# Week 02：Git & Docker

> 目标：掌握版本控制和容器化，这是工程化的基础

## 本周任务

### Day 1-2：Git 进阶
- [ ] Git 基础回顾：add, commit, push, pull
- [ ] 分支策略：feature branch, gitflow 简化版
- [ ] 合并 vs 变基：merge vs rebase
- [ ] 解决冲突的正确姿势
- [ ] .gitignore 最佳实践
- [ ] Git Hooks（pre-commit）

**练习（在 PowerShell 中执行）**：
```powershell
# 创建一个练习仓库，模拟多人协作
git init git-practice
cd git-practice

# 创建 main 分支的初始提交
Set-Content -Path README.md -Value "# Project"
git add .
git commit -m "init"

# 创建 feature 分支
git checkout -b feature/add-login
Set-Content -Path auth.py -Value "def login(): pass"
git add .
git commit -m "feat: add login function"

# 回到 main，创建另一个 feature
git checkout main
git checkout -b feature/add-signup
Set-Content -Path auth.py -Value "def signup(): pass"
git add .
git commit -m "feat: add signup function"

# 合并并解决冲突
git checkout main
git merge feature/add-login
git merge feature/add-signup  # 这里会有冲突，手动解决
```

> **💡 PowerShell 提示**：
> - `Set-Content` 替代 Linux 的 `echo ... > file`
> - `Get-Content` 替代 Linux 的 `cat`
> - `mkdir` 在 PowerShell 中也能用，不需要 `-p`

### Day 3-4：Docker
- [ ] Docker 核心概念：镜像、容器、仓库
- [ ] Dockerfile 编写
- [ ] docker-compose 多服务编排
- [ ] Docker 网络基础
- [ ] 常用命令：build, run, exec, logs, ps

**练习 — 给 Python 项目写 Dockerfile**：
```dockerfile
# 多阶段构建示例
FROM python:3.11-slim as base

WORKDIR /app

# 先复制依赖文件，利用缓存
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 再复制代码
COPY . .

# 非 root 用户运行
RUN useradd -m appuser
USER appuser

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**练习 — docker-compose 编排**：
```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
    depends_on:
      - db
      - redis

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine

volumes:
  pgdata:
```

### Day 5：Windows 命令行 & PowerShell 基础

> 作为 Windows 开发者，PowerShell 是你的主力工具

- [ ] PowerShell 基础命令
- [ ] 文件操作：`Get-Content`, `Set-Content`, `Copy-Item`, `Remove-Item`
- [ ] 进程管理：`Get-Process`, `Stop-Process`, `tasklist`, `taskkill`
- [ ] 网络工具：`Test-Connection`（ping）, `Invoke-WebRequest`（curl 替代）
- [ ] 环境变量：`$env:VARIABLE_NAME`
- [ ] SSH 基础（连接远程服务器）

**常用对照表**：

| Linux/Mac | PowerShell | 说明 |
|-----------|-----------|------|
| `cat file` | `Get-Content file` | 查看文件 |
| `echo "text" > file` | `Set-Content file "text"` | 写入文件 |
| `ls` | `Get-ChildItem` / `ls` | 列出文件 |
| `cp` | `Copy-Item` / `cp` | 复制 |
| `rm` | `Remove-Item` / `rm` | 删除 |
| `grep "text" file` | `Select-String "text" file` | 搜索文本 |
| `curl url` | `Invoke-WebRequest url` | HTTP 请求 |
| `ps` | `Get-Process` | 查看进程 |
| `export VAR=val` | `$env:VAR = "val"` | 设置环境变量 |

## 推荐资源

- 📖 Pro Git（git-scm.com/book）免费在线书
- 🎥 Docker 官方教程（docs.docker.com/get-started）
- 📝 Docker Cheat Sheet：docs.docker.com/get-started/docker_cheatsheet.pdf

## 本周产出

- [ ] GitHub 仓库：`git-practice`（展示分支操作记录）
- [ ] 给上周的 Python 项目加上 Dockerfile 和 docker-compose.yml
- [ ] 写一篇 Docker 入门笔记

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
