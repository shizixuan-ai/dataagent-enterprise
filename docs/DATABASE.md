DataAgent 数据库文档
版本：v2.0 | 更新日期：2026-08-05
关联文档：PRD 文档 | 架构文档 | 接口文档
一、数据库概览
DataAgent 系统涉及四类数据存储：
数据库	类型	用途	技术选型
管理数据库（MetaDB）	关系型	存储 Agent 配置、数据源元数据、知识库、会话记录等	MySQL 8.0
业务数据库（TPC-H）	关系型	存储业务数据，供 Agent 查询分析	MySQL 8.0 / StarRocks
向量数据库	向量型	存储表结构元数据的向量嵌入，支持 RAG 检索	Milvus 2.2.x
缓存数据库	键值型	会话状态、短期记忆、查询缓存	Redis 7.0
二、管理数据库（MetaDB）
管理数据库是 DataAgent 的“大脑”，负责持久化 Agent 配置、数据源元数据、知识库引用和系统级配置（如 LLM 模型设置）。DataAgent 支持两种数据库环境：MySQL（生产环境）和 H2（本地测试）。
2.1 ER 图
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DataAgent MetaDB ER 图                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐          ┌─────────────────┐                          │
│  │     agent        │          │   datasource    │                          │
│  ├─────────────────┤          ├─────────────────┤                          │
│  │ id (PK)         │◄─────────│ agent_id (FK)   │                          │
│  │ name            │          │ id (PK)         │                          │
│  │ description     │          │ type            │                          │
│  │ prompt          │          │ connection_url  │                          │
│  │ api_key         │          │ username        │                          │
│  │ status          │          │ password        │                          │
│  │ api_key_enabled │          │ driver_class    │                          │
│  │ created_at      │          │ created_at      │                          │
│  │ updated_at      │          │ updated_at      │                          │
│  └────────┬────────┘          └─────────────────┘                          │
│           │                                                                 │
│           │ 1                                                              │
│           │                                                                 │
│           │ N                                                              │
│           ▼                                                                 │
│  ┌─────────────────┐          ┌─────────────────┐                          │
│  │ agent_knowledge │          │business_knowledge│                         │
│  ├─────────────────┤          ├─────────────────┤                          │
│  │ id (PK)         │          │ id (PK)         │                          │
│  │ agent_id (FK)   │          │ agent_id (FK)   │                          │
│  │ knowledge_type  │          │ title           │                          │
│  │ content         │          │ content         │                          │
│  │ embedding_status│          │ enabled         │                          │
│  │ vector_id       │          │ embedding_status│                          │
│  │ created_at      │          │ vector_id       │                          │
│  │ updated_at      │          │ created_at      │                          │
│  └─────────────────┘          │ updated_at      │                          │
│                                └─────────────────┘                          │
│                                                                             │
│  ┌─────────────────┐          ┌─────────────────┐                          │
│  │ semantic_model  │          │    session      │                          │
│  ├─────────────────┤          ├─────────────────┤                          │
│  │ id (PK)         │          │ id (PK)         │                          │
│  │ agent_id (FK)   │          │ agent_id (FK)   │                          │
│  │ term            │          │ user_id         │                          │
│  │ physical_field  │          │ title           │                          │
│  │ synonyms        │          │ created_at      │                          │
│  │ description     │          │ updated_at      │                          │
│  │ data_type       │          └─────────────────┘                          │
│  │ created_at      │                   │                                   │
│  │ updated_at      │                   │ 1                                │
│  └─────────────────┘                   │                                   │
│                                         │ N                                │
│                                         ▼                                   │
│                                ┌─────────────────┐                          │
│                                │  session_turn   │                          │
│                                ├─────────────────┤                          │
│                                │ id (PK)         │                          │
│                                │ session_id (FK) │                          │
│                                │ question        │                          │
│                                │ sql             │                          │
│                                │ answer          │                          │
│                                │ token_usage     │                          │
│                                │ cost            │                          │
│                                │ created_at      │                          │
│                                └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────────────────┘
2.2 表结构定义
2.2.1 agent — Agent 配置表
存储 AI 助手的核心配置，是系统的中心实体。
CREATE TABLE agent (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    name VARCHAR(100) NOT NULL COMMENT 'Agent 名称',
    description TEXT COMMENT 'Agent 描述',
    prompt TEXT COMMENT '系统提示词，用于 NL2SQL/分析任务',
    api_key VARCHAR(64) COMMENT 'API 访问密钥，格式 sk-xxx',
    status VARCHAR(20) DEFAULT 'draft' COMMENT '状态: draft, published, offline',
    api_key_enabled TINYINT DEFAULT 0 COMMENT 'API 访问开关: 0-关闭, 1-开启',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间'
) COMMENT 'Agent 配置表';
字段说明：
字段	类型	说明
id	INT	主键，自增
name	VARCHAR(100)	Agent 名称，UI 展示用
description	TEXT	Agent 用途描述
prompt	TEXT	系统提示词
api_key	VARCHAR(64)	sk-xxx 格式的外部访问密钥
status	VARCHAR(20)	draft / published / offline
api_key_enabled	TINYINT	0/1 API 访问开关
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间
2.2.2 datasource — 数据源配置表
存储外部业务数据库的连接信息。
CREATE TABLE datasource (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    name VARCHAR(100) NOT NULL COMMENT '数据源名称',
    type VARCHAR(20) NOT NULL COMMENT '数据库类型: mysql, starrocks, postgresql',
    connection_url VARCHAR(500) NOT NULL COMMENT 'JDBC 连接 URL',
    username VARCHAR(100) COMMENT '用户名',
    password VARCHAR(255) COMMENT '密码（加密存储）',
    driver_class VARCHAR(200) COMMENT '驱动类名',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE
) COMMENT '数据源配置表';
2.2.3 semantic_model — 语义模型表
建立“人类语言”到“数据库物理表/字段”的硬映射，是 NL2SQL 的地基。
CREATE TABLE semantic_model (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    term VARCHAR(100) NOT NULL COMMENT '业务术语名称',
    physical_field VARCHAR(200) NOT NULL COMMENT '物理字段表达式',
    synonyms VARCHAR(500) COMMENT '同义词，逗号分隔',
    description TEXT COMMENT '业务描述，解释字段的特殊取值逻辑',
    data_type VARCHAR(20) COMMENT '数据类型: int, varchar, decimal, date',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE,
    UNIQUE KEY uk_agent_term (agent_id, term)
) COMMENT '语义模型表';
配置示例：
term	physical_field	synonyms	description
客户满意度分数	csat_score	满意度,CSAT,客户评分	取值 1-5，5 为非常满意
订单金额	price2	成交价,销售额,支付金额,amount	—
用户ID	user_id	会员ID,客户编号	—
2.2.4 business_knowledge — 业务知识表
存储业务逻辑字典，解决“什么是...？”的问题，如计算公式、专有名词和业务指标定义。
CREATE TABLE business_knowledge (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    title VARCHAR(200) NOT NULL COMMENT '知识标题',
    content TEXT NOT NULL COMMENT '知识内容（业务定义、计算公式等）',
    enabled TINYINT DEFAULT 1 COMMENT '是否启用',
    embedding_status VARCHAR(20) DEFAULT 'PENDING' COMMENT '向量化状态: PENDING, PROCESSING, COMPLETED, FAILED',
    vector_id VARCHAR(64) COMMENT '向量库中的 ID',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE
) COMMENT '业务知识表';
配置示例：
title	content
GMV 定义	GMV（商品交易总额）= 订单表中所有状态为“已支付”或“已发货”的订单金额总和，不扣除退款金额
复购率	复购率 = 在选定时间段内，购买次数大于等于 2 次的去重用户数 / 总去重用户数
2.2.5 agent_knowledge — Agent 知识库表
存储 Agent 的向量化知识文档。
CREATE TABLE agent_knowledge (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    knowledge_type VARCHAR(50) NOT NULL COMMENT '知识类型: schema_doc, business_doc, other',
    content TEXT NOT NULL COMMENT '知识内容',
    embedding_status VARCHAR(20) DEFAULT 'PENDING' COMMENT '向量化状态: PENDING, PROCESSING, COMPLETED, FAILED',
    vector_id VARCHAR(64) COMMENT '向量库中的 ID',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE
) COMMENT 'Agent 知识库表';
2.2.6 session — 会话表
存储用户与 Agent 的对话会话。
CREATE TABLE session (
    id VARCHAR(64) PRIMARY KEY COMMENT '会话 ID',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    user_id VARCHAR(64) NOT NULL COMMENT '用户 ID',
    title VARCHAR(200) COMMENT '会话标题（首轮问题摘要）',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE,
    INDEX idx_user_agent (user_id, agent_id),
    INDEX idx_updated (updated_at)
) COMMENT '会话表';
2.2.7 session_turn — 会话轮次表
存储每一轮对话的详细记录。
CREATE TABLE session_turn (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    session_id VARCHAR(64) NOT NULL COMMENT '会话 ID',
    turn_number INT NOT NULL COMMENT '轮次序号',
    question TEXT NOT NULL COMMENT '用户问题',
    sql_text TEXT COMMENT '生成的 SQL',
    answer TEXT COMMENT 'Agent 回答',
    columns JSON COMMENT '结果集列名',
    rows JSON COMMENT '结果集数据（仅限小数据集）',
    token_input INT COMMENT '输入 Token 数',
    token_output INT COMMENT '输出 Token 数',
    token_total INT COMMENT '总 Token 数',
    cost DECIMAL(10, 6) COMMENT '成本',
    latency_ms INT COMMENT '延迟（毫秒）',
    status VARCHAR(20) DEFAULT 'success' COMMENT '状态: success, failed, timeout,熔断',
    error_message TEXT COMMENT '错误信息',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    FOREIGN KEY (session_id) REFERENCES session(id) ON DELETE CASCADE,
    INDEX idx_session (session_id),
    INDEX idx_created (created_at)
) COMMENT '会话轮次表';
2.3 初始化脚本
-- 创建数据库
CREATE DATABASE IF NOT EXISTS dataagent_meta
    DEFAULT CHARACTER SET utf8mb4
    DEFAULT COLLATE utf8mb4_unicode_ci;

