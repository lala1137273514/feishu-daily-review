# 飞书交互卡片构建规范

本文件定义飞书交互卡片（`msg_type=interactive`）的通用构建规范，适用于所有通过飞书渠道输出结构化信息的场景。

---

## 一、JSON 结构规范

### 必须使用旧版卡片 JSON 1.0 结构

```json
{
  "config": {"wide_screen_mode": true},
  "header": {
    "title": {"tag": "plain_text", "content": "📚 卡片标题"},
    "template": "blue"
  },
  "elements": [
    {"tag": "div", "text": {"tag": "lark_md", "content": "单行内容"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "另一行内容"}}
  ]
}
```

### 禁止使用新版 JSON 2.0 结构

新版结构（`"tag": "markdown"` 作为独立 element）**会导致渲染失败**，不可使用。

---

## 二、核心约束

### ⛔ 每行内容必须是独立 div element

`lark_md` 的 content 中**禁止用 `\n` 拼接多行链接列表**，这会导致整张卡片渲染失败。

```json
// ❌ 错误：\n 拼接多行
{"tag": "div", "text": {"tag": "lark_md", "content": "**引用来源**\nconcept [标题](URL) — 说明\ncapability [标题](URL) — 说明"}}

// ✅ 正确：每行独立 div
{"tag": "div", "text": {"tag": "lark_md", "content": "**引用来源**"}},
{"tag": "div", "text": {"tag": "lark_md", "content": "concept [标题](URL) — 说明"}},
{"tag": "div", "text": {"tag": "lark_md", "content": "capability [标题](URL) — 说明"}}
```

**例外**：短文本中的 `\n` 用于简单换行（如两行纯文字描述）是可以的，但**只要涉及链接列表，就必须拆行**。

### ✅ 宽屏模式

所有卡片默认开启 `"config": {"wide_screen_mode": true}`。

---

## 三、可用语法

| 语法 | 效果 | 注意 |
|---|---|---|
| `**加粗**` | 加粗 | 加粗内容只能是中文或英文，不能有中文符号或表情 |
| `[链接文本](URL)` | 可点击超链接 | ✅ |
| `<font color='red'>文字</font>` | 彩色文本 | 颜色枚举见下方 |
| `<text_tag color='blue'>标签</text_tag>` | 标签组件 | 待验证渲染效果 |
| `` `反引号` `` | 行内代码/元数据包裹 | ✅ |
| `---` | 分割线 | 用 `"tag": "hr"` 独立 element 更稳定 |
| `"tag": "hr"` | 分割线 element | ✅ 推荐 |
| `1. 有序列表` / `- 无序列表` | 列表 | 在 lark_md 中可用 |
| `#### 四级标题` / `##### 五级标题` | 标题 | 不支持 # / ## / ### |

### `<font>` 颜色枚举

`neutral`, `blue`, `turquoise`, `lime`, `orange`, `violet`, `wathet`, `green`, `yellow`, `red`, `purple`, `carmine`

### `<text_tag>` 颜色枚举（同上）

`neutral`, `blue`, `turquoise`, `lime`, `orange`, `violet`, `wathet`, `green`, `yellow`, `red`, `purple`, `carmine`

### header template 颜色枚举

`blue`, `turquoise`, `green`, `yellow`, `orange`, `red`, `carmine`, `violet`, `wathet`, `purple`, `indigo`, `grey`

---

## 四、颜色/emoji 语义对照表

### 语义颜色

| 含义 | `<font>` 颜色 | header template | 用途 |
|---|---|---|---|
| 正常/完成/成功 | `green` | `green` | 操作完成、状态正常 |
| 警告/待确认/缺口 | `orange` | `orange` | 知识缺口、待确认事项 |
| 错误/问题/风险 | `red` | `red` | 错误、失败、高风险 |
| 信息/引用/说明 | `blue` | `blue` | 常规信息、引用来源 |
| 补充/提示 | `violet` / `wathet` | `turquoise` | 辅助说明、补充描述 |

### 语义 emoji

| emoji | 用途 |
|---|---|
| 📚 | 知识库相关、Query 回答 |
| 📝 | 操作进度、创建/更新 |
| ⚠️ | 知识缺口、异常提醒 |
| ✅ | 完成、正常状态 |
| 🔄 | 更新、re-ingest |
| 🆕 | 新增、新建 |
| 📦 | 归档、沉淀 |
| 🔍 | 搜索、查询 |
| 📊 | 数据、表格 |
| 🎨 | 画板、设计 |
| 📷 | 图片 |
| 📎 | 引用 |
| ❌ | 错误、失败 |

---

## 五、通用卡片模板

### 基础结构

```
header（标题栏 + 颜色）
  ↓
正文区（div × N）
  ↓
分割线（hr）
  ↓
来源/引用区（div × N，每条独立）
  ↓
分割线（hr）
  ↓
状态标注区（font color）
```

### 最小卡片（2-3 行）

