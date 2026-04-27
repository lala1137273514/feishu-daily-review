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
- 轻检：只做检查和比对，不执行写操作；发现异常通知owner，owner在主session中确认后执行修正
- 深度lint：自动处理状态A/B/C，事后通知owner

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