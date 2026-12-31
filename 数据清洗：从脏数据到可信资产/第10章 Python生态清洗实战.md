好，第二部分全部收官。现在进入第三部分——**工程落地：工具与规模化**。这部分把前面学的清洗方法论，从"单机脚本"推向"可复用、可调度、可监控的数据工程体系"。

我直接开始写第10章。

---

# 第10章 Python生态清洗实战
前9章我们侧重方法论和决策逻辑，本章开始落地——用Python把清洗方案变成可执行的代码。Python是数据分析师、算法工程师最常用的清洗工具，但**会用pandas不等于会做数据清洗**。很多人写的清洗脚本存在三个致命问题：隐式修改原数据、代码不可复用、没有异常处理。

> 核心原则：**清洗代码不是一次性草稿，而是需要可复现、可维护、可追溯的工程资产。** 本章不讲pandas基础语法，只讲清洗场景下的工程级写法。

## 10.1 清洗脚本的标准结构
一个合格的清洗脚本，应该遵循固定结构：

```python
# ============ 标准清洗脚本模板 ============
# 1. 导入与配置
import pandas as pd
import numpy as np
from datetime import datetime

# 2. 加载原始数据（不修改原数据）
df_raw = pd.read_csv('data_raw.csv')
df = df_raw.copy()  # 始终在副本上操作

# 3. 初始化清洗日志
cleaning_log = {
    'start_time': datetime.now(),
    'input_rows': len(df),
    'operations': []
}

# 4. 清洗步骤（每一步独立、可开关）
# Step 1: 去重
# Step 2: 缺失值处理
# Step 3: 异常值处理
# Step 4: 格式标准化
# Step 5: 逻辑校验

# 5. 验证
# 6. 输出
# 7. 记录日志
```

### 10.1.1 绝不隐式修改原数据
```python
# ❌ 错误：inplace=True 隐式修改，无法回溯
df.dropna(inplace=True)
df['age'].fillna(df['age'].mean(), inplace=True)

# ✅ 正确：链式赋值，保留原始数据
df_clean = df.dropna().copy()
df_clean['age'] = df_clean['age'].fillna(df_clean['age'].mean())
```

> `inplace=True`是pandas中最危险的参数之一。它直接修改原对象，一旦出错无法恢复，且破坏函数式编程的可复现性。**生产环境中禁止使用`inplace=True`。**

### 10.1.2 每一步清洗独立成函数
```python
def remove_duplicates(df, subset, keep='last'):
    """去重"""
    before = len(df)
    df = df.sort_values('update_time', ascending=False) if 'update_time' in df.columns else df
    df = df.drop_duplicates(subset=subset, keep=keep)
    after = len(df)
    return df, {'step': 'dedup', 'deleted': before - after}

def handle_missing(df, strategy='median', columns=None):
    """缺失值处理"""
    before_nulls = df[columns].isnull().sum().sum()
    for col in columns:
        if strategy == 'median':
            df[col] = df[col].fillna(df[col].median())
        elif strategy == 'mode':
            df[col] = df[col].fillna(df[col].mode()[0])
    after_nulls = df[columns].isnull().sum().sum()
    return df, {'step': 'fillna', 'filled': before_nulls - after_nulls}

# 主流程
df = df_raw.copy()
df, log1 = remove_duplicates(df, subset=['user_id'])
df, log2 = handle_missing(df, strategy='median', columns=['age', 'income'])
```

## 10.2 完整清洗工作流实战
以一份电商用户订单数据集为例，演示从加载到输出的完整流程。

