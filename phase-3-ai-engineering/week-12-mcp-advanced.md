# Week 12：MCP & 高级话题

> 目标：掌握 MCP 协议和 AI 工程的前沿话题

## 本周任务

### Day 1-2：MCP（Model Context Protocol）
- [ ] MCP 协议规范：Resources / Tools / Prompts
- [ ] MCP Server 开发
- [ ] MCP Client 集成
- [ ] 与现有 Agent 框架的结合

**练习 — 写一个 MCP Server**：
```python
# MCP Server 示例：天气查询工具
from mcp.server import Server
from mcp.types import Tool, TextContent

server = Server("weather-server")

@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="get_weather",
            description="获取指定城市的天气信息",
            inputSchema={
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "城市名称"}
                },
                "required": ["city"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "get_weather":
        city = arguments["city"]
        # 实际调用天气 API
        weather = await fetch_weather(city)
        return [TextContent(type="text", text=weather)]
```

### Day 3：AI 安全
- [ ] Prompt Injection 攻击 & 防御
- [ ] 越狱（Jailbreak）技术 & 对策
- [ ] 内容审核（Content Moderation）
- [ ] PII 数据脱敏
- [ ] 输出安全过滤

### Day 4：评估体系
- [ ] LLM 评估方法论
- [ ] 自动评估 vs 人工评估
- [ ] 评估数据集构建
- [ ] A/B 测试设计
- [ ] LMSYS / Chatbot Arena 评估方式

### Day 5：前沿话题
- [ ] 多模态模型（Vision-Language Model）
- [ ] AI Coding Agent（Cursor / Copilot / Codex）
- [ ] AI Agent 平台化
- [ ] 端侧模型部署（手机 / 浏览器）
- [ ] AI 基础设施（MLOps / LLMOps）

## 推荐资源

- 📖 MCP 官方文档（modelcontextprotocol.io）
- 📖 OWASP LLM Top 10（安全风险）
- 📝 LMSYS Chatbot Arena（lmsys.org）
- 📝 AI 工程师周刊 / Newsletter

## 本周产出

- [ ] 一个可用的 MCP Server
- [ ] AI 安全攻防实验笔记
- [ ] 前沿技术调研报告

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
