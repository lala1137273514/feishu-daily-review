# Feishu Wiki Lint & Rebuild SOP

## Lint（健康检查）— 时间驱动逐层剪枝

### 触发条件
- 用户明确说"lint"、"检查知识库健康"、"看看有没有重复/矛盾/断链"
- Ingest 完成后可以建议 Lint，但不自动执行

### 核心思路

文件夹的 `modified_time` 会随内部任何文件的增删改而更新。所以：

```
文件夹时间没变 → 整个文件夹没有变化 → 跳过，不深入
文件夹时间变了 → 内部有变化 → 逐层深入找具体变了什么
```

这大幅减少了 API 调用：只深入有变化的分支，跳过没变化的。

### 文档状态分类（6 种）

| 状态 | 含义 | 操作路径 |
|---|---|---|
| **A ⚠️ 已收录但原文更新** | Index source_doc_token 与总文档文件夹 token 一致，但 modified_time > source_modified_at | 读原文对比差异 → 内容没实质变化 → 只更新 frontmatter 时间；内容有实质变化 → 建议 re-ingest |
| **B 🆕 未收录** | 总文档文件夹中的文档，token 不在 Index source_doc_token 集合中 | 向用户建议 ingest → 用户确认后执行 |
| **C ⚠️ 同名不同 token** | Index 追踪的旧 token 不在总文档文件夹中，但总文档文件夹有同名新 token | 更新 source 页 source_doc_token → 指向新 token + 补 source_folder_token + 更新 source_modified_at |
| **D ✅ 无变化** | token 一致且 modified_time 与 source_modified_at 匹配 | 跳过 |
| **E 📌 废弃** | 文档名含"废弃"字样 | 跳过（不 ingest 废弃文档）|
| **F 🟡 旧版本** | 同系列有新版本（如 -20260430 vs -20260330），旧版本不重复 ingest | 跳过（已有新版本收录）|

### 时间精确度约束

**⚠️ 所有时间字段必须使用 ISO 8601 完整格式（含时分秒）**，如 `2026-04-26T11:53:10Z`。

禁止只写日期（如 `2026-04-19`），否则同一天内的多次更新无法区分。

### Folder Timestamps（文件夹时间基线）

存储在 Wiki Index 底部的 `## Folder Timestamps` 区块，格式：

```markdown
## Folder Timestamps
- source_root (P7IwfC2U9lzngXdXgAqcej77nIb): 2026-04-26T11:25:10Z
  - 0产品探索期 (KlvXfl3xeldGOOdnqFecjOsSn9d): 2026-04-26T09:40:39Z
  - 1产品定义 (R22rfXFjUltaOqdRkSIcpaf5nWh): 2026-04-26T08:28:39Z
  - 2需求文档 (CBpAfjzdFlWy5ld0fqwcYAVInvh): 2026-04-26T11:25:10Z
    - 基础功能 (CehTfykm0lTqozdlo6WcdlEknQf): 2026-04-26T11:50:59Z
    - 语音交互 (HP5ifsUUxlRmK1dF7bjcqhdInQh): 2026-04-26T11:25:10Z
    ...
```

**首次 lint**：全量扫描建立基线，写入 Folder Timestamps。
**后续 lint**：对比 Folder Timestamps 中的基线时间 vs 当前时间 → 只深入有变化的文件夹。

### 流程

#### 步骤 1 — 读 Wiki Index
1. feishu_fetch_doc(doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue)
2. 提取所有 source 页的 `source_doc_token` 和 `source_modified_at`
3. 提取 `## Folder Timestamps` 区块（如果存在）

#### 步骤 2 — 检查根目录时间
1. feishu_drive_file(action=list, folder_token=P7IwfC2U9lzngXdXgAqcej77nIb)
2. 对比根目录当前 modified_time 与 Folder Timestamps 中记录的基线时间
   - **无 Folder Timestamps（首次）** → 全量扫描建立基线，进入步骤 3
   - **根目录时间没变** → 🟢 整个 source_root 无变化，跳过文件夹覆盖率检查，只做 wiki 内部结构检查（步骤 7）
   - **根目录时间变了** → 进入步骤 3

#### 步骤 3 — 逐层剪枝：只深入有变化的子文件夹
1. 对根目录下每个子文件夹：
   - 查 Folder Timestamps 中是否有记录
   - **没有记录** → 🆕 新文件夹，需要深入
   - **有记录但时间没变** → ✅ 跳过整个子文件夹树
   - **有记录但时间变了** → ⚠️ 需要深入
