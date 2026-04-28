# Week 05：机器学习回顾

> 目标：用你的数学优势快速过一遍 ML 基础，为深度学习做准备

## 本周任务

### Day 1-2：经典 ML 算法
- [ ] 线性回归 / 逻辑回归（你数学好，重点理解损失函数推导）
- [ ] 决策树 / 随机森林 / GBDT
- [ ] SVM（拉格朗日对偶，你的数学功底用得上）
- [ ] K-Means 聚类
- [ ] PCA 降维

**关键公式要能手推**：
- 线性回归的正规方程：$\theta = (X^TX)^{-1}X^Ty$
- 逻辑回归的交叉熵损失：$J = -\frac{1}{m}\sum[y\log\hat{y} + (1-y)\log(1-\hat{y})]$
- SVM 的对偶问题

### Day 3：Scikit-learn 实战
- [ ] Pipeline 构建
- [ ] 特征工程：标准化、编码、缺失值处理
- [ ] 交叉验证
- [ ] 超参数调优：GridSearch / RandomSearch

**练习 — 完整 ML Pipeline**：
```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import cross_val_score

pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('clf', RandomForestClassifier(n_estimators=100))
])

scores = cross_val_score(pipeline, X, y, cv=5, scoring='accuracy')
print(f"Accuracy: {scores.mean():.3f} ± {scores.std():.3f}")
```

### Day 4-5：模型评估
- [ ] 混淆矩阵、精确率、召回率、F1
- [ ] ROC 曲线、AUC
- [ ] 偏差-方差权衡（Bias-Variance Tradeoff）
- [ ] 过拟合 / 欠拟合的诊断与解决

## 推荐资源

- 📖 《Hands-On Machine Learning》第三版（前 7 章）
- 📖 吴恩达 ML 课程（Coursera / B站搬运）
- 📝 Scikit-learn 官方教程

## 本周产出

- [ ] Jupyter Notebook：经典 ML 算法对比实验
- [ ] 选一个 Kaggle 入门赛做一次完整提交
- [ ] 笔记：各算法适用场景 & 数学原理总结

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
