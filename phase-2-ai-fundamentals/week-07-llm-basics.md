# Week 07：LLM 基础

> 目标：理解大语言模型的核心原理，这是 AI 工程师的核心知识

## 本周任务

### Day 1：Transformer 架构（重中之重）
- [ ] 读论文：*Attention Is All You Need*
- [ ] Self-Attention 机制（Q/K/V 矩阵计算）
- [ ] Multi-Head Attention
- [ ] Position Encoding（正弦编码 / RoPE / ALiBi）
- [ ] Encoder-Decoder 架构

**手推 Self-Attention**：
```
给定输入 X ∈ R^(n×d)

Q = XW_Q, K = XW_K, V = XW_V

Attention(Q,K,V) = softmax(QK^T / √d_k) V

其中 √d_k 是缩放因子，防止点积过大
```

### Day 2：LLM 演进
- [ ] GPT 系列：GPT-1 → GPT-2 → GPT-3 → GPT-4（Decoder-only）
- [ ] BERT 系列（Encoder-only，了解即可）
- [ ] LLaMA / Qwen / DeepSeek 等开源模型
- [ ] Scaling Laws（模型大小 vs 数据量 vs 性能）
- [ ] 涌现能力（Emergent Abilities）

### Day 3：Tokenizer & Embedding
- [ ] BPE（Byte-Pair Encoding）算法
- [ ] SentencePiece / tiktoken
- [ ] Word Embedding → Contextual Embedding
- [ ] Token 计数 & 成本计算

**练习**：
```python
import tiktoken

enc = tiktoken.encoding_for_model("gpt-4")
text = "Hello, how are you?"
tokens = enc.encode(text)
print(f"Text: {text}")
print(f"Tokens: {tokens}")
print(f"Token count: {len(tokens)}")
print(f"Decoded: {[enc.decode([t]) for t in tokens]}")
```

### Day 4：预训练 & 微调概念
- [ ] 预训练（Pre-training）：因果语言建模（CLM）
- [ ] 有监督微调（SFT）
- [ ] RLHF / DPO / GRPO 对齐
- [ ] 全量微调 vs 参数高效微调（PEFT）
- [ ] LoRA / QLoRA 原理（低秩分解，数学上你能理解得很深）

### Day 5：推理 & 部署概念
- [ ] 自回归生成（Autoregressive Generation）
- [ ] Beam Search / Top-k / Top-p / Temperature 采样
- [ ] KV Cache 原理
- [ ] 量化：INT8 / INT4 / GPTQ / AWQ
- [ ] 推理框架：vLLM / TGI / llama.cpp

## 推荐资源

- 📖 *Attention Is All You Need*（必读论文）
- 📖 *The Illustrated Transformer*（jalammar.github.io）
- 📖 Hugging Face NLP Course（huggingface.co/learn/nlp-course）
- 🎥 Andrej Karpathy: *Let's build GPT from scratch*

## 本周产出

- [ ] 笔记：Transformer 架构详解（带手绘图）
- [ ] 代码：从零实现一个简单的 Self-Attention
- [ ] 理解 Tokenizer 的工作原理

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
