DataAgent 接口文档
版本：v2.0 | 更新日期：2026-08-05
基础 URL（开发环境）：http://localhost:8080
基础 URL（生产环境）：https://dataagent.example.com
关联文档：PRD 文档 | 架构文档 | UI 方案
一、文档说明
1.1 接口总览
类型	协议	说明	对应 UI 模块
REST API	HTTP/JSON	前端 → Agent 服务	运行界面、智能体管理、知识库管理
SSE Stream	Server-Sent Events	Agent → 前端流式输出	运行界面（消息流）
MCP Tools	SSE	Agent → MCP Server	工具层（后端内部）
1.2 通用响应格式
{
  "code": 0,
  "message": "success",
  "data": { ... },
  "traceId": "req-xxx-xxx",
  "timestamp": 1722787200000
}
字段	类型	说明
code	int	0=成功，非0=失败
message	string	状态描述
data	object	业务数据
traceId	string	全链路追踪 ID
timestamp	long	响应时间戳
1.3 通用请求头
参数名	类型	必填	说明
X-Session-Id	string	否	会话 ID，用于多轮对话
X-User-Id	string	否	用户 ID，用于权限校验
二、运行界面接口（对话核心）
2.1 执行查询（同步）
接口描述：用户输入自然语言问题，Agent 执行查询并返回结果。对应 UI 中"发送"按钮。
请求方式：POST /api/agent/query
请求体：
{
  "question": "上周华东区订单量TOP10的商品有哪些？",
  "sessionId": "sess_xxx",
  "userId": "user_001",
  "options": {
    "maxRows": 1000,
    "timeout": 30,
    "humanFeedback": false,
    "onlySql": false,
    "simpleReport": false
  }
}
字段	类型	必填	说明	对应 UI
question	string	是	自然语言问题	输入框
sessionId	string	否	会话 ID，不传则创建新会话	历史会话列表
userId	string	否	用户 ID	—
options.maxRows	int	否	最大返回行数，默认 1000	参数配置
options.timeout	int	否	超时时间（秒），默认 30	—
options.humanFeedback	boolean	否	是否启用人工反馈，默认 false	☑ 人工反馈
options.onlySql	boolean	否	是否只返回 SQL，默认 false	☑ 仅NL2SQL
options.simpleReport	boolean	否	是否简洁报告，默认 false	☑ 简洁报告
响应体（成功） ：
{
  "code": 0,
  "message": "success",
  "data": {
    "queryId": "qry_xxx",
    "sql": "SELECT p.name, SUM(li.quantity) as total_qty FROM lineitem li JOIN orders o ON li.order_id = o.order_id JOIN part p ON li.part_id = p.part_id WHERE o.order_date >= DATE_SUB(CURDATE(), INTERVAL 7 DAY) AND o.region = '华东区' GROUP BY p.name ORDER BY total_qty DESC LIMIT 10",
    "columns": ["商品名称", "总销量"],
    "rows": [
      ["iPhone 15", 12345],
      ["MacBook Pro", 8765],
      ["iPad Air", 6543]
    ],
    "totalRows": 10,
    "executionTimeMs": 2450,
    "tokenUsage": {
      "inputTokens": 1200,
      "outputTokens": 350,
      "totalTokens": 1550,
      "cost": 0.012
    },
    "explanation": "查询结果显示了上周华东区订单量TOP10的商品，其中iPhone 15以12,345件的销量位居第一。",
    "intent": "data_query"
  },
  "traceId": "trace_xxx"
}
字段说明：
字段	说明	UI 展示
sql	生成的 SQL 语句	可展开查看，语法高亮
columns	结果集列名	表格表头
rows	结果集数据	表格内容
tokenUsage	Token 消耗与成本	消息底部小字
explanation	自然语言分析报告	Markdown 渲染
intent	识别到的意图类型	标签显示
响应体（失败-查询熔断） ：
{
  "code": 50001,
  "message": "查询熔断：预估扫描行数 1,200,000 超过阈值 1,000,000",
  "data": {
    "estimatedRows": 1200000,
    "threshold": 1000000,
    "suggestion": "请缩小查询范围，如增加时间或地区过滤条件"
  },
  "traceId": "trace_xxx"
}
错误码表：
错误码	说明
40001	参数错误
40002	问题为空
50001	查询熔断（扫描行数超阈值）
50002	SQL 生成失败
50003	SQL 校验失败（含危险操作）
50004	数据库执行异常
50005	Agent 超时
50006	权限不足
50007	LLM 服务不可用
2.2 流式查询（SSE）
接口描述：Server-Sent Events 流式返回 Agent 执行过程。对应 UI 中消息逐字/逐步展示。
请求方式：GET /api/agent/stream
请求参数：
参数名	类型	必填	说明
question	string	是	自然语言问题
sessionId	string	否	会话 ID
userId	string	否	用户 ID
humanFeedback	boolean	否	是否启用人工反馈
onlySql	boolean	否	是否只返回 SQL
simpleReport	boolean	否	是否简洁报告
事件流：
event: plan
data: {"step": "intent_recognition", "message": "识别用户意图...", "detail": "数据查询"}

