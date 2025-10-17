# 生产部署指南

> 一句话核心: 生产部署 = 可用性保障 + 安全防护 + 可维护性。

**文档版本**: v5.0
**适用时间**: 2025年10月

[TOC]

## 核心目标

- **可用性**: 服务稳定运行,快速响应,故障自愈
- **私密性**: 密钥安全,数据保护,访问控制
- **可维护性**: 日志完整,监控到位,问题可追溯

## 可用性保障

### 健康检查

云平台通过健康检查端点监控服务状态,应用需提供`/health`端点返回200表示服务运行,用于自动重启和负载均衡。

### 自动扩展与会话保持

**云平台自动扩展**:

- Azure App Service: 基于CPU/内存自动扩展实例
- AWS ECS: 基于CloudWatch指标扩展
- Google Cloud Run: 自动扩展到0,按请求计费

**会话保持(Session Stickiness)**:

Chainlit使用WebSocket长连接,多实例部署时必须启用会话保持,确保同一用户的所有请求路由到同一实例。

- Azure App Service: ARR Affinity(默认启用)
- AWS ALB: Sticky Sessions(基于Cookie)
- Google Cloud Run: 不支持多实例会话保持,需使用外部会话存储(Redis)或单实例部署

### 限流与防护

**云平台限流**:
- Azure App Service: IP限制规则
- AWS WAF: 速率限制规则
- Google Cloud Armor: DDoS防护和流量控制

## 私密性保障

### 密钥管理

**云密钥服务**:
- Azure Key Vault: Azure生态密钥管理
- AWS Secrets Manager: AWS生态密钥管理
- GCP Secret Manager: GCP生态密钥管理

**安全措施**:
- 使用云平台密钥服务,不在代码或环境变量中硬编码
- 密钥轮换: 定期更换API密钥
- 访问审计: 记录密钥访问日志

### 数据保护

**传输加密**:
- 云平台默认HTTPS(TLS 1.2+)
- Azure App Service/AWS ECS/Cloud Run自动处理证书

**存储加密**:
- 数据库加密: Azure Database/RDS/Cloud SQL透明数据加密
- 文件存储加密: S3 SSE、Azure Storage加密
- 备份自动加密

### 网络安全

**云平台安全组**:
- 只开放必要端口(80/443)
- 禁止直接访问数据库端口
- VPC/VNET隔离

**出站网络白名单**:

LLM应用可能需要访问外部服务,根据实际使用情况配置白名单:

- LLM API: api.openai.com, api.anthropic.com(可使用云平台托管版本,如Azure OpenAI, AWS Bedrock)
- Tiktoken文件: openaipublic.blob.core.windows.net(可提前下载缓存到容器镜像中)
- 监控服务: api.smith.langchain.com, api.helicone.ai(可选,不使用外部监控可关闭)
- 模型文件: huggingface.co(可选,使用云API则不需要)

**完全内网部署**: 使用云平台托管LLM服务(Azure OpenAI/AWS Bedrock/GCP Vertex AI) + 提前缓存tiktoken文件 + 禁用外部监控,可实现完全不依赖外部网络的部署。

## 可维护性保障

### 日志系统

**云平台日志服务**:
- Azure Monitor Logs: Azure生态日志收集和分析
- AWS CloudWatch Logs: AWS生态日志服务
- Google Cloud Logging: GCP生态日志服务

**应用日志应包含**:
- LLM调用: model、prompt_tokens、completion_tokens、cost(用于成本追踪)
- 错误详情: exception、stack_trace、request_id
- 关键业务事件: user_id、action、timestamp

### 分布式追踪

**云平台追踪服务**:

- Azure Application Insights: Azure生态分布式追踪
- AWS X-Ray: AWS生态请求追踪
- Google Cloud Trace: GCP生态追踪服务

**第三方追踪**:
- LangSmith: LangChain专用,LLM调用链路追踪
- Helicone: 通用LLM代理,支持多厂商

### 错误监控