USE dataagent_meta;

-- 创建 Agent 表
CREATE TABLE agent (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    name VARCHAR(100) NOT NULL COMMENT 'Agent 名称',
    description TEXT COMMENT 'Agent 描述',
    prompt TEXT COMMENT '系统提示词',
    api_key VARCHAR(64) COMMENT 'API 访问密钥',
    status VARCHAR(20) DEFAULT 'draft' COMMENT '状态: draft, published, offline',
    api_key_enabled TINYINT DEFAULT 0 COMMENT 'API 访问开关',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间'
) COMMENT 'Agent 配置表';

-- 创建数据源表
CREATE TABLE datasource (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    name VARCHAR(100) NOT NULL COMMENT '数据源名称',
    type VARCHAR(20) NOT NULL COMMENT '数据库类型',
    connection_url VARCHAR(500) NOT NULL COMMENT 'JDBC 连接 URL',
    username VARCHAR(100) COMMENT '用户名',
    password VARCHAR(255) COMMENT '密码',
    driver_class VARCHAR(200) COMMENT '驱动类名',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE
) COMMENT '数据源配置表';

-- 创建语义模型表
CREATE TABLE semantic_model (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    term VARCHAR(100) NOT NULL COMMENT '业务术语名称',
    physical_field VARCHAR(200) NOT NULL COMMENT '物理字段表达式',
    synonyms VARCHAR(500) COMMENT '同义词',
    description TEXT COMMENT '业务描述',
    data_type VARCHAR(20) COMMENT '数据类型',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE,
    UNIQUE KEY uk_agent_term (agent_id, term)
) COMMENT '语义模型表';

