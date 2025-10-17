# 从零搭建RAG系统

> 一句话核心: 需求→选型→实现,从零搭建可用的RAG聊天应用。

**文档版本**: v2.1
**适用时间**: 2025年10月

## 功能预期与实现方案

搭建RAG聊天应用,10个核心需求和对应方案:

1. **聊天界面** → Chainlit内置前端(开箱即用,支持WebSocket和文件上传)
2. **用户认证** → Chainlit Auth(密码认证+OAuth)
3. **对话编排** → LangGraph(状态机流程控制,支持复杂RAG工作流)
4. **LLM服务** → OpenAI GPT-3.5/4(主流稳定,API成熟)
5. **向量化** → OpenAI text-embedding-3-small(与LLM同厂商)
6. **向量存储** → ChromaDB(嵌入式,零配置,开发便捷)
7. **会话持久化** → PostgreSQL(Chainlit官方支持)
8. **文档处理** → LangChain TextSplitter(递归分块,保持语义完整)
9. **配置管理** → pydantic-settings(类型安全的环境变量加载)
10. **日志管理** → loguru(简洁易用的结构化日志)

## 工程化工具

现代Python项目必备工具:

1. **uv** - 快速依赖管理和环境隔离
2. **ruff** - 代码检查和格式化
3. **pyright** - 静态类型检查
4. **pre-commit** - 提交前自动质量检查
5. **typos** - 拼写检查

## 步骤1: Hello World

最简Chainlit应用(demo.py):
```python
import chainlit as cl

@cl.on_message
async def on_message(message: cl.Message):
    await cl.Message(content="你好!").send()
```

运行: `uv run chainlit run demo.py` → 访问 http://localhost:8000

**关键点**: `@cl.on_message` 接收用户消息, `cl.Message` 发送回复

## 步骤2: 添加用户认证

密码认证:
```python
@cl.password_auth_callback
def auth_callback(username: str, password: str):
    if username == "admin" and password == "admin":
        return cl.User(identifier="admin", metadata={"role": "admin"})
    return None
```

OAuth认证(可选):
```python
@cl.oauth_callback
def oauth_callback(provider_id: str, token: str, raw_user_data: dict, default_user: cl.User):
    return default_user
```

**关键点**: `@cl.password_auth_callback` 密码认证, `@cl.oauth_callback` 支持AWS Cognito等OAuth

## 步骤3: 接入LLM

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

@cl.on_chat_start
async def on_chat_start():
    llm = ChatOpenAI(model="gpt-3.5-turbo", streaming=True)
    cl.user_session.set("llm", llm)

@cl.on_message
async def on_message(message: cl.Message):
    llm = cl.user_session.get("llm")
    msg = cl.Message(content="")

    async for chunk in llm.astream([HumanMessage(content=message.content)]):
        await msg.stream_token(chunk.content)

    await msg.send()
```

**关键点**: `@cl.on_chat_start` 初始化LLM, `astream` 流式返回, `stream_token` 逐Token显示

## 步骤4: LangGraph工作流基础

LangGraph是状态机编排框架,核心是自动化的状态管理:

最简工作流(单节点):
```python
from langgraph.graph import StateGraph, MessagesState, END
from langchain_core.messages import HumanMessage

workflow = StateGraph(MessagesState)

# 节点函数: 输入State → 返回部分State(dict)
async def chat_node(state: MessagesState):
    messages = state["messages"]  # 读取State
    response = await llm.ainvoke(messages)
    return {"messages": [response]}  # 返回更新字段

# 构建流程
workflow.add_node("chat", chat_node)
workflow.set_entry_point("chat")
workflow.add_edge("chat", END)

app = workflow.compile()

# 使用工作流
initial_state = {"messages": [HumanMessage(content="你好")]}
result = await app.ainvoke(initial_state)
print(result["messages"][-1].content)  # 获取AI回复
```

**关键点**:
- 节点输入State,返回部分字段的dict
- LangGraph自动合并返回值到State
- MessagesState的messages自动追加,不是覆盖

**深入理解**: 参见06文档(LangGraph深入理解)

## 步骤5: 多轮对话记忆

LangGraph通过checkpointer实现对话记忆:
```python
from langgraph.checkpoint.memory import InMemorySaver
from langchain_core.messages import HumanMessage

# 添加checkpointer
checkpointer = InMemorySaver()
app = workflow.compile(checkpointer=checkpointer)

# 第一轮对话
config = {"configurable": {"thread_id": "user-123"}}
input1 = {"messages": [HumanMessage(content="我叫张三")]}
result1 = await app.ainvoke(input1, config)

# 第二轮对话(记住历史)
input2 = {"messages": [HumanMessage(content="我叫什么名字?")]}
result2 = await app.ainvoke(input2, config)
# AI会回答: 你叫张三

# 在节点函数中获取用户问题
async def chat_node(state: MessagesState):
    user_query = state["messages"][-1].content  # 获取最新用户消息
    response = await llm.ainvoke(state["messages"])  # 传入完整历史
    return {"messages": [response]}
