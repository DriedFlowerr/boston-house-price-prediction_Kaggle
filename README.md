# Boston House Price Prediction (Kaggle)

## 项目目标
使用传统机器学习方法，对房价进行回归预测。

## 数据
- 训练集：`train.csv`
- 测试集：`test.csv`

## 主要流程
- 探索性分析（分布、相关性、离群点）
- 缺失值处理
- 特征工程（类型转换、总面积、偏度校正、独热编码）
- 线性模型（Lasso、Ridge）与梯度提升树（XGBoost）
- 模型集成（Stacking）

## 运行方式
在 VS Code 中打开 [boston-house-price.ipynb]，按顺序运行代码单元即可。

## 输出
生成 `submission.csv` 作为 Kaggle 提交文件。