# 📚 EduAI - 智能教育助手

EduAI 是一个基于 DeerFlow 改造的智能教育助手，专为教育场景设计的 AI 助手，支持备课、查数据、批阅等教育相关功能。

## 功能特性

- 📝 **智能备课**：帮助教师快速生成教学大纲、课件内容、练习题等
- 📊 **数据查询**：智能检索教育数据、学生成绩、考试分析等
- ✍️ **智能批阅**：自动批改作业、试卷，提供详细反馈
- 💬 **教学对话**：支持与 AI 进行教学相关的问答和讨论
- 🤖 **多模态交互**：支持文本、图片、文件等多种输入方式

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/ly-wang19/EduAI.git
cd EduAI
```

### 2. 配置环境

运行设置向导：

```bash
make setup
```

### 3. 启动服务

**Docker 开发模式**（推荐）：

```bash
make docker-start
```

**本地开发模式**：

```bash
make dev
```

### 4. 访问应用

打开浏览器访问：**http://localhost:3000**

## 端口配置

EduAI 使用以下端口配置：

| 服务 | 端口 | 说明 |
|------|------|------|
| **前端访问** | **3000** | 用户访问入口 |
| Gateway API | 8888 | 内部 API 服务 |
| LangGraph | 2025 | Agent 运行时 |
| Provisioner | 8002 | Sandbox 管理 |

可通过 `PORT` 环境变量修改前端访问端口：
```bash
PORT=8080 make docker-start  # 访问 http://localhost:8080
```

## 教育功能模块

### 备课助手

- 生成教学大纲
- 制作课件内容
- 设计练习题和测试题
- 教学资源推荐

### 数据查询

- 学生成绩分析
- 考试统计报表
- 学习进度跟踪
- 知识点掌握情况

### 智能批阅

- 作业自动批改
- 主观题评分
- 错误分析
- 个性化反馈建议

## 配置说明

详细配置请参考 [配置指南](backend/docs/CONFIGURATION.md)

## 技术架构

EduAI 基于 [DeerFlow](https://github.com/bytedance/deer-flow) 框架构建，采用以下技术栈：

- **后端**：Python + FastAPI + LangGraph
- **前端**：Next.js + React
- **容器化**：Docker + Docker Compose
- **AI 模型**：支持多种 LLM（OpenAI、Claude、DeepSeek 等）

## 贡献指南

欢迎贡献代码！请查看 [CONTRIBUTING.md](CONTRIBUTING.md) 了解详细信息。

## 许可证

本项目基于 MIT 许可证开源。

## 致谢

感谢 [DeerFlow](https://github.com/bytedance/deer-flow) 项目提供的技术基础。
