# 附录A～E

---

## 附录A 数据清洗工具清单

本附录按功能分类整理数据清洗常用工具与框架，涵盖开源与商业方案，供读者根据团队规模和技术栈选型参考。

### A.1 编程语言与核心库

|工具|类型|适用场景|学习难度|备注|
| ---- | ---- | ---- | ---- | ---- |
|Python|编程语言|通用清洗、探索性分析|★☆☆☆☆|数据清洗首选语言|
|Pandas|Python库|单机中小数据（≤百万行）|★☆☆☆☆|第10章详细讲解|
|Polars|Python/Rust库|单机大数据、高性能|★★☆☆☆|比Pandas快5~10倍|
|PySpark|Python/Scala库|分布式大数据清洗|★★★☆☆|第10章详细讲解|
|Dask|Python库|并行计算、超出内存的数据|★★☆☆☆|API兼容Pandas|
|Great Expectations|Python库|数据质量测试与验证|★★☆☆☆|第13章涉及|
|SQL|查询语言|数据库内清洗|★☆☆☆☆|每个数据工程师必备|

### A.2 数据质量监控工具

|工具|类型|开源/商业|核心能力|适用规模|
| ---- | ---- | ---- | ---- | ---- |
|Great Expectations|数据质量测试|开源|数据验证、文档生成、质量报告|中小~大型|
|dbt tests|SQL测试框架|开源（有商业版）|schema测试、自定义测试、CI集成|中小~大型|
|Monte Carlo|数据可观测性|商业|自动监控、异常检测、血缘|大型|
|Bigeye|数据可观测性|商业|自动阈值、异常检测|中大型|
|Deequ|数据质量库|开源（AWS开源）|基于Spark的质量度量|大型|
|Griffin|数据质量平台|开源（eBay开源）|准确性、完整性、及时性度量|大型|
|Soda|数据质量|开源+商业|轻量级数据测试|中小~大型|

### A.3 数据集成与ETL工具

|工具|类型|开源/商业|特点|
| ---- | ---- | ---- | ---- |
|Apache Airflow|工作流调度|开源|清洗Pipeline编排（第12章）|
|DolphinScheduler|工作流调度|开源|国产，可视化强|
|DataX|数据同步|开源（阿里）|异构数据源离线同步|
|SeaTunnel|数据集成|开源|实时+离线，轻量级|
|Flink CDC|实时数据捕获|开源|实时清洗（第18章物联网场景）|
|Kettle (Pentaho)|ETL工具|开源|拖拽式，低代码|
|Informatica|ETL平台|商业|企业级，功能全面|
|DataStage|ETL平台|商业|IBM产品，大型金融客户常用|

### A.4 数据治理与目录工具

|工具|类型|开源/商业|核心能力|
| ---- | ---- | ---- | ---- |
|Apache Atlas|数据治理|开源|数据血缘、元数据管理|
|DataHub|数据目录|开源（LinkedIn）|数据发现、血缘、治理|
|Amundsen|数据目录|开源（Lyft）|数据发现、元数据|
|Alation|数据目录|商业|智能数据目录、治理|
|Collibra|数据治理|商业|企业级治理平台|
|Marquez|数据血缘|开源|轻量级血缘追踪|

### A.5 数据可视化与探查工具

|工具|类型|开源/商业|用途|
| ---- | ---- | ---- | ---- |
|Jupyter Notebook|交互式分析|开源|探索性数据分析（第2章）|
|DataSpell|IDE|商业|JetBrains数据科学IDE|
|Tableau|BI工具|商业|数据质量可视化看板|
|Superset|BI工具|开源|轻量级数据看板|
|Grafana|监控看板|开源|质量指标实时监控（第13章）|
|Ydata-profiling|自动探查|开源|自动生成数据画像报告|

### A.6 大数据平台

