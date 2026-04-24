# Feishu Wiki Lint & Rebuild SOP

## Lint（健康检查）

### 触发条件
- 用户明确说"lint"、"检查知识库健康"、"看看有没有重复/矛盾/断链"
- Ingest 完成后可以建议 Lint，但不自动执行

### 流程

#### 步骤 1 — 读 Wiki Index
feishu_fetch_doc(doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue)

#### 步骤 2 — 逐目录列出实际文件
feishu_drive_file(action=list) 逐个列出所有子目录：
- sources/ → IYv3fEjeklArIrd1WQ9c3Iymnqe
- concepts/ → V5I7fAyGilB0H1dZ9m4cePHWnoe
- scenarios/ → AbgmfMaRNl6ZGtdkMLAc87fonq8
- capabilities/ → BFuBfADZRlh6gXdEkX8cWUdWnbb
- synthesis/ → SGBVfTYlXlCSNqdsS1BcLjJnnid
- entities/ → ESVBfHBxdl0PD1c4EncNrfcnJd
- raw/docs/ → WqLsfGX0IlboQGdm4p8cwvk0nxu

#### 步骤 2.1 — 时效性检查（新增）

**扫描所有 source 页的 frontmatter，提取追踪字段：**
1. 逐个读取 sources/ 目录下的文档内容（feishu_fetch_doc）
2. 从 frontmatter 中提取 `source_doc_token` 和 `source_modified_at`
3. 对每个 source_doc_token，调用 feishu_drive_file(action=get_meta, request_docs=[{doc_token: source_doc_token, doc_type: source_type}])
4. 对比原文当前 modified_time 与 source_modified_at：
   - modified_time > source_modified_at → ⚠️ **待更新**
   - 原文不存在 → 🔴 **原文丢失**
   - 时间一致 → ✅ **当前**

**对 dataset 页同样检查：**
1. 提取 `source_table_token` 和 `record_count`
2. 调用 feishu_bitable_app_table_record(action=list) 获取当前记录数
3. 当前记录数 ≠ record_count → ⚠️ **数据已变化**

**输出时效性报告：**
```
⚠️ 待更新 (N):
  - [source页标题] → 原文更新于 YYYY-MM-DD，快照基于 YYYY-MM-DD
  - ...

✅ 当前 (N):
  - [source页标题]
  - ...

🔴 原文丢失 (N):
  - [source页标题] → 原文token不存在或无权限
  - ...
```

**如果发现待更新 → 主动提醒用户**，建议 re-ingest（参考 references/feishu-ingest-sop.md Re-ingest 流程）

#### 步骤 3 — 交叉比对生成 lint 报告

**结构性检查**：
| 检查项 | 说明 |
|---|---|
| 重复页 | 同目录下同名文档超过 1 个 |
| 孤儿页 | 实际存在但 Index 中未列出 |
| 鬼页 | Index 中列出但实际不存在 |
| Index 链接失效 | Index 中的链接指向错误/不存在文档 |
| 遗留 .md 文件 | 旧版 markdown-first 产物 |
| 空目录 | 子目录中无文档 |
| 目录混乱 | 非 docx 类型文件混入 wiki 目录 |
| datasets 空缺 | 有 bitable/sheet 原始资料但无 dataset 页 |

**内容性检查**（可选，需逐页读取）：
| 检查项 | 说明 |
|---|---|
| raw/docs/ 存档覆盖率 | 哪些 source 有对应 raw 存档 |
| frontmatter 完整性 | 哪些页面缺少必填的追踪字段（version/status/last_reviewed 等） |
| derived_from 链完整性 | concept/capability/scenario 的 derived_from 指向的 source 是否存在 |
| 矛盾 | 不同页对同一事实表述不一致 |
| 隐性概念 | 被反复提及但没有自己页面的术语 |
| 隐性实体 | 被反复引用但没有 entity 页的名词 |
| 过期声明 | 被新 source 推翻但未更新的页（status=deprecated 但未标记） |
| 断引用 | wiki 页中引用的另一个 wiki 页不存在 |

**分级**：
- 🔴 必须修：重复页、遗留 .md、Index 链接失效、空目录、原文丢失
- 🟡 建议修：孤儿页、raw 存档缺失、过期声明、隐性实体、⚠️ 待更新（原文有更新）、frontmatter 不完整
- 🟢 可选修：隐性概念、矛盾、断引用

#### 步骤 4 — 向用户展示报告摘要
只展示 🔴 和 🟡，🟢 放在完整报告中。

**时效性报告单独展示**，格式清晰列出哪些 source 需要更新。

**澄清长度限制**：≤ 10 行摘要（不含时效性报告，时效性报告另算）

#### 步骤 5 — 用户确认后，串行执行修复
- 删除操作：重复页、遗留 .md（feishu_drive_file action=delete）— 需二次确认
- 补收录：孤儿页补进 Index（feishu_update_doc 更新 Index）
- **frontmatter 补全**：缺少追踪字段的页面，用 feishu_update_doc 补充（mode=replace_range 或 overwrite）
- 补建建议 → 建议用户做 Rebuild 或 Ingest，不自动执行
- **⚠️ 待更新 → 建议用户 re-ingest**，不自动执行（参考 Re-ingest 流程）

#### 步骤 6 — 更新 Wiki Log
feishu_update_doc(mode=append, doc_id=QeBHdsMS4oWhiGxiDEPck9bxn7f)

---

## 时效性轻检（Heartbeat 模式）

用于 heartbeat 定期自动检查，不做完整 lint，只检查时效性。

### 流程
1. 读取 Wiki Index，提取所有 source 页的 source_doc_token 和 source_modified_at
2. 逐个调用 feishu_drive_file(action=get_meta) 查询原文当前 modified_time
3. 发现 modified_time > source_modified_at → 通过飞书消息通知用户
4. 不发现 → 不打扰（HEARTBEAT_OK 或静默）

### 通知格式
> ⚠️ Wiki 时效性提醒：以下原文有更新，建议 re-ingest：
> - 正式1.0版本需求与说明 → 原文更新于 2026-04-21，当前快照基于 2026-04-20
> 回复"更新"执行 re-ingest，回复"跳过"暂时忽略。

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