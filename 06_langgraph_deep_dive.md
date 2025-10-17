# LangGraph深入理解

> 一句话核心: LangGraph是状态流转的语法糖,理解手动实现才能理解它的价值。

**文档版本**: v1.0
**适用时间**: 2025年10月

[TOC]

## 手动实现版本

流水线模型: 一份数据(State)在流水线上依次被不同工人(处理函数)加工。

```python
from typing import TypedDict

# 1. 定义状态(流水线上的工件)
class State(TypedDict):
    raw_data: str
    processed_data: str
    analysis_result: dict
    step_count: int

# 2. 定义处理函数(流水线上的工人,可以用class+继承保证接口一致,这里简化)
async def worker_a(state: State) -> None:
    # 工人A: 清洗数据
    state["processed_data"] = clean_data(state["raw_data"])
    state["step_count"] += 1

async def worker_b(state: State) -> None:
    # 工人B: 分析数据
    state["analysis_result"] = analyze(state["processed_data"])
    state["step_count"] += 1

# 3. for循环模拟线性流水线
async def run_pipeline(state: State) -> State:
    workers = [worker_a, worker_b]

    for worker in workers:
        await worker(state)

    return state
```

### 问题1: 条件分支需要硬编码

```python
async def run_workflow_with_condition(state: State) -> State:
    await retrieve_processor(state)

    # 硬编码if-else
    if len(state["retrieved_docs"]) > 0:
        await generate_processor(state)
    else:
        await fallback_processor(state)

    return state
```

### 问题2: 循环需要硬编码

```python
async def run_workflow_with_loop(state: State) -> State:
    # 想实现: 检索 → 生成 → 评估 → (不满意则循环)
    max_iterations = 3
    for i in range(max_iterations):
        await retrieve_processor(state)
        await generate_processor(state)

        # 硬编码判断逻辑
        if evaluate_quality(state) > 0.8:
            break

    return state
```

### 问题3: 容易不小心覆盖数据

```python
async def bad_processor(state: State) -> None:
    # 不小心覆盖了整个messages列表
    state["messages"] = [AIMessage(content="新回复")]  # 丢失了历史消息!

    # 正确做法: 追加
    state["messages"].append(AIMessage(content="新回复"))
```

### 问题4: 多轮对话需要手动管理历史

```python
# 需要手动维护每个用户的状态
conversation_history = {}

async def chat(user_id: str, message: str):
    if user_id not in conversation_history:
        conversation_history[user_id] = State()

    state = conversation_history[user_id]
    state.messages.append(HumanMessage(content=message))

    await run_workflow(state)
    conversation_history[user_id] = state  # 手动保存

    return state
```

## LangGraph做了什么?

LangGraph把上面的模式抽象成语法糖。

### 核心API

```python
from langgraph.graph import StateGraph, MessagesState, END

# 1. 创建图,指定State类型
workflow = StateGraph(MessagesState)

# 2. 添加节点(名字 + 处理函数)
workflow.add_node("retrieve", retrieve_node)
workflow.add_node("generate", generate_node)

# 3. 设置入口
workflow.set_entry_point("retrieve")

# 4. 添加边(定义执行顺序)
workflow.add_edge("retrieve", "generate")
workflow.add_edge("generate", END)

# 5. 编译
app = workflow.compile()
```

### 条件分支

```python
# 定义判断函数
def decide_next(state: MessagesState) -> str:
    if condition:
        return "path_a"
    return "path_b"

# 添加条件边
workflow.add_conditional_edges(
    "retrieve",     # 从哪个节点
    decide_next,    # 判断函数
    {
        "path_a": "generate",   # 返回值 → 目标节点
        "path_b": "fallback"
    }
)
```

**说明**: 条件边可以指向任意节点,包括前面的节点(形成循环)

### LangGraph语法糖价值

```python
# LangGraph内部做的事情(简化版)
current_state = initial_state
for node in execution_order:  # 按图结构遍历
    partial_update = await node(current_state)  # 节点返回部分字段
    current_state = smart_merge(current_state, partial_update)  # 智能合并
return current_state
```

1. **声明式流程** - 图结构替代硬编码if-else/for
2. **部分更新+智能合并** - 节点返回部分字段,自动合并(messages追加不覆盖)
3. **条件分支** - `add_conditional_edges`动态选择下一个节点(可指向前面节点实现循环)

## State与Graph的共生关系

State定义决定了Graph能做什么:

```python
from typing import TypedDict
from langgraph.graph import StateGraph

class MyState(TypedDict):
    messages: list
    user_info: dict
    step_count: int

workflow = StateGraph(MyState)
```

**规则**:
- Graph的State类型在创建时固定
- 节点输入参数类型必须是State
- 节点返回值必须是State的子集(部分字段)
- 无法在运行时改变State结构

## 节点函数的定义规则

### 输入参数

节点函数**必须**接收State作为唯一参数:

```python
# 正确
async def my_node(state: MyState) -> dict:
    messages = state["messages"]
    return {"step_count": 1}

# 错误 - 不能有额外参数
async def bad_node(state: MyState, extra_param: str) -> dict:
    # LangGraph无法调用
    pass
```

