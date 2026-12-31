# 第11章 SQL数据清洗
Python适合交互式探索、复杂逻辑和算法填充，但在企业环境中，**80%以上的日常清洗任务跑在SQL上**。数仓分层、ETL调度、定时数据修复，底层几乎全是SQL。本章聚焦：如何用纯SQL完成从探查到清洗的全流程，以及数仓体系下清洗层的标准设计。

> 核心原则：**SQL清洗的优势不是"能做多复杂"，而是"可调度、可审计、可复用、可版本化"。** 一条SQL就是一个数据管道节点，这是Python脚本难以替代的。

## 11.1 SQL清洗的基础武器库
在写清洗SQL之前，必须熟练掌握以下几类SQL语法——它们是清洗的"原子操作"。

### 11.1.1 空值处理
```sql
-- 空值判断（NULL不能用=判断）
WHERE age IS NULL;        -- ✅ 正确
WHERE age = NULL;         -- ❌ 永远返回false

-- 填充空值
COALESCE(age, 0)                    -- 取第一个非NULL值
COALESCE(address, '未知')           -- 字符串默认值
COALESCE(income, city_avg_income)  -- 用关联子查询填充

-- NULL与空字符串的区别
WHERE phone IS NULL OR phone = '';  -- 两者都要处理
```

### 11.1.2 条件分支
```sql
-- CASE WHEN：SQL清洗的灵魂
CASE 
    WHEN age IS NULL THEN '未知'
    WHEN age < 18 THEN '未成年'
    WHEN age BETWEEN 18 AND 35 THEN '青年'
    WHEN age BETWEEN 36 AND 60 THEN '中年'
    ELSE '老年'
END AS age_group

-- IIF（部分数据库支持，如SQL Server）
IIF(score >= 60, '及格', '不及格') AS pass_status
```

### 11.1.3 字符串清洗
```sql
-- 去空格
TRIM(name)                    -- 首尾空格
LTRIM(RTRIM(name))           -- 左空格+右空格
REPLACE(name, ' ', '')       -- 去除所有空格

-- 正则替换（MySQL 8.0+ / PostgreSQL / Hive）
REGEXP_REPLACE(phone, '[^0-9]', '')     -- 只保留数字
REGEXP_REPLACE(address, '[^\u4e00-\u9fa5]', '')  -- 只保留中文

-- 截取与拼接
SUBSTRING(phone, 1, 3)       -- 前3位
CONCAT('+86-', phone)        -- 拼接
```

### 11.1.4 日期处理
```sql
-- 字符串转日期
STR_TO_DATE('2026-12-29', '%Y-%m-%d')    -- MySQL
TO_DATE('2026-12-29', 'YYYY-MM-DD')      -- PostgreSQL/Hive
CAST('2026-12-29' AS DATE)               -- 标准SQL

-- 日期格式化
DATE_FORMAT(order_date, '%Y-%m-%d')      -- MySQL
TO_CHAR(order_date, 'YYYY-MM-DD')        -- PostgreSQL

-- 日期计算
DATE_ADD(order_date, INTERVAL 7 DAY)     -- MySQL
order_date + INTERVAL '7 days'           -- PostgreSQL
DATE_SUB(order_date, 7)                  -- Hive
```

## 11.2 数据探查SQL模板
清洗前必须先探查。以下是可直接复用的探查SQL模板：

### 11.2.1 表级概况
```sql
-- 行数、列数（列数需要查information_schema）
SELECT COUNT(*) AS total_rows FROM user_table;

-- 字段类型（MySQL）
DESCRIBE user_table;
```

### 11.2.2 空值率统计
```sql
SELECT 
    COUNT(*) AS total,
    SUM(CASE WHEN age IS NULL OR age = '' THEN 1 ELSE 0 END) AS age_null,
    ROUND(SUM(CASE WHEN age IS NULL OR age = '' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS age_null_pct,
    SUM(CASE WHEN income IS NULL THEN 1 ELSE 0 END) AS income_null,
    ROUND(SUM(CASE WHEN income IS NULL THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS income_null_pct
FROM user_table;
```

