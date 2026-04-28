# 文档富内容处理方案

飞书文档 fetch 后，原文中的图片、表格、画板、引用等富内容会以 XML 占位标签或完整 XML 形式返回。本文件定义各类富内容的统一处理策略，确保信息不丢失、推断必标注、资源可控。

---

## 总原则

1. **信息不丢失**：原文里的图/表/画板/引用，在 wiki 页中必须有对应位置，不能静默跳过
2. **忠实还原优先**：能用结构化格式还原的优先还原（表格→Markdown表格、画板→mermaid），不能用结构化还原的用文字描述
3. **推断必须标注**：AI 视觉理解产生的描述/mermaid 都是 `[推断]`，引导用户回原文确认
4. **资源可控**：单次 ingest 限制 AI 视觉理解调用次数，防配额爆

---

## 统一写入格式

所有富内容在 wiki 页中的呈现遵循统一格式：

```markdown
> {emoji} [原文{类型}]：{核心内容还原/描述} `[推断，建议回原文确认](原文链接)`
```

- **emoji**：📷 图片 / 🎨 画板 / 📊 表格 / 📎 引用 / ⚠️ 缺失
- **类型**：图示/画板/表格/引用/嵌入内容
- **`[推断]` 标签**：AI 视觉理解产出的必加；直接从原文 XML 解析的不加
- **原文链接**：始终提供，作为验证和补充入口

---

## 一、表格（`<lark-table>`）

**fetch 输出**：完整 XML，每个 `<lark-td>` 内容可提取。

### 处理策略

| 规模 | 方案 |
|---|---|
| 小表 ≤5行5列 | 解析 XML → 还原为 Markdown 表格，直接写入 wiki 页 |
| 大表 >5行5列 | 解析 XML → 提取关键行列做摘要表格 + 标注 `[完整数据见原文]` |
| 纯数值/配置表 | 触发 dataset 页路由 |

### 解析方法

从 `<lark-table>` XML 中逐行逐列提取 `<lark-td>` 的文字内容，拼接为 Markdown 表格格式。

### 输出示例

小表：
```markdown
| 记忆层 | 内容 | 有效期 | 用途 |
|---|---|---|---|
| Profile | 性格/姓名/性别 | 永久 | 贯穿所有对话 |
| Preferences | 饮食偏好/作息 | 半永久 | 高度个性化推荐 |
```

大表摘要：
```markdown
| 记忆层 | 有效期 | 核心用途 |
|---|---|---|
| Profile | 永久 | 用户画像 |
| Preferences | 半永久 | 个性化推荐 |
| ... (共9层) [完整数据见原文](链接) |
```

---

## 二、图片（`<image token="xxx"/>`）

**fetch 输出**：只留 `<image token="xxx" width="" height="" align=""/>` 占位标签。

### 处理步骤

1. 扫描 fetch 结果，提取所有 `<image token="xxx"/>`
2. 逐个调用 `feishu_doc_media(action=download, resource_token=token, resource_type=media)` 下载到本地
3. 用 `read` 工具读取本地图片文件，主模型直接看图理解（优先方案，不消耗专用视觉模型配额）
4. 若主模型视觉能力不足（如手写字识别率低），fallback 到 `image` 工具或 `miaoda-studio-cli image-understanding`（专用视觉模型）
5. 判断信息价值等级 → 决定输出深度

### 信息价值分级

| 等级 | 判断标准 | 输出方式 |
|---|---|---|
| 🔴 关键 | 承载核心逻辑（架构图/流程图/状态机/层级体系/数据模型） | 必须描述化：详细文字描述 + 标注 `[推断]` |
| 🟡 辅助 | 补充说明（示意图/截图/配图），去掉不影响知识完整性 | 简要描述 + 标注 `[原文含XX示意图]` |
| ⚪ 装饰 | 纯装饰/分隔/情绪配图 | 标注 `[原文含装饰图，不影响核心知识]` |

### 关键图描述格式

```markdown
> 📷 [原文图示]：三层架构层级体系——底层 Agent Core（对话/记忆/任务调度），
> 中层 Tool Layer（日程/邮件/检索/具身执行），上层 User Interaction（UI/播报/具身表达）。
> 每层之间有双向箭头连接。`[推断，建议回原文确认](链接)`
```

### 配额控制

单次 ingest 最多 **5 张图** 的 AI 理解，超出标注 `[原文含N张图，详见原文]`。

---

## 三、画板/白板（`<whiteboard token="xxx"/>`）

**fetch 输出**：只留 `<whiteboard token="xxx"/>` 占位标签。

### 处理步骤

1. 扫描 fetch 结果，提取所有 `<whiteboard token="xxx"/>`
2. 调用 `feishu_doc_media(action=download, resource_token=token, resource_type=whiteboard)` 下载缩略图到本地
3. 用 `read` 工具读取本地缩略图文件，主模型直接看图理解（优先方案）
   - 若主模型视觉能力不足，fallback 到 `image` 工具或 `miaoda-studio-cli image-understanding`
4. AI 视觉理解 → 输出两部分：
   - **结构化元素**：节点名、连线方向、层级关系
   - **补充描述**：手绘标注、自由元素、无法结构化的部分
5. 判断适合的 mermaid 类型 → 生成代码

### mermaid 类型匹配

