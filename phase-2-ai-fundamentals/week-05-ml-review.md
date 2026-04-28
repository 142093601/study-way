# Week 05：机器学习基础

> 目标：用你的数学优势过一遍 ML 核心概念，不需要全学，聚焦最常用的

## ⚡ 你的起点

你是信息与计算科学专业，概率统计、线性代数、优化理论都学过。
这一周不是从零学 ML，而是**把数学知识映射到 ML 术语上**。

## Day 1（周一）：线性回归 & 逻辑回归

> 这两个你数学上已经学过，现在用代码实现一遍

### 上午 9:00-12:00 — 线性回归

**数学 → 代码映射**：
```
你学过的数学：      ML 里的名字：
y = Xθ + ε         → 线性模型
min ||y - Xθ||²    → 最小二乘法 / MSE 损失
θ = (X^TX)^(-1)X^Ty → 正规方程
∂J/∂θ = 0          → 梯度为零的解析解
```

```python
# day1/01_linear_regression.py
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score

# 造数据
np.random.seed(42)
X = np.random.randn(100, 3)
y = X @ np.array([2, -1, 0.5]) + np.random.randn(100) * 0.1

# 划分训练/测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# 训练
model = LinearRegression()
model.fit(X_train, y_train)

# 评估
y_pred = model.predict(X_test)
print(f"系数: {model.coef_}")          # 应该接近 [2, -1, 0.5]
print(f"截距: {model.intercept_:.4f}")
print(f"MSE: {mean_squared_error(y_test, y_pred):.4f}")
print(f"R²: {r2_score(y_test, y_pred):.4f}")

# 手动实现正规方程
theta = np.linalg.inv(X_train.T @ X_train) @ X_train.T @ y_train
print(f"手动计算系数: {theta}")
```

### 下午 14:00-17:00 — 逻辑回归

```python
# day1/02_logistic_regression.py
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.datasets import make_classification
from sklearn.metrics import classification_report, confusion_matrix

# 二分类数据
X, y = make_classification(n_samples=200, n_features=5, random_state=42)

model = LogisticRegression()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)
print(confusion_matrix(y_test, y_pred))
print(classification_report(y_test, y_pred))
```

**关键概念整理**：
- Sigmoid 函数：σ(z) = 1/(1+e^(-z))，把任意值映射到 (0,1)
- 交叉熵损失：-Σ[y·log(p) + (1-y)·log(1-p)]
- 逻辑回归 = 线性回归 + Sigmoid + 交叉熵损失

### 晚上复盘
- [ ] 线性回归的正规方程和梯度下降的区别？
- [ ] 逻辑回归为什么用交叉熵而不是 MSE？
- [ ] R² 分数的含义？

---

## Day 2（周二）：决策树 & 集成学习

### 上午 9:00-12:00 — 决策树

```python
# day2/01_decision_tree.py
from sklearn.tree import DecisionTreeClassifier, export_text
from sklearn.datasets import load_iris

iris = load_iris()
dt = DecisionTreeClassifier(max_depth=3, random_state=42)
dt.fit(iris.data, iris.target)

# 打印决策规则
print(export_text(dt, feature_names=iris.feature_names))
```

**核心概念**：
- 信息增益 / 基尼不纯度（分裂标准）
- 过拟合：树太深 → 记住了训练数据
- 剪枝：max_depth, min_samples_split, min_samples_leaf

### 下午 14:00-17:00 — 随机森林 & GBDT

```python
# day2/02_ensemble.py
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.model_selection import cross_val_score

# 随机森林 = 多棵树投票（Bagging）
rf = RandomForestClassifier(n_estimators=100, random_state=42)
rf_scores = cross_val_score(rf, X, y, cv=5)
print(f"随机森林: {rf_scores.mean():.3f} ± {rf_scores.std():.3f}")

# GBDT = 多棵树接力学习（Boosting）
gbdt = GradientBoostingClassifier(n_estimators=100, random_state=42)
gbdt_scores = cross_val_score(gbdt, X, y, cv=5)
print(f"GBDT: {gbdt_scores.mean():.3f} ± {gbdt_scores.std():.3f}")
```

**面试常问**：
- 随机森林 vs GBDT：Bagging 降方差，Boosting 降偏差
- XGBoost/LightGBM = GBDT 的高效实现

### 晚上复盘
- [ ] 决策树的分裂标准有哪些？
- [ ] 随机森林的"随机"体现在哪里？
- [ ] Bagging 和 Boosting 的区别？

---

## Day 3（周三）：特征工程 & Pipeline

### 上午 9:00-12:00 — 特征处理

