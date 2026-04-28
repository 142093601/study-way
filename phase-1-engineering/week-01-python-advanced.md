# Week 01：Python 进阶 & 工程化（详细版）

> 目标：从"会写脚本"升级到"能写工程级 Python"
> 每天时间：上午 9:00-12:00 | 下午 14:00-18:00 | 晚上复盘 30 分钟

---

## 📋 开始之前（周一早上 9:00，花 30 分钟）

### 环境准备（Windows）

> 以下所有命令在 **PowerShell** 或 **Windows Terminal** 中执行

```powershell
# 1. 确认 Python 版本（需要 3.10+）
python --version

# 如果没有 Python 或版本太低，去官网下载安装：
# https://www.python.org/downloads/
# 安装时勾选 "Add Python to PATH"

# 2. 安装 uv（超快的 Python 包管理器，替代 pip）
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
# 安装后重启终端

# 3. 创建本周的工作目录
mkdir ~\ai-study\week01
cd ~\ai-study\week01

# 4. 创建虚拟环境
uv venv .venv
.venv\Scripts\activate
# 激活后命令行前面会出现 (.venv) 标记

# 5. 安装本周需要的包
uv pip install pydantic httpx pytest ruff mypy
```

### 创建项目结构

```powershell
mkdir week01\day1
mkdir week01\day2
mkdir week01\day3
mkdir week01\day4
mkdir week01\day5
mkdir week01\tests
New-Item week01\__init__.py -ItemType File
New-Item week01\day1\__init__.py -ItemType File
# ... 以此类推
```

> **💡 提示**：Windows 上也可以用 Git Bash 执行 Linux 风格的命令，但建议统一用 PowerShell，避免混淆。

---

## Day 1（周一）：装饰器 & 上下文管理器

> 核心理解：装饰器本质就是一个函数，接收一个函数，返回一个新函数

### 上午 9:00-10:30 — 理解装饰器

**先看最简单的装饰器**：

```python
# day1/01_decorator_basic.py

# 装饰器的本质：一个函数，接收函数作为参数，返回新函数
def my_decorator(func):
    def wrapper():
        print("函数执行前")      # 前置逻辑
        func()                   # 调用原函数
        print("函数执行后")      # 后置逻辑
    return wrapper

# 手动使用装饰器（不用 @ 语法）
def say_hello():
    print("Hello!")

say_hello = my_decorator(say_hello)  # 手动装饰
say_hello()

# 用 @ 语法（效果完全一样，只是语法糖）
@my_decorator
def say_hi():
    print("Hi!")

say_hi()
```

**练习 1**：自己写一个，不要复制粘贴。写一个 `timer` 装饰器，打印函数执行时间。

```python
# day1/02_timer_decorator.py
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)  # 别忘了返回值！
        end = time.time()
        print(f"{func.__name__} 执行耗时: {end - start:.4f} 秒")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    return "done"

result = slow_function()
print(f"返回值: {result}")
```

**关键点**：
- `*args, **kwargs` 让装饰器能装饰任意参数的函数
- 别忘了 `return result`，否则原函数的返回值会丢失
- 用 `@wraps(func)` 保留原函数的元信息（名字、文档）

### 上午 10:30-12:00 — 带参数的装饰器

```python
# day1/03_decorator_with_args.py
from functools import wraps
import time

# 带参数的装饰器 = 三层函数
def retry(max_attempts=3, delay=1):
    """失败重试装饰器"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    print(f"第 {attempt} 次尝试失败: {e}")
                    if attempt < max_attempts:
                        time.sleep(delay)
            raise Exception(f"经过 {max_attempts} 次尝试仍然失败")
        return wrapper
    return decorator

@retry(max_attempts=3, delay=0.5)
def unstable_api_call():
    import random
    if random.random() < 0.7:
        raise ConnectionError("网络超时")
    return {"status": "ok"}

# 测试
try:
    result = unstable_api_call()
    print(f"成功: {result}")
except Exception as e:
    print(f"最终失败: {e}")
```