### 11.2.3 数值分布探查
```sql
-- 五数概括
SELECT 
    MIN(order_amount) AS min_val,
    PERCENTILE_APPROX(order_amount, 0.25) AS q1,
    PERCENTILE_APPROX(order_amount, 0.5) AS median,
    PERCENTILE_APPROX(order_amount, 0.75) AS q3,
    MAX(order_amount) AS max_val,
    AVG(order_amount) AS mean,
    STDDEV(order_amount) AS std
FROM order_table;
```

> `PERCENTILE_APPROX`是Hive/Spark SQL的近似分位数函数，大数据场景下比精确分位数快得多。

### 11.2.4 枚举值分布
```sql
SELECT 
    order_status, 
    COUNT(*) AS cnt,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) AS pct
FROM order_table 
GROUP BY order_status 
ORDER BY cnt DESC;
```

### 11.2.5 重复数据探查
```sql
-- 完全重复
SELECT *, COUNT(*) AS dup_cnt
FROM user_table
GROUP BY user_id, age, address, ...
HAVING COUNT(*) > 1;

-- 业务主键重复
SELECT user_id, COUNT(*) AS cnt
FROM user_table
GROUP BY user_id
HAVING COUNT(*) > 1
ORDER BY cnt DESC;
```

### 11.2.6 逻辑矛盾探查
```sql
-- 时间先后矛盾
SELECT *
FROM order_table
WHERE pay_time < order_time;

-- 数值矛盾
SELECT *
FROM order_table
WHERE ABS(order_amount - detail_total - shipping_fee + discount) > 0.01;

-- 状态矛盾
SELECT *
FROM order_table
WHERE order_status = '已取消' AND pay_time IS NOT NULL;
```

## 11.3 SQL清洗实战：完整案例
以一张电商订单表`ods_orders`（原始层）清洗到`dwd_orders`（明细层）为例：

```sql
-- ============ DWD层清洗SQL ============
INSERT OVERWRITE TABLE dwd_orders PARTITION (dt='2026-12-29')

SELECT 
    -- 1. 字段保留与重命名
    order_id,
    user_id,
    order_time,
    pay_time,
    ship_time,
    
    -- 2. 金额清洗：负值归零 + 盖帽
    CASE 
        WHEN order_amount < 0 THEN 0
        WHEN order_amount > percentile_99 THEN percentile_99
        ELSE order_amount
    END AS order_amount,
    
    -- 3. 缺失值填充
    COALESCE(address, '未知') AS address,
    COALESCE(coupon_amount, 0) AS coupon_amount,
    
    -- 4. 格式标准化
    TRIM(phone) AS phone_clean,
    REGEXP_REPLACE(phone, '[^0-9]', '') AS phone_std,
    DATE_FORMAT(order_time, 'yyyy-MM-dd') AS order_date,
    
    -- 5. 新增标记字段
    CASE WHEN age IS NULL THEN 1 ELSE 0 END AS age_missing_flag,
    CASE WHEN order_amount > percentile_99 THEN 1 ELSE 0 END AS amount_capped_flag,
    
    -- 6. 枚举值统一
    CASE order_status
        WHEN '1' THEN '待支付'
        WHEN '2' THEN '已支付'
        WHEN '3' THEN '已发货'
        WHEN '4' THEN '已完成'
        WHEN '5' THEN '已取消'
        ELSE '未知'
    END AS order_status_std,
    
    -- 7. 派生字段
    DATEDIFF(pay_time, order_time) AS pay_delay_hours,
    
    -- 8. 数据来源标记
    'ods_orders' AS data_source,
    CURRENT_TIMESTAMP() AS etl_time

FROM (
    -- 子查询：去重 + 计算盖帽阈值
    SELECT 
        o.*,
        PERCENTILE_APPROX(o.order_amount, 0.99) OVER() AS percentile_99
    FROM (
        -- 最内层：按业务主键去重，保留最新
        SELECT *
        FROM ods_orders
        WHERE dt = '2026-12-29'
        QUALIFY ROW_NUMBER() OVER(PARTITION BY order_id ORDER BY update_time DESC) = 1
    ) o
) t

-- 9. 逻辑校验过滤
WHERE order_time <= pay_time          -- 过滤时间矛盾
  AND order_amount >= 0               -- 过滤负金额
  AND user_id IS NOT NULL;            -- 过滤悬空外键
```

