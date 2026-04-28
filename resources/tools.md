# 工具清单（Windows 版）

## 开发环境

| 工具 | 用途 | 安装 |
|------|------|------|
| VS Code | IDE（推荐） | code.visualstudio.com |
| Cursor | AI IDE（推荐） | cursor.com |
| PyCharm | Python IDE | jetbrains.com |
| Docker Desktop | 容器化 | docker.com |
| **WSL2** | Linux 子系统（vLLM 等工具需要） | 微软商店安装 Ubuntu |
| **Windows Terminal** | 终端（比 cmd 好用） | 微软商店免费安装 |
| **Git for Windows** | Git + Git Bash | git-scm.com |

## Python 工具

| 工具 | 用途 |
|------|------|
| uv | 依赖管理（推荐，比 pip 快 10 倍） |
| pytest | 单元测试 |
| ruff | 代码格式化 + lint（替代 black + flake8） |
| mypy | 类型检查 |
| Jupyter | 数据分析 |

## AI/ML 工具

| 工具 | 用途 | Windows 支持 |
|------|------|-------------|
| Hugging Face Transformers | 模型加载 & 推理 | ✅ 原生 |
| LangChain / LlamaIndex | LLM 应用框架 | ✅ 原生 |
| vLLM | 高性能推理 | ⚠️ 需要 WSL2/Docker |
| Ollama | 本地模型运行 | ✅ 有 Windows 版 |
| ChromaDB / Milvus | 向量数据库 | ✅ 原生 |
| LangSmith / LangFuse | 可观测性 | ✅ 云端 |

## 部署工具

| 工具 | 用途 |
|------|------|
| Docker Desktop | 容器化部署（Windows 原生支持） |
| GitHub Actions | CI/CD |
| Vercel / Railway | 快速部署（免费额度） |

## 学习工具

| 工具 | 用途 |
|------|------|
| Notion / Obsidian | 笔记管理 |
| Excalidraw | 画架构图（浏览器版） |
| Draw.io | 流程图 |
| Anki | 知识点记忆 |

## ⚠️ Windows 注意事项

1. **vLLM 不支持 Windows 原生** → 用 WSL2 或 Docker
2. **PyTorch GPU 版本** → 安装时选 CUDA 版本：`uv pip install torch --index-url https://download.pytorch.org/whl/cu121`
3. **路径分隔符** → Python 代码中用 `/` 或 `pathlib`，不要用 `\`
4. **换行符** → Git 配置 `core.autocrlf=true`，避免 LF/CRLF 问题
5. **WSL2 安装** → 如果需要跑 Linux 工具（vLLM、某些 ML 库），建议安装 WSL2：
   ```powershell
   wsl --install
   # 安装后重启，打开 Ubuntu 设置用户名密码
   ```
