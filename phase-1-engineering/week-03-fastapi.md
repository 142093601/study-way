# Week 03：FastAPI 后端开发

> 目标：能用 FastAPI 写出生产级的后端 API

## 本周任务

### Day 1：FastAPI 基础
- [ ] 路由、请求方法（GET/POST/PUT/DELETE）
- [ ] Pydantic 数据校验
- [ ] 路径参数 vs 查询参数 vs 请求体
- [ ] 自动文档（Swagger UI / ReDoc）

**练习 — 最小 API**：
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="AI Study API")

class ChatRequest(BaseModel):
    message: str
    model: str = "gpt-4"

class ChatResponse(BaseModel):
    reply: str
    tokens_used: int

@app.post("/chat", response_model=ChatResponse)
async def chat(req: ChatRequest):
    return ChatResponse(
        reply=f"Echo: {req.message}",
        tokens_used=len(req.message.split())
    )

@app.get("/health")
async def health():
    return {"status": "ok"}
```

### Day 2：中间件、异常处理、依赖注入
- [ ] CORS 中间件
- [ ] 自定义异常处理
- [ ] Depends 依赖注入（数据库连接、认证）
- [ ] 请求日志中间件

### Day 3：数据库集成
- [ ] SQLAlchemy ORM 基础
- [ ] 数据库迁移：Alembic
- [ ] 异步数据库操作：async SQLAlchemy / asyncpg
- [ ] 连接池配置

### Day 4：认证 & 安全
- [ ] JWT Token 认证
- [ ] OAuth2 with Password flow
- [ ] API Key 认证
- [ ] 速率限制

### Day 5：流式输出（重点！）
- [ ] Server-Sent Events (SSE)
- [ ] StreamingResponse 实现流式对话
- [ ] 与 LLM API 流式对接

**练习 — 流式对话 API**：
```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import asyncio

app = FastAPI()

async def generate_stream(message: str):
    words = f"这是对 '{message}' 的流式回复，逐字输出..."
    for char in words:
        yield f"data: {char}\n\n"
        await asyncio.sleep(0.05)
    yield "data: [DONE]\n\n"

@app.post("/chat/stream")
async def chat_stream(message: str):
    return StreamingResponse(
        generate_stream(message),
        media_type="text/event-stream"
    )
```

## 推荐资源

- 📖 FastAPI 官方文档（fastapi.tiangolo.com）— 写得极好
- 🎥 FastAPI 作者的完整课程（YouTube）
- 📝 SQLAlchemy 2.0 文档

## 本周产出

- [ ] GitHub 仓库：`fastapi-ai-backend`
- [ ] 包含：用户认证、对话 API、流式输出、数据库操作
- [ ] 写好 Dockerfile 和 docker-compose.yml
- [ ] README 带 API 文档截图

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
