# 📊 Olist 数据分析学习笔记（阶段 4：探索性分析 EDA）

> **前置准备**：已完成阶段1-3，得到清洗后的数据集 `df_orders_delivered`（96,470 条已送达订单），日期已转为 datetime 类型。
>
> **本阶段目标**：从订单、销售额、品类、物流等维度，用数据回答业务问题，并画出可视化图表。

---

## 📈 分析 1：订单量随时间变化

### 1.1 提取日期 + 按天统计订单数

```python
# 1. 从下单时间中提取"日期"（去掉时分秒）
# .dt.date 把 datetime 转成纯日期对象（如 2017-11-24）
df_orders_delivered['order_date'] = df_orders_delivered['order_purchase_timestamp'].dt.date

# 2. 按日期统计每天订单数
# groupby('日期')：把同一天的订单归到一组
# .size()：数每组有多少行 = 每天订单数
daily_orders = df_orders_delivered.groupby('order_date').size()

# 3. 看看结果
print("总天数：", len(daily_orders))
print("日均订单：", round(daily_orders.mean(), 1))   # round 保留1位小数
print("最高单日：", daily_orders.max())
print("最低单日：", daily_orders.min())
```

**输出**：
```
总天数： 612
日均订单： 157.6
最高单日： 1147
最低单日： 1
```

**解读**：
- 数据覆盖约 2 年（2016.9 - 2018.8）
- 日均 158 单，但最高 1147 单（日均的 7 倍多！）→ 可能有促销日
- 最低 1 单 → 平台早期单量稀少

---

### 1.2 画折线图：每日订单量趋势

```python
# matplotlib 画图三步法：建画布 → 画图 → 显示

# 第1步：创建画布，figsize 设置宽15英寸高5英寸（横长适合时间序列）
plt.figure(figsize=(15, 5))

# 第2步：画折线图
# x = 日期，y = 订单数；color 线条颜色；linewidth 线条粗细
plt.plot(daily_orders.index, daily_orders.values, color='steelblue', linewidth=1)

# 加标题和坐标轴标签
plt.title('Olist 每日订单量变化（2016-2018）', fontsize=14)
plt.xlabel('日期')
plt.ylabel('订单数')

# 旋转 x 轴标签 45 度，防止日期挤一起重叠
plt.xticks(rotation=45)

# 显示半透明网格线，方便读数（alpha 越小越透明）
plt.grid(True, alpha=0.3)

# 第3步：显示图表（Jupyter 里可省略，但写上是好习惯）
plt.show()
```

**matplotlib 画图三步法**：
```
1. plt.figure()  → 建画布
2. plt.plot()    → 画图
3. plt.show()    → 显示
```

**常用参数速查**：
| 参数 | 作用 |
|---|---|
| `figsize=(宽, 高)` | 画布尺寸（英寸） |
| `color='steelblue'` | 颜色 |
| `linewidth=1` | 线宽 |
| `rotation=45` | 刻度旋转角度 |
| `alpha=0.3` | 透明度（0~1） |

---

### 1.3 定位异常尖刺：找出订单量最高的一天

```python
# .idxmax()：返回最大值对应的索引（这里是日期）
# .max()：返回最大值本身
# 组合口诀：idxmax 找位置，max 找数值
peak_day = daily_orders.idxmax()
peak_value = daily_orders.max()

print("订单量最高的一天：", peak_day)
print("当天订单数：", peak_value)
```

**输出**：
```
订单量最高的一天： 2017-11-24
当天订单数： 1147
```

**数据故事**：2017-11-24 正是巴西**黑色星期五（Black Friday）**！
- 日均 158 单 → 黑五当天 1147 单 = **7.3 倍**
- 完整流程：画图 → 发现异常 → 定位日期 → 验证原因 ✅

> 💡 `.idxmax()` vs `.sort_values().head(1)`：都能找最大，但 `idxmax()` 更直接高效，只找最大值不重排整个数据。

---

### 1.4 验证黑五影响范围（前后一周）

```python
# 把日期字符串转成 datetime 对象，方便做日期运算
peak_date = pd.to_datetime(peak_day)

# 筛选黑五前后各7天的数据
# pd.Timedelta(days=7)：表示"7天的时间差"，可加减
# peak_date - 7天 = 黑五往前推一周
# 两个条件用 & 连接（每个条件必须加括号！）
mask = (daily_orders.index >= (peak_date - pd.Timedelta(days=7)).date()) & \
       (daily_orders.index <= (peak_date + pd.Timedelta(days=7)).date())
bf_period = daily_orders[mask]

print(bf_period)
```