-- 创建业务知识表
CREATE TABLE business_knowledge (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    title VARCHAR(200) NOT NULL COMMENT '知识标题',
    content TEXT NOT NULL COMMENT '知识内容',
    enabled TINYINT DEFAULT 1 COMMENT '是否启用',
    embedding_status VARCHAR(20) DEFAULT 'PENDING' COMMENT '向量化状态',
    vector_id VARCHAR(64) COMMENT '向量库中的 ID',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE
) COMMENT '业务知识表';

-- 创建 Agent 知识库表
CREATE TABLE agent_knowledge (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    knowledge_type VARCHAR(50) NOT NULL COMMENT '知识类型',
    content TEXT NOT NULL COMMENT '知识内容',
    embedding_status VARCHAR(20) DEFAULT 'PENDING' COMMENT '向量化状态',
    vector_id VARCHAR(64) COMMENT '向量库中的 ID',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE
) COMMENT 'Agent 知识库表';

-- 创建会话表
CREATE TABLE session (
    id VARCHAR(64) PRIMARY KEY COMMENT '会话 ID',
    agent_id INT NOT NULL COMMENT '所属 Agent ID',
    user_id VARCHAR(64) NOT NULL COMMENT '用户 ID',
    title VARCHAR(200) COMMENT '会话标题',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    FOREIGN KEY (agent_id) REFERENCES agent(id) ON DELETE CASCADE,
    INDEX idx_user_agent (user_id, agent_id),
    INDEX idx_updated (updated_at)
) COMMENT '会话表';

