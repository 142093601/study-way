# Week 11：模型部署 & 推理优化

> 目标：能把模型部署到生产环境，理解推理优化的核心技术

## 本周任务

### Day 1：模型推理基础
- [ ] Hugging Face Transformers 库
- [ ] 模型加载 & 推理
- [ ] Pipeline 封装
- [ ] GPU vs CPU 推理

### Day 2：推理优化
- [ ] 量化（Quantization）：INT8 / INT4
- [ ] GPTQ / AWQ / GGUF 格式
- [ ] KV Cache 原理与优化
- [ ] Batching 策略

**练习 — 量化模型**：
```python
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.float16,
    bnb_4bit_quant_type="nf4"
)

model = AutoModelForCausalLM.from_pretrained(
    "Qwen/Qwen2-7B",
    quantization_config=quantization_config,
    device_map="auto"
)
```

### Day 3：推理框架
- [ ] vLLM：PagedAttention、高吞吐推理
- [ ] Ollama：本地模型运行
- [ ] llama.cpp：CPU 推理优化
- [ ] TGI（Text Generation Inference）

**练习 — vLLM 部署（推荐用 WSL2 或 Linux 服务器）**：

> ⚠️ vLLM 原生不支持 Windows，你需要以下方案之一：
> - **方案 A（推荐）**：安装 WSL2（Windows Subsystem for Linux）
> - **方案 B**：用 Docker Desktop 运行
> - **方案 C**：用 Google Colab / 云服务器

```bash
# 方案 A：在 WSL2 中安装
pip install vllm

# 启动 OpenAI 兼容 API
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2-7B-Instruct \
    --host 0.0.0.0 \
    --port 8000
```

```powershell
# 方案 B：用 Docker Desktop 运行
docker run -d --gpus all ^
  -p 8000:8000 ^
  vllm/vllm-openai:latest ^
  --model Qwen/Qwen2-7B-Instruct
```

```powershell
# 测试（在 PowerShell 中）
Invoke-WebRequest -Uri "http://localhost:8000/v1/chat/completions" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{"model":"Qwen/Qwen2-7B-Instruct","messages":[{"role":"user","content":"Hello!"}]}'

# 或者用 Python 测试
python -c "
import httpx
r = httpx.post('http://localhost:8000/v1/chat/completions',
    json={'model':'Qwen/Qwen2-7B-Instruct','messages':[{'role':'user','content':'Hello!'}]})
print(r.json())
"
```

### Day 4：模型服务架构
- [ ] 模型网关（Model Gateway）
- [ ] 负载均衡
- [ ] 多模型路由（简单请求用小模型，复杂用大模型）
- [ ] 缓存策略：语义缓存 / 精确缓存
- [ ] 流式输出实现

### Day 5：监控 & 成本
- [ ] Token 用量监控
- [ ] 延迟监控（TTFT / TPS）
- [ ] 成本估算 & 控制
- [ ] 告警设计

## 推荐资源

- 📖 vLLM 文档（docs.vllm.ai）
- 📖 Hugging Face 文档
- 📝 量化技术详解博客
- 📝 Ollama 官方文档

## 本周产出

- [ ] 用 vLLM 部署一个开源模型
- [ ] 实现模型路由（大模型 + 小模型切换）
- [ ] 笔记：推理框架对比 & 选型建议

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