|工具|类型|备注|
| ---- | ---- | ---- |
|Hadoop HDFS|分布式存储|大数据底座|
|Apache Hive|数据仓库|SQL on Hadoop|
|Apache Iceberg/Hudi|数据湖格式|支持UPSERT、时间旅行|
|ClickHouse|OLAP数据库|实时分析，速度快|
|Elasticsearch|搜索引擎|日志类数据清洗后检索|

> **选型建议**：小团队从Python+Pandas+SQL+Airflow起步即可；中大型团队建议引入Great Expectations做质量验证、DataHub做数据目录；超大规模（PB级）需要Spark+Flink+Iceberg+Atlas的组合。

---

## 附录B 正则表达式速查表

正则表达式是处理**格式不一致、脏文本**的利器。本附录整理数据清洗中最常用的正则模式。

### B.1 基础元字符

|元字符|含义|示例|
| ---- | ---- | ---- |
|`.`|任意单个字符（除换行）|`a.c` 匹配 abc, a1c|
|`\d`|数字 [0-9]|`\d\d` 匹配 12, 99|
|`\D`|非数字|`\D+` 匹配 abc|
|`\w`|字母/数字/下划线 [A-Za-z0-9_]|`\w+` 匹配 hello_123|
|`\W`|非\w|`\W+` 匹配 @#$|
|`\s`|空白字符（空格/制表/换行）|`\s+` 匹配多个空格|
|`\S`|非空白字符|`\S+` 匹配非空白|
|`^`|字符串开头|`^abc` 匹配以abc开头|
|`$`|字符串结尾|`xyz$` 匹配以xyz结尾|

### B.2 量词

|量词|含义|示例|
| ---- | ---- | ---- |
|`*`|0次或多次|`a*` 匹配 "", "a", "aaa"|
|`+`|1次或多次|`\d+` 匹配 "1", "123"|
|`?`|0次或1次|`colou?r` 匹配 color, colour|
|`{n}`|恰好n次|`\d{4}` 匹配4位数字|
|`{n,m}`|n到m次|`\d{2,4}` 匹配2~4位数字|
|`{n,}`|至少n次|`\w{3,}` 至少3个字符|

### B.3 分组与选择

|语法|含义|示例|
| ---- | ---- | ---- |
|`[abc]`|a或b或c|`[0-9]` 匹配任意数字|
|`[^abc]`|非a非b非c|`[^0-9]` 匹配非数字|
|`(abc)`|捕获分组|`(\d{4})-(\d{2})` 分组提取年月|
|`(?:abc)`|非捕获分组|只分组不匹配|
|`a\|b`|a或b|`cat\|dog` 匹配cat或dog|

### B.4 数据清洗常用正则模式

|场景|正则|说明|
| ---- | ---- | ---- |
|**手机号（中国大陆）**|`^1[3-9]\d{9}$`|11位，1开头，第二位3~9|
|**手机号（宽松提取）**|`1[3-9]\d{9}`|从文本中提取手机号|
|**固话（带区号）**|`^0\d{2,3}-\d{7,8}$`|如 010-12345678|
|**邮箱**|`^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$`|标准邮箱格式|
|**身份证号（18位）**|`^\d{17}[\dXx]$`|17位数字+1位校验|
|**IP地址（IPv4）**|`^(?:(?:25[0-5]|2[0-4]\d|[01]?\d\d?)\.){3}(?:25[0-5]|2[0-4]\d|[01]?\d\d?)$`|0~255.0~255.0~255.0~255|
|**URL**|`^https?://[^\s/$.?#].[^\s]*$`|HTTP/HTTPS链接|
|**日期 YYYY-MM-DD**|`^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$`|标准日期|
|**日期 YYYY/MM/DD**|`^\d{4}/(0[1-9]|1[0-2])/(0[1-9]|[12]\d|3[01])$`|斜杠分隔|
|**金额（带小数）**|`^\d+(\.\d{1,2})?$`|如 123, 123.45|
|**纯中文**|`^[\u4e00-\u9fa5]+$`|仅中文字符|
|**中文姓名（2~4字）**|`^[\u4e00-\u9fa5]{2,4}$`|中文姓名|
|**去除首尾空白**|`^\s+|\s+$`|trim操作|
|**多空格合并为单空格**|`\s+`|替换为单个空格|
|**HTML标签清除**|`<[^>]+>`|移除所有HTML标签|
|**连续重复字符**|`(.)\1+`|匹配 "aaa" 中的重复|
|**中英文混排分离**|`[\u4e00-\u9fa5]+`|提取中文部分|
|**提取数字**|`\d+(\.\d+)?`|提取整数或小数|

