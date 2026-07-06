# 📒 Olist 数据分析学习笔记（阶段 1-3）

## 📋 项目背景

Olist 是巴西的一家电商平台，连接中小卖家和消费者。本数据集包含 2016-2018 年的真实订单数据，共 **9 个 CSV 文件**，存放在 `date/` 文件夹下。

### 数据表概览

| 表名 | 行数 | 列数 | 作用 |
|---|---|---|---|
| `olist_orders_dataset` | 99,441 | 8 | ⭐ 订单主表（核心） |
| `olist_customers_dataset` | 99,441 | 5 | 客户信息 |
| `olist_order_items_dataset` | 112,650 | 7 | 订单内的商品明细 |
| `olist_order_payments_dataset` | 103,886 | 5 | 支付记录 |
| `olist_order_reviews_dataset` | 99,224 | 7 | 评价记录 |
| `olist_products_dataset` | 32,951 | 9 | 商品目录 |
| `olist_sellers_dataset` | 3,095 | 4 | 卖家目录 |
| `olist_geolocation_dataset` | — | — | 地理位置信息 |
| `product_category_name_translation` | — | — | 葡语品类名→英文翻译 |

### 表的连接关系

```
       olist_customers
            │
       customer_id
            │
            ▼
       olist_orders  ◄──── olist_order_payments   (order_id)
            │
         order_id
            │
     ┌──────┴──────┐
     ▼              ▼
olist_order_items   olist_order_reviews  (order_id)
     │
  ┌──┴──┐
  ▼     ▼
olist_products    olist_sellers
  │
  ▼
product_category_name_translation
```

**核心要点**：`orders` 订单表是中心，通过 `order_id` 和 `customer_id` 与其他表关联。

---

## 📖 阶段 1：导入库与读取数据

### 1.1 导入数据分析库

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

