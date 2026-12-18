# 宿命之下（FateBound）· ai-narrative-engine

**简体中文** | [English](./README.en.md) | [在线演示](https://story.justvibe.cloud/)

> **《宿命之下 (FateBound)》** — A full-stack LLM-driven interactive narrative & text-adventure engine built with Go (Gin, GORM, WebSocket) and Vue 3 (TypeScript, Pinia, Element Plus), featuring modular story mods (`FateBound`), entity/state management, long-context compression, narrative validation, and multi-provider AI routing.

基于 **Go + Vue 3** 构建的 AI 交互式叙事与文字冒险游戏 **《宿命之下（FateBound）》** 及其底层叙事引擎。与普通单轮套壳对话不同，本项目在服务端独立设计了**游戏状态机、实体管理、长上下文记忆压缩、叙事一致性校验与可插拔模组（Mod）加载器**，内置完整的《宿命之下（`mods/FateBound`）》玄幻文字冒险剧本与暗黑仙侠主题前端，支持多大模型 Provider 动态切换与 WebSocket 实时交互。

---

## 系统架构

```mermaid
flowchart LR
  FE["Vue 3.5 + TypeScript<br/>Pinia + Element Plus + Marked"] -->|HTTP / WebSocket| API["Go Backend :8182<br/>Gin + JWT/OAuth + CORS"]
  API --> Engine["Game Engine Core"]
  subgraph Engine["Game Engine (backend/game_engine)"]
    Mod["Mod Loader<br/>剧本/模组配置加载"]
    State["State Manager<br/>剧情状态与阶段推进"]
    Entity["Entity Manager<br/>角色/物品/关系实体"]
    Comp["Compression Manager<br/>长上下文摘要与压缩"]
    Valid["Narrative Validator<br/>输出结构与规则校验"]
  end
  API --> Router["Multi-Provider AI Router<br/>OpenAI / Anthropic / Google / Custom"]
  API --> DB["SQLite (GORM)<br/>会话/存档/用户/模型配置"]
```

---

## 核心特性

- **模组化剧本引擎（`mod_loader.go`）**：世界观、数值规则、开场事件与角色模板以独立模组目录挂载（如 `./mods`），支持热扩展不同题材剧本。
- **结构化状态与实体管理（`state_manager.go` / `entity_manager.go`）**：将 LLM 自由文本输出与确定性游戏状态解耦，持久化追踪角色属性、场景、物品与关系变化（含单元测试）。
- **长对话上下文压缩（`compression_manager.go`）**：随着回合数增长自动压缩历史记忆，在控制 Token 成本的同时保留关键剧情事实。
- **叙事校验与兜底（`narrative_validator.go`）**：对模型生成的剧情与状态更新指令进行格式/逻辑校验，减少幻觉导致的存档错乱。
- **多模型 Provider 与管理后台**：内置 OpenAI / Anthropic / Google 及兼容接口配置、JWT + OAuth 鉴权、后台模型/提供商管理与 Docker Compose 一键部署。

---

## 技术栈

| 层级 | 技术选型 |
| :--- | :--- |
| 后端 | Go 1.24、Gin、GORM + SQLite、Gorilla WebSocket、JWT |
| 前端 | Vue 3.5、TypeScript 5.6、Vite 6、Pinia、Vue Router、Element Plus、Marked |
| 部署 | Docker、Docker Compose（健康检查 + 只读 Mod 挂载）、Nginx |

---

## 目录结构

```text
.
├── backend/
│   ├── main.go                 # 服务入口、CORS 与端口监听 (:8182)
│   ├── game_engine/            # 核心叙事引擎（状态/实体/压缩/校验/模组加载）
│   ├── controllers/            # game / chat / ai / provider / model / auth / admin
│   ├── services/               # 模型调用与业务编排服务
│   ├── models/                 # GORM 数据模型与自动迁移
│   └── routes/                 # REST 与 WebSocket 路由注册
├── frontend/                   # Vue 3 + TypeScript 前端应用
├── mods/                       # 剧本模组目录（容器只读挂载）
├── deploy/                     # Nginx 反向代理配置示例
├── docker-compose.yml          # 前后端编排与健康检查
└── DEPLOYMENT.md               # 生产部署与运维手册
```

---

## 本地运行

### 1. 准备环境变量

```bash
cp .env.example .env
# 按需填写 JWT_SECRET 与任一模型 API Key（OPENAI_API_KEY / ANTHROPIC_API_KEY / GOOGLE_API_KEY）
```

### 2. 方式一：Docker Compose 一键启动（推荐）

```bash
docker compose up -d --build
```

- 前端：`http://localhost:3000`
- 后端：`http://localhost:8182`（健康检查：`/health`）

### 3. 方式二：本地开发模式

```bash
# 启动 Go 后端
cd backend
go run main.go

# 新开终端启动前端
cd frontend
npm install
npm run dev
```

---

## 运行测试

```bash
cd backend
go test ./...
```

---

## License

MIT