**练习 2**：写一个 `rate_limit` 装饰器，限制函数每秒最多调用 N 次。

### 下午 14:00-15:30 — 实用装饰器练习

```python
# day1/04_cache_decorator.py
from functools import wraps
from typing import Dict, Any

def memoize(func):
    """缓存装饰器：相同参数不重复计算"""
    cache: Dict[tuple, Any] = {}

    @wraps(func)
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
            print(f"  缓存未命中，计算 {func.__name__}{args}")
        else:
            print(f"  缓存命中，直接返回 {func.__name__}{args}")
        return cache[args]

    return wrapper

@memoize
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

# 测试
print("计算 fibonacci(10):")
result = fibonacci(10)
print(f"结果: {result}")
```

**练习 3**：写一个 `log` 装饰器，记录函数名、参数、返回值到文件。

### 下午 15:30-17:00 — 上下文管理器

```python
# day1/05_context_manager.py
import time

# 方式一：类实现（__enter__ 和 __exit__）
class Timer:
    def __enter__(self):
        self.start = time.time()
        return self  # 返回值给 as 变量

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.elapsed = time.time() - self.start
        print(f"耗时: {self.elapsed:.4f} 秒")
        return False  # 不吞掉异常

# 使用
with Timer() as t:
    time.sleep(0.5)
print(f"代码块执行了 {t.elapsed:.4f} 秒")
```

```python
# 方式二：contextmanager 装饰器（更简单）
from contextlib import contextmanager

@contextmanager
def timer():
    start = time.time()
    yield  # yield 之前是 __enter__，之后是 __exit__
    elapsed = time.time() - start
    print(f"耗时: {elapsed:.4f} 秒")

with timer():
    time.sleep(0.5)
```

```python
# 实际应用：数据库连接管理
@contextmanager
def db_connection(host, port):
    print(f"连接数据库 {host}:{port}")
    connection = {"host": host, "port": port, "connected": True}
    try:
        yield connection  # 把连接交给 with 块使用
    except Exception as e:
        print(f"发生错误，回滚: {e}")
        raise
    finally:
        connection["connected"] = False
        print("关闭数据库连接")

# 使用
with db_connection("localhost", 5432) as conn:
    print(f"使用连接: {conn}")
    # 如果这里出错，会自动回滚并关闭连接
```

### 下午 17:00-18:00 — 练习 & 整理

**练习 4**：写一个 `temp_directory` 上下文管理器，创建临时目录，用完自动删除。

```python
import tempfile
import shutil
from contextlib import contextmanager

@contextmanager
def temp_directory():
    dir_path = tempfile.mkdtemp()
    print(f"创建临时目录: {dir_path}")
    try:
        yield dir_path
    finally:
        shutil.rmtree(dir_path)
        print(f"删除临时目录: {dir_path}")

with temp_directory() as tmp:
    print(f"在 {tmp} 中工作...")
    # 任何操作，结束后自动清理
```

### 晚上复盘（18:30-19:00）

- [ ] 装饰器的本质是什么？（一个接收函数、返回函数的函数）
- [ ] 带参数的装饰器为什么是三层嵌套？
- [ ] `*args, **kwargs` 在装饰器里的作用？
- [ ] `@wraps(func)` 为什么重要？
- [ ] 上下文管理器的 `__enter__` 和 `__exit__` 分别在什么时候执行？

**笔记区**：
```
今天学到的关键概念：
1. ...
2. ...
遇到的问题：
1. ...
```

---

## Day 2（周二）：生成器、迭代器 & 类型注解

### 上午 9:00-10:30 — 迭代器 & 生成器

```python
# day2/01_iterator.py

# 迭代器协议：实现了 __iter__ 和 __next__ 的对象
class CountDown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1

# 使用
for num in CountDown(5):
    print(num)  # 5, 4, 3, 2, 1
```