**结论**：黑五是"**单日脉冲型**"促销，没有提前预热也没延后效应，只有 11-24 当天飙升。

**日期运算知识点**：
```python
日期 ± pd.Timedelta(days=N)  → 得到新日期
日期A - 日期B                 → 得到 Timedelta（时间差）
```

---

## 📦 分析 2：按月看订单趋势（降采样）

每日数据波动太大（像锯齿），按月统计趋势更平滑。这是"**降采样**"技巧。

```python
# 1. 提取"年-月"周期（如 2017-11）
# .dt.to_period('M')：把日期转成"年-月"周期，自动归到月
# 注意：不要用 .dt.month，它只取月份数字(1-12)，会把不同年的同月混一起！
df_orders_delivered['order_month'] = df_orders_delivered['order_purchase_timestamp'].dt.to_period('M')

# 2. 按月统计订单数
monthly_orders = df_orders_delivered.groupby('order_month').size()

# 3. 画图
plt.figure(figsize=(15, 5))
# marker='o'：折线上加圆点标记
# .astype(str)：把 Period 转成字符串，否则 matplotlib 画 x 轴可能报错
plt.plot(monthly_orders.index.astype(str), monthly_orders.values,
         marker='o', color='steelblue', linewidth=2)
plt.title('Olist 每月订单量趋势', fontsize=14)
plt.xlabel('年-月')
plt.ylabel('订单数')
plt.xticks(rotation=45)
plt.grid(True, alpha=0.3)
plt.show()
```

**结论**：
- 整体**增长趋势**，平台处于上升期
- **2017-11 达到顶峰**（黑五带动整月）
- 2018 年稳定在较高水平

**`.dt.to_period('M')` vs `.dt.month`**：
| 方法 | 结果 | 问题 |
|---|---|---|
| `.dt.month` | 数字 1-12 | ❌ 2017-11 和 2018-11 混在一起 |
| `.dt.to_period('M')` | 2017-11 | ✅ 区分不同年份的同月 |

---

## 💰 分析 3：销售额分析

### 3.1 计算每个订单的总金额

一笔订单可能含多个商品，需先按订单汇总价格和运费。

```python
# groupby('order_id')：按订单号分组
# .agg(新列名=(原列, 聚合函数))：同时算多列聚合，并自定义列名
#   - total_price：对 price 列求和（商品总价）
#   - total_freight：对 freight_value 列求和（运费总价）
# .reset_index()：把分组键 order_id 从索引变回普通列（方便后续合并）
order_value = df_items.groupby('order_id').agg(
    total_price=('price', 'sum'),
    total_freight=('freight_value', 'sum')
).reset_index()

# 算出每单客户实付总额 = 商品价 + 运费
order_value['order_total'] = order_value['total_price'] + order_value['total_freight']

# 看看结果
order_value.head()
```

**`.agg()` 知识点**：
- 比 `.size()`（只能数行数）强大，可**同时算多个指标**
- 语法：`.agg(新列名=(原列名, 聚合函数))`
- 聚合函数：`'sum'` 求和、`'mean'` 均值、`'count'` 计数、`'max'` 最大值

**`.reset_index()` 知识点**：
- `groupby` 后分组键默认变成**索引**（行标签），不是普通列
- 索引不能用 `df['order_id']` 访问，也无法用于合并
- `.reset_index()` 把索引变回普通列，索引重置为 0,1,2...
- **口诀**：groupby 后基本都要加 `.reset_index()`

---

### 3.2 合并订单表和金额表（merge）

把"金额信息"接到"订单表"上，才能按日期统计销售额。

```python
# merge 语法：左表.merge(右表, on='连接键', how='连接方式')
# on='order_id'：用 order_id 做连接（两张表都要有这列）
# how='inner'：内连接，只保留两表都有的 order_id
df_merged = df_orders_delivered.merge(order_value, on='order_id', how='inner')

# 看看合并后的结果
print("合并前行数 - 订单表:", len(df_orders_delivered))
print("合并前行数 - 金额表:", len(order_value))
print("合并后行数:", len(df_merged))
df_merged[['order_id', 'order_purchase_timestamp', 'order_total']].head()
```

**四种连接方式（类似 SQL JOIN）**：
| how | 含义 | 图示 |
|---|---|---|
| `'inner'` | 内连接，取交集（两边都有的） | ●●● |
| `'left'` | 左连接，保留左表全部，右表没有填 NaN | ●●●○○ |
| `'right'` | 右连接，保留右表全部 | ○○●●● |
| `'outer'` | 外连接，取并集，缺失填 NaN | ○●●●○ |