### B.5 Python正则示例

```python
import re

# 手机号提取
text = "联系我：13812345678，备用：15987654321"
phones = re.findall(r'1[3-9]\d{9}', text)
# → ['13812345678', '15987654321']

# 邮箱验证
email = "test@example.com"
is_valid = bool(re.match(r'^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$', email))

# 身份证号脱敏
id_card = "110101199001011234"
masked = re.sub(r'^(\d{6})\d{8}(\d{4})$', r'\1********\2', id_card)
# → "110101********1234"

# 去除多余空白
text = "  你好   世界  \t\n"
clean = re.sub(r'\s+', ' ', text.strip())
# → "你好 世界"

# 金额提取
text = "订单金额：¥1,234.56，运费：¥10"
amounts = re.findall(r'[\d,]+\.?\d*', text)
# → ['1,234.56', '10']
```

### B.6 SQL正则（Hive/Spark SQL）

```sql
-- Hive正则匹配
SELECT * FROM users WHERE phone RLIKE '^1[3-9][0-9]{9}$';

-- 提取邮箱域名
SELECT regexp_extract(email, '@(.+)$', 1) AS domain FROM users;

-- 替换（脱敏）
SELECT regexp_replace(phone, '^(\\d{3})\\d{4}(\\d{4})$', '$1****$2') AS masked_phone 
FROM users;

-- 分割
SELECT split(tags, ',') AS tag_array FROM items;
```

> **注意**：不同数据库正则语法略有差异。MySQL用`REGEXP`，Hive用`RLIKE`，PostgreSQL用`~`操作符。

---

## 附录C 数据标准模板

本附录提供可直接落地的数据标准文档模板，涵盖字段标准、枚举标准、编码标准三类。

### C.1 数据标准管理规范（模板）

```yaml
# ============================================================
# 数据标准文档模板 v1.0
# 适用域：用户域
# 版本：V1.2
# 生效日期：2026-01-01
# 负责人：用户中台团队
# 审批人：数据治理委员会
# ============================================================

domain:
  name: 用户域
  description: 用户基础信息、用户行为、用户标签相关标准
  owner: 用户中台
  version: V1.2
  effective_date: 2026-01-01

fields:
  # ─── 用户ID ───
  - name: user_id
    chinese_name: 用户ID
    layer: ODS/DWD/DWS/ADS  # 各层统一
    data_type: BIGINT
    length: 18
    nullable: false
    primary_key: true
    description: 用户全局唯一标识，由用户中心生成
    generation_rule: 雪花算法
    example: 123456789012345678
    constraints:
      - 纯数字
      - 长度18位
      - 全局唯一
    tags: [核心字段, 用户标识]

  # ─── 手机号 ───
  - name: phone
    chinese_name: 手机号
    data_type: VARCHAR
    length: 11
    nullable: true
    description: 用户绑定手机号
    format: ^1[3-9]\d{9}$
    mask_rule: 前3后4脱敏 → 138****5678
    encryption: AES-256（存储加密）
    example: "13812345678"
    constraints:
      - 11位数字
      - 1开头，第二位3~9
    tags: [PII, 敏感字段]

  # ─── 邮箱 ───
  - name: email
    chinese_name: 邮箱
    data_type: VARCHAR
    length: 64
    nullable: true
    format: ^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$
    mask_rule: 用户名首字符保留 → a***@domain.com
    example: "zhangsan@example.com"

  # ─── 性别 ───
  - name: gender
    chinese_name: 性别
    data_type: TINYINT
    nullable: true
    description: 用户性别
    enum:
      0: 未知
      1: 男
      2: 女
    default: 0
    tags: [枚举字段]

  # ─── 出生日期 ───
  - name: birth_date
    chinese_name: 出生日期
    data_type: DATE
    format: yyyy-MM-dd
    description: 用户出生日期
    constraints:
      - 不能晚于当前日期
      - 不能早于1900-01-01
    example: "1990-05-15"

  # ─── 注册时间 ───
  - name: register_time
    chinese_name: 注册时间
    data_type: TIMESTAMP
    format: yyyy-MM-dd HH:mm:ss
    timezone: Asia/Shanghai
    description: 用户注册成功时间
    constraints:
      - 不能晚于当前时间
      - 不能早于平台上线时间
    example: "2024-03-15 14:30:00"

  # ─── 用户状态 ───
  - name: user_status
    chinese_name: 用户状态
    data_type: TINYINT
    enum:
      0: 未激活
      1: 正常
      2: 冻结
      3: 注销
    default: 0
    description: 用户账户状态
```

