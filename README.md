# EduAgent — 教育场景的 AI 多智能体辅助平台

> 面向教育培训机构的 AI 原生教学辅助系统。  
> 基于 **LangChain 1.2.10 + LangGraph 1.0.9 + FastAPI** 构建，核心大模型为 **DeepSeek-V3 / DeepSeek-Coder-V2**。

---

## 项目背景

教培机构每天面对四类重复性高、耗费师资的业务：

| 场景 | 痛点 |
|------|------|
| 学员答疑 | 同类问题反复出现，老师精力有限 |
| 试卷批改 | 量大、主观题评分容易不一致 |
| 简历审查 | 老师无暇逐份精读打分 |
| 技术面试 | 缺少随时可陪练并给出专业反馈的「面试官」 |

EduAgent 将这四类业务分别封装为独立的 AI Agent，每个 Agent 融合了企业私有知识、内置了完整业务流程、并配备了工程化容错机制。

---

## 四大核心 Agent

| Agent | 业务能力 | 核心技术范式 |
|-------|---------|------------|
| **智能问答（QA）** | 基于课程知识库实时答疑 | RAG 混合检索 + BGE-M3 + Reranker 精排 + SSE 流式 |
| **试卷批改（Exam）** | 自动批改选择题 / 简答题 / 编程题 | 三轨并行批改 + HitL 教师确认环 |
| **简历审查（Resume）** | 六维度评分并给出改进建议 | PDF 解析 + 结构化抽取 + 多维度并行评分 |
| **模拟面试（Interview）** | 五阶段全程技术面试陪练 | 状态机对话 + Think Tool 双轨质量评估 |

四个 Agent 之上由 **Orchestrator 编排层**统一做意图路由与多 Agent 串联 Pipeline。

---

## 技术栈

| 层面 | 选型 |
|------|------|
| 开发语言 | Python 3.11（严格锁定） |
| Web 框架 | FastAPI + SSE-Starlette |
| Agent 框架 | LangChain 1.2.10 + LangGraph 1.0.9 |
| 主力大模型 | DeepSeek-V3（问答 / 简历 / 面试）|
| 代码批改模型 | DeepSeek-Coder-V2 |
| 向量数据库 | Milvus |
| 关系数据库 | PostgreSQL + SQLAlchemy（全异步）|
| 缓存 | Redis |
| 对象存储 | MinIO |
| 嵌入模型 | BGE-M3（进程内，dense + sparse 双输出）|
| 精排模型 | BGE-Reranker-large（进程内）|
| 意图分类 | MiniLM-L6-v2（进程内）|
| 前端 | Vue3 + TypeScript + Element Plus |

> BGE-M3、BGE-Reranker、MiniLM **三个本地模型均为进程内调用**，无需单独起服务，启动时随后端进程并行预热。

---

## 系统架构

```
┌─────────────────────────────────────────────────┐
│              前端层   Vue3 SPA (:3000)            │
└────────────────────┬────────────────────────────┘
                     │ HTTP / SSE
┌────────────────────▼────────────────────────────┐
│            API 层   FastAPI (:8000)              │
│          JWT 鉴权 / SSE 流式 / 文件上传            │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│          编排层   Orchestrator                   │
│    MiniLM 意图识别 → 单 Agent 路由 / Pipeline     │
└──────┬───────────┬───────────┬───────────┬──────┘
       │           │           │           │
  ┌────▼───┐  ┌───▼────┐  ┌───▼────┐  ┌───▼──────┐
  │  QA    │  │  Exam  │  │Resume  │  │Interview │  ← LangGraph StateGraph × 4
  │ Agent  │  │ Agent  │  │ Agent  │  │  Agent   │
  └────────┘  └────────┘  └────────┘  └──────────┘
                       公共层
       ├── LLM Factory（DeepSeek API 统一封装）
       ├── BGE-Reranker / MiniLM / MemorySaver
       └── MCP Server（知识库检索 + Web 搜索）
                     │
┌────────────────────▼────────────────────────────┐
│   数据层   PostgreSQL · Redis · Milvus · MinIO   │
└─────────────────────────────────────────────────┘
```

