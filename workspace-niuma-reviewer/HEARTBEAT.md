# HEARTBEAT.md

## 时效性轻检（时间剪枝模式）

收到 HEARTBEAT 轮询时，执行以下检查：

### 步骤
1. 读 Wiki Index，提取 `## Folder Timestamps` 基线和所有 source 页的 source_doc_token / source_modified_at
2. 检查 source_root 根目录 (`P7IwfC2U9lzngXdXgAqcej77nIb`) 当前 modified_time
3. 对比 Folder Timestamps 基线
4. **根目录没变 → HEARTBEAT_OK，静默退出**
5. **根目录变了 → 逐层剪枝深入 → 定位状态 A/B/C 文档 → 飞书消息通知用户**

### 通知格式（仅在发现问题时发送）
> ⚠️ Wiki 时效性提醒：
> 
> 📄 以下原文有更新（状态A）：
> - [source页标题] → 原文 [当前时间]，快照 [快照时间]
> 
> 🆕 以下文件未收录（状态B）：
> - [文件名] → 位于 [子目录名]
> 
> ⚠️ 以下需更新token（状态C）：
> - [source页标题] → source_doc_token需更新
> 
> 回复"更新"执行，回复"跳过"暂时忽略。

### 不打扰条件
- 根目录时间与基线一致 → 不发消息