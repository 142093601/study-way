# Week 01：Python 进阶 & 工程化

> 目标：从"会写脚本"升级到"能写工程级 Python"

## 本周任务

### Day 1-2：Python 高级特性
- [ ] 装饰器（Decorator）原理与实战
- [ ] 上下文管理器（Context Manager）
- [ ] 生成器（Generator）与迭代器（Iterator）
- [ ] 类型注解（Type Hints）与 mypy
- [ ] dataclass / Pydantic 数据建模

**练习**：
```python
# 用装饰器实现一个简单的缓存（memoize）
from functools import wraps
from typing import Dict, Any

def memoize(func):
    cache: Dict[tuple, Any] = {}
    @wraps(func)
    def wrapper(*args, **kwargs):
        key = (args, tuple(sorted(kwargs.items())))
        if key not in cache:
            cache[key] = func(*args, **kwargs)
        return cache[key]
    return wrapper

@memoize
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)
```

### Day 3：异步编程
- [ ] async/await 语法
- [ ] asyncio 基础：gather, create_task, Queue
- [ ] aiohttp / httpx 异步 HTTP 请求
- [ ] 异步 vs 多线程 vs 多进程的区别

**练习**：写一个异步爬虫，同时请求 10 个 URL 并汇总结果

### Day 4-5：项目规范
- [ ] 项目结构最佳实践（src layout vs flat layout）
- [ ] pyproject.toml / setup.py 配置
- [ ] 虚拟环境管理：venv / conda / poetry
- [ ] 代码风格：black, ruff, isort
- [ ] 单元测试：pytest 基础

**练习**：把之前的练习代码整理成一个规范的 Python 项目

## 推荐资源

- 📖 《Fluent Python》第二版（重点看前 10 章）
- 📖 《Python Cookbook》（挑选感兴趣的章节）
- 🎥 Corey Schafer YouTube 频道
- 📝 Real Python 网站（realpython.com）

## 本周产出

- [ ] GitHub 仓库：`python-advanced-examples`
- [ ] 包含装饰器、异步编程、类型注解的示例代码
- [ ] README 写清楚每个示例的作用

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
（记录本周遇到的问题和收获）