**云平台告警**:
- Azure Monitor: 指标告警和日志告警
- AWS CloudWatch Alarms: 阈值告警
- Google Cloud Monitoring: 告警策略

**第三方错误追踪**:
- Sentry: 异常捕获、堆栈追踪、聚合告警

### 性能监控

**云平台监控**:
- Azure Monitor: CPU/内存/网络/请求指标
- AWS CloudWatch: 实例和应用指标
- Google Cloud Monitoring: 资源和服务监控

**关键指标**:
- 可用性
- P95响应时间
- 错误率
- LLM Token消耗和成本(通过日志聚合)

### 备份与恢复

**云数据库自动备份**:

- Azure Database/RDS/Cloud SQL: 自动每日备份,保留7-35天
- 时间点恢复(PITR): 恢复到任意时间点
- 定期测试恢复流程

**配置备份**:

- 使用基础设施即代码(Terraform/ARM/CloudFormation)
- Git管理所有配置

## 容器化部署

### Docker镜像

**多阶段构建**:
- builder阶段: 安装依赖、编译代码
- runtime阶段: 只包含必要文件
- 减小镜像体积(500MB → 150MB)

**安全措施**:
- 非root用户运行
- 只暴露必要端口
- 定期扫描漏洞

**健康检查**:
- HEALTHCHECK指令
- 用于容器自愈和负载均衡

### 本地开发 - Docker Compose

**服务编排**:
- app: Chainlit应用
- postgres: 聊天历史
- redis: 缓存
- chromadb: 向量数据库

**依赖管理**:
- depends_on配置启动顺序
- healthcheck确保依赖就绪

**密钥管理**:
- .env文件注入环境变量
- secrets机制(Compose 1.27+)

**资源限制**:
- deploy.resources限制CPU和内存
- 防止本地资源耗尽

### 云平台托管部署

**主流选择**:
- Azure App Service: Azure生态托管服务
- AWS ECS/Fargate: AWS生态容器服务
- Google Cloud Run: GCP无服务器容器
- Render/Railway/Fly.io: 个人项目和MVP快速部署


## CI/CD流程

**测试阶段**:
- ruff检查代码风格
- pyright类型检查
- pytest单元测试

**构建阶段**:
- Docker镜像构建
- 推送到镜像仓库(Docker Hub/ECR/ACR)

**部署阶段**:
- 蓝绿部署或滚动更新
- 健康检查通过
- 失败自动回滚

**缓存优化**:
- GitHub Actions cache加速构建
- Docker layer cache复用

## 部署检查清单

### 部署前
- [ ] 密钥迁移到环境变量或密钥服务
- [ ] 代码通过测试(单元、集成、E2E)
- [ ] 性能测试通过(负载、压力)
- [ ] 安全扫描通过(依赖漏洞、镜像扫描)
- [ ] 监控和告警已配置
- [ ] 文档已更新

### 部署时
- [ ] 使用蓝绿部署或滚动更新
- [ ] 数据库迁移已执行
- [ ] 健康检查正常
- [ ] 日志正常输出
- [ ] 监控指标正常
- [ ] 回滚方案已准备

### 部署后
- [ ] 核心功能测试通过
- [ ] 性能指标符合预期
- [ ] 错误率在正常范围
- [ ] 可用性达标
- [ ] 用户反馈收集

## 常见问题

**服务器规格**: 需由性能测试给出结论

**降低成本**: 通过日志分析Token使用,识别高消费用户和功能,在应用层优化

**突发流量**: 云平台自动扩展、云WAF限流保护

**数据库备份**: 云数据库自动备份,支持时间点恢复

## 总结

生产部署三大支柱:

1. **可用性**: 健康检查、负载均衡、自动扩展
2. **私密性**: 密钥管理、输入验证、访问控制、数据加密、网络安全
3. **可维护性**: 日志系统、分布式追踪、错误监控、性能监控、备份恢复

部署后持续收集监控数据和用户反馈,不断优化系统。