### 输出参数

节点返回值是**部分State**(字典):

```python
async def retrieve_node(state: MyState) -> dict:
    query = state["messages"][-1].content
    docs = search(query)

    # 只返回要更新的字段
    return {
        "retrieved_docs": docs,
        "step_count": state["step_count"] + 1
    }
    # 不需要返回完整State
```

**返回规则**:
- 返回dict,key必须是State中定义的字段
- 可以只返回部分字段,其他字段保持不变
- 不能返回State中没有的字段

## 状态合并机制

LangGraph的默认合并策略:

```python
# 伪代码
def merge(current_state, node_output):
    for key, value in node_output.items():
        current_state[key] = value  # 直接覆盖
    return current_state
```

**特殊类型的合并**:

对于`list`类型,LangGraph提供`add_messages`:

```python
from langgraph.graph import MessagesState

# MessagesState已内置合并逻辑
workflow = StateGraph(MessagesState)

# messages字段自动追加,不是覆盖
async def chat_node(state: MessagesState):
    new_msg = AIMessage(content="回复")
    return {"messages": [new_msg]}  # 会追加到已有messages
```

**自定义合并**:

```python
from langgraph.graph import StateGraph
from typing import Annotated
from operator import add

class CustomState(TypedDict):
    messages: Annotated[list, add]  # 使用add操作符合并列表
    count: int  # 默认覆盖

workflow = StateGraph(CustomState)
```

## MessagesState深入

MessagesState是最常用的State:

```python
# LangGraph内置定义
class MessagesState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]

# add_messages的特殊逻辑:
# 1. 如果新消息有id且与已有消息id相同 → 替换
# 2. 否则 → 追加
```

**实际应用**:

```python
async def retrieve_node(state: MessagesState):
    user_msg = state["messages"][-1]

    # 通过相同id实现替换(而非追加)
    enhanced_msg = HumanMessage(
        content=f"参考文档: {docs}\n\n{user_msg.content}",
        id=user_msg.id  # 关键: 使用原消息id
    )
    return {"messages": [enhanced_msg]}
```

## 实际工作流示例

### CSV数据分析工作流

```mermaid
graph LR
    Start([用户上传CSV]):::startNode --> Analyze[分析节点<br/>分析数据特征<br/>推荐可视化类型]:::processNode
    Analyze --> Generate[代码生成节点<br/>生成Python绘图代码]:::processNode
    Generate --> Execute[执行节点<br/>运行代码生成图表]:::processNode
    Execute --> Check{检查节点<br/>代码执行成功?}:::decisionNode
    Check -->|成功| Result([返回图表]):::endNode
    Check -->|失败| Generate

    classDef startNode fill:#e1f5e1,stroke:#4caf50,stroke-width:2px
    classDef processNode fill:#e3f2fd,stroke:#2196f3,stroke-width:2px
    classDef decisionNode fill:#fff3e0,stroke:#ff9800,stroke-width:2px
    classDef endNode fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px
```

## 附加功能: Checkpointer和流式输出

LangGraph开发组将两个独立的功能集成到了框架中,虽然与图编排的核心逻辑无关,但确实有用。

### Checkpointer(状态持久化)

Checkpointer在每个节点执行后保存State:

```python
from langgraph.checkpoint.memory import InMemorySaver

checkpointer = InMemorySaver()
app = workflow.compile(checkpointer=checkpointer)

# 多轮对话
config = {"configurable": {"thread_id": "user-123"}}
result = await app.ainvoke(input1, config)
result = await app.ainvoke(input2, config)  # 自动恢复历史

# 时光机: 查看历史状态
state_history = app.get_state_history(config)
for state in state_history:
    print(state.values)  # 每个节点执行后的快照
```

**用途**:
1. 多轮对话(通过thread_id自动恢复历史)
2. 断点续传(节点失败后重试)
3. 调试(回放执行过程)

**注意**: Checkpointer与图编排逻辑无关,是额外的持久化层。

### 流式输出

LangGraph支持三种流式模式:

```python
# 模式1: values - 每个节点完成后返回完整State
async for state in app.astream(input, stream_mode="values"):
    print(state)

# 模式2: updates - 每个节点返回的增量更新
async for update in app.astream(input, stream_mode="updates"):
    print(update)

# 模式3: messages - AI消息的token级流式
async for msg, metadata in app.astream(input, stream_mode="messages"):
    if isinstance(msg, AIMessageChunk):
        print(msg.content, end="", flush=True)
```

**用途**: 实时展示执行进度,提升用户体验。


## 总结

LangGraph核心机制:
1. **语法糖本质**: 自动化的状态管理循环(State + for循环)
2. **State与Graph共生**: State结构决定Graph能力
3. **节点规则**: 输入State,返回部分State字典
4. **状态合并**: 默认覆盖,特殊类型(list)可配置追加
5. **条件路由**: `add_conditional_edges`优雅处理分支和循环

Checkpointer和流式输出是附加功能,与图编排核心逻辑无关,但对实际应用有帮助。

理解这些机制后,LangGraph不再神秘,只是一个优雅的状态流转框架。