```

**关键点**: checkpointer按thread_id保存历史,新消息自动追加,节点中用`state["messages"][-1]`获取最新用户消息

## 步骤6: Chainlit对话历史持久化

三种Data Layer方案:
1. **Official Data Layer** - 官方实现,仅支持PostgreSQL
2. **SQLAlchemy Data Layer** - 社区实现,支持多种数据库
3. **DynamoDB Data Layer** - AWS生态,使用DynamoDB

代码配置(SQLAlchemy方案):
```python
from chainlit.data.sql_alchemy import SQLAlchemyDataLayer

@cl.data_layer
def get_data_layer():
    return SQLAlchemyDataLayer(
        conninfo="postgresql://user:pass@localhost:5432/chatdb",
        storage_provider=storage_client  # 可选,用于文件存储
    )
```

**关键点**: Chainlit Data Layer存储UI层面的对话历史,与LangGraph的checkpointer互补

## 步骤7: 知识库检索

用户提问后的检索流程:

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings

# 1. 初始化向量库
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma(
    collection_name="knowledge_base",
    embedding_function=embeddings,
    persist_directory="./chroma_db"
)

# 2. 相似度检索
async def retrieve_docs(query: str, k: int = 3):
    docs = await vectorstore.asimilarity_search(query, k=k)
    return docs

# 3. 构建上下文
def build_context(docs):
    context_parts = []
    for i, doc in enumerate(docs, 1):
        context_parts.append(f"[文档{i}]\n{doc.page_content}")
    return "\n\n".join(context_parts)

# 4. 增强prompt
async def enhance_query(query: str):
    docs = await retrieve_docs(query)
    if docs:
        context = build_context(docs)
        return f"参考以下文档回答问题:\n\n{context}\n\n问题: {query}"
    return query
```

**关键点**: 问题向量化 → 余弦相似度检索 → Top-K结果 → 拼接上下文 → 增强prompt

## 步骤8: 知识库文件上传

### 暴露Chainlit内部FastAPI

Chainlit内部使用FastAPI,可以添加自定义路由:

```python
from fastapi import UploadFile, File, HTTPException, Depends
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

# 1. 获取Chainlit的FastAPI app
app = cl.get_fastapi_app()

# 2. 定义独立的身份校验(不使用Chainlit的认证)
security = HTTPBearer()

async def verify_token(credentials: HTTPAuthorizationCredentials = Depends(security)):
    token = credentials.credentials
    # 自定义token验证逻辑
    if token != "your-secret-token":
        raise HTTPException(status_code=401, detail="Invalid token")
    return token

# 3. 添加文件上传路由
@app.post("/api/kb-files")
async def upload_knowledge_file(
    file: UploadFile = File(...),
    token: str = Depends(verify_token)
):
    # 保存文件
    content = await file.read()

    # 处理文档: 分块 → 向量化 → 存储
    await process_document(content, filename=file.filename)

    return {"status": "success", "filename": file.filename}
```

### 关键实现点

1. **绕过Chainlit认证**: 使用FastAPI的`Depends`自定义身份校验
2. **独立token机制**: 不依赖Chainlit的session和cookie
3. **标准RESTful接口**: 支持任意HTTP客户端调用

**关键点**: `cl.get_fastapi_app()` 获取底层FastAPI, `HTTPBearer` 自定义认证, `@app.post` 添加路由

## 步骤9: 聊天时临时上传

用户在聊天界面上传文件后,处理方式有多种,其中两种典型方案:

### 方案1: 解析后加入prompt

处理流程:
1. 解析文件内容(提取纯文本)
2. 将文件内容直接拼接到用户问题的prompt中
3. 发送给LLM生成回答

**优点**: 实现简单,无需向量库
**缺点**: 仅适合小文件(受LLM上下文长度限制),后续对话无法继续引用该文件

**适用场景**: 单次问答,小文件(几页PDF或几KB文本)

### 方案2: 解析后存储到知识库

处理流程:
1. 解析文件内容并分块
2. 向量化后存储到向量库
3. 标记该session启用RAG模式
4. 后续对话都走检索流程(步骤7)

**优点**: 支持大文件,后续对话可持续引用
**缺点**: 实现复杂,需要管理向量库生命周期(session结束后清理临时数据)

**适用场景**: 多轮问答,大文件,需要深度分析

**关键点**: 小文件用方案1(直接prompt), 大文件或需要多轮引用用方案2(RAG流程)

## 步骤10: 生产环境优化

关键优化点:

1. **错误处理**: try-except + 降级策略(检索失败→直接对话)
2. **异步处理**: 文档处理用后台任务, 避免阻塞聊天
3. **成本控制**: embedding缓存, 相似query去重
4. **监控日志**: 结构化日志, 追踪检索质量和响应时间
5. **向量库选择**: 生产用Pinecone/Weaviate, 开发用ChromaDB

详见08文档(生产部署指南)。

## 总结

从功能角度看,RAG聊天系统由以下部分组成:

**Chainlit提供**:

- UI界面(内置前端,开箱即用)
- WebSocket通信(实时消息推送)
- 聊天历史持久化(PostgreSQL存储)
- 文件上传能力(前端组件+后端处理)

**LangGraph提供**:
- 工作流编排(状态机管理)
- 多轮对话记忆(Checkpointer)

**向量数据库提供**:

- 知识库存储(ChromaDB/Pinecone)
- 相似度检索(向量搜索)

**LLM提供**:
- 自然语言理解和生成(OpenAI/Anthropic API)

本质上都是API调用和数据流转,将各组件串联即可构建完整系统。