```python
import pandas as pd
import numpy as np
from datetime import datetime

# ============ 1. 加载数据 ============
df_raw = pd.read_csv('orders_raw.csv')
df = df_raw.copy()

# ============ 2. 数据探查 ============
print(f"原始数据: {df.shape}")
print(df.describe(include='all'))
print(f"空值统计:\n{df.isnull().sum()}")
print(f"重复行: {df.duplicated().sum()}")

# ============ 3. 去重 ============
df = df.sort_values('update_time', ascending=False)
df = df.drop_duplicates(subset=['order_id'], keep='first')

# ============ 4. 缺失值处理 ============
# order_amount缺失 → 删除（关键字段）
df = df.dropna(subset=['order_amount'])
# address缺失 → 填充"未知"
df['address'] = df['address'].fillna('未知')
# age缺失 → 标记+分组中位数填充
df['age_missing'] = df['age'].isnull().astype(int)
df['age'] = df.groupby('city')['age'].transform(lambda x: x.fillna(x.median()))

# ============ 5. 异常值处理 ============
# 负金额 → 删除
df = df[df['order_amount'] >= 0]
# 极端高值 → 盖帽
upper = df['order_amount'].quantile(0.99)
df['amount_capped'] = (df['order_amount'] > upper).astype(int)
df['order_amount'] = df['order_amount'].clip(upper=upper)

# ============ 6. 格式标准化 ============
df['phone'] = df['phone'].astype(str).str.replace(r'\D', '', regex=True)
df['order_date'] = pd.to_datetime(df['order_date'], errors='coerce')

# ============ 7. 逻辑校验 ============
# 下单时间不能晚于支付时间
logic_violations = df[df['order_time'] > df['pay_time']]
df = df[df['order_time'] <= df['pay_time']]

# ============ 8. 验证 ============
print(f"清洗后数据: {df.shape}")
print(f"残留空值: {df.isnull().sum().sum()}")
print(f"残留重复: {df.duplicated(subset=['order_id']).sum()}")

# ============ 9. 输出 ============
df.to_csv('orders_clean.csv', index=False)
print("清洗完成")
```

## 10.3 Pandas高级清洗技巧
### 10.3.1 apply vs 向量化
```python
# ❌ 慢：apply逐行执行
df['age_group'] = df['age'].apply(lambda x: '青年' if x < 30 else '中年')

# ✅ 快：向量化操作（np.where / pd.cut）
df['age_group'] = np.where(df['age'] < 30, '青年', '中年')
df['age_group'] = pd.cut(df['age'], bins=[0, 18, 35, 60, 120], labels=['少年', '青年', '中年', '老年'])
```

> 百万行数据，`apply`可能耗时数分钟，向量化操作只需几秒。

### 10.3.2 条件填充（where / mask）
```python
# where: 满足条件保留原值，不满足填充
df['score'] = df['score'].where(df['score'] <= 100, 100)

# mask: 满足条件填充，不满足保留原值（与where相反）
df['score'] = df['score'].mask(df['score'] < 0, 0)
```

### 10.3.3 分组填充
```python
# 按分组填充缺失值
df['income'] = df.groupby('city')['income'].transform(lambda x: x.fillna(x.median()))

# 按多列分组
df['price'] = df.groupby(['category', 'brand'])['price'].transform(lambda x: x.fillna(x.mean()))
```

### 10.3.4 自定义聚合清洗
```python
# 对重复记录做自定义合并
def merge_duplicates(group):
    return pd.Series({
        'order_amount': group['order_amount'].sum(),  # 金额求和
        'order_count': len(group),                     # 记录次数
        'last_update': group['update_time'].max()      # 最新时间
    })

df_dedup = df.groupby('user_id').apply(merge_duplicates).reset_index()
```

## 10.4 PySpark：海量数据分布式清洗
当数据量超过单机内存（百万→亿级），pandas失效，需要PySpark。

### 10.4.1 PySpark清洗基础
```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("data_cleaning").getOrCreate()

# 加载数据
df = spark.read.csv("hdfs://path/to/data.csv", header=True, inferSchema=True)

# 去重
df = df.dropDuplicates(['user_id'])

# 缺失值处理
df = df.fillna({'address': '未知', 'age': 0})

# 条件填充
df = df.withColumn('age',
    F.when(df['age'].isNull(), F.median('age').over(Window.partitionBy('city')))
     .otherwise(df['age'])
)

# 异常值盖帽
upper = df.approxQuantile('order_amount', [0.99], 0.01)[0]
df = df.withColumn('order_amount', F.when(df['order_amount'] > upper, upper).otherwise(df['order_amount']))

# 格式标准化
df = df.withColumn('phone', F.regexp_replace('phone', r'\D', ''))

# 输出
df.write.mode('overwrite').parquet("hdfs://path/to/clean/")
```

### 10.4.2 PySpark vs Pandas 对照表
|操作|Pandas|PySpark|
| ---- | ---- | ---- |
|去重|`drop_duplicates()`|`dropDuplicates()`|
|填充|`fillna()`|`fillna()` / `na.fill()`|
|条件|`np.where()`|`F.when().otherwise()`|
|分组聚合|`groupby().agg()`|`groupBy().agg()`|
|窗口函数|不支持|`Window`|
|执行方式|立即执行（eager）|懒执行（lazy）|

