# AI Agent工程化实践与冷思考

## 引言
1. 2022年11月末ChatGPT发布,2023年3月API开放后,开始有人尝试做智能客服、知识库问答
2. 核心是LLM(Large Language Model大语言模型),GPT是Generative Pre-trained Transformer(生成式预训练转换器)的简称,其中注意力机制(Attention Mechanism)是突破性创新,让模型理解上下文关系
3. 各种大模型每天跑分竞争,但都不便宜
4. 除了价格贵,LLM还有其他缺陷: 幻觉(生成不存在的事实)、无法持续学习、黑盒、只有大脑没有四肢(无法主动获取信息或执行操作)
5. 于是有了Agent,可以赋予四肢: 调用数据库、搜索引擎、API、执行代码等工具
6. 可惜Agent本身没有智能,本质就是编排API调用,难点在于如何设计调用逻辑
7. 说到API,就有3种演进: Completion → Chat Completions(2023) → Responses API(2025.3),每次API范式更新都伴随外围工具的消亡或重写,可能Agent只是过渡方案,仅为弥补LLM能力不足(无法真正规划与执行)
8. 也有另一种可能: LLM能力触及天花板(推理能力、幻觉问题难突破),同时Agent正好补全"四肢",厂商不再仅提供LLM API,改为提供各种垂直Agent,用户拉各种专业Agent到聊天室互相沟通协作,形成智囊团(Multi-agent System)
9. 说到做一个Agent,要处理的东西很多: 前端UI、数据抽象层、后端Session管理、基础设施(向量数据库/对象存储/日志监控),以及最重要的Agent交互逻辑设计(Graph/Workflow)
10. 引言完,开始正文

## 当人们谈论Agent时(对应01_agent_mindmap文档)
1. Agent使用场景: 智能客服、代码助手(Claude Code/Cursor)、内容生成、数据分析
2. 能做Agent的软件很多: Dify/n8n/LangFlow完整平台,Chainlit/Streamlit做UI,LangGraph/LangChain做编排
3. 做Agent要考虑: Prompt工程、RAG检索、记忆机制、Code Sandbox、性能优化、成本控制、安全合规
4. 个人对未来的猜想: 悲观是模型能力提升后Agent消失,中性是厂商成熟产品压缩中间层,乐观是Multi-agent生态成熟但需突破性交互设计

## 主角登场

### Chainlit介绍(对应02文档)
1. 做了前端(React)、数据抽象(@cl.Message/@cl.Action)、Session管理(内存/数据库)
2. 比如提供了核心API: @cl.on_chat_start会话初始化、@cl.on_message消息处理、cl.Message发送
3. 没做周边工具集成(RAG/向量库自己实现)、编排能力(需配LangGraph)
4. 致命问题: Python异步性能差、WebSocket不稳定、10并发就崩溃、生产环境不可靠

### LangGraph背景(对应03文档)
1. 为什么需要编排: 多轮对话要记忆、RAG要检索、复杂任务要多步骤规划(ReAct模式: Reasoning,Acting,Observation) (个人感觉像PDCA: Plan,Do,Check,Act)
2. RAG通常做法: 离线(文档 → 分块 → 向量化 → 存储),在线(问题向量化 → 检索Top-K → 重排序 → 组装Prompt → LLM生成)
3. 编排工具演进: LangChain链式调用 → LangGraph图状态机,针对生产场景重新设计

### LangGraph也没什么神奇的(对应06文档)
1. 核心: 定义State(共享状态对象)、Node(处理函数)、Edge(节点连接,支持条件边)、编译Graph(有向图支持循环)
2. 本质就是if-else + 状态机,好处是可以循环、状态持久化(Checkpoint)

### 项目开始前的铺垫(对应04文档,05文档)
1. Prompt工程: 结构化设计(角色+任务+上下文+示例+约束+格式)、Few-shot、思维链(CoT)、迭代优化
2. 性能问题: Chainlit并发差(Python asyncio问题)、LangGraph抽象开销大、实测10并发崩溃延迟飙升
3. 成本控制: 模型选择(GPT-4 vs 3.5价格10倍差)、Prompt长度优化、缓存策略(Redis精确匹配/语义缓存)
4. 生产级考虑: 日志监控(LangSmith/Helicone)、错误处理(重试/降级)、安全审计(PII检测/内容过滤)
5. 提议重写Chainlit后端: Python异步混乱、设计不够,考虑langgraph生态,可以暂时改用js重写,或者使用go等,将chainlit/langgraph一并重写

## 实战教程(对应07文档)

## 结束和声明
1. 建议体验n8n/Dify低代码平台,常见模式可视化,加速理解工作流
2. 不看好LangGraph: 没有技术含量的工程产品,本质就是if-else包装,目前研究方向不认可这个路线
3. 甚至不看好整个Agent发展: 模型见顶(提升有限、幻觉未解决、推理提升慢)、厂商抢工程化(Responses API内置状态管理、Claude Code理解更深、中间层被压缩)
4. 2-3年窗口期: 短期有机会(企业内部、垂直领域),长期红利期短,差异化在业务理解 > 纯技术
5. 个人观点仅供参考,本次侧重周边内容,但真正难点在Graph设计和测试