%matplotlib inline
```

| 库 | 作用 |
|---|---|
| `pandas` | 表格数据处理，核心库（DataFrame 结构） |
| `numpy` | 数值计算 |
| `matplotlib.pyplot` | 基础绘图库 |
| `seaborn` | 基于 matplotlib 的高级绘图库，图表更美观 |
| `%matplotlib inline` | Jupyter 魔法命令，让图表直接显示在 cell 输出中 |

> 💡 `as pd` 是给库起别名，是社区约定俗成的写法，所有人写法一致，方便交流。

---

### 1.2 读取订单主表

```python
df_orders = pd.read_csv('date/olist_orders_dataset.csv')
df_orders.head()
```

**知识点**：
- `pd.read_csv('路径')` —— 读取 CSV 文件，返回 DataFrame
- 路径 `'date/olist_orders_dataset.csv'` 表示 `date` 文件夹下的文件
- `df_orders =` —— 把读取结果存入变量，方便后续使用
- `.head()` —— 默认显示前 5 行，快速预览数据

> 💡 命名规范：`df_` 前缀表示这是一个 DataFrame，后面跟表名，如 `df_orders`、`df_items`，一眼就能看出存的是什么。

---

### 1.3 读取其余 6 个核心表

```python
df_customers = pd.read_csv('date/olist_customers_dataset.csv')
df_items = pd.read_csv('date/olist_order_items_dataset.csv')
df_payments = pd.read_csv('date/olist_order_payments_dataset.csv')
df_reviews = pd.read_csv('date/olist_order_reviews_dataset.csv')
df_products = pd.read_csv('date/olist_products_dataset.csv')
df_sellers = pd.read_csv('date/olist_sellers_dataset.csv')
```

读取结果（各表规模）：

```
订单表 orders：    (99441, 8)
客户表 customers： (99441, 5)
订单商品表 items： (112650, 7)
支付表 payments：  (103886, 5)
评价表 reviews：   (99224, 7)
商品表 products：  (32951, 9)
卖家表 sellers：   (3095, 4)
```

---

## 🔍 阶段 2：数据概览

### 2.1 用 `.info()` 看表格结构

```python
df_orders.info()
```

输出解读：
- **99,441 行 × 8 列**
- 每列含义、非空值数量、数据类型
- 发现：所有列都是 `str`（字符串）类型，**包括日期列** ⚠️
- 发现：3 列有缺失值（付款时间、发货时间、送达时间）

### 订单表字段含义

| 列名 | 含义 | 缺失数 |
|---|---|---|
| `order_id` | 订单号（主键，唯一） | 0 |
| `customer_id` | 客户号（每单不同） | 0 |
| `order_status` | 订单状态 | 0 |
| `order_purchase_timestamp` | 下单时间 | 0 |
| `order_approved_at` | 付款确认时间 | 160 |
| `order_delivered_carrier_date` | 交给物流时间 | 1,783 |
| `order_delivered_customer_date` | 送达客户时间 | 2,965 |
| `order_estimated_delivery_date` | 预计送达时间 | 0 |

---

### 2.2 用 `.shape` 看数据规模

```python
df_orders.shape   # 输出 (99441, 8)
```

返回 `(行数, 列数)` 元组。

---

### 2.3 用 `.describe()` 看统计量

```python
df_orders.describe()
```

> ⚠️ 注意：`.describe()` 默认只统计**数字列**。订单表全是字符串，所以显示的是文字列的统计：`count`（计数）、`unique`（唯一值数）、`top`（最频繁值）、`freq`（出现次数）。

**关键发现**：
- `order_status` 有 8 种取值，最频繁的是 `delivered`（96,478 次）
- `order_id`、`customer_id` 的 `unique` = 总行数 → 每行都唯一，可作主键
- 预计送达时间只有 459 种不同值 → 是批量预设的，非逐单计算

---

### 2.4 用 `.describe()` 看数字列统计（items 表）

```python
df_items[['price', 'freight_value']].describe()
```

输出：

| 统计量 | price 价格 | freight_value 运费 |
|---|---|---|
| count | 112,650 | 112,650 |
| mean | 120.65 | 19.99 |
| std | 183.63 | 15.81 |
| min | 0.85 | 0.00 |
| 25% | 39.90 | 13.08 |
| 50% | 74.99 | 16.26 |
| 75% | 134.90 | 21.15 |
| max | 6,735 | 409.68 |

**关键洞察**：
1. **均值（120.65）远大于中位数（74.99）** → 价格分布严重右偏（长尾分布），少数高价商品拉高均值
2. **标准差（183.63）比均值还大** → 价格差异巨大，从 0.85 到 6,735
3. **运费相对集中**（std 仅 15.81）→ 运费可能按重量/距离计算，与商品价不完全挂钩
4. **存在 0 元运费** → 可能为包邮或数据异常

> 💡 **统计量含义速查**：
> - `mean` 均值：平均值
> - `std` 标准差：数据离散程度，越大越分散
> - `min/max` 最小/最大值
> - `25%/50%/75%` 分位数：50% 即中位数，25% 表示有 25% 的数据低于此值

---

### 2.5 用 `.head()` 预览订单商品表

```python
df_items.head(10)
```

`items` 表各字段：

| 列名 | 含义 |
|---|---|
| `order_id` | 订单号 |
| `order_item_id` | 同一订单内第几个商品（1, 2, 3...） |
| `product_id` | 商品编号 |
| `seller_id` | 卖家编号 |
| `shipping_limit_date` | 卖家发货截止时间 |
| `price` | 商品价格（雷亚尔 R$） |
| `freight_value` | 运费 |

> 💡 **关键概念**：一笔订单可含多个商品（1对多关系），所以在 items 表中同一个 `order_id` 会出现多行，用 `order_item_id` 区分。

---

## 🧹 阶段 3：数据清洗

数据清洗三大任务：**缺失值处理**、**类型转换**、**重复值检查**。

### 3.1 统计缺失值

```python
df_orders.isnull().sum()
```

输出：

```
order_id                            0
customer_id                         0
order_status                        0
order_purchase_timestamp            0
order_approved_at                 160
order_delivered_carrier_date     1783
order_delivered_customer_date    2965
order_estimated_delivery_date       0
```

**方法说明**：
- `.isnull()` → 标记每个单元格是否为空（返回 True/False 的 DataFrame）
- `.sum()` → True 当作 1 求和，得到每列缺失总数

---

### 3.2 验证缺失值原因：查看订单状态分布

```python
df_orders['order_status'].value_counts()
```

输出：

```
delivered      96478
shipped         1107
canceled         625
unavailable      609
invoiced         314
processing       301
created            5
approved           2
```

**验证结论**：
- `delivered`（已送达）= 96,478
- 送达时间非空数 = 99,441 - 2,965 = 96,476
- 两者几乎吻合 → **送达时间缺失是合理的**，对应未送达订单（shipped/canceled 等）

**`.value_counts()` 知识点**：统计某列每个值的出现次数，分类列分析必备。加 `normalize=True` 可返回占比。

---

### 3.3 筛选已送达订单

```python
df_orders_delivered = df_orders[df_orders['order_status'] == 'delivered']

