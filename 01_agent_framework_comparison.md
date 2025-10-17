# Agent概述

> 一句话核心: 这些框架只是调用LLM API的工程化封装,所有智能来自LLM,框架只是if-else代码。

**文档版本**: v4.0
**适用时间**: 2025年10月

[TOC]

## 常见误解

- "智能体"、"自主决策"、"环境感知"都是营销词汇

- 实际是: while循环+LLM调用+if-else判断+工具函数调用

- 这些是工程权宜之计,存在成本高、不可控、效果不稳定问题

**LLM应用框架本质**: 封装API调用、管理会话、控制流程的代码库,不提供智能

## 为什么需要Agent框架

**模型能力不足**: 当前LLM无法学习、无法持续学习、黑盒运作

**外围补偿方案**:
- RAG补知识(检索外部文档)
- 记忆补学习(存储对话历史)
- 工具补能力(调用外部API)

**临时性质**: 随着模型能力提升(长上下文、推理增强),框架会逐步简化

## 使用场景概览

**问答系统**: 企业知识库问答、客服机器人、技术文档助手

**内容生成**: 文案写作、代码生成、报告自动化

**任务自动化**: 工作流编排、数据处理、多步骤推理

**分析决策**: 数据分析、趋势预测、方案推荐

## 编排工具演进

**第一代: Chains (2022.10)**:
- 结构化工作流,将多个步骤连接成链式调用
- 问题: 仅支持线性流程,无法处理分支和循环

**第二代: Agents (2022末)**:
- 动态决策和工具使用,支持ReAct模式
- 问题: 用户反馈"易上手但难定制和扩展",无法满足生产环境复杂需求

**第三代: LCEL (2023.Q3)**:
- LangChain Expression Language,声明式定义Runnable
- 优势: 运行时优化执行链路,支持流式输出
- 问题: 仍然是DAG框架,无法处理循环计算图

**第四代: LangGraph (2024.1)**:
- 低级别agent运行时,图状态机架构
- 解决问题: 支持循环、分支、多agent、streaming、checkpointing、human-in-the-loop
- 设计权衡: 优先生产就绪性而非易用性
- 使用场景: 复杂状态管理、分支、循环、多agent应用

**第五代: LangGraph 1.0 (2025.10)**:
- 正式版发布,生产案例: LinkedIn、Uber、Replit
- 配套工具: LangGraph Cloud、LangGraph Studio(可视化调试)

**启示**: 从易用到生产,每代解决前代的核心痛点,选择时根据复杂度匹配工具

## API接口演进冲击

**Completion API (2020.6-2024.1)**:
- 特征: 自由文本提示,续写补全模式
- 能力: 文本生成、代码补全、单次任务
- 局限: 无对话上下文概念,不支持角色区分(system/user/assistant)
- 废弃: GPT-3.5 Turbo和GPT-4不兼容,2024年1月4日强制迁移

**Chat Completions API (2023.3至今)**:
- 特征: 结构化消息数组,角色区分(system/user/assistant)
- 能力: 多轮对话、function calling、structured output
- 局限: 客户端管理对话状态,每次请求需发送完整历史,长对话Token消耗大
- 优势: 更好处理对话场景,成为行业标准接口

**Responses API (2025.3至今)**:
- 特征: 服务端管理对话状态,统一Chat Completions和Assistants API
- 能力: 内置工具(web search、code interpreter)、MCP集成、自动维护历史
- 优势: 解决客户端状态管理负担,降低长对话Token成本
- 权衡: 服务端状态增加供应商锁定,降低客户端控制力
- 现状: 新项目推荐使用,Chat Completions长期支持,Assistants API 2026年上半年废弃

**关键教训**: API范式变化导致外围工具库需要重写适配,选型时考虑供应商锁定风险

## 各框架介绍

### Chainlit
- **是什么**: Python后端Web聊天框架 + 会话管理 + LangChain集成层
- **能做什么**: 提供聊天界面、处理Socket.IO连接、存储会话历史、用户认证
- **不能做什么**: 不理解对话、不生成回答、不检索知识(需要LLM和其他组件)
- **语言支持**: 仅Python后端,提供React客户端库(@chainlit/react-client)用于自定义集成
- **局限**: UI定制能力有限,会话状态仅存内存,不适合高并发生产环境

### Dify
- **是什么**: 完整的LLMOps平台,提供可视化工作流编排和部署
- **能做什么**: 可视化提示词IDE、工作流编排、应用发布、日志监控、API管理
- **不能做什么**: 不提供底层LLM能力,依赖外部LLM API
- **局限**: 完整功能需要自托管,云服务版本有限制

### n8n
- **是什么**: 工作流自动化平台,集成LLM节点
- **能做什么**: 可视化编排工作流、集成数百种服务(Slack/GitHub/数据库等)、支持LLM节点调用
- **不能做什么**: 不专注于LLM应用,LLM只是众多节点之一
- **语言支持**: Node.js/TypeScript
- **局限**: LLM功能不如专用框架丰富

### LangFlow
- **是什么**: 可视化流程编辑器,拖拽组装LangChain组件
- **能做什么**: 图形化构建LLM调用流程,导出代码或API
- **不能做什么**: 不能表达复杂业务逻辑,不能替代编程
- **局限**: 性能低于纯代码,版本管理困难

### AutoGen
- **是什么**: 多LLM实例轮流调用的编排框架
- **能做什么**: 创建多个LLM实例(称为Agent),控制调用顺序,支持人类中断
- **不能做什么**: 不保证对话收敛,不控制Token成本
- **局限**: Token消耗大(多实例轮流调用),稳定性难保证,无UI

### CrewAI
- **是什么**: 任务流程编排框架,强调角色定义
- **能做什么**: 定义LLM角色和任务,提供Sequential/Hierarchical流程模式
- **不能做什么**: 不提供UI,调试监控能力弱
- **局限**: 生态较新,社区支持有限

### Semantic Kernel
- **是什么**: 微软的LLM编排框架,支持多语言
- **能做什么**: 插件系统封装工具,自动生成执行步骤,深度集成Azure
- **不能做什么**: 不简化复杂性(概念多学习曲线陡)
- **局限**: Python版本功能少于C#版本,更适合企业非个人

## 参考文档

1. [LangChain官方文档](https://python.langchain.com/)
2. [LangGraph官方文档](https://langchain-ai.github.io/langgraph/)
3. [OpenAI Platform文档](https://platform.openai.com/docs/)
4. [Chainlit官方文档](https://docs.chainlit.io/)
5. [Dify官方文档](https://docs.dify.ai/)
6. [n8n官方文档](https://docs.n8n.io/)
7. [Building LangGraph: Designing an Agent Runtime from first principles](https://blog.langchain.com/building-langgraph/)
8. [OpenAI Responses vs Chat Completions Guide](https://platform.openai.com/docs/guides/responses-vs-chat-completions)
