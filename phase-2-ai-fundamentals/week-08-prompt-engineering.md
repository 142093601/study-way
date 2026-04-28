# Week 08：Prompt Engineering

> 目标：掌握与 LLM 高效交互的技巧，这是 AI 应用开发的基础

## 本周任务

### Day 1：Prompt 基础模式
- [ ] Zero-shot / Few-shot / Chain-of-Thought (CoT)
- [ ] System Prompt / User Prompt / Assistant Prompt
- [ ] 角色设定 & 约束条件
- [ ] 输出格式控制（JSON / Markdown / 结构化）

**练习 — 不同 Prompt 策略对比**：
```python
import openai

# Zero-shot
zero_shot = "将以下文本分类为正面/负面：'这个产品太好用了！'"

# Few-shot
few_shot = """
分类任务：
文本："服务很差" → 负面
文本："质量不错" → 正面
文本："价格太贵" → 负面
文本："这个产品太好用了！" →
"""

# Chain-of-Thought
cot = """
请一步步分析以下文本的情感：
1. 首先识别情感关键词
2. 分析语境
3. 给出最终分类

文本："这个产品太好用了！"
"""
```

### Day 2：结构化输出
- [ ] JSON Mode / Function Calling
- [ ] Pydantic 输出解析
- [ ] Instructor 库（结构化输出的利器）
- [ ] 重试 & 错误处理

**练习 — 结构化信息提取**：
```python
from pydantic import BaseModel
from typing import List
import instructor
from openai import OpenAI

client = instructor.from_openai(OpenAI())

class PersonInfo(BaseModel):
    name: str
    age: int
    skills: List[str]

def extract_info(text: str) -> PersonInfo:
    return client.chat.completions.create(
        model="gpt-4",
        response_model=PersonInfo,
        messages=[
            {"role": "user", "content": f"从以下文本中提取人物信息：{text}"}
        ]
    )

result = extract_info("我叫张明，25岁，会Python和机器学习")
print(result)  # PersonInfo(name='张明', age=25, skills=['Python', '机器学习'])
```

### Day 3：Prompt 设计模式
- [ ] ReAct（Reasoning + Acting）
- [ ] Self-Consistency（多路径投票）
- [ ] Tree of Thoughts（ToT）
- [ ] Meta-Prompting

### Day 4：Prompt 优化 & 测试
- [ ] Prompt 版本管理
- [ ] A/B 测试 Prompt 效果
- [ ] 评估指标设计
- [ ] 对抗性 Prompt & 防御

### Day 5：国产模型 Prompt 差异
- [ ] OpenAI vs Claude vs 通义千问 vs DeepSeek 的 Prompt 差异
- [ ] 各模型的强项 & 弱项
- [ ] 多模型路由策略

## 推荐资源

- 📖 OpenAI Prompt Engineering Guide
- 📖 Anthropic Prompt Engineering Guide
- 📝 LangChain Hub（Prompt 模板库）
- 📝 Learn Prompting（learnprompting.org）

## 本周产出

- [ ] Prompt 模板库：整理 10+ 个常用场景的 Prompt
- [ ] 对比实验：不同 Prompt 策略的效果对比
- [ ] 笔记：Prompt Engineering 最佳实践总结

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