-- 创建会话轮次表
CREATE TABLE session_turn (
    id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    session_id VARCHAR(64) NOT NULL COMMENT '会话 ID',
    turn_number INT NOT NULL COMMENT '轮次序号',
    question TEXT NOT NULL COMMENT '用户问题',
    sql_text TEXT COMMENT '生成的 SQL',
    answer TEXT COMMENT 'Agent 回答',
    columns JSON COMMENT '结果集列名',
    rows JSON COMMENT '结果集数据',
    token_input INT COMMENT '输入 Token 数',
    token_output INT COMMENT '输出 Token 数',
    token_total INT COMMENT '总 Token 数',
    cost DECIMAL(10, 6) COMMENT '成本',
    latency_ms INT COMMENT '延迟（毫秒）',
    status VARCHAR(20) DEFAULT 'success' COMMENT '状态',
    error_message TEXT COMMENT '错误信息',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    FOREIGN KEY (session_id) REFERENCES session(id) ON DELETE CASCADE,
    INDEX idx_session (session_id),
    INDEX idx_created (created_at)
) COMMENT '会话轮次表';

三、业务数据库（TPC-H）
业务数据库是 Agent 查询分析的目标数据库。本项目使用 TPC-H 基准数据集。
3.1 TPC-H 数据模型概述
TPC-H 是典型的雪花模型，共 8 张表：
表名	说明	数据量（SF=1）	类型
region	区域表	5 行	维度表（固定）
nation	国家表	25 行	维度表（固定）
customer	客户表	150,000 行	维度表
supplier	供应商表	10,000 行	维度表
part	零件/商品表	200,000 行	维度表
partsupp	零件-供应商关系表	800,000 行	关联表
orders	订单表	1,500,000 行	事实表
lineitem	订单明细表	6,000,000 行	事实表
3.2 表结构详解
3.2.1 region — 区域表
CREATE TABLE region (
    r_regionkey INT PRIMARY KEY COMMENT '区域键',
    r_name CHAR(25) NOT NULL COMMENT '区域名称',
    r_comment VARCHAR(152) COMMENT '备注'
) COMMENT '区域表';
3.2.2 nation — 国家表
CREATE TABLE nation (
    n_nationkey INT PRIMARY KEY COMMENT '国家键',
    n_name CHAR(25) NOT NULL COMMENT '国家名称',
    n_regionkey INT NOT NULL COMMENT '所属区域键',
    n_comment VARCHAR(152) COMMENT '备注',
    FOREIGN KEY (n_regionkey) REFERENCES region(r_regionkey)
) COMMENT '国家表';
3.2.3 customer — 客户表
CREATE TABLE customer (
    c_custkey INT PRIMARY KEY COMMENT '客户键',
    c_name VARCHAR(25) NOT NULL COMMENT '客户名称',
    c_address VARCHAR(40) NOT NULL COMMENT '客户地址',
    c_nationkey INT NOT NULL COMMENT '所属国家键',
    c_phone CHAR(15) NOT NULL COMMENT '电话',
    c_acctbal DECIMAL(15, 2) NOT NULL COMMENT '账户余额',
    c_mktsegment CHAR(10) NOT NULL COMMENT '市场细分',
    c_comment VARCHAR(117) COMMENT '备注',
    FOREIGN KEY (c_nationkey) REFERENCES nation(n_nationkey)
) COMMENT '客户表';
3.2.4 supplier — 供应商表
CREATE TABLE supplier (
    s_suppkey INT PRIMARY KEY COMMENT '供应商键',
    s_name CHAR(25) NOT NULL COMMENT '供应商名称',
    s_address VARCHAR(40) NOT NULL COMMENT '供应商地址',
    s_nationkey INT NOT NULL COMMENT '所属国家键',
    s_phone CHAR(15) NOT NULL COMMENT '电话',
    s_acctbal DECIMAL(15, 2) NOT NULL COMMENT '账户余额',
    s_comment VARCHAR(101) COMMENT '备注',
    FOREIGN KEY (s_nationkey) REFERENCES nation(n_nationkey)
) COMMENT '供应商表';
3.2.5 part — 零件/商品表
CREATE TABLE part (
    p_partkey INT PRIMARY KEY COMMENT '零件键',
    p_name VARCHAR(55) NOT NULL COMMENT '零件名称',
    p_mfgr CHAR(25) NOT NULL COMMENT '制造商',
    p_brand CHAR(10) NOT NULL COMMENT '品牌',
    p_type VARCHAR(25) NOT NULL COMMENT '类型',
    p_size INT NOT NULL COMMENT '尺寸',
    p_container CHAR(10) NOT NULL COMMENT '容器',
    p_retailprice DECIMAL(15, 2) NOT NULL COMMENT '零售价',
    p_comment VARCHAR(23) COMMENT '备注'
) COMMENT '零件表';
3.2.6 partsupp — 零件-供应商关系表
CREATE TABLE partsupp (
    ps_partkey INT NOT NULL COMMENT '零件键',
    ps_suppkey INT NOT NULL COMMENT '供应商键',
    ps_availqty INT NOT NULL COMMENT '可用数量',
    ps_supplycost DECIMAL(15, 2) NOT NULL COMMENT '供应成本',
    ps_comment VARCHAR(199) COMMENT '备注',
    PRIMARY KEY (ps_partkey, ps_suppkey),
    FOREIGN KEY (ps_partkey) REFERENCES part(p_partkey),
    FOREIGN KEY (ps_suppkey) REFERENCES supplier(s_suppkey)
) COMMENT '零件-供应商关系表';
3.2.7 orders — 订单表
CREATE TABLE orders (
    o_orderkey INT PRIMARY KEY COMMENT '订单键',
    o_custkey INT NOT NULL COMMENT '客户键',
    o_orderstatus CHAR(1) NOT NULL COMMENT '订单状态: O-未完成, F-已完成, P-处理中',
    o_totalprice DECIMAL(15, 2) NOT NULL COMMENT '订单总金额',
    o_orderdate DATE NOT NULL COMMENT '订单日期',
    o_orderpriority CHAR(15) NOT NULL COMMENT '订单优先级',
    o_clerk CHAR(15) NOT NULL COMMENT '处理职员',
    o_shippriority INT NOT NULL COMMENT '发货优先级',
    o_comment VARCHAR(79) COMMENT '备注',
    FOREIGN KEY (o_custkey) REFERENCES customer(c_custkey)
) COMMENT '订单表';
3.2.8 lineitem — 订单明细表
CREATE TABLE lineitem (
    l_orderkey INT NOT NULL COMMENT '订单键',
    l_partkey INT NOT NULL COMMENT '零件键',
    l_suppkey INT NOT NULL COMMENT '供应商键',
    l_linenumber INT NOT NULL COMMENT '行号',
    l_quantity DECIMAL(15, 2) NOT NULL COMMENT '数量',
    l_extendedprice DECIMAL(15, 2) NOT NULL COMMENT '扩展价格',
    l_discount DECIMAL(15, 2) NOT NULL COMMENT '折扣',
    l_tax DECIMAL(15, 2) NOT NULL COMMENT '税费',
    l_returnflag CHAR(1) NOT NULL COMMENT '退货标志: A-已退货, N-未退货, R-退货中',
    l_linestatus CHAR(1) NOT NULL COMMENT '行状态: O-未发货, F-已发货',
    l_shipdate DATE NOT NULL COMMENT '发货日期',
    l_commitdate DATE NOT NULL COMMENT '承诺日期',
    l_receiptdate DATE NOT NULL COMMENT '收货日期',
    l_shipinstruct CHAR(25) NOT NULL COMMENT '发货说明',
    l_shipmode CHAR(10) NOT NULL COMMENT '发货方式',
    l_comment VARCHAR(44) COMMENT '备注',
    PRIMARY KEY (l_orderkey, l_linenumber),
    FOREIGN KEY (l_orderkey) REFERENCES orders(o_orderkey),
    FOREIGN KEY (l_partkey, l_suppkey) REFERENCES partsupp(ps_partkey, ps_suppkey)
) COMMENT '订单明细表';
3.3 表关系图
┌───────────┐     ┌───────────┐
│  region   │─────│  nation   │
│ r_regionkey│     │ n_regionkey│
└───────────┘     └─────┬─────┘
                        │
          ┌─────────────┼─────────────┐
          │             │             │
          ▼             ▼             ▼
   ┌───────────┐ ┌───────────┐ ┌───────────┐
   │ customer  │ │ supplier  │ │ partsupp  │
   │ c_nationkey│ │ s_nationkey│ │ ps_partkey│
   └─────┬─────┘ └─────┬─────┘ │ ps_suppkey│
         │             │       └─────┬─────┘
         │             │             │
         ▼             ▼             │
   ┌───────────┐ ┌───────────┐      │
   │  orders   │ │   part    │◄─────┘
   │ o_custkey │ │ p_partkey │
   └─────┬─────┘ └───────────┘
         │
         ▼
   ┌───────────┐
   │ lineitem  │
   │ l_orderkey│
   │ l_partkey │
   │ l_suppkey │
   └───────────┘

