# SmartVoyage 多智能体协作出行助手

基于 **A2A + MCP** 的多智能体出行助手：主控 `ChatService` 经 A2A 路由天气、票务、行程 3 个独立子代理，各子代理经 MCP 调用工具，对接 MySQL 业务库与 Milvus 旅游团向量检索；支持 Planning + ReAct 混合编排与三层记忆持久化。

> 说明：本项目基于课程项目框架进行二次开发与优化。个人主要工作包括工具参数 Schema 治理（Pydantic + StructuredTool）、天气子代理 A2A 状态判定修复、规划路由与并发优化、记忆持久化与旅游团 RAG 入库重构等。

## 核心能力

- **A2A + MCP 协作**：主控经 AgentNetwork 路由 3 个独立子代理（天气 / 票务 / 行程），子代理经 MCP 工具对接 MySQL 与 Milvus 向量检索。
- **三层记忆**：基于 MySQL 的 10 轮短期窗口、用户偏好画像与实体历史，持久化并在重启后自动加载。
- **规划路由与并发优化**：Planning + ReAct 混合编排，启发式路由让单意图 / 独立意图跳过规划；复杂任务按步骤依赖分组，用 `asyncio.gather` 并发执行同组步骤。
- **工具 Schema 与状态机修复**：针对 MCP 桥接缺少参数 Schema 导致模型拼接字符串传参失败的问题，改用 Pydantic + StructuredTool 拆分结构化字段；修正天气子代理 A2A 状态判定，区分缺日期追问（`INPUT_REQUIRED`）与超范围无数据（`COMPLETED`），并补全 artifacts 防客户端重复执行。

## 架构

```mermaid
flowchart LR
    U[用户 / 前端 static] --> API[api_server.py<br/>FastAPI :8080]
    API --> CS[ChatService 主控<br/>意图路由 + Planning/ReAct + 记忆]
    CS -->|A2A :5005| W[天气子代理]
    CS -->|A2A :5006| T[票务子代理]
    CS -->|A2A :5007| TR[行程子代理]
    W -->|MCP :8002| WM[天气 MCP 工具]
    T -->|MCP :8001| TM[票务 MCP 工具]
    TR -->|MCP :8003| TRM[行程 MCP 工具]
    WM --> DB[(MySQL)]
    TM --> DB
    TRM --> DB
    TRM --> MV[(Milvus<br/>旅游团向量)]
    CS --> DB
```

| 服务 | 文件 | 端口 |
|---|---|---|
| 天气 MCP | `mcp_server/mcp_weather_server.py` | 8002 |
| 票务 MCP | `mcp_server/mcp_ticket_server.py` | 8001 |
| 行程 MCP | `mcp_server/mcp_trip_server.py` | 8003 |
| 天气子代理（A2A） | `a2a_server/weather_server.py` | 5005 |
| 票务子代理（A2A） | `a2a_server/ticket_server.py` | 5006 |
| 行程子代理（A2A） | `a2a_server/trip_server.py` | 5007 |
| 主控 API + 前端 | `api_server.py` | 8080 |

## 快速开始

环境要求：Python 3.11+、本地 MySQL、本地 Milvus（默认 `localhost:19530`）。

```bash
pip install -r requirements.txt
cp .env.example .env   # 填入自己的 Key 与数据库密码；或直接设置同名环境变量
```

> 注意：代码通过环境变量读取密钥（见 `config.py`），不会自动加载 `.env` 文件；请用 shell / IDE 的环境变量功能注入，或自行引入 `python-dotenv`。

初始化数据库与向量库：

```bash
mysql -u root -p < sql/create_all_tables.sql
mysql -u root -p travel_rag < sql/insert_may01_data.sql
python sql/init_tour_group_rag.py   # 旅游团数据向量化入库 Milvus
```

按顺序启动（每个服务一个终端；MCP 服务以 `SmartVoyage.` 包路径导入，请把本仓库克隆为名为 `SmartVoyage` 的目录，并从其父目录运行）：

```bash
python SmartVoyage/mcp_server/mcp_weather_server.py
python SmartVoyage/mcp_server/mcp_ticket_server.py
python SmartVoyage/mcp_server/mcp_trip_server.py
python SmartVoyage/a2a_server/weather_server.py
python SmartVoyage/a2a_server/ticket_server.py
python SmartVoyage/a2a_server/trip_server.py
python SmartVoyage/api_server.py   # 打开 http://127.0.0.1:8080
```

主要接口：`POST /api/chat`、`POST /api/chat/stream`、`GET /api/memory`、`GET /api/agents`。

## 环境变量

| 变量 | 说明 |
|---|---|
| `DASHSCOPE_API_KEY` | 大模型与 Embedding API Key（必填） |
| `QWEATHER_API_KEY` | 和风天气 API Key |
| `QWEATHER_API_HOST` | 和风天气 API Host（默认 `devapi.qweather.com`） |
| `MYSQL_HOST` / `MYSQL_USER` / `MYSQL_PASSWORD` / `MYSQL_DATABASE` | MySQL 连接（默认 localhost / root / 空 / travel_rag） |
| `MILVUS_HOST` | Milvus 地址（默认 localhost，端口 19530） |

## 项目结构

```text
SmartVoyage/
├── api_server.py        # FastAPI 入口：聊天、流式、记忆、代理状态接口
├── chat_service.py      # 主控：意图路由、Planning+ReAct、A2A 调度
├── memory.py            # 三层记忆：短期窗口 / 偏好画像 / 实体历史
├── main_prompts.py      # Prompt 模板
├── config.py            # 配置（密钥走环境变量）
├── a2a_server/          # 天气 / 票务 / 行程子代理（A2A）
├── mcp_server/          # 天气 / 票务 / 行程工具服务（MCP）
├── sql/                 # 建表、样例数据、旅游团 RAG 入库脚本
├── static/index.html    # 前端页面
└── utils/               # JSON 编码、天气数据抓取
```

## 已知限制

- 依赖本地 MySQL 与 Milvus，暂无 Docker Compose 一键部署。
- `requirements.txt` 未锁定版本，`langchain` / `python-a2a` 等库升级可能带来 API 变化。
- 票务与天气数据为样例 / 第三方 API 数据，不保证实时性。
