# MEMORY.md - 你的长期记忆

每次醒来都会读这个文件。惜字如金，只留真正重要的。

## 索引

> `memory/` 下的文件索引。新建文件时在此添加条目。需要详情时再读取对应文件。

- 2026-04-17.md: 牛马赋能师设计、superpowers安装、周报、Codex接入讨论、MD转飞书文档
- 2026-04-18.md: 飞书云盘开启、Wiki工作流搭建(ingest多轮)、feishu-wiki-maintainer skill迭代
- 2026-04-27.md: B站热点cron任务调试（超时、富文本格式、权限授权）
- learnings/：自我改进日志
  - LEARNINGS.md: 教训和发现（纠正、知识盲区、最佳实践）
  - ERRORS.md: 操作失败和异常记录
  - FEATURE_REQUESTS.md: 用户请求的缺失能力

## 用户画像

- 秦宇龙，产品项目部，北京
- 在做Loona Deskmate（桌面Agent产品），涉及Agent评测、Langfuse落地、产品定义
- 拥有一个共享飞书文件夹，包含：需求文档、方案文档、用户研究、法务文档等
- 希望把飞书文档体系沉淀成结构化wiki（飞书原生文档优先，不是markdown）
- 有一个wiki-project文件夹，参考karpathy-llm-wiki方法论但改造成飞书原生载体
- 还在搭建"牛马赋能师"Agent——AI需求诊断与落地方案顾问

## 事件日志

- 2026-04-17: 周报完成、牛马赋能师Agent方案初稿产出、superpowers skill安装、Markdown转飞书文档
- 2026-04-18: 飞书云盘能力开启、多轮wiki ingest、feishu-wiki-maintainer skill创建并迭代到最终版、Wiki Index/Log从md迁移到飞书云文档
- 2026-04-27: B站热点cron任务多轮调试（超时→精简搜索→权限授权→富文本→interactive卡片格式最终确认）

## 记忆

> 沉淀过的认知。决策、教训、重要偏好、关键上下文。memory/ 是笔记，这里是定稿。

### 关键决策
- **飞书原生文档优先**：用户明确纠正过，最终载体必须是飞书云文档，不是本地Markdown。wiki工作流已经全部切换到飞书云文档体系。
- **feishu-wiki-maintainer skill已建成v3**：Plan-then-Execute模式（主agent规划+写操作，subagent只做纯读） + 去重优先 + 导航必更 + 串行写入。环境配置(folder_token等)写死在SKILL.md里。
- **subagent无法继承飞书OAuth**：实测确认，飞书写操作必须主agent执行。

### 关键资源链接
- Wiki根目录（DM Wiki文件夹）：云盘folder_token `GAwkfFuNllv7rXd47NacGCbcn5b`
- Wiki Index: https://f4x6dn8llc.feishu.cn/docx/LHL4d4mX4oGGjQxpksLcKGK8nue
- Wiki Log: https://f4x6dn8llc.feishu.cn/docx/QeBHdsMS4oWhiGxiDEPck9bxn7f
- 周报(4.13-4.17): https://www.feishu.cn/docx/FGjPdnR8VoQFN2xm3TQcGLWenQd

### 偏好
- **飞书消息用交互卡片格式**：用户确认过，推送类消息（B站热点、速报等）优先用 `msg_type=interactive` 飞书卡片，蓝色标题头、列表排版、markdown超链接、分割线、趋势点评、底部按钮。不用纯文本或 post 富文本（表格渲染不好）。

### 教训
- 飞书创建文档有频率限制，大量写入必须串行慢写，遇到folder locked先跳过后回补
- 群聊中把`requireMention`改成false后所有群都会自动响应，需谨慎
- karpathy-llm-wiki的GitHub仓库不能直接用add-skill安装（没有规范SKILL.md）
- 不做去重检查会导致重复文档堆积，必须ingest前先查Index
- context溢出是实际问题：长文档+多轮ingest会快速耗尽context，Plan-then-Execute可以缓解
- subagent无法继承OAuth授权——飞书写操作必须主agent执行
- 妙搭渠道模型额度容易耗尽，GLM-5.1有API限速问题
- 飞书post富文本不支持表格，表格渲染用interactive卡片里的markdown也不行；最终用列表排版+超链接效果好
- isolated agent用feishu_im_user_message需要用户OAuth授权，否则只能用message工具发纯文本
