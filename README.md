# 智面 — AI 智能面试平台

基于大语言模型的在线面试模拟系统，支持简历解析、智能出题、多轮对话评估、实时流式反馈。

## 功能特性

- **简历智能解析**：上传 PDF 简历，AI 自动提取关键信息并结构化
- **自适应出题**：根据目标岗位（实习/正式）自动调整面试难度和提问方向
- **多轮对话面试**：模拟真实面试场景，逐题问答，实时评分
- **流式评语输出**：基于 SSE 协议，AI 评语逐字推送，无需等待
- **综合评估报告**：面试结束后自动生成多维度能力分析
- **后台管理系统**：用户管理、面试记录查看、数据统计

## 技术架构

```
Vue 3 前端 → FastAPI 后端 → DeepSeek API
                ├── PostgreSQL（业务数据）
                ├── Redis（缓存/消息队列）
                ├── Celery（异步任务）
                └── Docker Compose（容器编排）
```

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端框架 | FastAPI（全链路异步） |
| 前端框架 | Vue 3 + Vite |
| AI 模型 | DeepSeek API（兼容 OpenAI SDK） |
| 数据库 | PostgreSQL 16 |
| 缓存/队列 | Redis 7 + Celery |
| ORM | SQLAlchemy 2.0（async + asyncpg） |
| 认证 | JWT 无状态认证 |
| 部署 | Docker + Docker Compose |

## 快速开始

### 环境要求

- Docker Desktop 4.x+
- Node.js 18+
- DeepSeek API Key

### 启动后端

```bash
cd ai-interview-backend
cp .env.example .env          # 填入 DEEPSEEK_API_KEY
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build
docker exec -it ai-interview-app alembic upgrade head
docker exec -it ai-interview-app python scripts/create_first_admin.py
```

### 启动前端

```bash
cd ai-interview-frontend && npm install && npm run dev   # 用户端 :3000
cd ai-interview-admin && npm install && npm run dev      # 后台管理 :3001
```

### 访问地址

| 端 | 地址 |
|------|------|
| 用户端 | http://localhost:3000 |
| 后台管理 | http://localhost:3001 |
| API 文档 | http://localhost:8006/docs |

### 测试账号

| 角色 | 邮箱 | 密码 |
|------|------|------|
| 管理员 | admin@ai-interview.com | ai-interview&admin |
| 用户 | 前端自行注册 | — |

## 项目结构

```
├── ai-interview-backend/     # FastAPI + Docker
│   ├── app/
│   │   ├── api/              # client(用户端) + backoffice(管理端) 双端 API
│   │   ├── services/         # 业务逻辑层（AIService, InterviewService）
│   │   ├── models/           # SQLAlchemy ORM
│   │   ├── schemas/          # Pydantic 数据校验
│   │   ├── core/             # 配置 + JWT + 日志
│   │   └── route/            # 路由注册中心
│   └── docker-compose.yml
├── ai-interview-frontend/    # Vue 3 用户端
└── ai-interview-admin/       # Vue 3 后台管理
```

## 设计亮点

- **全链路异步**：FastAPI + SQLAlchemy async + asyncpg + AsyncOpenAI，单线程高并发
- **SSE 流式传输**：AI 评语实时推送，用户体验流畅
- **AIService 统一封装**：Prompt 工程控制 AI 输出结构化 JSON，支持一键切换模型
- **状态机管理**：面试生命周期从 in_progress 到 completed 的完整状态流转
- **连接池优化**：pool_size=20 + pool_pre_ping + pool_recycle，避免连接泄漏
- **对话历史截断**：保留最近 6 条消息控制 Token 用量，降低 API 成本

## License

MIT