print("筛选后订单数：", len(df_orders_delivered))
print("送达时间缺失数：", df_orders_delivered['order_delivered_customer_date'].isnull().sum())
```

**知识点**：
- `df_orders['order_status'] == 'delivered'` → 生成布尔掩码（True/False 序列）
- `df_orders[掩码]` → 只保留 True 的行，即**条件筛选**
- 存入新变量 `df_orders_delivered`，原数据不动（好习惯）

> ⚠️ **避坑**：变量名用**下划线** `df_orders_delivered`，不要用点号 `df_orders.delivered`（pandas 会误认为是访问列）。

筛选后仍有 823 条送达时间为空（状态是 delivered 但时间没填），需进一步清理。

---

### 3.4 删除残留缺失 + 转换日期类型

```python
# 1. 删除送达时间仍为空的订单
df_orders_delivered = df_orders_delivered.dropna(subset=['order_delivered_customer_date'])

# 2. 定义需要转换的日期列
date_cols = ['order_purchase_timestamp',
             'order_approved_at',
             'order_delivered_carrier_date',
             'order_delivered_customer_date',
             'order_estimated_delivery_date']

# 3. 用循环把每列转成 datetime 类型
for col in date_cols:
    df_orders_delivered[col] = pd.to_datetime(df_orders_delivered[col])

# 4. 验证转换结果
df_orders_delivered.info()
```

**方法说明**：
- `.dropna(subset=[列名])` → 只针对指定列删除缺失行
- `pd.to_datetime(列)` → 把字符串转成 datetime 类型
- `for col in date_cols:` → 循环遍历列名列表，避免重复代码
- 转换后 5 列类型变为 `datetime64[us]`

**为什么要转 datetime？** 转换后可用 `.dt` 访问器提取时间维度：

```python
df['order_purchase_timestamp'].dt.year       # 年份
df['order_purchase_timestamp'].dt.month      # 月份
df['order_purchase_timestamp'].dt.dayofweek  # 星期几（0=周一）
df['order_purchase_timestamp'].dt.hour       # 小时
df['A'] - df['B']                            # 两个日期相减 = 时间差
```

这是后续算物流时效、按月统计的基础。

---

### 3.5 检查重复值

```python
print("订单表重复：", df_orders_delivered.duplicated().sum())
print("订单商品表重复：", df_items.duplicated().sum())
print("支付表重复：", df_payments.duplicated().sum())
print("评价表重复：", df_reviews.duplicated().sum())
print("商品表重复：", df_products.duplicated().sum())
print("客户表重复：", df_customers.duplicated().sum())
print("卖家表重复：", df_sellers.duplicated().sum())
```

结果：**全部为 0**，数据无重复行 ✅

**方法说明**：
- `.duplicated()` → 标记重复行（True/False）
- `.sum()` → 统计重复行总数

---

## ✅ 阶段 1-3 总结

| 阶段 | 核心方法 | 完成情况 |
|---|---|---|
| 1. 数据导入 | `pd.read_csv()` | ✅ 7 个表全部读入 |
| 2. 数据概览 | `.info()` `.describe()` `.head()` `.shape` | ✅ 搞清结构和分布 |
| 3. 数据清洗 | `.isnull()` `.dropna()` `pd.to_datetime()` `.duplicated()` | ✅ 99,441 → 96,470 行 |

**最终数据集**：`df_orders_delivered`，96,470 条已送达订单，日期类型已转换，无缺失无重复，可进入分析阶段。

---

## 📚 已掌握的 pandas 方法速查

| 方法 | 作用 |
|---|---|
| `pd.read_csv()` | 读取 CSV |
| `df.head(n)` | 前 n 行 |
| `df.info()` | 结构/类型/缺失概览 |
| `df.describe()` | 统计量（数字列或文字列） |
| `df.shape` | (行数, 列数) |
| `df['列名']` | 选取一列 |
| `df[['列1','列2']]` | 选取多列 |
| `df[条件]` | 条件筛选 |
| `df.isnull().sum()` | 每列缺失数 |
| `df.dropna(subset=[])` | 删除缺失行 |
| `pd.to_datetime()` | 转日期类型 |
| `df.duplicated().sum()` | 重复行数 |
| `df['列'].value_counts()` | 分类计数 |
| `df['列'].dt.year/month` | 提取时间维度 |
