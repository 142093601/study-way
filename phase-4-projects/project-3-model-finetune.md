# 项目三：模型微调 & 部署

> 难度：⭐⭐⭐⭐⭐ | 周期：1-2 周 | 展示你对模型层的理解（加分项）

## 项目概述

对一个开源模型进行微调，然后部署为 API 服务。这个项目不是必须做的，但如果做了，能让你在面试中脱颖而出。

## 为什么做这个项目

大部分 AI 工程师只会调 API，如果你能讲清楚微调和部署，说明你理解模型层，这是很大的加分项。

## 技术栈

| 层级 | 技术 |
|------|------|
| 模型 | Qwen2-7B / DeepSeek / LLaMA |
| 微调 | Hugging Face PEFT + LoRA |
| 训练 | PyTorch + Transformers |
| 推理 | vLLM / Ollama |
| 部署 | Docker + FastAPI |

## 项目方案（三选一）

### 方案 A：特定领域对话微调
- 目标：让模型擅长某个垂直领域（医疗/法律/金融）
- 数据：收集领域对话数据
- 方法：LoRA 微调

### 方案 B：指令跟随微调
- 目标：让模型更好地遵循特定指令格式
- 数据：构造指令数据集
- 方法：SFT + LoRA

### 方案 C：风格化输出微调
- 目标：让模型输出特定风格（正式/口语/特定格式）
- 数据：收集风格化样本
- 方法：LoRA 微调

## 开发步骤

### Step 1：数据准备
```python
# 数据格式示例
{
    "instruction": "请解释什么是机器学习",
    "input": "",
    "output": "机器学习是人工智能的一个分支，它让计算机能够从数据中学习..."
}
```
- [ ] 收集 / 构造数据集（100-1000 条）
- [ ] 数据清洗 & 格式化
- [ ] 划分训练集 / 验证集

### Step 2：LoRA 微调
```python
from peft import LoraConfig, get_peft_model
from transformers import AutoModelForCausalLM, TrainingArguments, Trainer

model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2-7B")

lora_config = LoraConfig(
    r=16,                    # 低秩维度
    lora_alpha=32,           # 缩放因子
    target_modules=["q_proj", "v_proj"],  # 要微调的层
    lora_dropout=0.05,
    task_type="CAUSAL_LM"
)

model = get_peft_model(model, lora_config)
print(f"可训练参数: {model.print_trainable_parameters()}")
```

### Step 3：训练 & 评估
- [ ] 配置训练参数
- [ ] 训练并监控 loss
- [ ] 验证集评估
- [ ] 对比微调前后效果

### Step 4：部署
- [ ] 模型合并（LoRA 权重 + 基础模型）
- [ ] vLLM 部署
- [ ] FastAPI 封装
- [ ] Docker 部署
- [ ] 性能测试

## 面试怎么说

> "我对 Qwen2-7B 做了 LoRA 微调，让它在特定领域的问答效果提升了 XX%。
> 微调用的 PEFT 库，r=16，只训练了 q_proj 和 v_proj 两个层的参数，
> 整个可训练参数只有原始模型的 0.1%。
> 部署时用了 vLLM 的 PagedAttention，推理速度比原生 Transformers 快了 3 倍。"

## 代码仓库

创建 GitHub 仓库：`llm-finetune-deploy`
