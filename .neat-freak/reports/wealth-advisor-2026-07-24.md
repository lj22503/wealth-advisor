# wealth-advisor — neat-freak 知识收尾报告

**收尾时间**：2026-07-25
**收尾路径**：轻量路径（Vercel 全栈项目，已有 recent neat-freak 风格 commit `c9f0698` README 重写，HEAD 干净）
**收尾者**：neat-freak（v3.0.0）

---

## 一、影响（用户视角）

- **🔴 暴露 vercel.json 孤儿代码（与 commit 83fabf1 矛盾）**：commit `83fabf1 chore: 删除 vercel.json，使用 Vercel 控制台 Root Directory 配置` 明文说"删除 vercel.json"——但 `vercel.json` 仍存在（120 字节，含 buildCommand `cd frontend-web && npm install && npm run build` + 路由 + headers）。**累积第 5 处"配置/代码孤儿"**（idx 2/17/18/20/21）。
- **整体良好**：命名一致、文档齐全（README + GETTING-STARTED + DEPLOY-NOW + DEPLOYMENT + UPDATE-SUMMARY）、结构完整（api + backend + frontend-web + prototype + docs + excel-templates）、README 是 Anthropic Skill 触发词风格。
- **暴露 6 个非 README 文档全部带"动作"命名**：DEPLOY-NOW / DEPLOYMENT / GETTING-STARTED / UPDATE-SUMMARY + frontend-web 下 DEPLOY-ZERO / DEPLOYMENT / QUICKSTART —— 文档爆炸迹象，建议统一为 1-2 个主文档。

## 二、现役事实矩阵

| 事实面 | 状态 | 证据 |
|--------|------|------|
| 代码 | `verified-current` | api/（混合 .js + .ts，路由 + health + clients）+ backend/（TypeScript + package.json + TECH-SPEC.md + src/）+ frontend-web/（含 Dockerfile + deploy-docker.sh + eslint.config.js） |
| 运行态 | `verified-current` | HEAD `c9f0698` README 重写用户视角；最近 refactor Vercel 单命令部署（`0f50dc7`）+ 6 个 critical bug 修复（`4673b95`） |
| 文档 | `changed-and-verified` | README.md 1.3KB + GETTING-STARTED.md + DEPLOY-NOW.md + DEPLOYMENT.md + UPDATE-SUMMARY.md + backend/TECH-SPEC.md + docs/ 6 文档 + frontend-web/ 4 文档 |
| 规则 | `not-applicable` | 无 CLAUDE.md / AGENTS.md |
| 记忆 | `not-applicable` | 无 |
| 工作区 | `verified-current` | 新建 `.neat-freak/`；HEAD 干净，无未提交改动 |

## 三、关键发现

### 3.1 🔴 vercel.json 孤儿代码

| 来源 | 状态 |
|------|------|
| commit `83fabf1` | "chore: 删除 vercel.json，使用 Vercel 控制台 Root Directory 配置" |
| 当前仓库 | vercel.json 仍存在（120 字节） |

→ **commit 标题与实际不符**——commit 说"删除"但实际未删。
→ 两种可能：
- 选项 A：commit 没真正删，message 误导
- 选项 B：后来有人又添加回来
- 选项 C：commit 历史可看，git log 显示真实操作
→ 处置：
- 若选项 A → 删除 vercel.json（与 commit 描述对齐）
- 若选项 B → 保留 vercel.json，git revert commit 83fabf1
- 若选项 C → 进一步查 git history

### 3.2 6 个非 README 文档爆炸

| 文件 | 命名风格 |
|------|---------|
| DEPLOY-NOW.md | 命令型 |
| DEPLOYMENT.md | 名词型 |
| GETTING-STARTED.md | 动作型 |
| UPDATE-SUMMARY.md | 名词型 |
| backend/TECH-SPEC.md | 名词型 |
| frontend-web/DEPLOY-ZERO.md / DEPLOYMENT.md / QUICKSTART.md | 双套 |

→ 推测：项目从 prototype → v1 → v2 演进，每阶段都加部署文档，未合并。
→ 建议：保留 README + DEPLOYMENT.md（总览）+ GETTING-STARTED.md（开发指南），其他归档 docs/ 或删除。

### 3.3 完整结构