```python
# day2/02_generator.py

# 生成器函数：用 yield 代替 return
def count_down(n):
    """生成器版本的倒计时"""
    while n > 0:
        yield n  # 暂停函数，返回值，下次从这里继续
        n -= 1

# 使用
for num in count_down(5):
    print(num)

# 生成器表达式（类似列表推导式，但是惰性的）
squares = (x**2 for x in range(10))  # 圆括号，不是方括号
print(next(squares))  # 0
print(next(squares))  # 1
print(list(squares))  # [4, 9, 16, 25, 36, 49, 64, 81]
```

**关键区别**：
```
列表：[1, 2, 3, 4, 5]  → 全部存在内存里
生成器：(x for x in range(5))  → 用一个算一个，省内存

处理 100 万条数据时，生成器优势巨大
```

### 上午 10:30-12:00 — 生成器实战

```python
# day2/03_generator_practice.py

def read_large_file(file_path):
    """逐行读取大文件，不一次性加载到内存"""
    with open(file_path, 'r') as f:
        for line in f:
            yield line.strip()

def filter_lines(lines, keyword):
    """过滤包含关键词的行"""
    for line in lines:
        if keyword in line:
            yield line

def batched(iterable, batch_size):
    """将可迭代对象分成固定大小的批次"""
    batch = []
    for item in iterable:
        batch.append(item)
        if len(batch) == batch_size:
            yield batch
            batch = []
    if batch:  # 最后一批
        yield batch

# 组合使用：读文件 → 过滤 → 分批处理
# for batch in batched(filter_lines(read_large_file("big.log"), "ERROR"), 100):
#     process_batch(batch)
```

**练习**：写一个 `fibonacci_generator()`，无限生成斐波那契数列。

### 下午 14:00-15:30 — 类型注解

```python
# day2/04_type_hints.py
from typing import Optional, List, Dict, Tuple, Union, Callable

# 基础类型注解
def greet(name: str) -> str:
    return f"Hello, {name}!"

# 复杂类型
def process_data(
    items: List[str],
    config: Dict[str, Union[int, str]],
    callback: Optional[Callable[[str], None]] = None
) -> Tuple[bool, str]:
    for item in items:
        if callback:
            callback(item)
    return True, "done"

# Python 3.10+ 新语法（推荐）
def process_modern(
    items: list[str],
    config: dict[str, int | str],
    callback: Callable[[str], None] | None = None
) -> tuple[bool, str]:
    ...

# 自定义类型
from typing import TypeAlias

Vector: TypeAlias = list[float]
Matrix: TypeAlias = list[Vector]

def dot_product(a: Vector, b: Vector) -> float:
    return sum(x * y for x, y in zip(a, b))
```

### 下午 15:30-17:00 — Pydantic 数据建模

```python
# day2/05_pydantic.py
from pydantic import BaseModel, Field, validator
from typing import Optional
from datetime import datetime

class UserProfile(BaseModel):
    """用户信息模型 - 自动校验数据"""
    name: str = Field(..., min_length=1, max_length=50)
    age: int = Field(..., ge=0, le=150)
    email: str
    bio: Optional[str] = None
    created_at: datetime = Field(default_factory=datetime.now)

    @validator('email')
    def validate_email(cls, v):
        if '@' not in v:
            raise ValueError('邮箱格式不正确')
        return v.lower()

# 使用 - 自动校验
user = UserProfile(name="张三", age=25, email="test@example.com")
print(user.model_dump())

# 错误数据会自动报错
try:
    bad_user = UserProfile(name="", age=-1, email="invalid")
except Exception as e:
    print(f"校验失败: {e}")
```

**Pydantic 为什么重要**：
- FastAPI 用它做请求/响应校验
- AI 应用中用它定义结构化输出
- 比手写 if-else 校验强 100 倍

### 下午 17:00-18:00 — dataclass 对比

```python
# day2/06_dataclass.py
from dataclasses import dataclass, field
from typing import List

@dataclass
class Point:
    """dataclass - 适合简单的数据容器"""
    x: float
    y: float

    def distance_to(self, other: 'Point') -> float:
        return ((self.x - other.x)**2 + (self.y - other.y)**2)**0.5

p1 = Point(0, 0)
p2 = Point(3, 4)
print(p1.distance_to(p2))  # 5.0

# dataclass vs Pydantic:
# dataclass: 轻量，无校验，纯数据容器
# Pydantic: 有校验，有序列化，适合 API 数据
```

