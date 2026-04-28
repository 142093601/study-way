# Week 06：深度学习 & PyTorch

> 目标：理解神经网络核心概念，能用 PyTorch 训练基础模型

## ⚡ 你的起点

你学过线性代数和微积分，反向传播本质就是链式法则。
这一周**不要试图学完所有 DL**，聚焦在"能用 PyTorch 训练一个能跑的模型"。

## Day 1（周一）：神经网络核心概念

### 上午 9:00-12:00 — 理论

**你需要理解的核心概念（不需要手推公式，但要能解释）**：

```
神经网络 = 多层的线性变换 + 非线性激活函数

输入 → [线性变换 → 激活] → [线性变换 → 激活] → ... → 输出
      Wx + b → ReLU        Wx + b → ReLU

训练过程：
1. 前向传播：输入 → 预测值
2. 计算损失：预测值 vs 真实值
3. 反向传播：用链式法则算梯度
4. 更新参数：θ = θ - lr * ∂Loss/∂θ
```

**激活函数**：
```
ReLU:    f(x) = max(0, x)     → 最常用，简单高效
Sigmoid: f(x) = 1/(1+e^-x)   → 二分类输出层
Softmax: 把向量变成概率分布    → 多分类输出层
GELU:    比 ReLU 平滑         → Transformer 里常用
```

### 下午 14:00-18:00 — 看 3Blue1Brown 视频