四、向量数据库（Milvus）
向量数据库存储表结构元数据的向量嵌入，支持 RAG 检索。本项目使用 Milvus 2.2.x（2.3 有 gRPC 版本冲突问题，已降级解决）。
4.1 Collection Schema
-- Milvus Collection: metadata_collection
-- 存储表结构元数据的向量嵌入

{
  "collection_name": "metadata_collection",
  "description": "表结构元数据向量库",
  "fields": [
    {
      "name": "id",
      "type": "Int64",
      "is_primary": true,
      "auto_id": true,
      "description": "主键"
    },
    {
      "name": "agent_id",
      "type": "Int64",
      "description": "所属 Agent ID"
    },
    {
      "name": "table_name",
      "type": "VarChar",
      "max_length": 64,
      "description": "表名"
    },
    {
      "name": "column_name",
      "type": "VarChar",
      "max_length": 64,
      "description": "字段名"
    },
    {
      "name": "column_type",
      "type": "VarChar",
      "max_length": 32,
      "description": "字段类型"
    },
    {
      "name": "column_comment",
      "type": "VarChar",
      "max_length": 256,
      "description": "字段注释/业务描述"
    },
    {
      "name": "keywords",
      "type": "VarChar",
      "max_length": 512,
      "description": "关键词（用于 BM25 检索）"
    },
    {
      "name": "embedding",
      "type": "FloatVector",
      "dim": 1024,
      "description": "向量嵌入（BGE-M3）"
    }
  ],
  "indexes": [
    {
      "field_name": "embedding",
      "index_type": "IVF_SQ8",
      "metric_type": "IP",
      "params": {"nlist": 128}
    },
    {
      "field_name": "keywords",
      "index_type": "BM25"
    }
  ]
}
4.2 向量化流程
┌─────────────────────────────────────────────────────────────────────────────┐
│                         向量化与检索流程                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. 元数据抽取                                                              │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │ 表名: orders                                                    │    │
│     │ 字段: order_id (bigint, 订单ID)                                │    │
│     │      customer_id (bigint, 客户ID)                              │    │
│     │      order_date (date, 订单日期)                               │    │
│     │      total_amount (decimal, 订单总金额)                        │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                      │                                      │
│                                      ▼                                      │
│  2. 文本拼接 + 向量化                                                       │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │ 文本: "表名: orders, 字段: order_id 订单ID, customer_id 客户ID" │    │
│     │ 向量: [0.123, -0.456, 0.789, ...] (1024维)                    │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                      │                                      │
│                                      ▼                                      │
│  3. 存储到 Milvus                                                          │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │ Collection: metadata_collection                                │    │
│     │ 支持混合检索: 向量检索 + BM25 关键词检索                       │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  ⭐ 踩坑点：TPC-H lineitem 表 600 万行，全量 embedding 会 OOM              │
│     解决方案：分批处理（每次 1000 条），12 小时完成                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