### 晚上复盘

- [ ] 生成器和列表的区别？什么时候用生成器？
- [ ] `yield` 的执行流程是怎样的？（画一遍）
- [ ] 类型注解会影响运行速度吗？（不会，只是给工具看的）
- [ ] Pydantic 和 dataclass 各自适合什么场景？

---

## Day 3（周三）：异步编程

### 上午 9:00-10:30 — async/await 基础

```python
# day3/01_async_basics.py
import asyncio

# 异步函数 = 用 async def 定义的函数
async def say_hello():
    print("Hello...")
    await asyncio.sleep(1)  # 模拟 IO 操作（网络请求、文件读写）
    print("...World!")

# 运行异步函数
asyncio.run(say_hello())
```

```python
# day3/02_sync_vs_async.py
import asyncio
import time

# 同步版本：总耗时 3 秒
def sync_main():
    time.sleep(1)
    print("任务1完成")
    time.sleep(1)
    print("任务2完成")
    time.sleep(1)
    print("任务3完成")

# 异步版本：总耗时 1 秒（并发执行）
async def async_main():
    await asyncio.gather(
        asyncio.sleep(1),  # 三个任务同时开始
        asyncio.sleep(1),
        asyncio.sleep(1),
    )
    print("三个任务都完成了")

# 对比
start = time.time()
sync_main()
print(f"同步耗时: {time.time() - start:.1f}秒")  # 3秒

start = time.time()
asyncio.run(async_main())
print(f"异步耗时: {time.time() - start:.1f}秒")  # 1秒
```

### 上午 10:30-12:00 — asyncio 核心 API

```python
# day3/03_asyncio_apis.py
import asyncio

async def fetch_data(url: str, delay: float) -> dict:
    """模拟网络请求"""
    print(f"开始请求 {url}")
    await asyncio.sleep(delay)
    print(f"完成请求 {url}")
    return {"url": url, "data": f"data from {url}"}

async def main():
    # 方式一：gather - 并发执行，等待全部完成
    results = await asyncio.gather(
        fetch_data("https://api1.com", 1),
        fetch_data("https://api2.com", 2),
        fetch_data("https://api3.com", 1.5),
    )
    print(f"gather 结果: {results}")

    # 方式二：create_task - 更灵活的并发
    task1 = asyncio.create_task(fetch_data("https://a.com", 1))
    task2 = asyncio.create_task(fetch_data("https://b.com", 2))

    # 可以在等待之前做其他事
    print("任务已创建，做其他事...")

    result1 = await task1  # 等待 task1 完成
    result2 = await task2  # 等待 task2 完成
    print(f"create_task 结果: {result1}, {result2}")

asyncio.run(main())
```

### 下午 14:00-16:00 — 异步 HTTP 请求

```python
# day3/04_async_http.py
import asyncio
import httpx  # 异步 HTTP 客户端

async def fetch_url(client: httpx.AsyncClient, url: str) -> str:
    """异步请求单个 URL"""
    response = await client.get(url, timeout=10)
    return f"{url}: {response.status_code}, {len(response.text)} bytes"

async def fetch_all(urls: list[str]) -> list[str]:
    """并发请求多个 URL"""
    async with httpx.AsyncClient() as client:
        tasks = [fetch_url(client, url) for url in urls]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        return results

# 使用
urls = [
    "https://httpbin.org/get",
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/2",
]

start = time.time()
results = asyncio.run(fetch_all(urls))
print(f"并发请求 {len(urls)} 个 URL，耗时: {time.time() - start:.1f}秒")
for r in results:
    print(f"  {r}")
```

### 下午 16:00-18:00 — 综合练习：异步爬虫

