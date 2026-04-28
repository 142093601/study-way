# Week 06：深度学习基础

> 目标：理解神经网络原理，能用 PyTorch 写基本模型

## 本周任务

### Day 1：神经网络基础
- [ ] 感知机 → 多层感知机（MLP）
- [ ] 激活函数：ReLU, Sigmoid, Tanh, GELU
- [ ] 前向传播 & 反向传播（手推一遍）
- [ ] 梯度下降 & 优化器：SGD, Adam, AdamW
- [ ] 学习率调度

### Day 2：PyTorch 基础
- [ ] Tensor 操作
- [ ] autograd 自动求导
- [ ] nn.Module 构建模型
- [ ] Dataset & DataLoader
- [ ] 训练循环写法

**练习 — 手写数字识别**：
```python
import torch
import torch.nn as nn
from torchvision import datasets, transforms

class SimpleNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.flatten = nn.Flatten()
        self.fc = nn.Sequential(
            nn.Linear(28*28, 256),
            nn.ReLU(),
            nn.Linear(256, 128),
            nn.ReLU(),
            nn.Linear(128, 10)
        )

    def forward(self, x):
        x = self.flatten(x)
        return self.fc(x)

# 训练循环
model = SimpleNet()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
criterion = nn.CrossEntropyLoss()

for epoch in range(10):
    for images, labels in train_loader:
        outputs = model(images)
        loss = criterion(outputs, labels)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
    print(f"Epoch {epoch+1}, Loss: {loss.item():.4f}")
```

### Day 3：CNN 卷积神经网络
- [ ] 卷积操作原理（数学定义）
- [ ] 池化层（MaxPool, AvgPool）
- [ ] 经典架构：LeNet → AlexNet → VGG → ResNet
- [ ] ResNet 的跳跃连接（Skip Connection）原理

### Day 4：RNN & 序列模型
- [ ] RNN 基础 & 梯度消失问题
- [ ] LSTM / GRU 原理
- [ ] Seq2Seq 架构
- [ ] 注意力机制入门（为 Transformer 做准备）

### Day 5：训练技巧
- [ ] Batch Normalization / Layer Normalization
- [ ] Dropout 正则化
- [ ] 数据增强（Data Augmentation）
- [ ] GPU 训练：.to(device), CUDA 基础

## 推荐资源

- 📖 《动手学深度学习》（d2l.ai）— 有中文版，代码可跑
- 📖 《Deep Learning》花书（理论参考）
- 🎥 吴恩达 Deep Learning 专项课程

## 本周产出

- [ ] PyTorch 实现：CNN 图像分类
- [ ] 笔记：反向传播手推 + PyTorch 代码对照
- [ ] 理解 ResNet 为什么能训练很深的网络

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
