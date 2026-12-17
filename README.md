# Octop 研究笔记

> **TencentCloud/Octop 的深度研究笔记**（自托管多用户多智能体 AI 助手平台）。
> 本仓库只收录**研究笔记**，不含 Octop 源码、镜像或任何第三方资产。

| 项 | 值 |
|---|---|
| 上游仓库 | <https://github.com/TencentCloud/Octop> |
| 笔记日期 | **2026-11-17** |
| 笔记参考版本 | **v1.0.3b6**（2026-11-15 最新提交） |
| 笔记正文 | [`Octop研究笔记.md`](./Octop研究笔记.md) |

---

## 一句话

> 一个进程跑在你自己的机器 / NAS / 服务器上，把 Web 控制台、CLI、IM 接入
> （飞书、钉钉、企微、微信、QQ、Telegram、Discord）、定时任务全部打包，
> 所有数据落在本地 `~/.octop/` 目录，主打**"数据不出门"**。

社区常称之为"开源版 WorkBuddy"：功能形态高度相似（专家、技能、连接器、知识库、定时任务），
但 WorkBuddy 是开箱即用的闭源成品（模型算力在云上），
Octop 面向个人 / 家庭 / 小团队，强调**自部署 + 自接模型**（云端 API 或本地 Ollama 皆可）。

---

## 笔记里有什么

| 章节 | 内容 |
|---|---|
| 一 · 项目定位 | 与 WorkBuddy 的关系边界、"自托管 / 数据不出门"这条主线 |
| 二 · 技术栈 | Python 3.12+ / FastAPI + uvicorn / React 18 + TS + Vite + Ant Design / SQLite(WAL) 或 PostgreSQL |
| 三 · 架构解剖 | 官方架构树、`Server → HarnessProcessor → HarnessAgent → 工具层` 的调用路径（含两张 mermaid 图） |
| 四 · 核心功能模块 | 专家（16 种 MBTI 人格 + 专家市场 + AgentTeams）、连接器（18 个腾讯系 + MCP 网关）、技能与插件（SKILL.md 目录 + SkillHub 协议）、记忆与知识库、开发者能力（ACP 双向 / 终端 AI+ / Browser AI+ / 远程桌面） |
| 五 · 数据目录 | `~/.octop/` 逐项说明；专家文件后端可插拔（本地磁盘 / Docker 沙箱 / PostgreSQL / COS-S3） |
| 六 · 部署速记 | Windows PowerShell 一行装、Docker + 镜像加速、模型接入、备份迁移、**两个已知踩坑** |
| 七 · 安全设计 | JWT 多用户隔离、工具审批门控、Shell allow/deny 护栏、PII 脱敏、API 文档默认关闭 |
| 八 · Roadmap | 进行中（AgentTeams、移动端）与规划中（自我进化、浏览器技能录制回放、Managed Agents、Project、云边协同…） |
| 九 · 学习价值 | 四条可迁移到其他项目的结论 |

---

## 三条最值得带走的结论

1. **单进程 + 控制面数据库重建状态**，是"家庭级自部署"复杂度上限的一个漂亮解法——
   **不需要 K8s 也能重启安全**。
2. **「专家 = 工作区 + 人设 + 记忆 + 模型供应商 + 通道 + 定时任务」的完整封装**，
   这个抽象值得借鉴到任何多 Agent 项目里。
3. **Harness / Gateway / Memory / Browser 四个运行时组件切得干净**，
   读上游源码时按这四条线走，不要按目录走。

另外一条生态观察：**SKILL.md 技能目录正在成为事实标准**——
Octop、WorkBuddy、OpenClaw 三方互认。

---

## ⚠️ 关于这份笔记的时效

- 笔记写于 **2026-11-17**，距今约一个月。Octop 是**活跃开发**的上游项目
  （Roadmap 里多项仍在推进），**功能、目录结构、镜像标签与已知踩坑都可能已经变化**。
- **引用前请回上游仓库核对**：版本号、安装脚本、镜像 tag、`~/.octop/` 目录结构、
  连接器与技能清单。
- 笔记里记录的两个踩坑（PyPI v1.0.1 包缺 `bundled` 目录、`init --force` 会连带删除已安装内容）
  **只代表当时的状态**，不要当成长期结论。
- 本仓库**不镜像上游任何内容**，Octop 的代码与资产版权归腾讯云所有。

---

## 🔗 相关

- 同一作者的总笔记库（22 条主线）→ [`Michael522020/ai-study-notes`](https://github.com/Michael522020/ai-study-notes)
  - 其中 [`07-Agent与智能体`](https://github.com/Michael522020/ai-study-notes/tree/main/07-Agent与智能体) 主线
    覆盖了 Agent 的产品形态、工具调用与 MCP、记忆与上下文、评测与可观测性、多 Agent 编排
  - [`22-实时桌面智能体与计算机操作`](https://github.com/Michael522020/ai-study-notes/tree/main/22-实时桌面智能体与计算机操作)
    主线覆盖了「AI 亲手操作电脑」这条线，与 Octop 的 Browser AI+ / 远程桌面能力直接相关

---

MIT © 2026 Michael522020