```python
# day3/01_feature_engineering.py
import pandas as pd
from sklearn.preprocessing import StandardScaler, OneHotEncoder, LabelEncoder
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer

# 常见数据处理
df = pd.DataFrame({
    'age': [25, 30, None, 45],
    'city': ['北京', '上海', '北京', '深圳'],
    'salary': [10000, 15000, 12000, 20000]
})

# 数值特征：标准化
scaler = StandardScaler()
df['age_scaled'] = scaler.fit_transform(df[['age']].fillna(df['age'].mean()))

# 类别特征：One-Hot 编码
df_encoded = pd.get_dummies(df, columns=['city'])
print(df_encoded)
```

### 下午 14:00-18:00 — 完整 Pipeline

```python
# day3/02_pipeline.py
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier

# 定义特征处理
numeric_features = ['age', 'salary']
categorical_features = ['city']

preprocessor = ColumnTransformer([
    ('num', Pipeline([
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler())
    ]), numeric_features),
    ('cat', OneHotEncoder(), categorical_features)
])

# 完整 Pipeline
full_pipeline = Pipeline([
    ('preprocessor', preprocessor),
    ('classifier', RandomForestClassifier())
])

# 一行代码完成：预处理 + 训练
# full_pipeline.fit(X_train, y_train)
```

---

## Day 4（周四）：模型评估

### 上午 9:00-12:00 — 分类评估

```python
# day4/01_classification_metrics.py
from sklearn.metrics import (
    accuracy_score, precision_score, recall_score, f1_score,
    confusion_matrix, classification_report, roc_curve, auc
)

# 核心指标
print(f"准确率: {accuracy_score(y_true, y_pred):.3f}")
print(f"精确率: {precision_score(y_true, y_pred):.3f}")  # 预测为正的里面，多少真的是正
print(f"召回率: {recall_score(y_true, y_pred):.3f}")     # 所有正样本中，找回了多少
print(f"F1:     {f1_score(y_true, y_pred):.3f}")          # 精确率和召回率的调和平均

# ROC 曲线
fpr, tpr, thresholds = roc_curve(y_true, y_prob)
roc_auc = auc(fpr, tpr)
```

**记忆方法**：
```
精确率 = 你说是正的里面，多少是对的（宁可漏报，不要误报）
召回率 = 所有正的里面，你找回了多少（宁可误报，不要漏报）
F1 = 两者的平衡
```

### 下午 14:00-18:00 — 回归评估 + 过拟合

```python
# day4/02_regression_metrics.py
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score
import matplotlib.pyplot as plt

# 过拟合诊断
train_scores = []
test_scores = []

for depth in range(1, 20):
    dt = DecisionTreeClassifier(max_depth=depth)
    dt.fit(X_train, y_train)
    train_scores.append(dt.score(X_train, y_train))
    test_scores.append(dt.score(X_test, y_test))

# 画学习曲线
plt.plot(range(1, 20), train_scores, label='训练集')
plt.plot(range(1, 20), test_scores, label='测试集')
plt.xlabel('树深度')
plt.ylabel('准确率')
plt.legend()
plt.title('过拟合诊断')
plt.savefig('overfitting.png')
```

---

## Day 5（周五）：综合练习

### 上午 — Kaggle 入门赛

选一个入门赛做完整流程：
- Titanic（二分类，经典）
- House Prices（回归）

完整走一遍：
1. 数据探索（EDA）
2. 特征工程
3. 模型选择
4. 交叉验证
5. 提交结果

### 下午 — 整理笔记

写一篇总结：各算法适用场景速查表

```
| 算法 | 类型 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|----------|
| 线性回归 | 回归 | 可解释 | 只能线性 | 简单回归 |
| 逻辑回归 | 分类 | 快速 | 只能线性 | 二分类 |
| 决策树 | 都行 | 可解释 | 易过拟合 | 需要解释 |
| 随机森林 | 都行 | 稳定 | 慢 | 通用 |
| GBDT | 都行 | 精度高 | 调参难 | 竞赛常用 |
| SVM | 都行 | 小样本好 | 大数据慢 | 小数据 |
```

---

## ✅ 本周 Checklist

- [ ] Day 1: 线性回归 & 逻辑回归（手写 + sklearn）
- [ ] Day 2: 决策树、随机森林、GBDT
- [ ] Day 3: 特征工程 & Pipeline
- [ ] Day 4: 评估指标 & 过拟合诊断
- [ ] Day 5: Kaggle 入门赛完整流程
- [ ] 周六: 写算法速查表笔记

## 📚 推荐资源

- 📖 [Scikit-learn 官方教程](https://scikit-learn.org/stable/tutorial/)
- 📖 [吴恩达 ML 课程](https://www.bilibili.com/video/BV1FT4y1E74V)（B站免费）
- 📖 [Kaggle 入门教程](https://www.kaggle.com/learn)
- 🎥 [3Blue1Brown: 神经网络](https://www.bilibili.com/video/BV1bx411M7Zx)