> `QUALIFY`是Hive/Spark SQL 2.0+的语法，等价于先开窗再过滤，比子查询嵌套更清晰。

## 11.4 窗口函数在清洗中的高级用法
窗口函数是SQL清洗中最强大的工具，没有之一。

### 11.4.1 去重保留最新
```sql
-- 按user_id去重，保留update_time最新的一条
SELECT *
FROM (
    SELECT *,
        ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY update_time DESC) AS rn
    FROM user_table
) t
WHERE rn = 1;
```

### 11.4.2 分组填充
```sql
-- 用同城市的中位数填充年龄缺失
SELECT 
    user_id,
    COALESCE(age, city_median_age) AS age_filled
FROM (
    SELECT *,
        MEDIAN(age) OVER(PARTITION BY city) AS city_median_age
    FROM user_table
) t;
```

### 11.4.3 连续异常检测
```sql
-- 检测同一用户连续3天消费超过1000元（刷单检测）
SELECT user_id, order_date, order_amount
FROM (
    SELECT *,
        SUM(CASE WHEN order_amount > 1000 THEN 1 ELSE 0 END) 
            OVER(PARTITION BY user_id ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS high_spend_cnt
    FROM order_table
) t
WHERE high_spend_cnt >= 3;
```

### 11.4.4 前后值填充（时间序列）
```sql
-- 用上一个非空值填充（前向填充）
SELECT 
    date,
    COALESCE(stock_price, LAG(stock_price) OVER(ORDER BY date)) AS price_filled
FROM stock_table;

-- 用前后非空值的平均填充
SELECT 
    date,
    COALESCE(stock_price, 
        (LAG(stock_price) OVER(ORDER BY date) + LEAD(stock_price) OVER(ORDER BY date)) / 2
    ) AS price_filled
FROM stock_table;
```

## 11.5 数仓分层：ODS→DWD清洗层设计
企业级数仓中，清洗不是一步到位，而是分层进行：

```
┌─────────────────────────────────────────────────┐
│  ODS（原始数据层）                               │
│  - 原始数据直接落地，不做任何清洗                  │
│  - 保留所有历史版本，可追溯                        │
├─────────────────────────────────────────────────┤
│  DWD（明细清洗层） ← 本章重点                     │
│  - 去重、空值处理、格式标准化                      │
│  - 枚举统一、逻辑校验                             │
│  - 输出：干净的单表明细                            │
├─────────────────────────────────────────────────┤
│  DWS（汇总层）                                   │
│  - 多表关联、宽表构建                             │
│  - 维度一致性校验                                 │
├─────────────────────────────────────────────────┤
│  ADS（应用层）                                   │
│  - 面向报表/模型的主题数据                         │
└─────────────────────────────────────────────────┘
```

### 11.5.1 DWD层清洗规范
```sql
-- DWD层命名规范
dwd_{业务域}_{实体}_{粒度}
-- 示例：dwd_trade_order_detail_df  (df = day full)
--       dwd_user_info_di           (di = day increment)

-- DWD层字段规范
-- 1. 所有字段必须有注释
-- 2. 新增字段命名：原字段名 + _clean / _std / _flag
-- 3. 必须保留原始字段（不覆盖）
-- 4. 必须包含 etl_time 字段
-- 5. 必须包含数据来源标记
```

### 11.5.2 增量清洗 vs 全量清洗
```sql
-- 全量清洗（每天全表重跑）
INSERT OVERWRITE TABLE dwd_orders PARTITION (dt='2026-12-29')
SELECT ... FROM ods_orders WHERE dt='2026-12-29';

-- 增量清洗（只处理新增数据）
INSERT INTO TABLE dwd_orders PARTITION (dt='2026-12-29')
SELECT ... FROM ods_orders WHERE dt='2026-12-29'
AND order_id NOT IN (SELECT order_id FROM dwd_orders WHERE dt='2026-12-29');
```