### C.2 枚举值标准模板

```yaml
# ============================================================
# 枚举值标准 v1.0
# ============================================================

enums:
  order_status:
    name: 订单状态
    domain: 交易域
    values:
      0: 待支付
      1: 已支付
      2: 已发货
      3: 已完成
      4: 已取消
      5: 已退款
    mapping_rules:
      - source: ods_orders.status
        target: dwd_orders.order_status
        note: 直接映射，无需转换

  payment_method:
    name: 支付方式
    domain: 交易域
    values:
      1: 支付宝
      2: 微信支付
      3: 银行卡
      4: 余额
      5: 其他
    mapping_rules:
      - source: ods_pay.channel
        target: dwd_pay.payment_method
        transform: |
          CASE channel
            WHEN 'alipay' THEN 1
            WHEN 'wechat' THEN 2
            WHEN 'bank' THEN 3
            ELSE 5
          END

  device_type:
    name: 设备类型
    domain: 流量域
    values:
      1: iOS
      2: Android
      3: Web
      4: 小程序
      5: 其他
```

### C.3 编码标准模板

```yaml
# ============================================================
# 编码标准（编码规范统一）
# ============================================================

naming_conventions:
  table_naming:
    pattern: "{layer}_{domain}_{entity}"
    example: "dwd_trade_orders"
    layers:
      ods: 原始数据层
      dwd: 明细数据层
      dws: 汇总数据层
      ads: 应用数据层
      dim: 维度层

  column_naming:
    pattern: "snake_case（小写+下划线）"
    examples:
      - user_id
      - order_amount
      - create_time
    forbidden:
      - 驼峰命名（userName）
      - 中文列名
      - 保留字（order, group, user）

  field_categories:
    id_fields: "{entity}_id"  # user_id, order_id
    time_fields: "{action}_time"  # create_time, pay_time
    amount_fields: "{entity}_amount"  # order_amount, refund_amount
    count_fields: "{entity}_cnt"  # order_cnt, login_cnt
    rate_fields: "{entity}_rate"  # conversion_rate
    status_fields: "{entity}_status"  # order_status

data_type_standards:
  id: BIGINT
  amount: DECIMAL(20,2)  # 金额统一decimal，禁止float
  time: TIMESTAMP  # 禁止用STRING存时间
  date: DATE
  phone: VARCHAR(11)  # 禁止BIGINT存手机号（会丢失前导0）
  enum: TINYINT  # 枚举统一tinyint
  text: STRING  # 长文本
  boolean: TINYINT  # 0/1表示

comment_standards:
  table_comment: "必须填写，说明表用途、更新频率、负责人"
  column_comment: "必须填写，说明字段含义、枚举值、示例"
  etl_comment: "每个清洗步骤必须添加注释"
```

