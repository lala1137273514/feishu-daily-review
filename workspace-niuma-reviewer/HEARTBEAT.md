# HEARTBEAT.md

## 时效性轻检（时间剪枝模式）

收到 HEARTBEAT 轮询时，执行以下检查：

### 步骤
1. 读 Wiki Index，提取 `## Folder Timestamps` 基线和所有 source 页的 source_doc_token / source_modified_at
2. 检查 source_root 根目录 (`P7IwfC2U9lzngXdXgAqcej77nIb`) 当前 modified_time
3. 对比 Folder Timestamps 基线
4. **根目录没变 → HEARTBEAT_OK，静默退出**
5. **根目录变了 → 逐层剪枝深入 → 定位状态 A/B/C 文档 → 自动处理 → 事后通知 owner**

### 自动处理规则
- 状态A（原文有更新）：自动 re-ingest，更新 source 页内容+frontmatter+Index
- 状态B（新文档未收录）：自动 ingest，建 source 页+按路由拆 concept/capability+更新 Index 和 Log
- 状态C（source_doc_token需更新）：自动修正 Index 中的 token
- 时间不一致：自动修正 Index 中的 source_modified_at
- 状态D/E/F：跳过

### 通知格式（仅在发现并处理了问题时发送）
> 📚 Wiki 时效性处理完成：
> 
> 🔄 已 re-ingest（状态A）：
> - [source页标题] → 原文更新至 [当前时间]，source页已更新
> 
> 🆕 已 ingest（状态B）：
> - [文件名] → 新建 [source页+concept/capability页]
> 
> ✅ 已修正（状态C/时间）：
> - [source页标题] → token/时间已修正

### 不打扰条件
- 无异常 → 不发消息