```python
# day3/05_async_crawler.py
import asyncio
import httpx
from datetime import datetime

async def fetch_page(client: httpx.AsyncClient, url: str) -> dict:
    """获取页面内容"""
    try:
        response = await client.get(url, timeout=5)
        return {
            "url": url,
            "status": response.status_code,
            "size": len(response.text),
            "success": True
        }
    except Exception as e:
        return {
            "url": url,
            "error": str(e),
            "success": False
        }

async def crawl(urls: list[str], max_concurrent: int = 5) -> list[dict]:
    """并发爬取，限制最大并发数"""
    semaphore = asyncio.Semaphore(max_concurrent)

    async def limited_fetch(client, url):
        async with semaphore:  # 限制并发
            return await fetch_page(client, url)

    async with httpx.AsyncClient() as client:
        tasks = [limited_fetch(client, url) for url in urls]
        return await asyncio.gather(*tasks)

# 测试
urls = [f"https://httpbin.org/delay/{i % 3}" for i in range(10)]

start = datetime.now()
results = asyncio.run(crawl(urls, max_concurrent=3))
elapsed = (datetime.now() - start).total_seconds()

success = sum(1 for r in results if r["success"])
print(f"爬取完成: {success}/{len(urls)} 成功, 耗时 {elapsed:.1f}秒")
```

### 晚上复盘

- [ ] async/await 的本质是什么？（协程，协作式并发）
- [ ] 异步和多线程的区别？（IO 密集用异步，CPU 密集用多进程）
- [ ] `asyncio.gather` 和 `asyncio.create_task` 的区别？
- [ ] 为什么要用 `Semaphore` 限制并发？

---

## Day 4（周四）：项目结构 & 工具链

### 上午 9:00-10:30 — 项目结构

```
my-project/
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── main.py          # 入口
│       ├── config.py         # 配置
│       ├── models/           # 数据模型
│       │   ├── __init__.py
│       │   └── user.py
│       ├── services/         # 业务逻辑
│       │   ├── __init__.py
│       │   └── auth.py
│       └── utils/            # 工具函数
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── test_auth.py
│   └── test_helpers.py
├── pyproject.toml            # 项目配置（替代 setup.py）
├── README.md
├── .gitignore
└── Dockerfile
```

### 上午 10:30-12:00 — pyproject.toml

```toml
# pyproject.toml
[project]
name = "my-project"
version = "0.1.0"
description = "AI 全栈学习项目"
requires-python = ">=3.10"
dependencies = [
    "pydantic>=2.0",
    "httpx>=0.25",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "ruff>=0.1",
    "mypy>=1.0",
]

[tool.ruff]
line-length = 100
select = ["E", "F", "I", "N", "W"]

[tool.mypy]
python_version = "3.11"
strict = true

[tool.pytest.ini_options]
testpaths = ["tests"]
```

### 下午 14:00-15:30 — 代码质量工具

```bash
# 安装工具
uv pip install ruff mypy pytest

# ruff - 超快的 linter + formatter（替代 flake8 + black + isort）
ruff check .          # 检查代码风格
ruff check --fix .    # 自动修复
ruff format .         # 格式化代码

# mypy - 类型检查
mypy src/

# pytest - 运行测试
pytest -v
```

### 下午 15:30-18:00 — pytest 单元测试

```python
# tests/test_helpers.py
import pytest

def add(a: int, b: int) -> int:
    return a + b

def divide(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("除数不能为零")
    return a / b

# 基础测试
def test_add():
    assert add(1, 2) == 3
    assert add(-1, 1) == 0
    assert add(0, 0) == 0

# 测试异常
def test_divide_by_zero():
    with pytest.raises(ValueError, match="除数不能为零"):
        divide(1, 0)

# 参数化测试
@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (0, 0, 0),
    (-1, 1, 0),
    (100, 200, 300),
])
def test_add_parametrize(a, b, expected):
    assert add(a, b) == expected
```

```python
# tests/test_auth.py
import pytest
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int

def validate_age(age: int) -> bool:
    return 0 <= age <= 150

# fixture - 测试前的准备工作
@pytest.fixture
def sample_user():
    return User(name="测试用户", age=25)

def test_user_creation(sample_user):
    assert sample_user.name == "测试用户"
    assert sample_user.age == 25

def test_validate_age():
    assert validate_age(25) is True
    assert validate_age(-1) is False
    assert validate_age(200) is False
```

