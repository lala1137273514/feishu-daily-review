# Feishu Wiki Ingest SOP

## 完整流程

### 步骤 0 — 去重检查（必须最先执行，不可跳过）
1. 读 Wiki Index（feishu_fetch_doc）
2. 在 Index 中搜索原文标题/关键词
3. 发现重复 → 向用户报告并给出 3 个选项：
   - a) 跳过，不做重复 ingest
   - b) 覆盖更新已有页面（re-ingest，更新source+刷新关联页）→ 进入 Re-ingest 流程
   - c) 并存（创建新 source，标注版本差异）
4. 等用户明确选择后再继续
5. 未发现重复 → 继续

**澄清长度限制**：≤ 2 句 + 3 个选项

### 步骤 1 — 获取原文元数据
1. **获取原文元数据** → feishu_drive_file(action=get_meta, request_docs=[{doc_token: 原文token, doc_type: source_type}])
   - 记录原文的 `modified_time`（**必须是 ISO 8601 完整格式，含时分秒**，如 `2026-04-26T11:53:10Z`），用于写入 source 页的 `source_modified_at` 字段
   - ⚠️ 禁止只写日期（如 `2026-04-19`），否则同一天内的多次更新无法区分
2. **确定 source_folder_token** → 从原文元数据的 `parent_token` 获取原文所在文件夹 token
   - 如果 parent_token 不在产品总文档文件夹（P7IwfC2U9lzngXdXgAqcej77nIb）的子目录中 → 向用户确认并手动指定
   - 记录 `source_folder_token`，用于写入 source 页 frontmatter
3. **记录原文所在文件夹的 modified_time** → 用于更新 Wiki Index 的 `## Folder Timestamps` 区块
   - 同时记录所有从 source_root 到原文所在文件夹的路径上每个文件夹的 modified_time

> ⚠️ **已废弃 raw/docs/ 存档步骤**。ingest 时直接读原文，不再复制到 raw/docs/。原文始终在产品总文档文件夹中，随时可读。

### 步骤 2 — 直接读取原文做拆分

**⚠️ 上下文保护：长文档分流规则**

读取原文后，判断文档长度：
- **≤ 5000 字** → 直接在当前上下文分析
- **> 5000 字** → 启用 **wiki-reader 持久 session** 做分析（保护主上下文）

#### wiki-reader session 使用流程

**初始化（首次 ingest 时）：**
```
sessions_spawn(
  agentId: "niuma-reviewer",
  mode: "session",
  label: "wiki-reader",
  task: "你是wiki-reader。等待接收长文档内容进行分析。无需做任何事，等待指令。"
)
```
→ 记录返回的 sessionKey，存入 memory（仅在首次创建，后续复用）。

**每次长文档分析：**
```
sessions_send(
  sessionKey: <保存的 sessionKey>,
  message: "请分析以下文档内容，返回结构化摘要（≤500字）：
  
  文档标题: {title}
  文档内容: {全文}
  
  请提取：
  1. 核心主题（1-2句）
  2. 关键概念（列表，每个一行）
  3. 主要流程/操作步骤
  4. 涉及的实体/模块
  5. 与其他已知概念的可能关联"
)
```
→ wiki-reader 返回结构化摘要 → wiki agent 收到摘要 → 进入步骤 3。

**为什么这样做：**
- wiki agent 上下文只装几百字摘要，不被原文撑爆
- wiki-reader session 持久存活，不重复加载 bootstrap
- wiki-reader 不需要飞书 OAuth（不调 API，只做文本分析）
- wiki-reader 可以记住之前分析过的文档，做跨文档关联

**注意：** wiki-reader session 创建后永久复用。如果发现 session 已断（sessions_send 报 session not found），重新 spawn 创建即可。

#### 正常读取流程

1. feishu_fetch_doc 直接读取原文（doc_id = source_doc_token）
2. 如果原文附带多维表格 → feishu_bitable_app_table_record(action=list) 读取记录
   - 记录 `record_count`，用于写入 dataset 页的 frontmatter
3. **扫描并处理富内容** → 按 `references/feishu-rich-content-handling.md` 执行
   - 步骤 2a：扫描 fetch 结果中的 `<image>` / `<whiteboard>` / `<lark-table>` / `<sheet>` / `<bitable>` / `<mention-doc>` / `<!-- Unsupported -->` 标签，分类登记
   - 步骤 2b：逐类处理（表格解析、图片/画板 download + AI 视觉理解、内嵌引用读数据、不支持块标注缺失）
   - 步骤 2c：配额控制（AI 视觉理解 ≤5次，lark-table 解析 ≤3个）
   - 步骤 2d：处理结果融入 wiki 页内容
4. 判断长度 → ≤5000 字自己分析 / >5000 字交 wiki-reader 分析

> ⚠️ 不再从 raw/docs/ 存档版读取，直接读原文即可

### 步骤 3 — 向用户汇报核心要点，征询侧重点
1. 用 1-3 句概括原文核心
2. 提出拆分方向选择（2-3 个选项）
3. 等用户确认

**澄清长度限制**：≤ 3 句要点 + ≤ 3 个选项

### 步骤 4 — 按文档类型路由决定拆分深度
1. 读 references/feishu-wiki-routing.md
2. 判断文档类型（8 类）
3. 判断信息密度（4 级）
4. 决定拆分维度和页数上限
5. 多文档/文件夹 → 按多文档规则统一规划

