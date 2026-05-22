# QuickInsight 碎片化知识阅读平台

## 项目简介

QuickInsight 是一个智能碎片化知识阅读平台，能够将用户上传的长篇文本（如十万字论文、百万字小说）通过 AI 分析提炼，压缩至正常人在 10 分钟以内可读完的篇幅，并以沉浸式信息流进行展示。

## 核心特性

- **智能摘要生成**：支持学术论文、小说、通用文章等多种文本类型的智能压缩
- **多AI模型调度**：集成 DeepSeek、Kimi、智谱清言等多个 AI 服务
- **沉浸式阅读体验**：类似 TikTok 的卡片式信息流展示
- **个性化推荐**：基于内容向量和协同过滤的混合推荐算法

## 技术架构

```
[前端 Vue.js/PWA] -> [API Gateway] -> [文件服务] -> [智能处理引擎] -> [用户服务] -> [推荐服务]
```

### 技术栈

- **前端**: Vue 3 + TypeScript + Vite + Tailwind CSS + PWA
- **后端**: Python + FastAPI
- **数据库**: PostgreSQL + MongoDB + Redis
- **消息队列**: RabbitMQ + Celery
- **AI服务**: DeepSeek, Kimi, GLM
- **容器化**: Docker + Docker Compose

---

## 项目开发状态

### 已完成的功能模块

| 模块 | 说明 | 状态 |
|------|------|------|
| **后端API服务** | FastAPI框架，包含认证、文档上传、摘要管理等端点 | ✅ 完成 |
| **数据库模型** | PostgreSQL用户/文档/摘要模型 + MongoDB内容存储 + Redis缓存 | ✅ 完成 |
| **文本分类器** | 智能识别学术论文、小说、通用文章 | ✅ 完成 |
| **AI引擎调度器** | 支持DeepSeek、Kimi、智谱GLM多模型调度 | ✅ 完成 |
| **Prompt工程管理** | 可配置的YAML模板系统 | ✅ 完成 |
| **文件解析器** | 支持TXT、PDF、DOCX、EPUB格式 | ✅ 完成 |
| **异步任务处理** | Celery + RabbitMQ任务队列 | ✅ 完成 |
| **前端Vue 3应用** | Vite + TypeScript + Pinia状态管理 | ✅ 完成 |
| **核心阅读器组件** | 自动滚动、速度调节、进度记录 | ✅ 完成 |
| **响应式信息流** | TikTok风格的卡片式阅读体验 | ✅ 完成 |
| **Docker容器化** | API/Worker/Frontend完整配置 | ✅ 完成 |
| **部署文档** | API文档、部署指南、项目结构说明 | ✅ 完成 |

### 已实现的文件结构

```
quickinsight/
├── api/                          # 后端 API 服务 ✅
│   ├── app/
│   │   ├── api/v1/               # API 路由 (auth, documents, summaries, health)
│   │   ├── core/                 # 核心配置 (config, security, logging, deps)
│   │   ├── models/               # 数据库模型 (user, document, summary, reading_session)
│   │   ├── schemas/              # Pydantic 模式 (user, document, summary)
│   │   ├── db/                   # 数据库连接 (PostgreSQL, MongoDB, Redis)
│   │   └── main.py               # FastAPI 应用入口
│   └── requirements.txt
├── frontend/                     # 前端应用 ✅
│   ├── src/
│   │   ├── views/                # 页面视图 (Home, Feed, Reader, Upload, Profile)
│   │   ├── router/               # 路由配置
│   │   ├── stores/               # Pinia 状态管理 (reading store)
│   │   ├── api/                  # API 客户端
│   │   └── styles/               # 全局样式
│   ├── package.json
│   └── vite.config.ts
├── worker/                       # 异步任务处理器 ✅
│   ├── tasks/
│   │   ├── celery_app.py         # Celery 应用配置
│   │   └── summarize_task.py     # 文档摘要任务
│   └── requirements.txt
├── services/                     # 核心业务服务 ✅
│   ├── classifier/               # 文本分类器
│   ├── ai_engine/                # AI 引擎调度
│   ├── prompt_engine/            # Prompt 管理
│   └── processor/                # 文件处理
├── config/prompts/               # Prompt 模板配置 ✅
├── docker/                       # Docker 配置 ✅
│   ├── api/Dockerfile
│   ├── worker/Dockerfile
│   └── frontend/Dockerfile
├── docs/                         # 文档 ✅
│   ├── API.md                    # API 接口文档
│   ├── DEPLOYMENT.md             # 部署指南
│   └── PROJECT_STRUCTURE.md      # 项目结构说明
├── docker-compose.dev.yml        # 开发环境配置 ✅
└── docker-compose.prod.yml       # 生产环境配置 ✅
```

---

## 快速开始

### 前置要求

- Python 3.11+
- Node.js 18+
- Docker & Docker Compose
- PostgreSQL 15+
- Redis 7+

### 环境配置

复制 `.env.example` 到 `.env` 并填写配置：

```bash
cp .env.example .env
```

### 本地开发

1. **启动基础设施服务：**

```bash
docker-compose -f docker-compose.dev.yml up -d postgres redis rabbitmq mongodb
```

2. **启动后端 API：**

