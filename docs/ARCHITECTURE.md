版本：v2.0 | 更新日期：2026-08-05
文档状态：正式版
参考架构：Spring AI Alibaba DataAgent
一、总体架构图

1.1 架构分层说明
层级	组件	说明
客户端层	Web UI / REST Client / MCP Client	用户交互入口，支持 Web 界面、API 调用和 MCP 协议接入
接入层	REST API / SSE Stream	同步接口与流式推送，支持多轮对话的实时反馈
核心编排层	GraphController / GraphServiceImpl / StateGraph	基于 Spring AI Alibaba StateGraph 的工作流引擎，负责 Agent 任务编排与状态管理
能力层	LlmService / VectorStoreService / McpServerService	大模型调用、向量检索、MCP 工具服务等核心能力
可观测层	Grafana + Prometheus	全链路追踪、Token/成本监控、性能指标采集
数据层	MySQL / Milvus / Redis	业务数据、向量知识库、会话缓存与记忆
二、运行时主流程

2.1 流程节点说明
节点	功能	输入	输出
IntentRecognitionNode	识别用户查询意图（查询/分析/对比）	用户问题	意图标签 + 关键实体
EvidenceRecallNode	⭐ 代码实现：从向量库召回相关表/字段证据	意图 + 实体	候选表/字段列表
QueryEnhanceNode	📝 设计覆盖：查询改写、同义词扩展、缩写映射	原始问题	增强后查询
SchemaRecallNode	⭐ 代码实现：基于增强查询召回精确表结构	增强查询	精确表结构
PlannerNode	任务规划与步骤拆解	检索结果	执行计划
SqlGenerateNode	调用 DeepSeek 生成 SQL	表结构 + 用户问题	SQL 语句
SemanticConsistencyNode	调用 Qwen-Turbo 校验 SQL 语义与安全性	SQL 语句	校验结果
SqlExecuteNode	执行 SQL 查询（含熔断检查）	SQL 语句	查询结果
ReportGeneratorNode	生成分析报告	查询结果	Markdown/HTML 报告
图例说明：⭐ 表示代码实现；📝 表示设计覆盖（不写完整代码，面试中以设计文档和伪代码呈现）
三、关键能力说明
3.1 人类反馈机制（HITL）
说明要点
● 入口：运行时请求参数 humanFeedback=true
● 数据字段：human_review_enabled 以运行时请求参数为准
● 图编排：PlannerNode 检测到需要人工审核时，转入 HumanFeedbackNode
● 暂停与恢复：使用 interruptBefore(HUMAN_FEEDBACK_NODE)，无反馈时进入"等待"状态，反馈到达后通过 threadId 继续执行
● 反馈结果：批准 → 继续执行；拒绝 → 回到 PlannerNode 重新规划
实现状态
能力	状态	说明
连续失败 3 次触发 webhook 告警	✅ 代码实现	简化版 HITL
流程内嵌暂停-等待-恢复	📝 设计覆盖	完整状态机设计
架构图

时序图