### C.4 标准偏离检测SQL模板

```sql
-- ============================================================
-- 标准偏离检测（自动化巡检）
-- 运行频率：每日
-- ============================================================

-- 1. 数据类型偏离
SELECT 
    'phone_type' AS check_item,
    SUM(CASE WHEN phone NOT RLIKE '^\\d{11}$' THEN 1 ELSE 0 END) AS violation_cnt,
    COUNT(*) AS total,
    ROUND(SUM(CASE WHEN phone NOT RLIKE '^\\d{11}$' THEN 1 ELSE 0 END) / COUNT(*) * 100, 2) AS violation_rate
FROM dwd_user_info
WHERE dt = '${dt}';

-- 2. 枚举值偏离
SELECT 
    'gender_enum' AS check_item,
    SUM(CASE WHEN gender NOT IN (0, 1, 2) THEN 1 ELSE 0 END) AS violation_cnt,
    COUNT(*) AS total
FROM dwd_user_info
WHERE dt = '${dt}';

-- 3. 时间格式偏离
SELECT 
    'register_time_format' AS check_item,
    SUM(CASE WHEN register_time > CURRENT_TIMESTAMP() THEN 1 ELSE 0 END) AS future_time_cnt,
    SUM(CASE WHEN register_time < '2020-01-01' THEN 1 ELSE 0 END) AS too_old_time_cnt
FROM dwd_user_info
WHERE dt = '${dt}';

-- 4. 空值率偏离（超过阈值告警）
SELECT 
    'user_id_null' AS check_item,
    SUM(CASE WHEN user_id IS NULL THEN 1 ELSE 0 END) AS null_cnt,
    COUNT(*) AS total,
    ROUND(SUM(CASE WHEN user_id IS NULL THEN 1 ELSE 0 END) / COUNT(*) * 100, 2) AS null_rate
FROM dwd_user_info
WHERE dt = '${dt}'
HAVING null_rate > 0.1;  -- 超过0.1%告警
```

---

## 附录D 清洗规则库

本附录汇总各行业的通用清洗规则，按脏数据类型分类，可直接复用或改编。

### D.1 缺失值处理规则

|规则ID|规则名称|适用场景|处理方式|代码示例（SQL）|
| ---- | ---- | ---- | ---- | ---- |
|MV-001|主键空值删除|主键字段为空|直接删除|`WHERE user_id IS NOT NULL`|
|MV-002|均值填充|数值型字段，近似正态分布|均值填充|`COALESCE(age, AVG(age) OVER())`|
|MV-003|中位数填充|数值型字段，偏态分布|中位数填充|`COALESCE(income, MEDIAN(income) OVER())`|
|MV-004|众数填充|类别型字段|众数填充|`COALESCE(gender, MODE() WITHIN GROUP(ORDER BY gender))`|
|MV-005|前向填充|时间序列数据|上一行值填充|`LAST_VALUE(value IGNORE NULLS) OVER(ORDER BY ts)`|
|MV-006|后向填充|时间序列数据|下一行值填充|`FIRST_VALUE(value IGNORE NULLS) OVER(ORDER BY ts ROWS BETWEEN 1 FOLLOWING AND 1 FOLLOWING)`|
|MV-007|插值填充|时序连续数据|线性插值|`INTERPOLATE(value, ts)`（Spark SQL）|
|MV-008|标记缺失|任何场景（保守策略）|保留空值，添加标记列|`CASE WHEN col IS NULL THEN 1 ELSE 0 END AS col_is_null`|
|MV-009|业务默认值|有明确业务默认值|填充默认值|`COALESCE(status, 0)`|
|MV-010|关联填充|可从其他表获取|JOIN后填充|`COALESCE(a.phone, b.phone)`|