> PySpark的懒执行特性意味着：代码定义的是"计算图"，只有遇到`show()`、`count()`、`write()`才会真正执行。

### 10.4.3 数据倾斜处理
```python
# 数据倾斜：某个city的用户特别多，groupby时该分区特别慢
# 解决方案：加盐（salting）
df = df.withColumn('city_salt', F.concat('city', F.lit('_'), F.rand() % 10))
df = df.groupBy('city_salt').agg(F.median('age').alias('age_median'))
```

## 10.5 文本清洗专用库
### 10.5.1 中文文本清洗
```python
import jieba
import re

# 去除HTML标签
df['text'] = df['text'].str.replace(r'<[^>]+>', '', regex=True)

# 去除URL
df['text'] = df['text'].str.replace(r'http\S+', '', regex=True)

# 中文分词
df['words'] = df['text'].apply(lambda x: ' '.join(jieba.lcut(x)))

# 去除停用词
stopwords = set(open('stopwords.txt').read().split())
df['words'] = df['words'].apply(lambda x: ' '.join([w for w in x.split() if w not in stopwords]))
```

### 10.5.2 模糊匹配库
```python
# fuzzywuzzy：字符串相似度
from fuzzywuzzy import fuzz

similarity = fuzz.ratio("北京市海淀区", "北京海淀中关村")  # 67
similarity = fuzz.token_sort_ratio("北京市海淀区", "北京海淀中关村")  # 更高

# rapidfuzz：fuzzywuzzy的C++加速版，速度快10倍
from rapidfuzz import fuzz as rfuzz
```

### 10.5.3 数据校验库
```python
# pandera：定义数据模式，自动校验
import pandera as pa

schema = pa.DataFrameSchema({
    'user_id': pa.Column(int, nullable=False),
    'age': pa.Column(int, pa.Check.in_range(0, 120)),
    'email': pa.Column(str, pa.Check.str_matches(r'^[\w\.-]+@[\w\.-]+\.\w+$')),
})

# 校验
validated_df = schema.validate(df)
```

## 10.6 清洗代码的工程规范
### 10.6.1 配置化
```python
# config.yaml
cleaning_config:
  dedup:
    subset: ['user_id']
    keep: 'last'
  missing:
    age: {method: 'median_by_group', group_by: ['city', 'gender']}
    address: {method: 'fill', value: '未知'}
  outliers:
    order_amount: {method: 'winsorize', limits: [0.01, 0.99]}
```

```python
# 从配置文件加载规则
import yaml
with open('config.yaml') as f:
    config = yaml.safe_load(f)

# 根据配置执行清洗
```

### 10.6.2 异常处理
```python
def safe_fillna(df, column, value):
    try:
        df[column] = df[column].fillna(value)
    except KeyError:
        print(f"警告: 字段 {column} 不存在")
    except Exception as e:
        print(f"填充失败: {e}")
    return df
```

### 10.6.3 单元测试
```python
# test_cleaning.py
import pytest

def test_remove_duplicates():
    df = pd.DataFrame({'user_id': [1, 1, 2], 'age': [20, 25, 30]})
    result, _ = remove_duplicates(df, subset=['user_id'])
    assert len(result) == 2
    assert result[result['user_id']==1]['age'].iloc[0] == 25  # 保留最后一条
```

## 10.7 本章小结
1. 清洗脚本必须遵循标准结构：加载→探查→清洗→验证→输出→日志；
2. 禁止`inplace=True`，始终在副本上操作，保留原始数据；
3. 每一步清洗独立成函数，可复用、可开关；
4. 向量化操作远快于`apply`，百万行数据必须向量化；
5. 亿级数据用PySpark分布式清洗，注意数据倾斜处理；
6. 清洗规则配置化，代码与规则分离；
7. 清洗代码需要异常处理和单元测试，保证稳定性。

> 思考题：
> 1. 你写了一个清洗脚本，本地测试通过，但放到生产环境跑失败了。请列出至少5种可能的失败原因。
> 2. PySpark的懒执行特性会给清洗调试带来什么困扰？如何排查？