---

## 环境要求

- Python **3.11**（严格锁定，不兼容其他版本）
- Conda（推荐用于环境隔离）
- Docker & Docker Compose
- DeepSeek API Key

---

## 快速开始

### 1. 克隆项目 & 创建环境

```bash
git clone <repo-url>
cd EduAgent

conda create -n edu_agent python=3.11 -y
conda activate edu_agent
pip install -r requirments.txt
```

### 2. 配置环境变量

```bash
cp .env.example .env.local
```

打开 `.env.local`，填写必填项：

```ini
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxxxxxx
JWT_SECRET_KEY=any-random-secret-string
```

### 3. 启动基础设施

```bash
docker-compose --env-file .env.local up -d postgres redis minio etcd milvus langfuse
```

### 4. 初始化数据（首次运行）

```bash
python scripts/init_minio.py        # 创建 MinIO Bucket
python scripts/init_milvus.py       # 创建 Milvus Collection
python scripts/seed_data.py         # 写入测试用户与试卷数据
```

### 5. 验证环境

```bash
python scripts/verify_env.py
```

### 6. 启动后端

```bash
# 在项目根目录（EduAgent/）下执行
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

### 7. 启动前端

```bash
cd frontend
npm install
npm run dev
```

---

## 服务端口

| 服务 | 端口 | 说明 |
|------|------|------|
| FastAPI 后端 | **8000** | REST + SSE 接口，`/docs` 查看 Swagger |
| Vue3 前端 | **3000** | 学员 / 教师 / 管理员界面 |
| PostgreSQL | **5433** | 宿主机 5432 已占用，隔离到 5433 |
| Redis | **6380** | 宿主机 6379 已占用 |
| MinIO API | **9002** | 宿主机 9000 已占用 |
| MinIO 控制台 | **9003** | 对象存储管理 |
| Milvus | **19531** | 宿主机 19530 已占用 |
| Langfuse | **3001** | LLM 调用追踪与可观测性 |

> 所有连接配置统一从 `.env.local` 读取，**禁止硬编码端口号**。

---

## 访问地址 & 测试账号

| 地址 | 说明 |
|------|------|
| http://localhost:3000 | 前端应用 |
| http://localhost:8000/docs | FastAPI 接口文档（Swagger） |
| http://localhost:3001 | Langfuse 可观测性平台 |
| http://localhost:9003 | MinIO 控制台 |

| 角色 | 密码 |
|------|------|
| student | Student@123456 |
| teacher | Teacher@123456 |
| admin | Admin@123456 |

---

## 目录结构

```
EduAgent/
├── backend/
│   ├── main.py                 
│   ├── config.py               
│   ├── dependencies.py        
│   ├── api/v1/                
│   ├── agents/                 
│   │   ├── qa/                
│   │   ├── exam/
│   │   ├── resume/
│   │   └── interview/
│   ├── core/
│   │   ├── llm_factory.py     
│   │   ├── orchestrator.py     
│   │   ├── knowledge_base.py   
│   │   ├── reranker.py          
│   │   ├── memory.py            
│   │   └── retry.py             
│   ├── db/migrations.py       
│   └── mcp/                     
├── frontend/src/
│   ├── views/                   
│   ├── api/                     
│   └── stores/                 
├── models/                     
│   ├── reranker/bge-reranker-large/
│   ├── classifier/all-MiniLM-L6-v2/
│   └── embedding/bge-m3/
├── scripts/
│   ├── init_milvus.py          
│   ├── seed_data.py             
│   ├── build_knowledge_base.py 
│   └── verify_env.py            
├── tests/                       
├── requirments.txt
├── docker-compose.yml
└── .env.example
