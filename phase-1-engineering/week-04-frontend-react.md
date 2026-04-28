# Week 04：React 前端基础

> 目标：能用 React 搭建 AI 应用的前端界面

## 本周任务

### Day 1-2：React 核心
- [ ] JSX 语法、组件化思维
- [ ] 函数组件 vs Class 组件（只学函数组件即可）
- [ ] Props 和 State
- [ ] useState, useEffect Hooks
- [ ] 事件处理、条件渲染、列表渲染

### Day 3：路由与状态管理
- [ ] React Router v6 基础
- [ ] Context API（够用就行，不用 Redux）
- [ ] 自定义 Hooks

### Day 4：API 对接
- [ ] fetch / axios 请求后端
- [ ] useEffect 中处理异步
- [ ] 加载状态、错误处理
- [ ] SSE 流式数据接收

**练习 — 流式对话组件**：
```jsx
function ChatBox() {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);

  const sendMessage = async () => {
    if (!input.trim()) return;
    const userMsg = { role: "user", content: input };
    setMessages(prev => [...prev, userMsg]);
    setInput("");
    setLoading(true);

    // SSE 流式接收
    const response = await fetch("/api/chat/stream", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ message: input }),
    });

    const reader = response.body.getReader();
    const decoder = new TextDecoder();
    let aiMsg = { role: "assistant", content: "" };
    setMessages(prev => [...prev, aiMsg]);

    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      const chunk = decoder.decode(value);
      // 解析 SSE data
      const lines = chunk.split("\n");
      for (const line of lines) {
        if (line.startsWith("data: ") && line !== "data: [DONE]") {
          aiMsg.content += line.slice(6);
          setMessages(prev => {
            const updated = [...prev];
            updated[updated.length - 1] = { ...aiMsg };
            return updated;
          });
        }
      }
    }
    setLoading(false);
  };

  return (
    <div className="chat-container">
      <div className="messages">
        {messages.map((msg, i) => (
          <div key={i} className={`message ${msg.role}`}>
            {msg.content}
          </div>
        ))}
      </div>
      <div className="input-area">
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          onKeyDown={e => e.key === "Enter" && sendMessage()}
          placeholder="输入消息..."
        />
        <button onClick={sendMessage} disabled={loading}>
          发送
        </button>
      </div>
    </div>
  );
}
```

### Day 5：UI 框架 & 样式
- [ ] Tailwind CSS 或 Ant Design
- [ ] 响应式布局基础
- [ ] Markdown 渲染（react-markdown）

## 推荐资源

- 📖 React 官方文档（react.dev）— 新版文档非常好
- 🎥 React 全栈教程（YouTube: Traversy Media）
- 📝 Tailwind CSS 文档

## 本周产出

- [ ] GitHub 仓库：`ai-chat-frontend`
- [ ] 聊天界面：支持流式对话、Markdown 渲染
- [ ] 与上周的 FastAPI 后端对接
- [ ] 能 Docker 部署前后端

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
