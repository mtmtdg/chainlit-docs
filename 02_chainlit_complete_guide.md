# Chainlit使用指南

> 一句话核心: Chainlit = Web聊天UI + 会话管理,处理工程问题,不处理智能。

**文档版本**: v4.0
**适用时间**: 2025年10月
**框架版本**: Chainlit 1.3+, LangChain 0.3+, LangGraph 1.0+

[TOC]

## 历史与组织关系

### 开发组织

**LangChain (LangChain AI公司)**:

- 创建者: Harrison Chase (2022年10月)
- 公司: LangChain AI (2023年4月成立)
- 产品线: LangChain、LangGraph、LangSmith、LangGraph Cloud

**Chainlit (Literal AI公司)**:
- 创建者: Dan Constantini & Willy Douhard (2023年)
- 公司: Literal AI (2023年成立,总部巴黎)
- 产品线: Chainlit(开源UI框架)、Literal AI(LLM可观测平台)
- 现状: 2025年5月原团队退出,转为社区维护(@Chainlit/chainlit-maintainers)

**关系**: 完全独立的组织,Chainlit通过集成层支持LangChain/LangGraph

### Chainlit架构

```mermaid
flowchart LR
    UI[Chainlit前端<br/>内置UI基于chainlit/react-client] <-->|Socket.IO| Server

    Server[Chainlit Server<br/>FastAPI + Socket.IO<br/>cl.on_message等装饰器]

    Server -->|调用| LC[LangChain]
    Server -->|调用| LG[LangGraph]

    LC -->|API调用| LLM[LLM<br/>OpenAI/Anthropic]
    LG -->|API调用| LLM

    LC -.->|检索| VectorDB[(向量数据库)]
    Server -.->|cl.data_layer<br/>可选| DB[(关系/NoSQL数据库)]
    Server -.->|文件存储<br/>可选| Storage[(对象存储)]

    style UI fill:#E3F2FD
    style Server fill:#87CEEB
    style LC fill:#98FB98
    style LG fill:#98FB98
    style LLM fill:#FFD700
    style VectorDB fill:#DDA0DD
    style DB fill:#DDA0DD
    style Storage fill:#DDA0DD
```

### 各组件定位

- **LangChain**: 编排框架(封装LLM API、chains/agents、集成向量DB/工具/Memory)

- **LangGraph**: 状态机框架(图结构控制流、生产场景精细控制、2025.10发布1.0)

- **Chainlit后端**: Python服务器(FastAPI + python-socketio,Socket.IO连接、会话管理、路由、业务逻辑调用)

- **Chainlit前端**: 内置React UI(开箱即用聊天界面)

- **@chainlit/react-client**: React客户端库(自建前端时使用,Chainlit作为后端API)

## Chainlit核心概念

- **user_id**: 用户唯一标识,通过认证系统设置
- **thread_id**: 持久化线程标识(数据库级别),恢复历史对话
- **session_id**: 临时会话标识(浏览器级别),通常用于维护websocket连接
- **Socket.IO**: 实时双向通信
- **生命周期装饰器**: @cl.on_chat_start、@cl.on_message、@cl.on_chat_end等
- **Message**: cl.Message发送消息,stream_token()流式显示
- **Element**: cl.Text、cl.Image、cl.File、cl.Audio、cl.Video、cl.Pdf
- **Step**: cl.Step展示中间步骤(工具调用、检索过程)
- **Action**: cl.Action创建按钮,@cl.action_callback处理点击
- **Command**: 斜杠命令,快捷触发预定义操作

## 认证系统

- 密码认证: `@cl.password_auth_callback`
- OAuth: `@cl.oauth_callback`(支持AWS Cognito等)

## 生命周期流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as Chainlit
    participant L as LLM

    U->>C: 打开聊天页面
    activate C
    C->>C: 触发 @on_chat_start
    Note over C: 初始化session<br/>创建Memory
    C->>U: 显示欢迎消息
    deactivate C

    U->>C: 发送消息
    activate C
    C->>C: 触发 @on_message
    C->>L: 调用LLM API
    activate L
    L-->>C: 流式返回Token
    C-->>U: 实时显示
    deactivate L
    deactivate C

    U->>C: 关闭页面
    C->>C: 触发 @on_chat_end
    Note over C: 清理资源
```

## 数据持久化

Chainlit官方文档列出三种开源data layer方案:

### 方案1: Official Data Layer
- 使用PostgreSQL + asyncpg
- 配置: 设置`.env`文件中的`DATABASE_URL`环境变量
- 官方推荐的默认选项

### 方案2: SQLAlchemy Data Layer
- 社区实现,通过SQLAlchemy支持多种数据库
- 需导入并配置连接信息
- 灵活性较高

### 方案3: DynamoDB Data Layer
- 社区实现,使用Amazon DynamoDB作为后端
- 适合AWS生态集成

### 方案4: Custom Data Layer
- 实现自定义data layer接口
- 需按照参考文档实现特定方法
- 支持任意存储后端

## 与LangChain/LangGraph集成

Chainlit通过`msg.stream_token()`支持将LangChain/LangGraph的流式响应逐字发送到前端。

## 文件上传处理

### 上传流程

Chainlit文件上传分为三个阶段:

1. **HTTP上传到临时目录**: 前端通过`POST /project/file`上传文件,后端保存到`{APP_ROOT}/.files/{session_id}/{file_id}`临时目录,返回file_id
2. **消息处理时创建Element**: 用户发送消息时,通过`message.elements`访问上传的文件引用,Chainlit创建Element对象并发送到前端
3. **异步上传到Storage Provider**: 使用`asyncio.create_task()`异步上传文件到配置的Storage Provider(如S3/Azure Blob),前端不等待此步骤完成

### 关键特性

- **临时URL**: 前端始终使用临时URL(`/project/file/{chainlitKey}`),即使异步上传完成也不会更新
- **异步上传**: 上传到Storage Provider是后台任务,不阻塞消息发送
- **需配置data_layer**: 文件持久化依赖data_layer中的storage_provider配置
- **会话结束清理**: 服务重启或会话结束时,临时目录被清理

### UI组件

**步骤追踪**: `cl.Step`显示中间步骤,用于展示RAG检索过程。

**按钮交互**: `cl.Action`创建按钮,`@cl.action_callback`处理点击。

## 配置文件

`.chainlit/config.toml`: 设置项目名称、会话超时、UI主题等。

局限: UI定制能力有限,复杂需求需要修改React源码。

## Chainlit的生产局限性

- **会话状态管理**: 会话仅存内存,无外部存储支持,多实例部署需sticky session
- **文件上传架构**: 服务器代理模式,大文件上传占用后端带宽和内存
- **Python生态并发性能**: GIL限制多核利用率,CPU密集型任务无法并行,AsyncIO生态库可能阻塞事件循环
- **监控与成本控制**: 无内置日志、性能指标、Token追踪,需自行集成
- **适用场景**: 适合原型验证、小规模工具(日活<1000),不适合高并发生产环境、需水平扩展

## 总结

Chainlit简化Web开发,处理UI和会话等工程问题,但不提供智能。所有理解、生成、检索需要集成LLM和其他组件。选择Chainlit因为它省去前端开发,不是因为它"智能"。

## 参考文档

1. [Chainlit官方文档](https://docs.chainlit.io/get-started/overview)