五、Redis 缓存
Redis 用于存储会话状态和短期记忆。
5.1 数据结构
Key 模式	类型	TTL	说明
session:{sessionId}	Hash	3600s	会话上下文
session:{sessionId}:turns	List	3600s	对话轮次
query:cache:{hash}	String	600s	查询结果缓存
rate:limit:{userId}	String	60s	限流计数
5.2 会话数据结构
// Key: session:{sessionId}
{
  "sessionId": "sess_xxx",
  "agentId": "agent_001",
  "userId": "user_001",
  "createdAt": 1722787200000,
  "updatedAt": 1722787500000,
  "context": {
    "lastFilters": {
      "region": "华东区",
      "timeRange": "last_week"
    },
    "lastOrderBy": "quantity DESC",
    "lastLimit": 10
  },
  "turnCount": 5
}

// Key: session:{sessionId}:turns
[
  {
    "turnId": 1,
    "question": "上周华东区订单量TOP10的商品有哪些？",
    "sql": "SELECT ...",
    "tokens": 1550,
    "timestamp": 1722787200000
  },
  {
    "turnId": 2,
    "question": "那华南区呢？",
    "sql": "SELECT ...",
    "tokens": 1200,
    "timestamp": 1722787350000
  }
]
5.3 缓存策略
缓存类型	Key 生成规则	TTL	说明
查询结果缓存	query:cache:{md5(question + sessionContext)}	600s	相同问题复用结果
元数据检索缓存	metadata:cache:{md5(query)}	3600s	表结构检索结果缓存
限流计数	rate:limit:{userId}	60s	每分钟最多 10 次查询
六、数据流转关系
┌─────────────────────────────────────────────────────────────────────────────┐
│                           数据流转关系图                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  用户问题                                                                    │
│      │                                                                      │
│      ▼                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    MetaDB (管理数据库)                               │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐    │   │
│  │  │   agent     │───▶│semantic_model│───▶│  Prompt 构建        │    │   │
│  │  │  (配置)     │    │  (语义映射)  │    │                     │    │   │
│  │  └─────────────┘    └─────────────┘    └─────────────────────┘    │   │
│  │         │                  │                                       │   │
│  │         ▼                  ▼                                       │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐    │   │
│  │  │ datasource  │    │business_    │───▶│  业务知识注入        │    │   │
│  │  │  (数据源)   │    │knowledge    │    │                     │    │   │
│  │  └─────────────┘    └─────────────┘    └─────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│      │                              │                                       │
│      ▼                              ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Milvus (向量数据库)                               │   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │  metadata_collection                                        │   │   │
│  │  │  表结构向量 → 混合检索 → EvidenceRecall                     │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│      │                                                                      │
│      ▼                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │              Redis (缓存/记忆)                                       │   │
│  │  ┌──────────────┐    ┌──────────────┐    ┌─────────────────────┐   │   │
│  │  │ session:*    │    │ query:cache:*│    │ rate:limit:*        │   │   │
│  │  │ (会话上下文) │    │ (查询缓存)   │    │ (限流)              │   │   │
│  │  └──────────────┘    └──────────────┘    └─────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│      │                                                                      │
│      ▼                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │              MySQL TPC-H (业务数据库)                               │   │
│  │  ┌──────────────┐    ┌──────────────┐    ┌─────────────────────┐   │   │
│  │  │    orders    │◄───│  lineitem    │───▶│    part             │   │   │
│  │  │  (订单表)    │    │  (明细表)    │    │    (商品表)         │   │   │
│  │  └──────────────┘    └──────────────┘    └─────────────────────┘   │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

