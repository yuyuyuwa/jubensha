# 后端依赖名称规划清单（实施计划步骤 3）

本清单仅列出计划用于后端的依赖**名称**，不包含任何安装命令，完全符合 PRD 与技术栈约束。

## 核心 Web 框架与运行环境
- fastapi
- uvicorn

## ORM 与数据库访问
- sqlalchemy

> 说明：SQLite 使用 Python 标准库自带的 `sqlite3` 模块配合 SQLAlchemy，无需额外第三方驱动。

## 请求体验与工具类依赖
- pydantic
- python-multipart

> 说明：上述依赖用于请求体数据校验和表单 / 文件上传处理，不引入除 FastAPI 生态外的其他 Web 框架。

