# 学生信息管理服务 (Student Ledger API)

一个基于 Django 和 Django REST Framework 构建的高效、简洁的学生信息管理 API 服务，支持完整的 CRUD 操作。

## 快速开始

### 1. 安装依赖
```bash
pip install -r requirements.txt
```

### 2. 数据库迁移
```bash
python config/student_service.py makemigrations
python config/student_service.py migrate
```

### 3. 启动服务
```bash
python config/student_service.py runserver
```
服务启动后，可通过浏览器或接口测试工具访问 `http://127.0.0.1:8000/api/students/`。