event: rag
data: {"step": "evidence_recall", "tables": ["orders", "customers", "lineitem", "part"], "score": 0.89, "message": "已检索到 4 张相关表"}

event: sql
data: {"step": "sql_generation", "sql": "SELECT ...", "message": "SQL 生成完成"}

event: validate
data: {"step": "sql_validate", "valid": true, "estimatedRows": 12345, "message": "SQL 校验通过"}

event: execute
data: {"step": "sql_execution", "rows": 10, "timeMs": 450, "message": "查询完成，返回 10 条记录"}

event: result
data: {"step": "result_generation", "report": "查询结果显示了...", "columns": [...], "rows": [...]}

event: done
data: {"status": "success", "traceId": "trace_xxx", "tokenUsage": {...}}
事件类型：
事件名	说明	UI 展示
plan	计划阶段	状态标签 + 加载动画
rag	RAG 检索阶段	进度提示
sql	SQL 生成阶段	SQL 代码块逐步显示
validate	SQL 校验阶段	校验状态图标
execute	SQL 执行阶段	进度条
result	结果生成阶段	表格/报告逐步渲染
error	错误信息	错误提示
done	执行完成	完成状态
2.3 继续对话（追问）
接口描述：在已有会话中继续提问，继承上下文。对应 UI 中多轮对话。
请求方式：POST /api/agent/continue
请求体：
{
  "sessionId": "sess_xxx",
  "question": "那华南区呢？"
}
字段	类型	必填	说明
sessionId	string	是	会话 ID
question	string	是	追问的问题
响应体：同 2.1

2.4 查询会话历史
接口描述：获取指定会话的所有对话历史。对应 UI 中左侧历史会话列表点击切换。
请求方式：GET /api/agent/session/{sessionId}
路径参数：
参数名	类型	必填	说明
sessionId	string	是	会话 ID
响应体：
{
  "code": 0,
  "data": {
    "sessionId": "sess_xxx",
    "userId": "user_001",
    "createdAt": "2026-08-05T10:00:00Z",
    "updatedAt": "2026-08-05T10:30:00Z",
    "turns": [
      {
        "turnId": 1,
        "question": "上周华东区订单量TOP10的商品有哪些？",
        "sql": "SELECT ...",
        "answer": "查询结果显示了...",
        "columns": ["商品名称", "总销量"],
        "rows": [["iPhone 15", 12345]],
        "tokenUsage": { "totalTokens": 1550, "cost": 0.012 },
        "timestamp": "2026-08-05T10:01:00Z"
      }
    ]
  }
}

2.5 获取会话列表
接口描述：获取当前用户的所有会话列表。对应 UI 中左侧历史会话列表。
请求方式：GET /api/agent/sessions
请求参数：
参数名	类型	必填	说明
userId	string	是	用户 ID
page	int	否	页码，默认 1
size	int	否	每页数量，默认 20
响应体：
{
  "code": 0,
  "data": {
    "total": 25,
    "list": [
      {
        "sessionId": "sess_001",
        "title": "上周华东区订单量分析",
        "lastQuestion": "那华南区呢？",
        "createdAt": "2026-08-05T10:00:00Z",
        "updatedAt": "2026-08-05T10:30:00Z",
        "turnCount": 5
      }
    ]
  }
}

三、智能体管理接口
3.1 获取智能体列表
接口描述：获取所有智能体列表。对应 UI 中智能体管理列表。
请求方式：GET /api/agents
响应体：
{
  "code": 0,
  "data": {
    "list": [
      {
        "agentId": "agent_001",
        "name": "数据分析助手",
        "description": "基于 TPC-H 数据集的通用数据分析",
        "status": "published",
        "dataSource": "MySQL-TPC-H",
        "createdAt": "2026-08-01T00:00:00Z",
        "updatedAt": "2026-08-05T00:00:00Z"
      },
      {
        "agentId": "agent_002",
        "name": "金融查询Agent",
        "description": "面向金融场景的数据查询",
        "status": "draft",
        "dataSource": "StarRocks",
        "createdAt": "2026-08-03T00:00:00Z",
        "updatedAt": "2026-08-03T00:00:00Z"
      }
    ]
  }
}

