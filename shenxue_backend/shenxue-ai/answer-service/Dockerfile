# 使用官方 Python 镜像
FROM python:3.11-slim

# 防止 Python 生成 .pyc 文件
ENV PYTHONDONTWRITEBYTECODE=1

# 让 Python 输出实时刷新（日志友好）
ENV PYTHONUNBUFFERED=1

# 设置工作目录
WORKDIR /app

# 安装系统依赖（只保留必须）
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 先复制 requirements.txt（利用缓存）
COPY requirements.txt .

# 安装 Python 依赖
RUN pip install --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

# 复制项目代码
COPY app/ ./app/

# 创建非 root 用户（安全最佳实践）
RUN useradd -m appuser && chown -R appuser /app
USER appuser

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

# 暴露端口
EXPOSE 8000

# 开发模式启动（带 reload）
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]