3.2 Prompt 配置与自动优化
说明要点
● 配置入口：/api/prompt-config/*
● Prompt 类型：sql-generator、validator、report-generator
● 自动优化方式：通过版本迭代记录量化指标（V1→V4）
Prompt 迭代记录
版本	策略	单表准确率	多表 JOIN 准确率
V1	基础 Few-Shot	62%	45%
V2	引入 CoT 思维链	71%	53%
V3	加入表结构检索 + 动态 Few-Shot	78%	61%
V4	增加自反思 + 结果校验	84%	69%
3.3 RAG 检索增强
说明要点
● 查询重写：EvidenceRecallNode 对用户问题进行语义改写
● 召回通道：AgentVectorStoreService 执行向量检索 + 关键词检索（混合检索）
● 文档类型：表结构元数据（表名、字段名、字段类型、字段注释）
● 关键配置：enable-hybrid-search、topK、相似度阈值
RAG 五节点流水线（设计覆盖）
节点	功能	实现状态
① IntentRecognitionNode	识别用户查询意图	📝 设计覆盖
② EvidenceRecallNode	从向量库召回相关表/字段证据	✅ 代码实现
③ QueryEnhanceNode	查询改写、同义词扩展	📝 设计覆盖
④ SchemaRecallNode	基于增强查询召回精确表结构	✅ 代码实现
⑤ TableRelationNode	召回表之间的外键关系	📝 设计覆盖
架构图

踩坑记录
踩坑点	现象	解决方案
Milvus 2.3 gRPC 版本冲突	Spring AI MCP 调用时报错	降级 Milvus 到 2.2
大表全量 embedding OOM	600 万行数据导致堆内存溢出	分批处理：每次 1000 条
3.4 报告生成
说明要点
● 报告节点：ReportGeneratorNode 读取 SQL 执行结果
● 输出格式：Markdown/HTML 表格 + 文字分析
● 流式输出：通过 SSE 实时推送报告内容
架构图

3.5 流式输出与多轮对话
说明要点
● 流式输出：GraphController SSE + GraphServiceImpl 流式处理
● 文本标记：在流中标记 SQL/表格/文字，前端按类型渲染
● 多轮对话：MultiTurnContextManager 记录"用户问题 + 上下文"，注入后续请求
● 短期记忆：Redis 存储会话上下文，支持 20 轮对话
架构图

3.6 MCP 与多模型调度
说明要点
● MCP：McpServerService 提供数据源查询工具，使用 Spring AI MCP Starter
● 多模型调度：ModelRegistry 管理当前激活模型
● 成本分层：SQL 生成使用 DeepSeek（低成本），校验使用 Qwen-Turbo（高准确率）
● 已内置工具：query_mysql、search_metadata
成本对比
模型	用途	成本	准确率
DeepSeek-V3	SQL 生成	低	84%（单表）
Qwen-Turbo	SQL 校验	中	69%（多表 JOIN）
混合调度	分层使用	比全用大模型省 30%+	—
架构图

3.7 可观测性（Harness 层）
说明要点
● 链路追踪：每次调用的完整轨迹（用户输入 → 意图识别 → SQL 生成 → 执行 → 输出）
● Token/成本监控：按用户维度聚合 Token 消耗和成本
● 质量评测：基于 20 个测试用例自动计算准确率
● Bad Case 归因（设计覆盖）：失败分类（检索失败 / 模型理解错 / 权限不足 / 超时）
监控指标
Metric 名称	类型	说明
agent_query_total	Counter	查询总数
agent_query_duration_seconds	Histogram	查询延迟（P50/P99）
agent_token_consumed_total	Counter	Token 消耗
agent_cost_total	Counter	成本总计
agent_sql_accuracy_rate	Gauge	SQL 准确率
3.8 API Key 与权限管理
说明要点
● 管理端：AgentController 支持 API Key 的生成与管理
● 调用方式：请求头 X-API-Key 传递
● 权限校验：MCP Server 层做简单用户身份校验（简化版实现）
● 行级权限（设计覆盖）：通过 DataScope 拦截器注入行级权限
架构图


四、代码实现 vs 设计覆盖 总览
能力模块	代码实现	设计覆盖	面试话术要点
RAG 混合检索	✅ EvidenceRecall + SchemaRecall	📝 五节点完整流水线	"核心检索已实现，五节点设计可扩展"
NL2SQL + Tool Calling	✅	—	"基于 Spring AI 2.0 Tool Calling 实现"
查询熔断（EXPLAIN）	✅	—	"基于 EXPLAIN 预估扫描行数，超阈值自动拦截"
Multi-Agent（Supervisor + 2 Workers）	✅	—	"Supervisor-Workers 模式，状态机管理"
MCP 协议集成	✅	—	"数据源封装为 MCP Server，支持动态注册"
成本分层调度	✅	📝 热切换配置	"DeepSeek + Qwen 分层，比全用大模型省 30%+"
可观测性（Grafana）	✅	—	"全链路追踪 + Token/成本监控"
短期记忆（Redis）	✅	—	"支持 20 轮多轮对话"
HITL	✅ 简化版（webhook）	📝 完整状态机	"简化版已实现，完整状态机已设计"
Python 执行引擎	❌	📝 完整设计	"MVP 阶段 SQL 覆盖 80% 场景，Python 引擎已设计"
权限管理	✅ 简化版	📝 行级权限	"简化版已实现，行级权限已设计"
五、技术选型与版本依据
层级	技术	版本	选型理由
框架	Spring AI	2.0.0 GA	2026.6.12 发布，Tool Calling 一等公民，MCP 原生集成
底座	Spring Boot	4.1.0+	Spring AI 2.0 最低要求
Java	Java 21	—	LTS，虚拟线程支持
Agent 框架	Spring AI Alibaba	1.0 GA	2026.5.13 发布，StateGraph 工作流引擎
向量数据库	Milvus	2.2.x	2.3 有 gRPC 版本冲突，踩坑后降级
关系数据库	MySQL	8.0	TPC-H 数据集存储
缓存/记忆	Redis	7.0	短期记忆 + 会话状态
可观测性	Micrometer + Prometheus + Grafana	—	Spring Boot 原生集成
MCP	spring-ai-starter-mcp-server-webmvc	2.0 GA	官方 Starter，SSE 模式
部署	Docker Compose	—	一键启动全部服务
大模型	DeepSeek-V3 + Qwen-Turbo	—	成本分层：DeepSeek 生成，Qwen 校验
六、踩坑三件套
面试官不关心你看了什么教程，只关心你踩过什么坑。
序号	踩坑点	现象	排查过程	解决方案
1	Milvus 2.3 gRPC 版本冲突	Spring AI MCP 调用时报错 io.grpc.netty.shaded.io.netty.handler.ssl.SslContext	对比两个模块的 gRPC 依赖版本，发现不兼容	降级 Milvus 到 2.2，exclude grpc-netty-shaded
2	大表全量 embedding OOM	TPC-H lineitem 600 万行，直接全量处理导致堆内存溢出	JVM 堆转储分析，发现向量化一次性加载所有数据	分批处理：每次 1000 条，分批提交
3	子 Agent 异常被主管吞掉	SQL Agent 抛异常后，主管 Agent 无感知，任务卡在 RUNNING 状态	排查发现并行调用用 CompletableFuture.allOf() 未处理异常分支	改用 CompletableFuture.exceptionally() 捕获
七、面试应对策略
7.1 核心话术
质疑	应对话术
"项目是不是照着阿里 DataAgent 抄的？"	"架构参考了 DataAgent，但我做了三个增强：①成本分层——DeepSeek 生成 SQL、Qwen 校验，成本降 30%+；②查询熔断——基于 EXPLAIN 预估扫描行数，超阈值自动拦截；③Harness 层——全链路可观测和 Bad Case 归因。"
"为什么用 Java 做 Agent，而不是 Python？"	"7 年 Java 经验是杠杆。Spring AI 2.0 在 2026 年已经成熟——Tool Calling 一等公民、MCP 原生集成——足够独立支撑生产级项目。"
"你和科班 AI 工程师比，优势在哪？"	"科班 AI 工程师懂模型，我懂系统。Agent 的核心瓶颈是让它在生产环境稳定、可观测、可治理。我 7 年高并发经验做这件事是直接平移的。"
7.2 追问链推演
追问	回答要点
"你的 RAG 检索是怎么做的？"	"核心 EvidenceRecall + SchemaRecall 混合检索 + Rerank，设计覆盖五节点流水线。"
"为什么没做 Python 执行引擎？"	"MVP 阶段 SQL 覆盖 80% 场景，设计覆盖 Python 引擎方案。"
"HITL 你做了吗？"	"简化版 webhook 告警已实现，完整状态机已设计。"
八、相关文档
● PRD 文档 - 产品需求文档
● 接口文档 - API 与 MCP 接口文档
● 快速开始 - 安装与配置指南
● Spring AI 2.0 GA 公告 - 框架版本依据
● Spring AI Alibaba DataAgent - 参考架构

九、版本历史
版本	日期	变更说明
v1.0	2026-08-02	初始版本
v2.0	2026-08-05	参考 DataAgent 官方架构重构，增加 HITL、RAG、MCP、可观测性等完整能力说明

— 架构文档结束 —

---

这份文档严格按照 Spring AI Alibaba DataAgent 官方架构文档的结构组织，包含：

1. **总体架构图** — 完整的分层架构图与说明
2. **运行时主流程** — StateGraph 工作流节点与执行路径
3. **关键能力说明** — HITL、Prompt 优化、RAG、报告生成、流式输出、MCP、可观测性、权限管理等
4. **代码 vs 设计覆盖总览** — 明确标注哪些是写代码、哪些是设计覆盖（适配 8 周策略）
5. **踩坑三件套** — 面试必讲的技术细节
6. **面试应对策略** — 核心话术与追问链推演