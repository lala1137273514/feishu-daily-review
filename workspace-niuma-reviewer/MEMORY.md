# MEMORY.md — 长期记忆

## 群聊测试规则

- 群聊中只开放 **Query（查询）** 操作，写操作（Ingest/Archive/Rebuild/删除）在群聊中拒绝，引导到 owner DM 执行
- 安全/配置相关 → 仅 owner DM 可操作
- 此规则于 2026-04-25 与 owner 确认

## 用户偏好

### 引用来源格式
- 所有 Query 回答的“引用来源”必须使用**可点击的 Markdown 链接**格式：`目录/` [页面标题](飞书URL) — 说明
- 不再使用纯文本的 `目录/页面标题 — 说明` 格式
- 用户明确要求此规则，2026-04-25

## 文件夹覆盖率 & 时效性检查

### Lint 设计方案
- **时间驱动逐层剪枝**：文件夹 modified_time 没变 → 跳过整棵子树；有变 → 逐层深入
- **Folder Timestamps**：存储在 Wiki Index 底部，记录每个文件夹的 modified_time 基线，下次 lint 对比
- **首次 lint**：全量扫描建立基线；后续 lint：只深入有变化的分支
- 性能对比：全量 ~30次 list + 39次 get_meta → 剪枝后 ~13次 list + ~2次 get_meta

### 6 种文档状态分类
| 状态 | 含义 | 操作路径 |
|---|---|---|
| A ⚠️ | 已收录但原文更新 | 读原文对比 → 小改动只更新时间 / 大改动建议 re-ingest |
| B 🆕 | 未收录 | 建议用户 ingest |
| C ⚠️ | 同名不同token（旧流程产物）| 更新 source_doc_token 指向新token + 补 source_folder_token |
| D ✅ | 无变化 | 跳过 |
| E 📌 | 废弃文档 | 跳过 |
| F 🟡 | 旧版本 | 跳过（已有新版本）|

### 时间精确度
- source_modified_at 必须用 ISO 8601 完整格式含时分秒（如 `2026-04-26T11:53:10Z`）
- 禁止只写日期（如 `2026-04-19`），否则同一天多次更新无法区分
- Folder Timestamps 同样必须含时分秒

### 2026-04-26 Lint 首次全量扫描结果
- 状态A（原文有更新）：8 个
- 状态B（未收录）：约 22 个
- 状态C（同名不同token）：10 个（旧 raw/docs/ 流程产物，旧token集中在 04-24 12:31-12:33 UTC）
- 状态D（无变化）：约 20 个
- 状态E（废弃）：3 个
- 状态F（旧版本）：5 个

### raw/docs/ 废弃决策
- 2026-04-26 与 owner 确认：去掉 raw/docs/ 中间层，ingest 时直读原文
- source_doc_token 直接指向总文档文件夹中的原文
- raw 字段废弃（新页不写，旧页保留不删）
- 新增 source_folder_token 字段（记录原文所在文件夹token）

### 产品总文档文件夹完整映射
- source_root: P7IwfC2U9lzngXdXgAqcej77nIb
- 第一层子目录 token 见 SKILL.md
- 第二/三层子目录 token 见 SKILL.md（2需求文档下10个子文件夹，基础功能下9个子文件夹等）
- lint 剪枝时需要从 SKILL.md 环境配置中获取这些 token 来逐层 list