### D.2 异常值处理规则

|规则ID|规则名称|检测方法|处理方式|代码示例|
| ---- | ---- | ---- | ---- | ---- |
|AV-001|3σ法则|均值±3倍标准差|截断或标记|`CASE WHEN amount > avg+3*std THEN avg+3*std END`|
|AV-002|IQR法则|Q1-1.5IQR ~ Q3+1.5IQR|标记异常|`amount BETWEEN q1-1.5*iqr AND q3+1.5*iqr`|
|AV-003|业务阈值|业务常识定义上下限|超范围标记|`age BETWEEN 0 AND 120`|
|AV-004|孤立森林|无监督学习|模型标记|`IForest(contamination=0.05)`|
|AV-005|Z-Score|标准化偏离度|`|z| > 3`标记|`ABS((x - mean) / std) > 3`|
|AV-006|箱线图法|四分位距|离群点标记|同IQR|
|AV-007|时序异常|STL分解/Prophet|标记突变点|`zscore(residual) > 3`|
|AV-008|逻辑矛盾|跨字段校验|标记矛盾|`end_time < start_time`|

### D.3 重复值处理规则

|规则ID|规则名称|适用场景|处理方式|代码示例|
| ---- | ---- | ---- | ---- | ---- |
|DV-001|完全重复删除|所有字段相同|保留第一条|`ROW_NUMBER() OVER(PARTITION BY * ORDER BY etl_time) = 1`|
|DV-002|主键去重|主键重复|保留最新/最完整|`ROW_NUMBER() OVER(PARTITION BY id ORDER BY update_time DESC) = 1`|
|DV-003|模糊去重|姓名+电话近似匹配|聚类后合并|`edit_distance(name) < 2 AND phone相似`|
|DV-004|跨表去重|多源数据合并|UNION + 去重|`UNION DISTINCT`|
|DV-005|保留非空最多|主键重复，字段互补|合并非空值|`COALESCE(a.col, b.col)`|

### D.4 格式不一致处理规则

|规则ID|规则名称|适用场景|处理方式|代码示例|
| ---- | ---- | ---- | ---- | ---- |
|FM-001|大小写统一|枚举/分类字段|统一小写|`LOWER(status)`|
|FM-002|去除空白|所有字符串字段|trim|`TRIM(col)`|
|FM-003|日期格式统一|多种日期格式|统一为yyyy-MM-dd|`TO_DATE(col, 'yyyy/MM/dd')`|
|FM-004|手机号格式化|带区号/空格/横线|提取纯数字|`REGEXP_REPLACE(phone, '[^0-9]', '')`|
|FM-005|金额单位统一|元/万元/分混用|统一为元|`CASE unit WHEN '分' THEN amount/100 ... END`|
|FM-006|编码统一|UTF-8/GBK混用|统一UTF-8|ETL层转换|
|FM-007|布尔值统一|0/1/true/false/Y/N|统一为0/1|`CASE WHEN col IN ('true','Y','yes') THEN 1 ELSE 0 END`|

### D.5 逻辑矛盾处理规则

|规则ID|规则名称|检测逻辑|处理方式|
| ---- | ---- | ---- | ---- |
|LC-001|时间矛盾|结束时间 < 开始时间|标记 + 交换或置空|
|LC-002|金额矛盾|订单金额 ≠ 商品金额之和|标记 + 以明细为准重算|
|LC-003|状态矛盾|已退款但状态非退款|标记 + 修正状态|
|LC-004|外键不存在|子表外键在父表无匹配|标记 + 删除或置空|
|LC-005|枚举冲突|同一实体不同源枚举值不同|标记 + 按优先级取|
|LC-006|业务规则冲突|未满18岁购买成人商品|标记 + 人工复核|

### D.6 跨表清洗规则