> 这里用 `inner`：只要"已送达且有金额"的订单，剔除无金额的异常单，保证销售额计算干净。

---

### 3.3 算月度销售额并画柱状图

```python
# 1. 提取年-月
df_merged['order_month'] = df_merged['order_purchase_timestamp'].dt.to_period('M')

# 2. 按月汇总销售额
# groupby 后只对一个列求和的简洁写法：groupby('分组列')['目标列'].sum()
monthly_sales = df_merged.groupby('order_month')['order_total'].sum().reset_index()

# 3. 把 Period 转成字符串（画图需要）
monthly_sales['order_month'] = monthly_sales['order_month'].astype(str)

# 4. 用 seaborn 画柱状图（语法比 matplotlib 更直观，直接传整个 DataFrame）
# sns.barplot(data=表, x=列名, y=列名)
plt.figure(figsize=(15, 5))
sns.barplot(data=monthly_sales, x='order_month', y='order_total', color='steelblue')
plt.title('Olist 每月销售额趋势', fontsize=14)
plt.xlabel('年-月')
plt.ylabel('销售额（雷亚尔）')
plt.xticks(rotation=45)
plt.grid(True, alpha=0.3, axis='y')   # axis='y' 只显示 y 轴网格
plt.show()
```

**`groupby` 两种写法对比**：
```python
# 写法1：只要一个聚合（简洁）
df.groupby('月份')['金额'].sum()

# 写法2：要多个聚合（用 .agg）
df.groupby('订单号').agg(
    总价=('价格','sum'),
    运费=('运费','sum')
)
```

**seaborn vs matplotlib**：
- `matplotlib`：底层，灵活但代码多，`plt.bar(x, y)`
- `seaborn`：高层，代码少更美观，`sns.barplot(data=df, x=, y=)`

**科学计数法**：y 轴 `1.15e6` = 1.15 × 10⁶ = 115 万雷亚尔。想显示完整数字可加 `plt.ticklabel_format(style='plain', axis='y')`。

---

### 3.4 计算客单价（AOV）

客单价 = 总销售额 ÷ 订单数，电商核心指标。

```python
total_revenue = df_merged['order_total'].sum()      # 总销售额
total_orders = df_merged['order_id'].nunique()      # 订单数（去重计数）
aov = total_revenue / total_orders                  # 客单价

# f-string 格式化：, 千分位，.2f 保留2位小数
print(f"总销售额: {total_revenue:,.2f} 雷亚尔")
print(f"总订单数: {total_orders:,} 笔")
print(f"平均客单价: {aov:.2f} 雷亚尔")
```

**输出**：
```
总销售额: 15,418,394.83 雷亚尔
总订单数: 96,470 笔
平均客单价: 159.83 雷亚尔
```

**计数方法对比**：
| 方法 | 含义 |
|---|---|
| `.nunique()` | 去重后计数（唯一值数量）✅ 数"实体数"首选 |
| `.count()` | 不去重计数（行数，可能重复） |
| `len(df)` | 总行数 |

**f-string 格式化速查**：
```python
f"{aov:.2f}"     # 154.32（保留2位小数）
f"{aov:,.2f}"    # 1,234,567.89（千分位+2位小数）
f"{aov:.1%}"     # 87.5%（百分比）
```

---

## 🛒 分析 4：热销品类分析

### 4.1 合并商品表和翻译表（葡语→英文）

商品表的品类名是葡萄牙语，先合并翻译表转成英文。

```python
# 读取翻译表
df_translation = pd.read_csv('date/product_category_name_translation.csv')

# 把商品表和翻译表合并
# how='left'：左连接，保留左表（商品表）所有行
# 没翻译到的品类顶多是英文列空着，不会丢商品数据
df_products = df_products.merge(df_translation, on='product_category_name', how='left')

# 看看效果
df_products[['product_id', 'product_category_name', 'product_category_name_english']].head(10)
```

> 💡 为什么用 `left` 不用 `inner`？有些品类名可能没收录在翻译表里，用 `inner` 会悄悄丢数据，`left` 保证商品不被误删。

---

### 4.2 合并 items 和 products，给每笔商品加品类

```python
# 合并前先选列：只取需要的两列，不要把整个商品表合过来（省内存、防混乱）
df_items_cat = df_items.merge(
    df_products[['product_id', 'product_category_name_english']],
    on='product_id',
    how='left'
)

# 看看合并结果
print("合并前行数:", len(df_items))
print("合并后行数:", len(df_items_cat))
df_items_cat[['order_id', 'product_id', 'price', 'product_category_name_english']].head()
```