七、数据字典汇总
7.1 MetaDB 表汇总
表名	用途	核心字段
agent	Agent 配置	id, name, prompt, api_key, status
datasource	数据源配置	agent_id, type, connection_url
semantic_model	语义映射	agent_id, term, physical_field, synonyms
business_knowledge	业务知识	agent_id, title, content, embedding_status
agent_knowledge	Agent 知识库	agent_id, content, embedding_status
session	会话管理	id, agent_id, user_id
session_turn	会话轮次	session_id, question, sql_text, token_total, cost
7.2 TPC-H 表汇总
表名	行数（SF=1）	用途
region	5	区域维度
nation	25	国家维度
customer	150,000	客户维度
supplier	10,000	供应商维度
part	200,000	商品维度
partsupp	800,000	商品-供应商关联
orders	1,500,000	订单事实
lineitem	6,000,000	订单明细事实
7.3 状态枚举值
字段	枚举值	说明
agent.status	draft	草稿
	published	已发布
	offline	已下线
*.embedding_status	PENDING	待向量化
	PROCESSING	处理中
	COMPLETED	已完成
	FAILED	失败
session_turn.status	success	成功
	failed	失败
	timeout	超时
	熔断	查询熔断
八、附录
附录 A：TPC-H 数据导入命令
# 1. 下载 TPC-H 数据生成工具
git clone https://github.com/electrum/tpch-dbgen.git
cd tpch-dbgen
make

# 2. 生成 SF=1 数据（约 1GB）
./dbgen -s 1

# 3. 导入 MySQL
mysql -u root -p tpc_h < dss.ddl
mysql -u root -p tpc_h --local-infile=1 < load.sql
附录 B：参考资料
文档	说明
TPC-H 规范	官方 TPC-H 基准规范
Milvus Schema 设计	向量数据库 Schema 设计指南
DataAgent 架构文档	官方架构设计
DataAgent 管理数据库 Schema	MetaDB 详细设计
— 数据库文档结束 —
```