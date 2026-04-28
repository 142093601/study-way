# Week 10：AI Agent

> 目标：理解 Agent 架构，能设计多 Agent 协作系统

## 本周任务

### Day 1：Agent 基础概念
- [ ] 什么是 AI Agent：感知 → 思考 → 行动
- [ ] ReAct 范式：推理 + 交替执行
- [ ] Function Calling / Tool Use
- [ ] Agent Loop 实现

### Day 2：工具集成
- [ ] 自定义工具（搜索、计算、API 调用）
- [ ] MCP（Model Context Protocol）基础
- [ ] 工具描述设计（让 LLM 正确选择工具）
- [ ] 错误处理 & 重试策略

**练习 — 手写 Agent Loop**：
```python
import json
from openai import OpenAI

client = OpenAI()

tools = [
    {
        "type": "function",
        "function": {
            "name": "search_web",
            "description": "搜索互联网获取信息",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "搜索关键词"}
                },
                "required": ["query"]
            }
        }
    }
]

def agent_loop(user_message: str, max_iterations: int = 5):
    messages = [
        {"role": "system", "content": "你是一个有帮助的助手，可以使用工具获取信息。"},
        {"role": "user", "content": user_message}
    ]

    for _ in range(max_iterations):
        response = client.chat.completions.create(
            model="gpt-4",
            messages=messages,
            tools=tools,
            tool_choice="auto"
        )

        msg = response.choices[0].message

        if msg.tool_calls:
            # 执行工具调用
            for tool_call in msg.tool_calls:
                result = execute_tool(tool_call.function.name,
                                     json.loads(tool_call.function.arguments))
                messages.append(msg)
                messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": json.dumps(result)
                })
        else:
            # 没有工具调用，返回最终答案
            return msg.content

    return "达到最大迭代次数"
```

### Day 3：多 Agent 架构
- [ ] 单 Agent vs 多 Agent
- [ ] Agent 通信模式：串行 / 并行 / 层级 / 对等
- [ ] 角色分工：规划者 / 执行者 / 审查者
- [ ] 框架对比：LangGraph / CrewAI / AutoGen

### Day 4：Agent 记忆 & 状态管理
- [ ] 短期记忆：对话上下文
- [ ] 长期记忆：向量数据库存储
- [ ] 工作记忆：当前任务状态
- [ ] 状态持久化

### Day 5：Agent 评估 & 调试
- [ ] Agent 常见失败模式
- [ ] 可观测性：LangSmith / LangFuse
- [ ] 成本控制（Agent 很烧 Token）
- [ ] 安全边界：防止 Agent 执行危险操作

## 推荐资源

- 📖 *Building Effective Agents*（Anthropic 博客）
- 📖 LangGraph 文档
- 📝 MCP 协议规范（modelcontextprotocol.io）
- 📝 CrewAI / AutoGen 官方教程

## 本周产出

- [ ] 手写一个 Agent（不用框架，理解原理）
- [ ] 用框架搭建一个多 Agent 系统
- [ ] 笔记：Agent 架构设计决策

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