3.2 创建智能体
接口描述：创建新的智能体。对应 UI 中"创建智能体"按钮。
请求方式：POST /api/agents
请求体：
{
  "name": "数据分析助手",
  "description": "基于 TPC-H 数据集的通用数据分析",
  "dataSourceId": "ds_001",
  "modelConfig": {
    "sqlModel": "deepseek-v3",
    "validatorModel": "qwen-turbo",
    "embeddingModel": "bge-m3"
  },
  "promptConfig": {
    "sqlGenerator": "你是一个数据分析助手...",
    "validator": "请校验以下SQL..."
  }
}
响应体：
{
  "code": 0,
  "data": {
    "agentId": "agent_003",
    "status": "draft"
  }
}

3.3 获取智能体详情
接口描述：获取指定智能体的完整配置。对应 UI 中智能体详情/配置页。
请求方式：GET /api/agents/{agentId}
响应体：
{
  "code": 0,
  "data": {
    "agentId": "agent_001",
    "name": "数据分析助手",
    "description": "基于 TPC-H 数据集的通用数据分析",
    "status": "published",
    "dataSource": {
      "id": "ds_001",
      "type": "mysql",
      "name": "TPC-H",
      "tables": ["orders", "lineitem", "part", "customer", "supplier", "partsupp"]
    },
    "modelConfig": {
      "sqlModel": "deepseek-v3",
      "validatorModel": "qwen-turbo",
      "embeddingModel": "bge-m3"
    },
    "promptConfig": {
      "sqlGenerator": "你是一个数据分析助手...",
      "validator": "请校验以下SQL..."
    },
    "stats": {
      "totalQueries": 156,
      "avgTokens": 1800,
      "avgCost": 0.018,
      "accuracy": 0.84
    }
  }
}

3.4 更新智能体
接口描述：更新智能体配置。对应 UI 中编辑智能体。
请求方式：PUT /api/agents/{agentId}
请求体：同 3.2

3.5 发布/下线智能体
接口描述：发布或下线智能体。对应 UI 中状态切换。
请求方式：POST /api/agents/{agentId}/publish
请求体：
{
  "action": "publish"
}
字段	类型	必填	说明
action	string	是	publish / unpublish
3.6 删除智能体
接口描述：删除智能体。对应 UI 中删除操作。
请求方式：DELETE /api/agents/{agentId}

四、知识库管理接口
4.1 获取知识库概览
接口描述：获取语义模型、业务知识、向量库状态。对应 UI 中知识库管理首页。
请求方式：GET /api/knowledge/overview
响应体：
{
  "code": 0,
  "data": {
    "semanticModels": { "total": 45 },
    "businessKnowledge": { "total": 12 },
    "vectorStore": {
      "status": "ready",
      "totalVectors": 23456,
      "lastSync": "2026-08-05T08:00:00Z"
    }
  }
}

4.2 获取语义模型列表
接口描述：获取业务术语到物理字段的映射。对应 UI 中语义模型 Tab。
请求方式：GET /api/knowledge/semantic-models
响应体：
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "sm_001",
        "term": "订单量",
        "physicalField": "COUNT(orders.order_id)",
        "description": "订单总数",
        "scope": "全局"
      },
      {
        "id": "sm_002",
        "term": "销售额",
        "physicalField": "SUM(orders.total_amount)",
        "description": "订单总金额",
        "scope": "全局"
      }
    ]
  }
}

4.3 创建语义模型
接口描述：添加业务术语映射。对应 UI 中语义模型新增。
请求方式：POST /api/knowledge/semantic-models
请求体：
{
  "term": "GMV",
  "physicalField": "SUM(orders.total_amount)",
  "description": "商品交易总额",
  "scope": "全局"
}

4.4 获取业务知识列表
接口描述：获取业务规则/知识条目。对应 UI 中业务知识 Tab。
请求方式：GET /api/knowledge/business-knowledge
响应体：
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "bk_001",
        "title": "GMV 定义",
        "content": "GMV = 商品交易总额，包含所有付款和未付款的订单金额",
        "enabled": true,
        "createdAt": "2026-08-01T00:00:00Z"
      }
    ]
  }
}

4.5 同步到向量库
接口描述：将当前知识库同步到向量库。对应 UI 中"同步到向量库"按钮。
请求方式：POST /api/knowledge/sync

