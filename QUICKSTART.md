# QuickInsight 快速启动指南

## 环境要求

- Python 3.11+
- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- RabbitMQ (可选，用于异步任务)

## 1. 配置 API 密钥

在 `api/.env` 文件中填入你的 AI API 密钥：

```bash
# DeepSeek API (推荐)
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxx

# Kimi API (可选)
KIMI_API_KEY=sk-xxxxxxxxxxxx

# 智谱 AI (可选)
ZHIPU_API_KEY=xxxxxxxxxxxx
```

获取 API 密钥：
- DeepSeek: https://platform.deepseek.com/
- Kimi (Moonshot): https://platform.moonshot.cn/
- 智谱 AI: https://open.bigmodel.cn/

## 2. 启动后端服务

```bash
cd api

# 创建虚拟环境
python -m venv venv
source venv/Scripts/activate  # Windows
# source venv/bin/activate  # Linux/Mac

# 安装依赖
pip install -r requirements.txt

# 运行数据库迁移
alembic upgrade head

# 启动 API 服务
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## 3. 启动前端服务

```bash
cd frontend

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

## 4. 启动 Celery Worker (可选)

```bash
cd worker
celery -A tasks.celery_app worker --loglevel=info
```

## 5. Docker 启动 (推荐用于生产)

```bash
docker-compose -f docker-compose.prod.yml up -d
```

## 验证安装

1. 打开 http://localhost:5173
2. 注册账号
3. 上传文档
4. 等待处理完成
5. 开始阅读

## 常见问题

### Q: 文档上传后一直显示处理中
A: 检查是否启动了 Celery Worker 和 RabbitMQ

### Q: API 返回 401 错误
A: 检查 Token 是否过期，重新登录

### Q: 摘要生成失败
A: 检查 AI API 密钥是否配置正确