|规则ID|规则名称|场景|SQL模式|
| ---- | ---- | ---- | ---- |
|CT-001|外键一致性|订单user_id在用户表存在|`LEFT JOIN + IS NULL检测`|
|CT-002|金额对账|DWD金额 vs 财务金额|`ABS(a.amount - b.amount) > 0.01`|
|CT-003|计数一致性|订单数 = 明细数之和|`GROUP BY + HAVING COUNT(*) != SUM(detail_cnt)`|
|CT-004|状态同步|订单状态与支付状态一致|`a.status != b.status`|
|CT-005|增量一致性|今日新增 ≥ 昨日新增（合理性）|`today_cnt < yesterday_cnt * 0.5 → 告警`|

### D.7 脱敏规则

|规则ID|规则名称|适用场景|处理方式|
| ---- | ---- | ---- | ---- |
|MS-001|手机号脱敏|展示场景|`138****5678`|
|MS-002|身份证脱敏|展示场景|`110101********1234`|
|MS-003|邮箱脱敏|展示场景|`a***@domain.com`|
|MS-004|姓名脱敏|展示场景|`张**`|
|MS-005|银行卡脱敏|展示场景|`6222********1234`|
|MS-006|地址脱敏|展示场景|`北京市海淀区****`|
|MS-007|哈希脱敏|关联场景（不可逆）|`MD5(phone + salt)`|
|MS-008|加密存储|存储场景（可逆）|`AES_ENCRYPT(col, key)`|

### D.8 行业专用规则

|行业|规则ID|规则名称|说明|
| ---- | ---- | ---- | ---- |
|电商|EC-001|GMV对账偏差<0.5%|DWD vs 财务系统|
|电商|EC-002|退款订单金额≤原订单|逻辑校验|
|金融|FN-001|借贷平衡校验|借=贷|
|金融|FN-002|交易流水连续性|流水号不中断|
|金融|FN-003|审计日志不可篡改|WORM存储|
|医疗|MD-001|EMPI主索引匹配|多源患者合并|
|医疗|MD-002|ICD-10归一|诊断编码统一|
|医疗|MD-003|LIS单位统一|mg/dL → mmol/L|
|医疗|MD-004|异常只标不改|检验异常值保留原始|
|物联网|IoT-001|时序对齐|多传感器时间对齐|
|物联网|IoT-002|噪声检测|3σ/小波去噪|
|物联网|IoT-003|漂移检测|线性回归斜率检测|
|物联网|IoT-004|脉冲检测|突变阈值检测|
|物联网|IoT-005|冻结检测|连续相同值超阈值|

---

## 附录E 术语表

本术语表按字母顺序排列，涵盖数据清洗、数据质量、数据治理领域的核心术语。

### A

|术语|英文|定义|
| ---- | ---- | ---- |
|准确率|Accuracy|数据与真实值的符合程度|
|主动学习|Active Learning|挑选最有价值的样本让人标注的机器学习方法|
|数据资产目录|Data Catalog|数据资产的注册、发现、理解平台|

### B

|术语|英文|定义|
| ---- | ---- | ---- |
|数据血缘|Data Lineage|数据从源头到消费的完整流转路径|
|业务主键|Business Key|业务层面的唯一标识（如订单号）|

### C

|术语|英文|定义|
| ---- | ---- | ---- |
|数据清洗|Data Cleaning|检测并纠正数据中的错误和不一致|
|数据质量六维度|DAMA Six Dimensions|完整性、准确性、一致性、及时性、唯一性、有效性|
|CDC（变更数据捕获）|Change Data Capture|捕获数据库的增删改变更|

### D

|术语|英文|定义|
| ---- | ---- | ---- |
|数据治理|Data Governance|对数据资产的管理行使权力和控制|
|数据质量|DQ (Data Quality)|数据满足使用要求的程度|
|数据标准|Data Standard|数据的定义、格式、编码的统一规范|
|数据脱敏|Data Masking|对敏感数据进行变形处理|
|数据漂移|Data Drift|数据分布随时间发生变化|

### E