### 晚上复盘

- [ ] `pyproject.toml` 和 `setup.py` 的区别？
- [ ] ruff 能替代哪些工具？
- [ ] pytest 的 fixture 是什么？
- [ ] 为什么要写单元测试？

---

## Day 5（周五）：综合练习 & GitHub

### 上午 9:00-12:00 — 整合本周所有代码

把前 4 天的代码整合成一个规范的项目：

```bash
# 创建最终项目结构
mkdir -p python-advanced-examples/src/python_exercises/{decorators,generators,async_code,models}
mkdir -p python-advanced-examples/tests
```

每个模块写清楚 README：

```python
# src/python_exercises/decorators/timer.py
"""
装饰器示例：计时器

用法：
    @timer
    def slow_function():
        time.sleep(1)

输出：
    slow_function 执行耗时: 1.0012 秒
"""
```

### 下午 14:00-16:00 — 写测试

给每个模块写至少 3 个测试用例。

### 下午 16:00-17:30 — 推送到 GitHub

```bash
cd python-advanced-examples

# 初始化 Git
git init
git add .
git commit -m "feat: week01 Python 进阶练习"

# 创建 GitHub 仓库（用 GitHub CLI 或网页创建）
gh repo create python-advanced-examples --public --push

# 或者手动推送
git remote add origin https://github.com/你的用户名/python-advanced-examples.git
git push -u origin main
```

### 下午 17:30-18:00 — 写 README

```markdown
# Python 进阶练习

Week 01 学习笔记，包含：

## 目录

### 1. 装饰器 (decorators/)
- `timer.py` - 计时装饰器
- `retry.py` - 重试装饰器
- `cache.py` - 缓存装饰器
- `log.py` - 日志装饰器

### 2. 生成器 (generators/)
- `countdown.py` - 倒计时生成器
- `file_reader.py` - 大文件逐行读取
- `batched.py` - 分批处理

### 3. 异步编程 (async_code/)
- `basic.py` - async/await 基础
- `http_client.py` - 异步 HTTP 请求
- `crawler.py` - 异步爬虫

### 4. 数据模型 (models/)
- `pydantic_models.py` - Pydantic 数据校验
- `dataclass_models.py` - dataclass 使用

## 运行测试

```bash
pip install pytest
pytest -v
```

## 学习笔记

[Week 01 学习总结链接]
```

### 晚上 18:30-19:00 — 本周总结

写下本周学到的 5 个最重要的概念：
1. 装饰器的本质是...
2. 生成器的优势是...
3. 异步编程适用于...
4. Pydantic 的价值在于...
5. ...

---

## ✅ 本周 Checklist

- [ ] Day 1: 装饰器（timer, retry, cache, log）
- [ ] Day 1: 上下文管理器（类实现 + contextmanager）
- [ ] Day 2: 生成器 & 迭代器
- [ ] Day 2: 类型注解 & Pydantic
- [ ] Day 3: async/await 基础
- [ ] Day 3: asyncio.gather & create_task
- [ ] Day 3: 异步 HTTP 请求（httpx）
- [ ] Day 4: 项目结构 & pyproject.toml
- [ ] Day 4: ruff & mypy & pytest
- [ ] Day 5: 整合项目 & 推送 GitHub
- [ ] 写完本周总结笔记

## 📚 推荐资源

- 📖 [Real Python - Primer on Python Decorators](https://realpython.com/primer-on-python-decorators/)
- 📖 [Real Python - Python Generators](https://realpython.com/introduction-to-python-generators/)
- 📖 [Python 官方文档 - asyncio](https://docs.python.org/3/library/asyncio.html)
- 📖 [Pydantic 官方文档](https://docs.pydantic.dev/)
- 🎥 [Corey Schafer - Python Decorators](https://www.youtube.com/watch?v=FsAPt_9Bf3U)
