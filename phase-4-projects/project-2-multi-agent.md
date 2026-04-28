# 项目二：多 Agent 协作系统

> 难度：⭐⭐⭐⭐ | 周期：1 周 | 展示你对 Agent 架构的深入理解

## 项目概述

搭建一个多 Agent 协作系统：多个 AI Agent 各司其职，协作完成复杂任务。比如一个"AI 研究助手"：搜索 Agent 负责找资料、分析 Agent 负责总结、写作 Agent 负责输出报告。

## 技术栈

| 层级 | 技术 |
|------|------|
| Agent 框架 | LangGraph / CrewAI / 手写 |
| 前端 | React + 实时状态展示 |
| 后端 | FastAPI + WebSocket |
| 工具集成 | 搜索 API / 计算器 / 代码执行 |
| 状态管理 | Redis / SQLite |

## Agent 角色设计

```
┌─────────────────────────────────────────────┐
│                  用户请求                     │
│          "帮我调研 RAG 的最新进展"             │
└─────────────────┬───────────────────────────┘
                  │
          ┌───────▼───────┐
          │   规划 Agent   │  ← 任务分解
          │  (Planner)    │
          └───────┬───────┘
                  │
    ┌─────────────┼─────────────┐
    ▼             ▼             ▼
┌────────┐  ┌────────┐  ┌────────┐
│搜索Agent│  │分析Agent│  │写作Agent│
│(Search)│  │(Analyze)│  │(Write) │
└───┬────┘  └───┬────┘  └───┬────┘
    │           │           │
    └───────────┼───────────┘
                ▼
        ┌───────────────┐
        │   审查 Agent   │  ← 质量把关
        │  (Reviewer)   │
        └───────┬───────┘
                ▼
           最终报告
```

## 功能清单

### 核心功能
- [ ] 任务分解（规划 Agent 将复杂任务拆分为子任务）
- [ ] 多 Agent 并行执行
- [ ] Agent 间通信 & 状态传递
- [ ] 结果汇总 & 报告生成
- [ ] 实时状态展示（前端）

### 进阶功能
- [ ] Agent 失败重试 & 降级策略
- [ ] 人机协作（Human-in-the-loop）
- [ ] 工具注册 & 动态发现
- [ ] 执行历史回放

### 加分项
- [ ] MCP 协议集成
- [ ] Agent 自我反思 & 修正
- [ ] 可视化 Agent 交互图

## 开发步骤

### Step 1：手写 Agent 框架
不用任何框架，从零实现 Agent Loop，理解原理：
```python
class Agent:
    def __init__(self, name, system_prompt, tools):
        self.name = name
        self.system_prompt = system_prompt
        self.tools = tools

    async def run(self, task, context=None):
        messages = [
            {"role": "system", "content": self.system_prompt},
            {"role": "user", "content": self.format_task(task, context)}
        ]
        # Agent Loop
        for _ in range(MAX_ITERATIONS):
            response = await llm_call(messages, tools=self.tools)
            if response.tool_calls:
                results = await self.execute_tools(response.tool_calls)
                messages.extend(results)
            else:
                return response.content
```

### Step 2：实现各个 Agent
1. 搜索 Agent（调用搜索 API）
2. 分析 Agent（文本分析 & 总结）
3. 写作 Agent（报告生成）
4. 审查 Agent（质量检查）

### Step 3：编排 & 协调
1. 用 LangGraph 或手写实现编排
2. 并行执行 & 依赖管理
3. 错误处理

### Step 4：前端展示
1. 实时显示各 Agent 状态
2. 执行流程可视化
3. 最终报告展示

## 面试怎么说

> "我做了一个多 Agent 研究助手系统。核心挑战是 Agent 间的协调——
> 一个任务可能需要搜索、分析、写作三个 Agent 协作完成。
> 我设计了一个 Planner-Executor-Reviewer 的架构，Planner 负责任务分解，
> Executor 负责执行，Reviewer 负责质量把关。
> 遇到的问题是 Agent 容易陷入死循环，我加了最大迭代次数和降级策略来解决。"

## 代码仓库

创建 GitHub 仓库：`multi-agent-system`