2. 对需要深入的子文件夹，调用 feishu_drive_file(action=list)
3. 对子文件夹内的每个子文件夹，重复步骤 3 的判断逻辑
4. 递归直到所有层级
5. 记录所有有变化路径上的文件夹当前 modified_time（用于更新 Folder Timestamps）

#### 步骤 4 — 在有变化的文件夹中定位具体文档
对每个到达的有变化的文件夹：
1. 列出文件夹内所有文档级文件（docx/bitable/sheet）
2. 对每个文档：
   - token 在 source_doc_token 集合中 → 调用 feishu_drive_file(action=get_meta) 查当前 modified_time
     - modified_time 与 source_modified_at 匹配 → ✅ 状态 D，跳过
     - modified_time > source_modified_at → ⚠️ 状态 A（原文有更新）
     - modified_time < source_modified_at → 异常，记录
   - token 不在 source_doc_token 集合中 → 🆕 状态 B（未收录）
   - 文档名含"废弃" → 📌 状态 E，跳过
   - 文档名含旧版本号（如 -20260330）且同系列有新版 → 🟡 状态 F，跳过

#### 步骤 5 — 检查状态 C（同名不同 token）
1. 对步骤 4 中发现的所有 🆕 状态 B 文档，检查其名称是否与某个已有 source 页的标题相同（或高度相似）
2. 如果同名 → 状态 C（同名不同 token）
   - 从状态 B 列表中移除
   - 加入状态 C 列表，记录 Index 旧 token 和 source_root 新 token
3. 对状态 C 的旧 token，调用 get_meta 确认是否还存在
   - 还存在 → 旧 token 是 raw/docs/ 的副本（旧流程产物），需要更新指向新 token
   - 不存在 → 🔴 原文丢失

#### 步骤 6 — 对状态 A 文档判断更新程度
对每个 ⚠️ 状态 A 文档：
1. feishu_fetch_doc 读原文最新内容
2. 对比 wiki source 页内容
3. **内容改动不大**（如只改了错别字/格式/标题）→ 只更新 frontmatter 时间字段：
   - `source_modified_at` → 更新为原文当前 modified_time
   - `last_reviewed` → 更新为今天
4. **内容有实质变化** → 建议用户 re-ingest（参考 references/feishu-ingest-sop.md Re-ingest 流程）

#### 步骤 7 — wiki 内部结构检查
无论文件夹覆盖率检查结果如何，都做此项：

**结构性检查**：
| 检查项 | 说明 |
|---|---|
| 重复页 | 同目录下同名文档超过 1 个 |
| 孤儿页 | 实际存在但 Index 中未列出 |
| 鬼页 | Index 中列出但实际不存在 |
| Index 链接失效 | Index 中的链接指向错误/不存在文档 |
| 空目录 | 子目录中无文档 |
| 目录混乱 | 非 docx 类型文件混入 wiki 目录 |

**内容性检查**（可选，需逐页读取）：
| 检查项 | 说明 |
|---|---|
| frontmatter 完整性 | 哪些页面缺少必填追踪字段（version/status/last_reviewed/source_doc_token/source_modified_at/source_folder_token） |
| derived_from 链完整性 | concept/capability/scenario 的 derived_from 指向的 source 是否存在 |
| 矛盾 | 不同页对同一事实表述不一致 |
| 隐性概念 | 被反复提及但没有自己页面的术语 |
| 隐性实体 | 被反复引用但没有 entity 页的名词 |
| 过期声明 | 被新 source 推翻但未更新的页 |
| 断引用 | wiki 页中引用的另一个 wiki 页不存在 |

**分级**：
- 🔴 必须修：重复页、Index 链接失效、空目录、原文丢失
- 🟡 建议修：孤儿页、frontmatter 不完整、过期声明、隐性实体、⚠️ 状态 A/C
- 🟢 可选修：隐性概念、矛盾、断引用

#### 步骤 8 — 向用户展示报告摘要
按状态分类展示：

```
⚠️ 状态A — 原文有更新 (N):
  - [source页标题] → 原文 2026-04-26T11:53Z，快照 2026-04-21T07:24Z → [仅更新时间 / 建议 re-ingest]

🆕 状态B — 未收录 (N):
  - [文件名] → 位于 [子目录名]

⚠️ 状态C — 同名不同token (N):
  - [source页标题] → 旧token不在source_root，需指向新token [新token]

✅ 状态D — 无变化 (N)
📌 状态E — 废弃文档 (N)
🟡 状态F — 旧版本 (N)
```