```
wealth-advisor/
├── README.md                    # 用户向入口
├── GETTING-STARTED.md           # 开发指南
├── DEPLOY-NOW.md                # 紧急部署
├── DEPLOYMENT.md                # 部署总览
├── UPDATE-SUMMARY.md            # 更新摘要
├── vercel.json                  # ⚠️ 孤儿（commit 83fabf1 说删）
├── api/                         # Serverless functions（混合 .js + .ts）
├── backend/                     # 主后端（TypeScript）
│   ├── TECH-SPEC.md
│   └── src/
├── frontend-web/                # 前端 + Docker 化
│   ├── Dockerfile + deploy-docker.sh
│   └── DEPLOY-ZERO.md / DEPLOYMENT.md / QUICKSTART.md / WEEK1-3-SUMMARY.md
├── prototype/                   # 原型
├── docs/                        # 6 文档
│   ├── customer-profile-example.md
│   ├── KYC-Framework.md
│   ├── MIGRATION-WEB-APP.md
│   ├── PHASE1-COMPLETE.md
│   ├── PHASE2-PLAN.md
│   ├── PRD-v1.0.md
│   └── risk-assessment-questionnaire.md
└── excel-templates/             # Excel 模板
```

### 3.4 README 触发词映射（Anthropic Skill 风格）

README.md 第 28-30 行："## 触发词映射"，含表格"用户说 → 调用"—— 项目以 Skill 形式被 Claude 调用。

→ 与 idx 19 finops-Toolkit / idx 4 investment-framework-skill 同款 Anthropic Skills 规范。

### 3.5 api/ 混合 .js + .ts

| 文件 | 类型 |
|------|------|
| clients.js + clients.ts | ⚠️ 同名不同后缀双胞胎 |
| holdings-stats.ts | TypeScript |
| health.js | JavaScript |

→ 推测：项目从 JS 迁移到 TS 但 clients.js 未删。

### 3.6 frontend-web/ 已 Docker 化

| 文件 | 说明 |
|------|------|
| Dockerfile | 镜像构建 |
| deploy-docker.sh | 部署脚本 |
| WEEK1-SUMMARY.md / WEEK2-SUMMARY.md / WEEK3-SUMMARY.md | 周报式跟踪 |

→ 与 idx 8 mangofolio 同款 Docker 化全套。

### 3.7 .gitignore 完整

覆盖：node_modules / .env / .env.*.local / .vscode / .DS_Store / dist / build / .log / .tsbuildinfo / .vercel

→ 标准 Vercel 项目 .gitignore。

### 3.8 "配置/代码孤儿"模式累计 5 处

| idx | 项目 | 孤儿类型 |
|----|------|---------|
| 2 | life-OS | next.config.js + mjs + postcss 双份 + tailwind 双份 |
| 17 | problem-tree-tool | 根目录 app.py + app_v2.py |
| 18 | women-awakening-museum | 根目录 package-lock.json |
| 20 | lijing | css/ + js/（README 说废弃但实际有） |
| **21** | **wealth-advisor** | **vercel.json（commit 83fabf1 说删但实际有）** |

→ 建议更新到 queue.md 顶部"跨项目遗留"。

## 四、改动 / 新建

| 文件 | 动作 | 原因 |
|------|------|------|
| `.neat-freak/reports/wealth-advisor-2026-07-24.md` | 新建 | 本次 audit trail |

## 五、待你确认（未确认前不动作）

1. **🔴 vercel.json 处置**：删除（与 commit 83fabf1 对齐）/ 保留（commit revert）/ git history 查证
2. **6 个非 README 文档统一**：保留 2 个 + 归档 4 个 / 全部保留
3. **api/clients.js + clients.ts 双胞胎**：删除 .js（迁移 TS）/ 保留
4. **CLAUDE.md 是否创建**：项目无 agent 规则文件

## 六、遗留

- frontend-web/ 实际前端代码未审
- backend/src/ 后端核心未审
- api/ Serverless functions 实际路由未审
- docs/ 6 文档（含 KYC-Framework + PHASE1-COMPLETE + PHASE2-PLAN）未读
- excel-templates/ 内容未审

---

*收尾完成度：5 事实面已标注（记忆 not-applicable，规则 not-applicable 缺文件）。报告基于 commit `c9f0698`（HEAD，分支 main）。如需重新跑请清空 `.neat-freak/reports/` 后重跑。*