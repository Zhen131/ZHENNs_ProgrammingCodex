---
type: 技术卡片
status: 草稿
aliases: [Class Weights, Class Weight, class_weight, 类别权重, 类权重, Weighted Loss, 加权损失, Cost-Sensitive Learning, 代价敏感学习, Sample Weight]
created: 2026-11-17
updated: 2026-11-17
---

# Class Weights（类别权重）

## 一句话

一类有 2,506 条，另一类只有 682 条。你不想为了拉平把多的那类扔掉 1,800 条。那就数据全留着，训练时规定：猜错一条少数类，罚的分是猜错一条多数类的 3.7 倍。给每一类定的这个倍数叫 Class Weights。

## 背景：它出现前的问题

治 [[Class Imbalance（类别不平衡）]] 最直接的办法是 [[Resampling（重采样）]]。它有个绕不开的代价：欠采样要扔数据，过采样要重复数据。标签是花钱花时间打出来的，扔掉很可惜。

## 核心机制

[[Loss Function（损失函数）]] 默认把每条样本的 loss 直接加起来，每条分量是 1。Class Weights 把分量改掉：每条样本的 loss 先乘上它所属类别的权重，再加起来。

```text
总 loss = Σ  weight[这条样本的类别] × 这条样本的 loss
```

权重怎么定？最常用的是"和数量成反比"：

```text
weight[c] = 样本总数 / (类别数 × 第 c 类的样本数)
```

两类各 2,506 条和 682 条时，算出来是 0.64 和 2.34。两个数相除正好是 3.7，也就是数量的比例倒过来。效果上，每一类对总 loss 的贡献变得一样大，模型再也不能靠只猜多数类来压低 loss。

### 最小例子

```python
import numpy as np
from sklearn.utils.class_weight import compute_class_weight

classes = np.unique(y_train)
weights = compute_class_weight("balanced", classes=classes, y=y_train)   # 就是上面那条公式
class_weight = dict(zip(classes, weights))

model.fit(X_train, y_train, epochs=5, class_weight=class_weight)         # Keras
```

scikit-learn 的很多模型更省事，直接写 `LogisticRegression(class_weight="balanced")`。

## 典型使用场景

- 数据少，一条都扔不起。我自己的七分类任务上，欠采样后用 3,819 条训练，Macro-F1 是 0.66；改用 Class Weights 把 7,027 条全用上，是 0.69。
- 两类错误的代价本来就不一样。漏掉一个病人比误报一个健康人严重得多，这时权重按代价定，不按数量定。这个思路叫 Cost-Sensitive Learning（代价敏感学习）。

## 局限性

- 和过采样一样不产生新信息。少数类的样本被放大了音量，但还是那几条。
- 权重太大时训练会不稳：碰到一条少数类样本，参数被猛拽一下。类别数量差到几百倍时要给权重封个顶。
- 模型输出的概率会偏。它被训练得更愿意说"少数类"，所以输出的 0.7 不再代表真实的七成把握。

## 容易混淆

**Class Weights 和模型的 weights（权重参数）是两个东西。** 模型的 weights 是训练要学出来的几万个数。Class Weights 是你在训练前定好的几个数，只用来算 loss，训练中不变。

**效果上约等于过采样。** 一类的权重是 3，和把这一类每条样本复制 3 份，对总 loss 的影响几乎一样。区别是 Class Weights 不占内存，也不会让一个 batch 里塞满同一条样本的复制品。

## 关联

- [[Class Imbalance（类别不平衡）]]：Class Weights 要治的那个问题。
- [[Resampling（重采样）]]：同一个问题的另一种治法，改数据不改 loss。两者选一个，叠着用等于补偿了两次。
- [[Loss Function（损失函数）]]：Class Weights 就是往 loss 里加的一组乘数。
- [[Gradient Descent（梯度下降）]]：权重大的样本 loss 大，梯度也大，所以参数更新会更照顾少数类。