强烈推荐：[3Blue1Brown 神经网络](https://www.bilibili.com/video/BV1bx411M7Zx)

4 集，每集 20 分钟，是理解神经网络最好的可视化讲解。**今天看完这 4 集就够了**。

---

## Day 2（周二）：PyTorch 基础

### 上午 9:00-12:00 — Tensor 操作

```python
# day2/01_tensor.py
import torch

# 创建 Tensor
a = torch.tensor([1, 2, 3])
b = torch.randn(3, 4)           # 正态分布随机数
c = torch.zeros(2, 3)           # 全零
d = torch.ones(2, 3)            # 全一

# 基本操作
x = torch.randn(3, 4)
print(x.shape)                   # torch.Size([3, 4])
print(x.sum(dim=0))              # 按列求和
print(x.mean(dim=1))             # 按行求均值

# 矩阵乘法
A = torch.randn(3, 4)
B = torch.randn(4, 5)
C = A @ B                        # 矩阵乘法
# 或者 C = torch.matmul(A, B)

# GPU 加速（如果有）
if torch.cuda.is_available():
    x = x.to('cuda')
    print(f"在 GPU 上: {x.device}")
```

### 下午 14:00-18:00 — 自动求导 & nn.Module

```python
# day2/02_autograd.py
import torch

# 自动求导
x = torch.tensor(2.0, requires_grad=True)
y = x ** 2 + 3 * x + 1          # y = x² + 3x + 1
y.backward()                     # 反向传播
print(f"dy/dx at x=2: {x.grad}")  # 2*2 + 3 = 7
```

```python
# day2/03_nn_module.py
import torch
import torch.nn as nn

class SimpleNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.layers = nn.Sequential(
            nn.Linear(10, 64),    # 输入 10 维 → 64 维
            nn.ReLU(),            # 激活函数
            nn.Linear(64, 32),    # 64 维 → 32 维
            nn.ReLU(),
            nn.Linear(32, 1)      # 输出 1 维（回归）
        )

    def forward(self, x):
        return self.layers(x)

model = SimpleNet()
print(model)

# 统计参数量
total_params = sum(p.numel() for p in model.parameters())
print(f"总参数量: {total_params}")
```

---

## Day 3（周三）：训练循环（最重要的一天）

### 全天 — 完整训练流程

```python
# day3/01_training_loop.py
import torch
import torch.nn as nn
from torch.utils.data import DataLoader, TensorDataset

# 1. 准备数据
X_train = torch.randn(1000, 10)
y_train = (X_train.sum(dim=1) > 0).float().unsqueeze(1)
dataset = TensorDataset(X_train, y_train)
loader = DataLoader(dataset, batch_size=32, shuffle=True)

# 2. 定义模型
model = nn.Sequential(
    nn.Linear(10, 32),
    nn.ReLU(),
    nn.Linear(32, 1),
    nn.Sigmoid()
)

# 3. 定义损失函数和优化器
criterion = nn.BCELoss()                    # 二分类交叉熵
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

# 4. 训练循环
for epoch in range(10):
    total_loss = 0
    for batch_X, batch_y in loader:
        # 前向传播
        predictions = model(batch_X)
        loss = criterion(predictions, batch_y)

        # 反向传播
        optimizer.zero_grad()    # 清空梯度（重要！）
        loss.backward()          # 计算梯度
        optimizer.step()         # 更新参数

        total_loss += loss.item()

    print(f"Epoch {epoch+1}, Loss: {total_loss/len(loader):.4f}")
```

**训练循环的 5 步口诀**：
```
1. 前向传播：predictions = model(X)
2. 计算损失：loss = criterion(predictions, y)
3. 清空梯度：optimizer.zero_grad()
4. 反向传播：loss.backward()
5. 更新参数：optimizer.step()
```

---

## Day 4（周四）：CNN 基础（只需要理解概念）

### 上午 9:00-12:00 — CNN 核心概念

**不需要从零实现 CNN，但要能解释**：

```
卷积操作：
- 用一个小的"滤波器"（如 3x3）在图片上滑动
- 每个位置做点积，提取局部特征
- 不同滤波器提取不同特征（边缘、纹理、形状）

池化操作：
- 把特征图缩小（如 2x2 取最大值）
- 减少计算量，增加平移不变性

经典架构演进：
LeNet (1998) → AlexNet (2012) → VGG (2014) → ResNet (2015)
关键创新：ResNet 的跳跃连接解决了深层网络的梯度消失问题
```

### 下午 14:00-18:00 — PyTorch CNN 实战

```python
# day4/01_cnn_mnist.py
import torch
import torch.nn as nn
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

# 数据
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])

train_data = datasets.MNIST('./data', train=True, download=True, transform=transform)
train_loader = DataLoader(train_data, batch_size=64, shuffle=True)

# CNN 模型
class SimpleCNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(1, 16, 3, padding=1),   # 1通道 → 16通道
            nn.ReLU(),
            nn.MaxPool2d(2),                   # 尺寸减半
            nn.Conv2d(16, 32, 3, padding=1),   # 16 → 32
            nn.ReLU(),
            nn.MaxPool2d(2),
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),
            nn.Linear(32 * 7 * 7, 128),
            nn.ReLU(),
            nn.Linear(128, 10)
        )

    def forward(self, x):
        x = self.features(x)
        return self.classifier(x)

model = SimpleCNN()
# 训练循环同 Day 3...
```

---

## Day 5（周五）：RNN/LSTM 概念 + 整理

### 上午 9:00-12:00 — 序列模型概念

**只需要理解，不需要手写代码**：

```
RNN（循环神经网络）：
- 处理序列数据（文本、时间序列）
- 每一步接收当前输入 + 上一步的隐藏状态
- 问题：长序列会"遗忘"早期信息（梯度消失）

LSTM（长短期记忆）：
- 加入"门控机制"：遗忘门、输入门、输出门
- 解决了 RNN 的长距离依赖问题
- 2017 年之前 NLP 的主流架构

Transformer（2017）：
- 用注意力机制替代循环
- 可以并行处理整个序列（比 RNN 快得多）
- 现在几乎所有 LLM 的基础
```

### 下午 14:00-18:00 — 整理本周笔记

写一篇总结：神经网络核心概念速查表

---

## ✅ 本周 Checklist

- [ ] Day 1: 理解神经网络核心概念 + 看 3Blue1Brown
- [ ] Day 2: PyTorch Tensor 操作 & nn.Module
- [ ] Day 3: 完整训练循环（5 步口诀）
- [ ] Day 4: CNN 概念 + MNIST 实战
- [ ] Day 5: RNN/LSTM/Transformer 概念 + 笔记
- [ ] 周六: 整理 PyTorch 代码模板

## 📚 推荐资源

- 📖 [3Blue1Brown 神经网络](https://www.bilibili.com/video/BV1bx411M7Zx)（必看）
- 📖 [PyTorch 官方教程](https://pytorch.org/tutorials/)
- 📖 [d2l.ai 动手学深度学习](https://zh.d2l.ai/)
- 📖 [吴恩达 DL 课程](https://www.bilibili.com/video/BV1FT4y1E74V)
