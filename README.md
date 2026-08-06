```markdown
# DataAgent-Enterprise

> 企业级智能数据分析 Agent 平台 —— 基于 Spring AI 2.0 + Nuxt.js 4 构建

DataAgent-Enterprise 是一个端到端的智能数据分析 Agent 系统，用户通过自然语言即可完成数据查询、分析与报告生成。项目覆盖 RAG 检索增强、Multi-Agent 协作、MCP 协议集成、Harness 可观测性等核心技术方向，是面向 2026 年 Agent 应用开发岗位的完整代表作。

---

## 🏗️ 项目结构

```
dataagent-enterprise/
├── backend/                    # Spring Boot 4.1 后端（Java 21 + Maven）
│   ├── pom.xml
│   ├── src/main/java/com/shizixuan/dataagent/
│   └── src/main/resources/
├── frontend/                   # Nuxt.js 4 前端（Vue 3 + TypeScript + Element Plus）
│   ├── package.json
│   ├── nuxt.config.ts
│   └── app/
├── docs/                       # 项目文档
│   ├── PRD.md                  # 产品需求文档
│   ├── API.md                  # 接口文档
│   ├── ARCHITECTURE.md         # 架构设计文档
│   └── DATABASE.md             # 数据库设计文档
├── docker-compose.yml          # 完整开发环境（MySQL + Redis + Milvus + etcd + MinIO）
├── .gitignore                  # 全局忽略配置
└── README.md                   # 项目说明（本文件）
```

---

## 🚀 快速启动

### 前置要求

| 工具 | 版本 | 说明 |
|------|------|------|
| Java | 21+ | 后端运行环境 |
| Maven | 3.9+ | 后端构建工具 |
| Node.js | 20+ | 前端运行环境 |
| pnpm | 8.x+ | 前端包管理器 |
| Docker | 24+ | 容器化环境（可选，用于完整服务） |

### 1. 启动后端服务

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

后端服务默认运行在 `http://localhost:8080`

### 2. 启动前端服务

```bash
cd frontend
pnpm install
pnpm dev
```

前端服务默认运行在 `http://localhost:3000`

### 3. 一键启动完整环境（含 MySQL + Redis + Milvus）

```bash
docker-compose up -d
```

> 首次启动会自动拉取镜像，耗时约 5-10 分钟，请耐心等待。

---

## 📚 技术栈

| 层级 | 技术 | 版本 |
|------|------|------|
| **后端框架** | Spring Boot | 4.1.0 |
| **AI 框架** | Spring AI | 2.0.0 GA |
| **Agent 引擎** | Spring AI Alibaba | 1.0 GA |
| **Java** | Java | 21 LTS |
| **向量数据库** | Milvus | 2.2.x |
| **关系数据库** | MySQL | 8.0 |
| **缓存** | Redis | 7.0 |
| **前端框架** | Nuxt.js | 4.5.1 |
| **UI 组件库** | Element Plus | 最新 |
| **状态管理** | Pinia | 最新 |
| **包管理器** | pnpm | 11.x |

---

## 📖 相关文档

- [产品需求文档（PRD）](./docs/PRD.md)
- [接口文档（API）](./docs/API.md)
- [架构设计文档（ARCHITECTURE）](./docs/ARCHITECTURE.md)
- [数据库设计文档（DATABASE）](./docs/DATABASE.md)
- [8 周开发排期](./docs/SPRINT.md)

---

## 🧑‍💻 开发者

**王积学**（GitHub: [shizixuan-ai](https://github.com/shizixuan-ai)）

- 7 年+ Java 后端开发经验
- 2026 年完成从"Java 后端"到"AI Agent 应用架构师"转型
- 项目覆盖：Java + RAG + Multi-Agent + MCP + Harness 六大核心方向

---

## 📄 License

MIT License
```