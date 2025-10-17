# RAG检索增强概述

> 一句话核心: RAG = 检索文档 + 拼接到prompt,所有理解和生成是LLM做的不是RAG系统。

**文档版本**: v4.0
**适用时间**: 2025年10月

[TOC]

## RAG本质

RAG(Retrieval-Augmented Generation)不是AI技术,是工程实践:
- **检索**: 向量相似度计算(数学运算)
- **拼接**: 字符串操作
- **生成**: 调用LLM API

所有"理解""分析""判断"由LLM完成,RAG只是数据管道。

## 核心组件

- **文档分块**: 按规则切分长文档,控制检索粒度和prompt长度
- **向量化**: Embedding模型将文本转为数字向量(不是LLM)
- **向量检索**: 余弦距离计算找相似文档(数学运算,不是语义理解)
- **Prompt拼接**: 将检索结果拼接到LLM输入

## 能力边界

```mermaid
flowchart LR
    subgraph RAG系统职责[RAG系统职责 - 数学运算]
        R1[向量相似度计算]
        R2[Top-K检索]
        R3[字符串拼接]
    end

    subgraph LLM职责[LLM职责 - 智能理解]
        L1[理解查询意图]
        L2[分析文档内容]
        L3[判断语义相关性]
        L4[生成自然语言]
    end

    Query[用户问题] --> R1
    R1 --> R2
    R2 --> R3
    R3 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> Answer[最终答案]

    style RAG系统职责 fill:#E8F5E9
    style LLM职责 fill:#FFF9C4
```

说明: RAG只做数学计算和字符串操作,所有理解和生成由LLM完成

## 工作流程

```mermaid
flowchart TD
    subgraph 文档准备阶段
        Doc[文档] -->|加载| Load[文档加载器]
        Load -->|分块| Split[文本分块<br/>chunk_size=500]
        Split -->|向量化| Embed1[Embedding模型]
        Embed1 -->|存储| VDB[(向量数据库)]
    end

    subgraph 查询阶段
        Query[用户问题] -->|向量化| Embed2[Embedding模型]
        Embed2 -->|计算相似度| VDB
        VDB -->|Top-K检索| Docs[检索到的文档片段]
    end

    subgraph 生成阶段
        Docs -->|拼接| Prompt[组装Prompt:<br/>基于以下文档回答...]
        Prompt -->|API调用| LLM[LLM]
        LLM -->|生成| Answer[最终答案]
    end

    style Embed1 fill:#98FB98
    style Embed2 fill:#98FB98
    style VDB fill:#87CEEB
    style LLM fill:#FFD700
```

说明: 绿色=数学计算(向量),蓝色=数据存储,黄色=智能理解(LLM)

## 技术栈

### 文档解析

**云服务**:
- **Amazon Textract**: OCR和文档分析,提取文本/表格/表单/签名等结构化数据,支持PDF/图片
- **Azure AI Document Intelligence**: OCR和文档处理,提取表格/图片/段落等结构化信息,输出Markdown格式,支持PDF/图片/Office文件/HTML
- **Google Document AI**: 文档处理,Layout Parser提取文本/表格/列表并创建分块,集成Vertex AI RAG Engine,支持fine-tuning和auto-labeling
- **IBM Granite-Docling**: 开源(Apache 2.0)视觉-语言模型,端到端文档转换,保留表格拓扑/数学公式/代码块/标题和阅读顺序

**框架**:
- **LlamaIndex**: 文档密集型工作流,支持PDF/Word/Excel/网页等格式,LlamaHub提供数据连接器
- **LangChain Document Loaders**: 将各种格式(CSV/PDF/HTML)转换为标准化Document对象,支持YouTube/Wikipedia/GitHub等数据源
- **Unstructured.io**: 文档解析服务,支持复杂布局和表格提取

**自托管方案**:
- **Apache Tika**: 支持1000+文件格式(PDF/Office/HTML等),集成Tesseract OCR,Java实现,可通过REST API调用
- **Docling**: IBM开源(MIT),支持PDF/图片/Office/HTML,集成EasyOCR/RapidOCR,GPU加速,完全本地执行

### 文本分块器

**LangChain**:
- RecursiveCharacterTextSplitter: 按分隔符优先级递归切分,平衡语义和长度
- CharacterTextSplitter: 简单按字符切分

**LlamaIndex**:
- SentenceSplitter: 按句子边界切分
- SemanticSplitterNodeParser: 语义感知切分