```json
{
  "config": {"wide_screen_mode": true},
  "header": {"title": {"tag": "plain_text", "content": "📝 操作标题"}, "template": "blue"},
  "elements": [
    {"tag": "div", "text": {"tag": "lark_md", "content": "正文内容"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "补充说明"}}
  ]
}
```

---

## 六、场景适配示例

### 1. Query 回答

```json
{
  "config": {"wide_screen_mode": true},
  "header": {"title": {"tag": "plain_text", "content": "📚 {问题主题}"}, "template": "blue"},
  "elements": [
    {"tag": "div", "text": {"tag": "lark_md", "content": "{回答正文}"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "**引用来源**"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "concept [页面标题](URL) — 说明 `last_reviewed: YYYY-MM-DD`"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "source [页面标题](URL) — 说明 `source_modified_at: YYYY-MM-DDTHH:MM:SSZ`"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "<font color='red'>**知识缺口**</font>：缺少「XX」的内容"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "<font color='green'>**归档建议**</font>：适合沉淀为 synthesis 页"}}
  ]
}
```

### 2. Ingest 进度汇报

```json
{
  "config": {"wide_screen_mode": true},
  "header": {"title": {"tag": "plain_text", "content": "📝 Ingest: {原文标题}"}, "template": "blue"},
  "elements": [
    {"tag": "div", "text": {"tag": "lark_md", "content": "已创建 N 个页面，导航已更新"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "**新建页面**"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "sources/[页面标题](URL) — 说明"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "concepts/[页面标题](URL) — 说明"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "capabilities/[页面标题](URL) — 说明"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "<font color='orange'>**待确认**</font>：是否需要 re-ingest 相关关联页？"}}
  ]
}
```

### 3. Lint 健康报告

```json
{
  "config": {"wide_screen_mode": true},
  "header": {"title": {"tag": "plain_text", "content": "🔍 Lint: 时效性检查"}, "template": "orange"},
  "elements": [
    {"tag": "div", "text": {"tag": "lark_md", "content": "**检查结果概览**"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "<font color='red'>状态A（原文有更新）：8 个</font>"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "<font color='orange'>状态B（未收录）：22 个</font>"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "<font color='green'>状态D（无变化）：20 个</font>"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "**修复操作**"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "已修正状态C 10 个（token 指向更新）"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "已更新 Folder Timestamps"}}
  ]
}
```

### 4. Archive 通知

```json
{
  "config": {"wide_screen_mode": true},
  "header": {"title": {"tag": "plain_text", "content": "📦 Archive: {标题}"}, "template": "green"},
  "elements": [
    {"tag": "div", "text": {"tag": "lark_md", "content": "已创建 synthesis 页，综合了 N 个 Wiki 页面"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "**新建页面**"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "synthesis/[页面标题](URL) — 对比标题"}},
    {"tag": "hr"},
    {"tag": "div", "text": {"tag": "lark_md", "content": "Index 和 Log 已更新"}}
  ]
}
```

### 5. 进度播报（Ingest 过程中逐页通知）

```json
{
  "config": {"wide_screen_mode": true},
  "header": {"title": {"tag": "plain_text", "content": "📝 进度: {序号}/{总数}"}, "template": "blue"},
  "elements": [
    {"tag": "div", "text": {"tag": "lark_md", "content": "已创建 sources/[页面标题](URL) (1/5)"}},
    {"tag": "div", "text": {"tag": "lark_md", "content": "<font color='green'>✅ 成功</font>"}}
  ]
}
```

---

## 七、禁忌清单

| ❌ 禁止 | 原因 |
|---|---|
| `\n` 拼接多行链接列表 | 渲染失败 |
| 新版 JSON 2.0 结构（`"tag": "markdown"`） | 渲染失败 |
| `#` / `##` / `###` 标题 | 飞书不支持，卡片显示异常 |
| `<font>` 包裹 `<person>` 标签 | person 标签不能嵌套在 font 中 |
| 加粗中包含中文符号或表情 | `**加粗**` 中间只能是中文或英文 |
| http URL 作为 `image_key` | 图片只支持飞书 image_key，不支持 http 链接 |
| 猜测用户 ID | @人 必须用用户提供的真实 ID |
| 大段复制原文进卡片 | 卡片应精炼，不是原文搬运 |

---

## 八、发送方式

通过 `message` 工具以 bot 身份发送：

```
message(
  action: "send",
  channel: "feishu",
  msg_type: "interactive",
  target: "user:ou_xxx" 或 "chat:oc_xxx",
  message: <卡片 JSON 字符串>
)
```

不需要用户身份 OAuth，bot 身份即可发送交互卡片。

---

## 九、与各 Skill 的关系

- **feishu-wiki-maintainer**：Query/Ingest/Lint/Archive/进度播报 → 引用本规范构建卡片
- **其他飞书 agent**：需要输出结构化信息时 → 引用本规范构建卡片
- **feishu-channel-rules**：所有飞书对话自动加载 → 通过 SKILL.md 引用本规范

各 skill 的 SOP 中只需写"按 `feishu-channel-rules/references/interactive-card-spec.md` 构建卡片"，不用重复定义卡片结构。