> 💡 **合并前选列是好习惯**：商品表有 9 列，但我们只要品类。合并前先 `df[['需要的列']]` 筛选，结果表更干净。
>
> ⚠️ 合并后行数若比合并前多 → 一个 product_id 在 products 表出现多次（数据问题）；若一样 → 一对一，正常。

---

### 4.3 统计热销品类 Top 10（销量 + 销售额双口径）

```python
# 口径1：按销量（件数）统计 Top 10
# groupby('品类').size()：数每组有多少行 = 销量件数
# .sort_values(ascending=False)：降序（从大到小）
# .head(10)：取前10
top_qty = df_items_cat.groupby('product_category_name_english').size() \
                      .sort_values(ascending=False).head(10)

print("===== 销量 Top 10 品类 =====")
print(top_qty)

# 口径2：按销售额统计 Top 10
# groupby('品类')['price'].sum()：对价格列按品类分组求和
top_rev = df_items_cat.groupby('product_category_name_english')['price'].sum() \
                      .sort_values(ascending=False).head(10)

print("\n===== 销售额 Top 10 品类 =====")
print(top_rev)
```

**销量 Top 10**：
```
bed_bath_table           11115
health_beauty             9670
sports_leisure            8641
furniture_decor           8334
computers_accessories     7827
housewares                6964
watches_gifts             5991
telephony                 4545
garden_tools              4347
auto                      4235
```

**销售额 Top 10**：
```
health_beauty            1258681.34
watches_gifts            1205005.68
bed_bath_table           1036988.68
sports_leisure            988048.97
computers_accessories     911954.32
furniture_decor           729762.49
cool_stuff                635290.85
housewares                632248.66
auto                      592720.11
garden_tools              485256.46
```

**`.sort_values()` 详解**：
```python
.sort_values()                  # 默认升序（从小到大）
.sort_values(ascending=False)   # 降序（从大到小）← 排行榜常用
```

**为什么要看两个口径？**
- 销量Top ≠ 销售额Top
- 走量型品类：卖得多但便宜（如日用品）
- 高客单型品类：卖得少但贵（如手表礼品）
- 两个口径结合，才能区分"走量型"vs"高客单型"

---

### 4.4 三种品类类型分析

| 类型 | 代表品类 | 特征 | 策略 |
|---|---|---|---|
| **全能型** 👑 | health_beauty | 销量第2 + 销售额第1 | 重点扶持，加大曝光 |
| **高客单型** 💎 | watches_gifts, cool_stuff | 销量一般，单价高 | 适合做促销，利润空间大 |
| **走量型** 📦 | bed_bath_table, housewares | 销量高，单价低 | 用来引流，组合销售 |

**关键对比**：
- `bed_bath_table`：销量冠军（11,115件），但销售额只排第3 → 走量型
- `watches_gifts`：销量才第7（5,991），但销售额第2 → 高客单型（约201雷亚尔/件）
- `health_beauty`：销量第2 + 销售额第1 → 全能型摇钱树

---

### 4.5 画双坐标轴对比图

销量（几千）和销售额（百万）数量级差太大，用**双 y 轴**才能同图显示。

```python
# 第1步：把销量和销售额合并到一张表
# pd.DataFrame({...})：用字典创建新表（键=列名，值=数据）
# 两个 Series 按品类名（index）自动对齐合并
# .fillna(0)：没进另一个榜的品类填0
top_compare = pd.DataFrame({
    '销量': top_qty,
    '销售额': top_rev
}).fillna(0)

# 按销售额降序取前10
top_compare = top_compare.sort_values('销售额', ascending=False).head(10)
print(top_compare)
```

```python
# 第2步：画双坐标轴图
# fig, ax1 = plt.subplots()：创建画布和第一个坐标轴 ax1
# （双轴图必须用 ax 对象，plt 只能管一个 y 轴）
fig, ax1 = plt.subplots(figsize=(15, 6))

# 品类名作为 x 轴
x = top_compare.index

# 左轴：销量（柱状图）
# ax1.bar()：在左轴画柱状图
bars = ax1.bar(x, top_compare['销量'], color='lightblue', label='销量(件)')
ax1.set_xlabel('品类')
ax1.set_ylabel('销量(件)', color='blue')
ax1.tick_params(axis='y', labelcolor='blue')           # y轴刻度颜色
ax1.set_xticklabels(x, rotation=45, ha='right')        # ha='right' 右对齐

# 右轴：销售额（折线图）
# ax2 = ax1.twinx()：克隆一个共享 x 轴的新 y 轴
ax2 = ax1.twinx()
line = ax2.plot(x, top_compare['销售额'], color='red', marker='o',
                linewidth=2, label='销售额(雷亚尔)')
ax2.set_ylabel('销售额(雷亚尔)', color='red')
ax2.tick_params(axis='y', labelcolor='red')

plt.title('Top 10 品类：销量 vs 销售额对比', fontsize=14)
plt.tight_layout()   # 自动调整间距，防止标签重叠被裁掉
plt.show()
```

