# 🦞 个人日复盘 Skill

飞书个人日复盘助手——自动采集飞书数据，生成日复盘云文档，维护 OKR 和项目追踪。

## 功能

- **自动数据采集** — 飞书消息、日程、文档、会议转录、Agent 记忆，并行拉取
- **日复盘云文档** — 整合时间线、业务线、洞察、Todo，输出为飞书云文档
- **智能检查补充** — 次日自动检查昨日遗漏，低风险直接修补，高风险卡片通知
- **今日 Todo 推送** — 每天早上推送一张交互卡片，列当日重点任务
- **OKR & 项目追踪** — 自动更新多维表格中的 KR 进度、项目状态、进度日志
- **零代码迁移** — 换人使用只需跑一次初始化卡片

## 快速开始

### 1. 安装

**方式一：ClawHub（推荐）**

```bash
openclaw skill install daily-review
```

**方式二：Git 克隆**

```bash
cd ~/workspace/agent/workspace/skills
git clone https://github.com/lala1137273514/feishu-daily-review.git
```

**方式三：手动拷贝**

将整个 `daily-review/` 目录复制到 OpenClaw 工作空间的 `skills/` 目录下：

```
{workspace}/skills/daily-review/
├── SKILL.md
├── README.md
└── references/
```

**前置条件：**

- OpenClaw Agent 运行中
- 已配置飞书插件（`feishu` channel）
- 首次使用需在妙搭管理后台确认飞书 OAuth 授权范围

### 2. 初始化

在 DM 中对 Agent 说「初始化日报」：

Agent 会自动：
1. 发送引导卡片（权限授权 + 存储位置 + OKR + 项目 + 时间 + 周末）
2. 创建多维表格（复盘日历 / OKR / 项目 / 进度日志 四张表）
3. 写入 `references/config.md`

### 3. 设置 Cron

初始化完成后，Agent 自动注册两个 cron 任务：
- **每天 9:30** — 检查昨日复盘 + 推送今日 Todo 卡片
- **每天 18:00** — 主跑当日增量复盘

### 4. 手动触发

也可以随时手动说：
- 「复盘」— 跑完整日复盘流程（含澄清卡片）
- 「复盘补充 XX」— 追加内容到当日复盘
- 「加个 todo：XX」— 直接记录待办

## 权限需求

| 权限 | 类型 | 用途 |
|------|------|------|
| `im:message` | 只读 | 读取消息 |
| `calendar:event:read` | 只读 | 读取日程 |
| `drive:drive:read` | 只读 | 搜索文档 |
| `doc:doc:read` | 只读 | 读取文档 |
| `doc:doc:write` | 写入 | 创建/编辑复盘文档 |
| `im:message:write` | 写入 | 发送交互卡片 |
| `task:write` | 写入 | 创建飞书任务 |
| `bitable:write` | 写入 | 写入多维表格 |

每个写入权限都有降级方案，详见 `references/setup.md`。

## 文件结构

```
daily-review/
├── SKILL.md                    # 核心逻辑（完整流程 Step 0-10）
└── references/
    ├── setup.md                # 初始化文档（权限矩阵 + 建表模板 + 迁移说明）
    ├── config.template.md      # 配置模板（占位符，可提交 GitHub）
    └── config.md               # 运行时配置（含真实 token，不提交）
```

## 数据隐私

- ✅ `SKILL.md`、`references/setup.md`、`references/config.template.md` 不含任何敏感数据，可直接发布
- ❌ `references/config.md` 和 `memory/` 目录包含个人数据，已加入 `.gitignore`
- 🔒 多维表格中的内容对链接持有者可见，请根据需求设置权限

## 路线图

- [x] 日复盘自动采集 + 云文档生成
- [x] 次日自动检查补充
- [x] 今日 Todo 交互卡片推送
- [x] OKR & 项目多维表格追踪
- [x] 初始化流程 + 零代码迁移
- [x] GitHub 安全发布（去敏）
- [ ] 周报 Skill（7 天聚合）
- [ ] 月报 Skill（4 周聚合）

## License

MIT