**澄清长度限制**：≤ 10 行摘要（不含详细状态报告，详细报告另算）

#### 步骤 9 — 用户确认后，串行执行修复

**状态 A — 仅更新时间**：
- feishu_update_doc(mode=replace_range) 更新 source 页 frontmatter 中的 `source_modified_at` 和 `last_reviewed`

**状态 A — 需要 re-ingest**：
- 建议用户执行，参考 Re-ingest 流程

**状态 C — 更新 token**：
- feishu_update_doc(mode=replace_range) 更新 source 页 frontmatter：
  - `source_doc_token` → 改为总文档文件夹中的新 token
  - `source_modified_at` → 改为新 token 的当前 modified_time
  - `source_folder_token` → 补充新 token 所在文件夹 token
  - 删除 `raw` 字段（如果存在）

**状态 B — 未收录**：
- 建议用户 ingest，不自动执行

**结构性修复**：
- 删除操作：重复页 — 需二次确认
- 补收录：孤儿页补进 Index
- frontmatter 补全：缺少追踪字段的页面

#### 步骤 10 — 更新 Folder Timestamps 和 Wiki Log
1. feishu_update_doc 更新 Wiki Index 中的 `## Folder Timestamps` 区块（mode=replace_range 或 overwrite）
   - 把当前检查到的所有文件夹时间写入
   - 如果是首次 → 全量写入
   - 如果已有 → 只更新有变化的文件夹时间
2. feishu_update_doc(mode=append, doc_id=QeBHdsMS4oWhiGxiDEPck9bxn7f) 追加 Wiki Log
   - Log 条目包含：lint 日期、各状态数量、修复操作、Folder Timestamps 更新说明

---

## 时效性轻检（Heartbeat 模式）— 时间剪枝

用于 heartbeat 定期自动检查，不做完整 lint，只做时间剪枝时效性检查。

### 流程
1. 读取 Wiki Index，提取 Folder Timestamps 和所有 source 页的 source_doc_token / source_modified_at
2. 检查根目录时间 → 对比 Folder Timestamps 基线
3. **根目录没变 → 静默退出（HEARTBEAT_OK）**
4. **根目录变了 → 逐层剪枝深入 → 定位状态 A/B/C 文档**
5. 发现问题 → 通过飞书消息通知用户

### 通知格式
> ⚠️ Wiki 时效性提醒：
> 
> 📄 以下原文有更新（状态A）：
> - 正式1.0版本需求 → 原文 2026-04-26T08:29Z，快照 2026-04-20T08:16Z
> 
> 🆕 以下文件未收录（状态B）：
> - 电脑信息同步交互需求（手机端） → 位于 2需求文档/基础功能/电脑通讯
> 
> ⚠️ 以下需更新token指向（状态C）：
> - Developer模式开放程度 → source_doc_token需从旧token更新为新token
> 
> 回复"更新"执行 re-ingest / token更新，回复"收录"执行 ingest，回复"跳过"暂时忽略。

---

## Rebuild（补建空目录/缺实体）

### 触发条件
- 用户明确说"补建实体"、"entities空了"、"补建XX目录"
- Lint 发现空目录 → 只建议 Rebuild，不自动执行
- Ingest 发现 entities 空 → 只建议 Rebuild，不自动执行

### 流程

#### 步骤 1 — 确认空目录或缺实体
读 Wiki Index + feishu_drive_file(action=list) 交叉比对，定位空目录或缺失实体。

#### 步骤 2 — 从已有 wiki 内容提炼
1. 遍历 Index 中所有页面，找出被反复引用但没有自己页面的名词
2. 判断每个名词属于哪个目录类型：
   - 是"东西" → entity（产品、平台、服务）
   - 是抽象定义 → concept
   - 是能力 → capability
   - 是场景 → scenario
3. 列出需要补建的页面清单

#### 步骤 3 — 向用户汇报补建计划
列出补建清单（名词 + 类型 + 一句话说明）。

**澄清长度限制**：≤ 5 行补建清单

等用户确认后再执行。

#### 步骤 4 — 串行创建补建页面
1. 每个页从已有 wiki 内容提炼，不依赖原文
2. **每个页必须包含完整 frontmatter**（参考 references/feishu-wiki-templates.md）
3. 串行 feishu_create_doc
4. 记录 token 和 url

#### 步骤 5 — 更新导航
1. feishu_update_doc(mode=append) 更新 Index
2. feishu_update_doc(mode=append) 追加 Log
3. 标注"补建"而非"ingest"