五、监控与统计接口
5.1 获取统计概览
接口描述：获取监控面板顶部统计数据。对应 UI 中监控面板统计卡片。
请求方式：GET /api/monitor/stats/overview
请求参数：
参数名	类型	必填	说明
startDate	string	否	开始日期（ISO 8601）
endDate	string	否	结束日期（ISO 8601）
响应体：
{
  "code": 0,
  "data": {
    "totalQueries": 1234,
    "totalTokens": 3200000,
    "totalCost": 64.5,
    "avgLatencyMs": 2100,
    "successRate": 0.96,
    "failedQueries": 49
  }
}

5.2 获取调用记录
接口描述：获取最近调用记录列表。对应 UI 中调用记录表格。
请求方式：GET /api/monitor/traces
请求参数：
参数名	类型	必填	说明
page	int	否	页码，默认 1
size	int	否	每页数量，默认 20
status	string	否	状态筛选：success/failed/all
startDate	string	否	开始日期
endDate	string	否	结束日期
响应体：
{
  "code": 0,
  "data": {
    "total": 1234,
    "list": [
      {
        "traceId": "trace_xxx",
        "sessionId": "sess_001",
        "userId": "user_001",
        "question": "上周订单量TOP10的商品",
        "intent": "data_query",
        "tokenUsage": { "totalTokens": 1550, "cost": 0.012 },
        "latencyMs": 2450,
        "status": "success",
        "timestamp": "2026-08-05T10:30:12Z"
      }
    ]
  }
}

5.3 获取 Token 统计
接口描述：获取 Token 消耗统计。对应 UI 中 Token 消耗图表。
请求方式：GET /api/monitor/stats/token
请求参数：
参数名	类型	必填	说明
userId	string	否	用户 ID
sessionId	string	否	会话 ID
startDate	string	否	开始日期
endDate	string	否	结束日期
groupBy	string	否	分组维度：day/hour/model
响应体：
{
  "code": 0,
  "data": {
    "totalQueries": 15,
    "totalTokens": 48000,
    "totalCost": 0.96,
    "avgTokensPerQuery": 3200,
    "byModel": {
      "deepseek": { "queries": 10, "tokens": 32000, "cost": 0.64 },
      "qwen": { "queries": 5, "tokens": 16000, "cost": 0.32 }
    },
    "byDate": [
      { "date": "2026-08-05", "tokens": 12000, "cost": 0.24 },
      { "date": "2026-08-04", "tokens": 8000, "cost": 0.16 }
    ]
  }
}

5.4 获取 Grafana 面板 URL
接口描述：获取 Grafana 嵌入 URL。对应 UI 中监控面板 Grafana iframe。
请求方式：GET /api/monitor/grafana-url
响应体：
{
  "code": 0,
  "data": {
    "url": "https://grafana.example.com/d/agent/agent-dashboard?kiosk"
  }
}

六、系统设置接口
6.1 获取模型配置
接口描述：获取当前模型配置。对应 UI 中设置页面。
请求方式：GET /api/settings/models
响应体：
{
  "code": 0,
  "data": {
    "sqlModel": "deepseek-v3",
    "validatorModel": "qwen-turbo",
    "embeddingModel": "bge-m3",
    "availableModels": [
      { "id": "deepseek-v3", "name": "DeepSeek V3", "type": "chat", "costPer1k": 0.001 },
      { "id": "qwen-turbo", "name": "Qwen Turbo", "type": "chat", "costPer1k": 0.002 },
      { "id": "bge-m3", "name": "BGE M3", "type": "embedding", "costPer1k": 0.0001 }
    ]
  }
}

6.2 更新模型配置
接口描述：更新模型配置。对应 UI 中模型切换。
请求方式：PUT /api/settings/models
请求体：
{
  "sqlModel": "deepseek-v3",
  "validatorModel": "qwen-turbo",
  "embeddingModel": "bge-m3"
}

6.3 获取数据源列表
接口描述：获取所有数据源配置。对应 UI 中数据源管理。
请求方式：GET /api/settings/datasources
响应体：
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "ds_001",
        "name": "TPC-H",
        "type": "mysql",
        "status": "connected",
        "host": "localhost",
        "port": 3306,
        "database": "tpc_h"
      }
    ]
  }
}

6.4 测试数据源连接
接口描述：测试数据源连接是否正常。对应 UI 中数据源测试按钮。
请求方式：POST /api/settings/datasources/test
请求体：
{
  "type": "mysql",
  "host": "localhost",
  "port": 3306,
  "database": "tpc_h",
  "username": "root",
  "password": "root"
}
响应体：
{
  "code": 0,
  "data": {
    "status": "success",
    "message": "连接成功",
    "latencyMs": 15
  }
}