> 增量清洗效率高，但必须处理"更新"场景（如订单状态变更）。通常用`INSERT OVERWRITE`覆盖当天分区，而不是`INSERT INTO`。

## 11.6 存储过程与调度脚本
### 11.6.1 存储过程（MySQL / SQL Server）
```sql
DELIMITER //
CREATE PROCEDURE sp_clean_orders(IN p_date VARCHAR(8))
BEGIN
    -- 1. 清空目标分区
    DELETE FROM dwd_orders WHERE dt = p_date;
    
    -- 2. 执行清洗插入
    INSERT INTO dwd_orders
    SELECT ... FROM ods_orders WHERE dt = p_date;
    
    -- 3. 记录日志
    INSERT INTO cleaning_log (batch_date, rows_cleaned, etl_time)
    SELECT p_date, ROW_COUNT(), NOW();
END //
DELIMITER ;

-- 调用
CALL sp_clean_orders('20261229');
```

### 11.6.2 调度脚本（Shell + SQL）
```bash
#!/bin/bash
# clean_orders.sh

DT=$1
if [ -z "$DT" ]; then
    DT=$(date +%Y%m%d)
fi

echo "开始清洗: $DT"

hive -e "
INSERT OVERWRITE TABLE dwd_orders PARTITION (dt='$DT')
SELECT ...
FROM ods_orders
WHERE dt='$DT';
"

if [ $? -eq 0 ]; then
    echo "清洗成功: $DT"
    # 触发下游任务
    # airflow trigger_dag dwd_to_dws
else
    echo "清洗失败: $DT"
    exit 1
fi
```

## 11.7 SQL清洗的常见陷阱
1. **NULL参与运算**：`NULL + 1 = NULL`，任何与NULL的运算结果都是NULL，必须用`COALESCE`兜底；
2. **浮点比较**：`WHERE amount = 0.1`可能失败（浮点精度），应该用`ABS(amount - 0.1) < 0.0001`；
3. **字符串比较大小写**：MySQL默认不区分大小写（`'A'='a'`），需要`BINARY 'A'='a'`才区分；
4. **去重时未排序**：`ROW_NUMBER()`没有`ORDER BY`会导致随机保留，结果不可复现；
5. **子查询嵌套过深**：SQL超过5层嵌套，可读性和性能都会急剧下降，应该拆分成临时表；
6. **全表扫描**：清洗SQL忘记加分区条件`WHERE dt='xxx'`，导致全表扫描，拖垮集群。

```sql
-- ❌ 错误：忘记分区条件
SELECT * FROM ods_orders o JOIN dim_user u ON o.user_id = u.user_id;

-- ✅ 正确：限定分区
SELECT * FROM ods_orders WHERE dt='2026-12-29'
JOIN dim_user WHERE dt='2026-12-29' ON ...
```

## 11.8 本章小结
1. SQL清洗的核心武器：`COALESCE`、`CASE WHEN`、正则函数、窗口函数；
2. 探查SQL是清洗的前置步骤，空值率、分布、枚举、重复、逻辑矛盾五类探查缺一不可；
3. 窗口函数`ROW_NUMBER()`是SQL去重的首选方案，`QUALIFY`语法更简洁；
4. 数仓分层中，DWD层是清洗的核心战场，遵循命名规范、不覆盖原始字段、保留清洗标记；
5. 增量清洗注意"更新"场景，通常用`INSERT OVERWRITE`覆盖当天分区；
6. SQL清洗必须加分区条件，防止全表扫描拖垮集群。

> 思考题：
> 1. 用一条SQL实现：按user_id去重（保留最新），同时对age缺失值用同城市中位数填充，最后过滤掉order_amount为负的记录。请写出完整SQL。
> 2. 增量清洗场景下，如果一条订单记录的状态从"已支付"更新为"已完成"，你的清洗SQL如何处理？