### 步骤 5 — 产出执行计划（Plan 阶段）
1. 写入 team/wiki-exec-plan.md
2. 包含：原文信息、去重结果、拆分计划表、每页完整 Markdown（含 frontmatter）、导航更新指令
3. 向用户汇报拆分计划表（只展示 目录/标题/一句话摘要）

**澄清长度限制**：只展示计划表，不发完整 Markdown 内容

4. 等用户确认后进入 Execute 阶段

**轻量模式**：只有 1-2 个页时，跳过计划文件，直接串行执行

### 步骤 6 — 串行创建飞书云文档（Execute 阶段）
1. 逐个 feishu_create_doc（title + markdown + folder_token）
2. **每页的 Markdown 必须包含完整的 frontmatter**（参考 references/feishu-wiki-templates.md）
3. 串行执行，一个成功再下一个
4. 遇限频 → 等几秒重试
5. 遇 folder locked → 记录失败，当前轮结束后补写
6. 记录每页 {目录, 标题, token, url, frontmatter字段}

### 步骤 6.1 — Frontmatter 字段写入规则

**Source 页必须包含：**
- `source_doc_token`: 原文token（步骤0或步骤1获取）
- `source_modified_at`: 原文最后修改时间（步骤1获取，**必须是 ISO 8601 完整格式含时分秒**，如 `2026-04-26T11:53:10Z`）
- `source_type`: 原文类型（docx/sheet/bitable/wiki）
- `source_folder_token`: 原文所在文件夹token（步骤1获取，用于文件夹覆盖率检查）
- `ingest_version`: 首次为 v1，re-ingest时递增
- `version`: v1
- `status`: current
- `last_reviewed`: 今天日期

> ⚠️ `raw` 字段已废弃，新创建的 source 页不再写入此字段。旧 source 页中的 `raw` 字段保留不删（兼容历史数据）。

**非Source 页必须包含：**
- `version`: v1
- `status`: current
- `last_reviewed`: 今天日期
- `derived_from`: [依赖的source页token列表]（concept/capability/scenario）
- `scope`: 当前版本范围（如 v1.0）
- `supersedes`: []（仅concept，如有替代旧页则填）
- `compares`: []（仅synthesis）
- `source_table_token` + `record_count`（仅dataset）

### 步骤 7 — 更新导航
1. feishu_update_doc(mode=append, doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue) 追加 Wiki Index 条目
   - 每个条目附加 `v1` `current` `scope: v1.0` 等状态标记
2. feishu_update_doc 更新 Wiki Index 的 `## Folder Timestamps` 区块
   - 把步骤1中收集的所有文件夹 modified_time 写入/更新
   - 如果是首次 → 全量写入
   - 如果已有 → 更新有变化的文件夹时间
3. feishu_update_doc(mode=append, doc_id=QeBHdsMS4oWhiGxiDEPck9bxn7f) 追加 Wiki Log
   - Log 条目包含 frontmatter tracking 信息
4. 导航更新失败 → 向用户明确报告

### 步骤 8 — 向用户报告
1. 新建了哪些页（带链接）
2. 有何矛盾/开放问题
3. 导航是否成功更新
4. **哪些已有页面可能需要同步更新**（基于 derived_from 反向追溯）

### 步骤 9 — 建议后续操作（可选，≤ 2 句）
1. 发现 entities 空 → 建议 Rebuild
2. 发现知识缺口 → 建议补充 Ingest
3. 建议 Lint 检查健康

---

## Re-ingest 流程（原文更新后重新 ingest）

当 lint 时效性检查发现原文有更新，或用户主动要求 re-ingest 时：

### 步骤 R0 — 确认更新范围
1. 读取目标 source 页的 frontmatter（确认 source_doc_token、当前 ingest_version）
2. 获取原文当前元数据，确认 modified_time > source_modified_at
3. 读取原文最新内容，对比与 source 页的差异
4. 向用户汇报差异要点，确认更新范围

### 步骤 R1 — 更新 source 页
1. 用 feishu_update_doc(mode=overwrite) 覆盖 source 页内容
2. 更新 frontmatter：
   - `ingest_version`: 递增（v1 → v2）
   - `source_modified_at`: 更新为原文当前修改时间
   - `version`: 递增
   - `last_reviewed`: 今天日期
3. 在 source 页的"版本记录"章节追加：
   - v2 (YYYY-MM-DD): 更新说明（简要描述改了什么）

### 步骤 R2 — 更新 source_folder_token（如有变化）
1. 检查原文是否移到了新文件夹（parent_token 变化）
2. 如果文件夹变了 → 更新 source 页的 `source_folder_token`
3. 如果没变 → 不动

> ⚠️ **已废弃 raw 存档更新步骤**。不再重新复制到 raw/docs/。

### 步骤 R3 — 追溯并更新关联页
1. 扫描 Wiki Index，找出所有 `derived_from` 包含该 source 页 token 的 concept/capability/scenario 页
2. 逐页检查：原文更新是否影响该页的内容
3. 受影响的页面 → 用 feishu_update_doc 更新内容 + 更新 frontmatter（version 递增、last_reviewed 更新）
4. 不受影响的页面 → 只更新 last_reviewed 为今天
5. 向用户报告哪些关联页需要更新、哪些不需要

### 步骤 R4 — 更新导航
1. 更新 Wiki Index 中相关条目的版本标记
2. 更新 Wiki Index 的 `## Folder Timestamps` 区块 — 更新原文路径上所有文件夹的 modified_time
3. 追加 Wiki Log：记录 re-ingest 事件

### 步骤 R5 — 向用户报告
1. 哪些页面被更新了（source + 关联页）
2. 哪些关联页不受影响
3. 有无新的矛盾或开放问题