|术语|英文|定义|
| ---- | ---- | ---- |
|EDA（探索性数据分析）|Exploratory Data Analysis|通过统计和可视化理解数据特征|
|ETL|Extract-Transform-Load|数据抽取、转换、加载|
|ELT|Extract-Load-Transform|先加载后转换（数据湖模式）|
|EMPI|Enterprise Master Patient Index|企业级患者主索引（医疗）|

### F

|术语|英文|定义|
| ---- | ---- | ---- |
|数据联邦|Federation|跨数据源统一查询而不移动数据|

### G

|术语|英文|定义|
| ---- | ---- | ---- |
|GMV|Gross Merchandise Volume|商品交易总额|

### H

|术语|英文|定义|
| ---- | ---- | ---- |
|HIPAA|Health Insurance Portability and Accountability Act|美国医疗信息隐私法案|

### I

|术语|英文|定义|
| ---- | ---- | ---- |
|ICD-10|International Classification of Diseases|国际疾病分类第10版|
|IQR（四分位距）|Interquartile Range|Q3 - Q1，用于异常值检测|
|数据孤岛|Data Silo|数据分散在不同系统无法互通|

### K

|术语|英文|定义|
| ---- | ---- | ---- |
|KPI|Key Performance Indicator|关键绩效指标|

### L

|术语|英文|定义|
| ---- | ---- | ---- |
|数据湖|Data Lake|以原始格式存储海量数据的存储库|
|LLM|Large Language Model|大语言模型|

### M

|术语|英文|定义|
| ---- | ---- | ---- |
|MDM（主数据管理）|Master Data Management|企业核心数据的统一管理|
|元数据|Metadata|描述数据的数据|

### P

|术语|英文|定义|
| ---- | ---- | ---- |
|PII（个人身份信息）|Personally Identifiable Information|可识别个人的信息|
|Pipeline|Data Pipeline|数据流转的自动化管道|

### Q

|术语|英文|定义|
| ---- | ---- | ---- |
|数据质量评分|DQ Score|综合评估数据质量的量化分数|

### R

|术语|英文|定义|
| ---- | ---- | ---- |
|RACI矩阵|Responsible-Accountable-Consulted-Informed|责任分配矩阵|
|正则化|Normalization|将数据转换为统一格式（注意与数据库范式区分）|

### S

|术语|英文|定义|
| ---- | ---- | ---- |
|SLA（服务等级协议）|Service Level Agreement|数据质量/时效的承诺协议|
|Schema|Schema|数据库表结构定义|
|数据溯源|Provenance|追踪数据的来源和历史变更|

### T

|术语|英文|定义|
| ---- | ---- | ---- |
|时序数据|Time Series Data|按时间顺序采集的数据点序列|

### W

|术语|英文|定义|
| ---- | ---- | ---- |
|数据仓库|Data Warehouse|面向主题、集成、稳定、反映历史变化的数据集合|

### Z

|术语|英文|定义|
| ---- | ---- | ---- |
|脏数据|Dirty Data|存在错误、不完整、不一致、重复等问题的数据|
|3σ法则|3-Sigma Rule|均值±3倍标准差之外的数据点视为异常|

---

> **附录使用建议**：
> - **附录A（工具清单）**：选型时参考，根据团队规模和预算选择组合；
> - **附录B（正则速查）**：写清洗代码时直接查阅，建议打印出来贴在工位；
> - **附录C（标准模板）**：复制到YAML/Markdown文件中，按实际业务修改后发布；
> - **附录D（规则库）**：清洗规则设计时直接复用，按规则ID引用便于追溯；
> - **附录E（术语表）**：跨团队沟通时对齐概念，避免"鸡同鸭讲"。

---

**至此，《数据清洗：从脏数据到可信资产》全书正文（第1～21章）+ 附录A～E 已全部完成。** 加上之前完成的各章，整本书的骨架、血肉和工具箱都已齐备。