```bash
cd api
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

访问 API 文档：http://localhost:8000/docs

3. **启动异步任务处理器：**

```bash
cd worker
pip install -r requirements.txt
celery -A tasks.celery_app worker --loglevel=info
```

4. **启动前端开发服务器：**

```bash
cd frontend
npm install
npm run dev
```

访问前端：http://localhost:5173

### Docker 部署

```bash
docker-compose -f docker-compose.prod.yml up -d
```

---

## 下一步工作

### 必需项 (MVP 完成)

| 任务 | 优先级 | 说明 | 状态 |
|------|--------|------|------|
| **用户认证实现** | 高 | 实现真实的注册/登录逻辑，连接数据库 | ✅ 完成 |
| **AI API 密钥配置** | 高 | 配置 DeepSeek/Kimi/智谱 API 密钥并测试 | 待配置 |
| **数据库迁移** | 高 | 使用 Alembic 创建数据库表结构 | ✅ 完成 |
| **文件上传接口** | 高 | 完善文件上传、保存逻辑 | ✅ 完成 |
| **摘要生成测试** | 高 | 端到端测试文档摘要生成流程 | 待测试 |
| **前端登录/注册页面** | 高 | 实现用户登录注册界面 | ✅ 完成 |
| **前端路由保护** | 高 | 未登录用户跳转到认证页 | ✅ 完成 |
| **前端API客户端** | 高 | 完整的 API 调用方法 | ✅ 完成 |

### 功能完善

| 任务 | 优先级 | 说明 |
|------|--------|------|
| **推荐算法** | 中 | 实现基于内容相似度的推荐 |
| **WebSocket 通知** | 中 | 实现实时处理进度推送 |
| **阅读统计** | 中 | 记录用户阅读行为数据 |
| **书签功能** | 低 | 实现书签增删改查 |
| **主题切换** | 低 | 实现深色/浅色主题切换 |

### 测试与优化

| 任务 | 优先级 | 说明 |
|------|--------|------|
| **单元测试** | 中 | 为核心模块编写单元测试 |
| **集成测试** | 中 | API 端到端测试 |
| **性能优化** | 低 | 数据库查询优化、缓存策略 |
| **错误处理** | 中 | 完善异常处理和错误提示 |

### 部署与运维

| 任务 | 优先级 | 说明 |
|------|--------|------|
| **监控配置** | 中 | Prometheus + Grafana 监控 |
| **日志聚合** | 低 | ELK 或 Loki 日志收集 |
| **CI/CD** | 中 | GitHub Actions 自动化部署 |
| **备份策略** | 高 | 数据库备份与恢复方案 |

---

## API 文档

启动服务后访问：
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

主要端点：

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/auth/register` | 用户注册 |
| POST | `/api/v1/auth/login` | 用户登录 |
| GET | `/api/v1/auth/me` | 获取当前用户信息 |
| POST | `/api/v1/documents/upload` | 上传文档 |
| GET | `/api/v1/documents` | 获取文档列表 |
| GET | `/api/v1/summaries/feed` | 获取推荐信息流 |
| GET | `/api/v1/summaries/{id}` | 获取摘要详情 |
| POST | `/api/v1/summaries/{id}/bookmark` | 切换书签 |

详细 API 文档请查看 [docs/API.md](docs/API.md)

---

## 开发路线图

### Phase 1: MVP (Weeks 1-6)
- [x] 核心架构设计与基础框架搭建
- [x] 基础文件上传与解析 (支持 TXT, PDF)
- [x] 多 AI 模型调度器
- [x] 基础阅读器界面
- [ ] 用户认证系统 (待实现真实逻辑)

### Phase 2: 核心智能 (Weeks 7-12)
- [x] 多 AI 模型调度器 (DeepSeek, Kimi, 智谱)
- [x] 高级文本分类器
- [x] 模板化摘要系统
- [x] 交互式阅读器 (自动滚动、速度调节)
- [ ] 基础推荐算法 (待实现)

### Phase 3: 体验优化 (Weeks 13-18)
- [ ] PWA 离线支持
- [ ] 高级推荐系统
- [ ] 社交功能 (评论、分享)
- [ ] 浏览器扩展
- [ ] 移动端应用

### Phase 4: 规模化 (Weeks 19-24)
- [ ] 多租户支持
- [ ] API 开放平台
- [ ] 数据分析后台
- [ ] 国际化支持

---

## 贡献指南

欢迎贡献！请查看 [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) 了解开发环境设置。

提交规范：
```
feat: 新功能
fix: 修复bug
docs: 文档更新
style: 代码格式
refactor: 重构
test: 测试相关
chore: 构建/工具相关
```

---

## 许可证

MIT License

---

## 联系方式

- 项目主页: https://github.com/yourusername/quickinsight
- 问题反馈: https://github.com/yourusername/quickinsight/issues

---

## 附录

### 相关文档

- [API 文档](docs/API.md) - 完整的 API 接口说明
- [部署指南](docs/DEPLOYMENT.md) - 详细的部署步骤
- [项目结构](docs/PROJECT_STRUCTURE.md) - 代码结构说明
- [开发说明书](碎片化知识阅读平台开发说明书.md) - 原始需求文档

### 技术支持

如遇问题，请：
1. 查看相关文档
2. 搜索已有 Issues
3. 创建新 Issue 并附上详细描述