**基于LLM的分块**:
- **LangExtract** (Google): 使用LLM从非结构化文本提取结构化信息块,精确定位来源,支持长文档并行处理,支持Gemini/OpenAI/本地模型

### Embedding模型

**API方案**:
- **OpenAI Embeddings**: text-embedding-3-large(3072维),text-embedding-3-small(1536维)
- **Voyage AI**: Anthropic官方推荐
- **Cohere Embed**: 支持100+语言
- **Google Vertex AI Embeddings**: text-embedding-004

**本地方案**:
- **sentence-transformers**: HuggingFace开源模型库
- **BGE**(BAAI): 中文和多语言支持
- **multilingual-e5**: 多语言支持

### 向量数据库

**专用向量数据库**:
- **Pinecone**: 全托管,serverless扩展
- **Qdrant Cloud**: 托管服务,支持过滤
- **Weaviate**: 混合搜索(向量+知识图谱),开源+托管
- **Zilliz Cloud**: Milvus托管版

**云厂商向量服务**:
- **Azure AI Search**: 托管搜索服务,原生向量搜索
- **Azure Cosmos DB**: MongoDB vCore支持向量搜索
- **AWS OpenSearch Service**: 托管OpenSearch,支持向量搜索,GPU加速
- **AWS S3 Vectors** (2025新增): S3原生向量存储
- **AWS DocumentDB**: MongoDB兼容,支持向量搜索
- **AWS MemoryDB**: Redis兼容,支持向量搜索
- **Google Cloud SQL for MySQL**: MySQL向量搜索扩展
- **Snowflake Cortex**: 原生向量数据类型

**现代数据库向量支持**:
- **PostgreSQL + pgvector**: 开源扩展,数据和向量统一存储
- **MongoDB Atlas Vector Search**: MongoDB云服务向量搜索
- **Redis Vector**: Redis向量搜索

**本地开源方案**:
- **ChromaDB**: 嵌入式向量数据库
- **Milvus**: 开源向量数据库
- **Qdrant**: 开源向量数据库,Rust实现

### Reranker模型

**API方案**:
- **Cohere Rerank**: 跨编码器架构,支持VPC/本地部署
- **Jina Reranker v2**: 支持100+语言,支持function calling和代码搜索

**本地方案**:
- **BAAI/bge-reranker-large**: 开源reranker模型
- **BAAI/bge-reranker-v2-m3**: 多语言支持
- Cross-Encoder模型(HuggingFace): 通用跨编码器实现

### LLM

**API方案**:
- OpenAI GPT-4/GPT-3.5-turbo
- Anthropic Claude 3.5/3
- Google Gemini Pro

**本地方案**:
- Ollama(Llama 3/Mistral等)
- vLLM部署开源模型

## 检索质量

### 分块策略

**递归分块(RecursiveCharacterTextSplitter)**:
- 原理: 按分隔符优先级递归切分(段落→句子→词),尽量保持语义完整
- 优点: 平衡语义完整性和长度控制
- 参数: chunk_size(单块大小,如500)、chunk_overlap(重叠部分,如50,保持上下文连续性)
- 权衡: chunk_size更小更精确但检索结果可能不完整,更大则上下文完整但相关性降低

**固定大小分块(CharacterTextSplitter)**:
- 原理: 简单按字符数切分,不考虑语义边界
- 优点: 实现简单,token成本可预测
- 缺点: 可能在句子中间切断,破坏语义完整性

**语义分块**:
- 原理: 按段落/章节等自然边界切分
- 优点: 保持语义完整性
- 缺点: 块大小不均匀,难以控制成本
- 适用: 结构化文档(Markdown、HTML)

**句子窗口**:
- 原理: 检索时只用句子向量,生成时返回周围上下文
- 优点: 检索精确(句子级别),生成完整(上下文)
- 缺点: 存储开销大(每句子+上下文都存储)
- 实现: 检索句子,返回前后N句

### 向量检索细节

**距离度量**:
- 余弦相似度(Cosine Similarity): 最常用,衡量向量方向相似度,范围[-1,1]
- 欧氏距离(Euclidean Distance): 衡量向量空间中的直线距离
- 点积(Dot Product): 结合向量长度和方向,适合归一化向量

**向量维度**:
- text-embedding-3-small: 1536维
- text-embedding-3-large: 3072维
- multilingual-e5-large: 1024维
- 权衡: 维度越高表达能力越强但计算和存储成本越高

**相似度阈值**:
- 设置最低相似度阈值(如0.7)过滤不相关结果
- 过高: 可能检索不到任何文档
- 过低: 返回大量不相关文档
- 建议: 根据实际数据集测试调整