6.5 获取系统健康状态
接口描述：检查所有服务组件的健康状态。对应 UI 中系统状态指示。
请求方式：GET /api/health
响应体：
{
  "status": "UP",
  "components": {
    "database": { "status": "UP", "latencyMs": 12 },
    "milvus": { "status": "UP", "latencyMs": 8 },
    "redis": { "status": "UP", "latencyMs": 2 },
    "llm": { "status": "UP", "latencyMs": 45 },
    "mcp": { "status": "UP", "latencyMs": 5 }
  }
}

七、MCP 工具接口（后端内部）
7.1 MCP Server 信息
属性	值
协议	MCP (Model Context Protocol)
传输方式	SSE (Server-Sent Events)
服务端点	/mcp/sse
7.2 Tool: query_mysql
描述：执行 SQL 查询 MySQL 数据库。
参数：
参数名	类型	必填	说明
sql	string	是	合法 SQL 查询语句
maxRows	int	否	最大返回行数，默认 1000
返回：
{
  "columns": ["column1", "column2"],
  "rows": [["value1", "value2"]],
  "rowCount": 123
}
7.3 Tool: search_metadata
描述：从向量知识库检索相关的表结构和字段信息。
参数：
参数名	类型	必填	说明
query	string	是	检索关键词
topK	int	否	返回数量，默认 10
返回：
[
  {
    "tableName": "orders",
    "columns": [
      { "name": "order_id", "type": "bigint", "comment": "订单ID" }
    ],
    "score": 0.89
  }
]

八、接口与 UI 对应关系
UI 功能	接口	方式
发送问题	POST /api/agent/query	同步
流式输出	GET /api/agent/stream	SSE
继续追问	POST /api/agent/continue	同步
会话历史列表	GET /api/agent/sessions	同步
切换会话	GET /api/agent/session/{id}	同步
智能体列表	GET /api/agents	同步
创建智能体	POST /api/agents	同步
智能体详情	GET /api/agents/{id}	同步
发布智能体	POST /api/agents/{id}/publish	同步
语义模型列表	GET /api/knowledge/semantic-models	同步
业务知识列表	GET /api/knowledge/business-knowledge	同步
同步到向量库	POST /api/knowledge/sync	同步
统计概览	GET /api/monitor/stats/overview	同步
调用记录	GET /api/monitor/traces	同步
Token 统计	GET /api/monitor/stats/token	同步
Grafana 嵌入	GET /api/monitor/grafana-url	同步
模型配置	GET/PUT /api/settings/models	同步
数据源列表	GET /api/settings/datasources	同步
健康检查	GET /api/health	同步
九、错误码汇总
错误码	HTTP 状态码	说明
0	200	成功
40001	400	参数错误
40002	400	问题为空
50001	503	查询熔断
50002	500	SQL 生成失败
50003	400	SQL 校验失败
50004	500	数据库异常
50005	504	Agent 超时
50006	403	权限不足
50007	503	LLM 服务不可用
50008	404	会话不存在
50009	404	智能体不存在
十、附录：接口调用流程图
┌─────────────────────────────────────────────────────────────────────────────┐
│                          运行界面 - 接口调用流程                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. 加载会话列表                                                            │
│     GET /api/agent/sessions                                                 │
│     → 展示左侧历史会话列表                                                   │
│                                                                             │
│  2. 发送问题（同步）                                                        │
│     POST /api/agent/query                                                   │
│     → 展示完整结果（表格 + 报告）                                            │
│                                                                             │
│  3. 发送问题（流式）                                                         │
│     GET /api/agent/stream                                                   │
│     → 逐步展示：计划 → RAG → SQL → 校验 → 执行 → 结果                       │
│                                                                             │
│  4. 继续追问                                                                 │
│     POST /api/agent/continue                                                │
│     → 继承上下文，展示新结果                                                  │
│                                                                             │
│  5. 切换会话                                                                 │
│     GET /api/agent/session/{sessionId}                                      │
│     → 加载历史对话记录                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                        监控面板 - 接口调用流程                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. 加载统计概览                                                            │
│     GET /api/monitor/stats/overview                                         │
│     → 展示统计卡片                                                          │
│                                                                             │
│  2. 加载调用记录                                                            │
│     GET /api/monitor/traces                                                 │
│     → 展示调用记录表格                                                       │
│                                                                             │
│  3. 加载 Grafana 面板                                                       │
│     GET /api/monitor/grafana-url                                            │
│     → 嵌入 Grafana iframe                                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

十一、附录：变更历史
版本	日期	变更说明
v1.0	2026-08-02	初始版本
v2.0	2026-08-05	基于 PRD 和 UI 方案重构，增加智能体管理、知识库管理、监控统计、系统设置等完整接口
— 接口文档结束 —
```