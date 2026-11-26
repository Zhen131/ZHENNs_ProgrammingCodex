---
type: 技术卡片
status: 草稿
aliases: [Resampling, 重采样, Undersampling, Under-sampling, Downsampling, 欠采样, 下采样, Oversampling, Over-sampling, Upsampling, 过采样, 上采样, SMOTE, Random Undersampling, Random Oversampling, Balanced Sampling, 均衡采样]
created: 2026-11-17
updated: 2026-11-17
---

# Resampling（重采样）

## 一句话

三类帖子分别有 17,368、12,181、8,542 条。每类只随机留 8,542 条，三类一样多，再拿去训练。这种"改每一类拿去训练的条数、把各类拉平"的做法叫 Resampling。往下砍叫 Undersampling（欠采样），往上补叫 Oversampling（过采样）。

## 背景：它出现前的问题

数据有 [[Class Imbalance（类别不平衡）]] 时，模型会偏向样本多的那一类。最直接的想法就是：既然数量不一样惹的祸，那就把数量弄成一样。

## 核心机制

### Undersampling（欠采样）：砍多的

找出最少的那一类有多少条，其余每一类都随机抽这么多条，多出来的不用。

```python
per_class = df["label"].value_counts().min()          # 最少的一类有几条
balanced = (df.groupby("label", group_keys=False)
              .sample(n=per_class, random_state=42))   # 每类抽一样多
```

好处是简单、训练快、每条都是真数据。代价是扔数据：最少的一类决定了能用多少。我有 7,982 条有效标签，七类里最少的一类 682 条，拉平后只剩 4,774 条，3,200 条白打了。

### Oversampling（过采样）：补少的

把少数类的样本重复抽，抽到和多数类一样多。

```python
most = df["label"].value_counts().max()
balanced = (df.groupby("label", group_keys=False)
              .sample(n=most, replace=True, random_state=42))   # replace=True 允许重复
```

好处是一条数据都不扔。代价是同一条样本被看很多遍，模型容易把它背下来，也就是过拟合，见 [[Generalization（泛化）]]。

SMOTE 是过采样的一个变种：不直接复制，而是在两条相近的少数类样本之间"插"出一条新的。它在数值特征上好用，在文本的词频向量上效果一般。

### 必须守的一条顺序

**先切分，再重采样，而且只对训练集过采样。** 先过采样再切分，同一条样本的复制品会同时落进训练集和测试集，模型等于考前看过原题，分数虚高。欠采样没有复制品，先做后做都不泄题。

## 典型使用场景

- 数据很多、少数类也有几千条：用 Undersampling，扔掉一些多数类不心疼。
- 数据很少、扔不起：用 Oversampling，或者换成 [[Class Weights（类别权重）]]。
- 教学和小项目：Undersampling 最好讲，一行代码，没有新概念。

## 局限性

- 两个方向都不产生新信息。Undersampling 丢信息，Oversampling 重复旧信息。少数类真的太少时，只有去找更多真实样本才管用。
- 拉平后的类别比例和真实世界不一样。模型会高估少数类出现的频率，上线后少数类的误报会变多。

## 容易混淆

**Undersampling 和 Underfitting（欠拟合）只是名字像。** Undersampling 是少拿数据的动作，Underfitting 是模型没学会的结果。

**和统计学里的 Resampling 不完全是一回事。** 统计学里 Resampling 还包括 Bootstrap、Cross-Validation 这类"反复抽样来估计误差"的方法。机器学习里谈类别不平衡时说的 Resampling，专指欠采样和过采样。

## 关联

- [[Class Imbalance（类别不平衡）]]：Resampling 要治的那个问题。
- [[Class Weights（类别权重）]]：同一个问题的另一种治法，不动数据，改 loss。两者选一个，不要叠着用。
- [[Generalization（泛化）]]：Oversampling 让模型反复看同一条样本，过拟合的风险由此而来。
- [[Supervised Learning（监督学习）]]：Resampling 按标签分组抽样，只有带标签的数据才能做。
