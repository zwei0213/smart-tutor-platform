# 知心智学 · 智能学习平台 (v1.0)

- **GitHub 仓库**：https://github.com/zwei0213/smart-tutor-platform

## 一、目录结构与文档导航

```text
├── AGENTS.md                                    # 架构边界与 API 工程规范
├── .agents/skills/                              # 辅助开发 Agent Skills
├── contracts/                                   # OpenAPI 3.1.0 契约文档与 Mock 服务
├── ai-tutor-service/                            # 独立 AI 助教与推理微服务 (Port 8001)
├── platform-backend/                            # 业务后端服务 (Port 8000, SQLite / PostgreSQL)
├── platform-frontend/                           # 前端门户与三端工作台 (Vue 3 + Nginx)
├── deploy/monitoring/                           # Prometheus 采集与告警规则配置
├── scripts/                                     # 密钥初始化 (init-prod-env.py) 与本地启动 (start-dev.ps1)
├── docs/
│   ├── production-deployment-guide.md           # Docker Compose / Staging / HTTPS / 监控与备份运维手册
│   ├── api-redesign-specification.md            # HTTP API 工程规范与全量平面说明
│   ├── feature-technology-breakdown.md          # 全平台各模块技术选型、数据模型与实现拆解
│   ├── architecture-and-maintainers-guide.md    # 代码分层架构与二次开发维护指南
│   └── ai-v1-evaluation-report.md               # AI 助教服务 V1.0 策略参数与能力评估说明
├── docker-compose.yml                           # 生产编排 (PostgreSQL 16 + 双后端 + Nginx)
└── docker-compose.staging.yml                   # Staging 覆盖编排 (含 Prometheus 监控 profile)
```

---

## 二、部署与启动指南

### 1. 服务器 Docker Compose 部署（推荐）

完整服务器上线步骤、Staging 编排、HTTPS 证书配置、Prometheus 监控与 PostgreSQL 备份方案详见 **[docs/production-deployment-guide.md](./docs/production-deployment-guide.md)**：

```bash
# 1. 生成 256-bit 随机生产密钥与初始超级管理员强密码（首次运行将在终端打印初始密码）
python3 scripts/init-prod-env.py --domain https://learn.your-company.com

# 2. 编辑 .env 填入有效的 DASHSCOPE_API_KEY 后，一键构建并启动集群
docker compose up --build -d
```

### 2. Windows 本地联调启动

前置条件：项目根目录已准备 `.venv` Python 虚拟环境，且 `platform-frontend/` 已通过 `pnpm install` 安装前端依赖。

```powershell
# 自动生成本地 .env（含默认 admin 密码输出），并依次拉起 8001 / 8000 / 5173 三端服务
.\scripts\start-dev.ps1
```

启动后访问 `http://localhost:5173`：
- 使用终端打印的初始超级管理员账号（默认 `admin`）登录管理后台，在「AI 与安全设置」中配置大模型 API Key，并审批教师资质、导入账号或审核课程上架；
- 师生也可直接在门户登录页切换至 **「注册新账号」** 自助注册（学生注册即用，教师注册后需管理员审核通过）。

### 3. 契约与构建快速校验

```powershell
# 前端生产构建校验
pnpm --dir platform-frontend build
```