### 检索策略

**Top-K选择**:
- 增加K值(如3→10)让LLM自己筛选相关片段
- 权衡: K越大上下文越完整但Token成本越高

**混合检索**:
- 向量检索(语义相似) + BM25(关键词精确匹配)
- 优势: 结合语义理解和精确匹配,各取所长
- 实现: 两种检索结果加权融合(如0.7*向量 + 0.3*BM25)

**重排序(Reranking)**:
- 使用专门的reranker模型(如Cohere Rerank、BGE-reranker)对初步检索结果二次排序
- 原理: reranker模型同时考虑query和文档,比单独向量相似度更准确
- 成本: 增加API调用或计算开销

## 生成质量

### Prompt工程

**明确约束**:
- "只使用提供的文档内容回答,不要使用文档外的知识"
- "如果文档中找不到相关信息,明确说'文档中未找到相关信息'"
- "回答时标注信息来源,使用[文档N]格式"

**提供示例**:
- Few-shot示例展示期望的回答格式和引用方式
- 示例中包含"找不到信息"的情况,避免LLM强行回答

**控制回答风格**:
- 指定回答长度(简洁/详细)
- 要求列举式回答还是段落式回答
- 是否需要解释推理过程

### 防止幻觉

**引用溯源**:
- 检索时给每个文档片段分配唯一编号(如[文档1]、[文档2])
- 在prompt中明确要求使用编号标注来源
- 示例: "根据[文档1],产品支持导出功能"
- 解析LLM回答中的引用编号,检查引用的文档片段是否真实存在
- 验证回答内容是否与引用文档一致

**幻觉检测**:
- 检查LLM回答是否包含检索文档中不存在的信息
- 使用另一个LLM调用验证事实一致性
- 对比回答和文档的语义相似度

**置信度评估**:
- 要求LLM对回答的置信度打分(1-5)
- 低置信度时提示用户"此回答不确定"
- 记录置信度用于质量分析

## 成本控制

### 查询缓存

**精确匹配缓存**:
- 对相同问题直接返回缓存结果
- 使用问题文本hash作为缓存键
- 设置过期时间(如24小时)避免过期数据

**语义相似缓存**:
- 计算新问题与缓存问题的向量相似度
- 相似度>0.95时复用缓存结果
- 权衡: 提高命中率但可能返回不够精确的答案

**缓存失效策略**:
- 文档更新时清空相关缓存
- LRU淘汰策略控制缓存大小
- 监控缓存命中率优化策略

### Embedding成本优化

**本地模型**:
- 使用HuggingFace模型(如sentence-transformers/all-MiniLM-L6-v2)
- 优点: 免费,推理速度快
- 缺点: 质量略低于OpenAI/Cohere API,需要GPU资源

**批量向量化**:
- 文档准备阶段批量调用embedding API
- 减少API请求次数,降低网络开销
- 使用异步并发处理提高速度

### LLM成本优化

**控制prompt长度**:
- 限制检索文档数量(Top-3而非Top-10)
- 限制每个文档片段长度(chunk_size=500而非1000)
- 去除检索文档中的无关内容(如格式符号)

**模型选择**:
- 简单问题使用便宜模型(GPT-3.5-turbo)
- 复杂问题使用强模型(GPT-4)
- 根据问题复杂度动态选择

**流式输出**:
- 使用流式响应降低用户感知延迟
- 不影响Token成本,但提升用户体验

## 常见问题

- **检索不到相关文档**: 检查chunk_size是否太大,增加Top-K值,更换embedding模型
- **LLM不使用检索结果**: 改进prompt设计,明确要求"只使用提供的文档"
- **多语言支持**: 使用多语言embedding模型(如multilingual-e5)
- **质量评估**: 准备测试集(问题+标准答案),对比准确性和引用正确性

## 总结

RAG是工程实践,不是AI技术。核心流程简单:检索(向量相似度计算) → 拼接(字符串操作) → 生成(LLM API调用)。

优化方向聚焦三个领域:
- **检索质量**: 分块策略(固定大小/语义/句子窗口)、检索策略(Top-K/混合检索/重排序)
- **生成质量**: Prompt工程(明确约束/提供示例)、防止幻觉(引用溯源/幻觉检测/置信度评估)
- **成本控制**: 查询缓存(精确/语义)、Embedding优化(本地模型/批量处理)、LLM优化(控制prompt长度/模型选择)

所有智能由LLM提供,RAG只是数据管道。优化重点在检索准确性和prompt设计,而非架构复杂度。