| 画板结构 | mermaid 类型 | 说明 |
|---|---|---|
| 线性流程（A→B→C→D） | `flowchart LR/TD` | 单向链路 |
| 层级图（上下分层） | `flowchart TD` | 三层架构等 |
| 状态机（状态+转换条件） | `stateDiagram` | 状态流转 |
| 时序交互（角色来回） | `sequenceDiagram` | 手机↔服务端↔电脑 |
| 大量交叉连线 | `flowchart` 做骨架 + 文字补充 | 细节用描述补充 |
| 自由涂鸦/无结构 | ❌ 不适合 mermaid | 按图片策略纯文字描述化 |

### 输出格式（适合 mermaid 的画板）

```markdown
> 🎨 [原文画板] → 结构化还原 + 补充描述：
> 
> ```mermaid
> stateDiagram-v2
>   [*] --> 未授权登录
>   未授权登录 --> 已授权登录 : 扫码授权
>   已授权登录 --> 已连接 : 建立连接
>   已连接 --> 连接断开 : 网络异常
>   连接断开 --> 已连接 : 重连成功
>   已授权登录 --> 未授权登录 : 退出登录
> ```
> 
> 画板还标注了"方案一需同一局域网"的约束条件（位于左上角手写文字）。`[推断，建议回原文确认](链接)`
```

### 输出格式（不适合 mermaid 的画板）

按图片关键等级策略处理，文字描述化。

### 画板额外风险

- 缩略图分辨率低，手写文字 AI 可能识别不准
- mermaid 节点名/连线错一个就渲染歪了
- 必须标注 `[推断]`，比图片级别更高的不确定性提示
- 建议 prompt 中明确要求 AI 输出 mermaid 语法，同时输出无法结构化的补充描述

---

## 四、内嵌引用

| fetch 标签 | 处理方式 |
|---|---|
| `<sheet token="xxx"/>` | 调 `feishu_sheet(action=read, spreadsheet_token=xxx)` 读数据 → 按表格策略处理 |
| `<bitable token="xxx"/>` | 调 `feishu_bitable_app_table_record(action=list, app_token=xxx, table_id=xxx)` 读记录 → 触发 dataset 路由 |
| `<mention-doc token="xxx" type="bitable/wiki/docx">标题</mention-doc>` | 记录引用关系：`本节引用了 [标题](链接)，详情见原文` |

### sheet / bitable 的输出格式

```markdown
> 📎 [原文引用]：本节内嵌了电子表格 [表格标题](链接)，数据已提取至本页/关联 dataset 页。
```

### mention-doc 的输出格式

```markdown
> 📎 [原文引用]：本节引用了文档 [Loona Deskmate 工具UI展示需求表](链接)，详情见原文。
```

---

## 五、富文本标记

| fetch 标记 | 处理 |
|---|---|
| `<text bgcolor="light-yellow">xxx</text>` | 保留文字，标注 `⚠️重点：xxx` |
| `{folded="true"}` | fetch 已展开内容，正常读取，不特殊处理 |
| `<mention-user id="ou_xxx"/>` | 标注 `@[某人]`，不展开姓名 |
| `<mention-doc ...>` | 按内嵌引用策略处理 |

---

## 六、不支持块（`<!-- Unsupported block type: 999 -->`）

标注缺失，不猜测内容：

```markdown
> ⚠️ [原文嵌入内容]：原文此处包含嵌入内容（类型未识别），本 source 页无法还原，参见原文 [链接]
```

---

## 执行流程整合（Ingest 步骤 2 增加子步骤）

### 步骤 2a — 扫描富内容

扫描 fetch 的 Markdown，分类登记：
- image × N
- whiteboard × N
- lark-table × N
- sheet × N
- bitable × N
- mention-doc × N
- Unsupported × N

### 步骤 2b — 逐类处理

- **lark-table** → XML 解析为 Markdown 表格/摘要
- **image** → download 到本地 + `read` 看图（主模型优先）→ 分级描述化；主模型不够时 fallback 专用视觉模型
- **whiteboard** → download 缩略图到本地 + `read` 看图（主模型优先）→ mermaid 或描述化；主模型不够时 fallback
- **sheet** → API 读数据 → 表格策略
- **bitable** → API 读数据 → dataset 路由
- **mention-doc** → 记录引用关系
- **Unsupported** → 标注缺失

### 步骤 2c — 配额控制

- AI 视觉理解上限：**5 次/单次 ingest**（image + whiteboard 合计）
- 超出 → 标注 `[原文含N张图/画板，详见原文]`
- lark-table 解析上限：**3 个/单次 ingest**
- 超出 → 做摘要引用

### 步骤 2d — 融入拆分

处理结果写入对应 wiki 页内容中，每个富内容位置标注原文链接。

---

## Re-ingest 时的富内容更新

re-ingest 时，富内容处理策略与首次 ingest 相同，但需额外注意：

1. **图片/画板有更新** → 重新 download + AI 理解 → 对比原描述是否有变化
2. **表格有新增/修改行** → 重新解析 XML → 更新 wiki 页中的表格内容
3. **内嵌引用有变化** → 重新调 API 读数据 → 更新
4. **原描述标注 `[推断]`** → 新描述同样标注，不因历史描述存在而跳过重新推断