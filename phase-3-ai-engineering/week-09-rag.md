# Week 09：RAG（检索增强生成）

> 目标：掌握生产级 RAG 系统的设计与实现，这是当前 AI 工程最核心的技能

## 本周任务

### Day 1：RAG 基础架构
- [ ] RAG 是什么：检索 + 生成的组合
- [ ] 向量数据库选型：ChromaDB / Milvus / Qdrant / Pinecone / Weaviate
- [ ] Embedding 模型选型：OpenAI / BGE / Jina / text2vec
- [ ] 文档加载：PDF / Word / Markdown / 网页

### Day 2：文档处理 & 分块策略
- [ ] 分块（Chunking）策略：固定大小 / 语义分割 / 递归分割
- [ ] Chunk 大小 & 重叠的影响
- [ ] 元数据管理（来源、页码、时间）
- [ ] 多模态文档处理（表格、图片）

**练习 — 文档分块**：
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50,
    separators=["\n\n", "\n", "。", "！", "？", ".", " "]
)

chunks = splitter.split_text(document_text)
print(f"文档分为 {len(chunks)} 个块")
```

### Day 3：检索策略
- [ ] 稠密检索（Dense Retrieval）：向量相似度
- [ ] 稀疏检索（Sparse Retrieval）：BM25
- [ ] 混合检索（Hybrid Search）
- [ ] Reranking：Cross-Encoder 重排序
- [ ] 多路召回策略

### Day 4：生成 & 评估
- [ ] 检索结果注入 Prompt 的方式
- [ ] 上下文窗口管理
- [ ] RAG 评估指标：
  - Faithfulness（忠实度）
  - Answer Relevancy（答案相关性）
  - Context Relevancy（上下文相关性）
- [ ] RAGAS 评估框架

### Day 5：进阶 RAG 技术
- [ ] Query Transformation（查询改写）
- [ ] HyDE（假设性文档嵌入）
- [ ] Self-RAG（自适应检索）
- [ ] Graph RAG（知识图谱 + RAG）
- [ ] Agentic RAG（Agent 驱动的 RAG）

## 推荐资源

- 📖 LangChain RAG 教程
- 📖 Pinecone Learning Center
- 📝 RAG 论文：*Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*
- 📝 Advanced RAG Patterns（LlamaIndex 文档）

## 本周产出

- [ ] 完整 RAG 应用：文档问答系统
- [ ] 支持 PDF / Word / Markdown 上传
- [ ] 实现混合检索 + Reranking
- [ ] 用 RAGAS 做评估并写报告

## 打卡

- Day 1: ⏳
- Day 2: ⏳
- Day 3: ⏳
- Day 4: ⏳
- Day 5: ⏳
- 周六整理: ⏳

**笔记区**：