**双坐标轴三步法**：
| 步骤 | 代码 | 作用 |
|---|---|---|
| 1 | `fig, ax1 = plt.subplots()` | 创建画布和第一个坐标轴 |
| 2 | `ax1.bar(...)` | 在左轴画柱状图 |
| 3 | `ax2 = ax1.twinx()` | 克隆共享 x 轴的新 y 轴 |
| 4 | `ax2.plot(...)` | 在右轴画折线 |

**`plt.subplots()` vs `plt.figure()`**：
```python
plt.figure()              # 只建画布，用 plt 画图（简单图表）
fig, ax = plt.subplots()  # 建画布+返回坐标轴对象，用 ax 画图（复杂图表如双轴）
```

**图表观察结论**：
- `watches_gifts`、`cool_stuff`：蓝柱矮（销量低）+ 红线高（销售额高）→ 高客单型
- `bed_bath_table`：蓝柱最高（销量冠军）+ 红线中等 → 走量型
- `health_beauty`：蓝柱高 + 红线最高 → 全能型

---

## ⏱️ 分析 5：物流时效分析（进行中）

### 5.1 计算下单到送达的天数

```python
# 计算下单到送达的天数
# 日期A - 日期B：两个 datetime 相减，得到 Timedelta（时间差）
# .dt.days：把 Timedelta 转成整数天数（去掉时分秒）
df_merged['delivery_days'] = (
    df_merged['order_delivered_customer_date'] - df_merged['order_purchase_timestamp']
).dt.days

# 看看分布
print(df_merged['delivery_days'].describe())
```

**物流链路拆解**：
```
下单 ──→ 付款确认 ──→ 交给物流 ──→ 送达客户
purchase   approved     carrier       delivered
```
本步先算**端到端总时效**（下单→送达），后续深入专题再拆每个环节。

> ⚠️ 留意 `min` 有没有**负数**：若有，说明送达时间早于下单时间（数据错误或时区问题），需清洗。

---

## ✅ 阶段 4 阶段性小结

| # | 分析维度 | 核心发现 | 关键方法 |
|---|---|---|---|
| 1 | 订单量趋势 | 整体增长，2017-11黑五单日1147单爆发 | `groupby().size()`、`idxmax()` |
| 2 | 月度订单趋势 | 增长趋势，黑五月度顶峰 | `dt.to_period('M')` |
| 3 | 销售额分析 | 与订单量一致，客单价159.83雷亚尔 | `merge`、`agg`、`nunique` |
| 4 | 热销品类 | health_beauty全能型，watches_gifts高客单型 | `groupby().sum()`、双坐标轴图 |
| 5 | 物流时效 | （进行中） | `Timedelta`、`.dt.days` |

---

## 📚 本阶段新增 pandas/matplotlib 方法速查

| 方法 | 作用 |
|---|---|
| `df['列'].dt.date` | 提取日期部分 |
| `df['列'].dt.to_period('M')` | 转年-月周期 |
| `df['列'].dt.days` | Timedelta 转整数天数 |
| `pd.Timedelta(days=N)` | 时间差对象 |
| `pd.to_datetime()` | 转日期类型 |
| `s.idxmax()` / `s.idxmin()` | 最大/最小值的索引 |
| `s.sort_values(ascending=False)` | 降序排列 |
| `df.groupby('列').agg(新名=(原列,函数))` | 多列聚合 |
| `df.groupby('列')['目标列'].sum()` | 单列聚合 |
| `df.reset_index()` | 索引变回普通列 |
| `df.merge(右表, on=, how=)` | 合并表 |
| `df['列'].nunique()` | 去重计数 |
| `pd.DataFrame({...})` | 字典建表 |
| `df.fillna(0)` | 填充缺失值 |
| `plt.figure(figsize=)` | 建画布 |
| `plt.plot()` | 折线图 |
| `sns.barplot(data=, x=, y=)` | 柱状图 |
| `fig, ax = plt.subplots()` | 建画布+坐标轴 |
| `ax.twinx()` | 双 y 轴 |
| `plt.tight_layout()` | 自动调整间距 |
