# Feishu Search SOP

## 搜索的根目录假设

当用户已经明确指定某个飞书文件夹作为 wiki 根目录时，把该文件夹视为当前知识库根。

典型结构：
- 根目录
  - `sources/`
  - `concepts/`
  - `scenarios/`
  - `capabilities/`
  - `synthesis/`
  - `datasets/`
  - `entities/`
  - `Wiki Index`
  - `Wiki Log`

如果用户没有显式指定根目录，则默认使用当前正在维护的 wiki 根目录。

## Query / Search 的目标

Query 不是"去原始资料里重新研究一遍"，而是：
1. 优先利用已经沉淀的 wiki 页回答问题
2. 只在 wiki 不足时，才回到原始资料
3. 如回答具有长期价值，再决定是否 archive 为新的 synthesis 页面

## 搜索路径

### 一级入口：导航层
先看：
- `Wiki Index`
- `Wiki Log`

作用：
- `Wiki Index`：快速定位主题、目录、页面名称与覆盖范围
- `Wiki Log`：判断最近新增内容、最近更新主题、尚未完成的待补页

### 二级入口：按问题类型路由

#### 1. 能力问题
例子：
- "我们现在怎么定义 Slack 消息管理？"
- "Loona Developer 模式有哪些能力？"
- "日程查询时UI是怎么呈现的？"

优先路径：
1. `capabilities/`
2. `concepts/`
3. `sources/`
4. `synthesis/`（如果问题是综合比较）

#### 2. 场景问题
例子：
- "Loona 在桌面陪伴场景下有哪些典型用法？"
- "主动服务有哪些具体场景？"

优先路径：
1. `scenarios/`
2. `capabilities/`
3. `concepts/`
4. `sources/`

#### 3. 概念 / 边界问题
例子：
- "什么叫发送前确认？"
- "开发者模式协议边界是什么？"

优先路径：
1. `concepts/`
2. `synthesis/`
3. `sources/`

#### 4. 法务 / 合规问题
例子：
- "隐私政策里对图片和文档是怎么处理的？"
- "用户协议里怎么限定高风险用途？"

优先路径：
1. `concepts/`
2. `synthesis/`
3. `sources/`

#### 5. 版本 / 路线图 / 综合问题
例子：
- "国内版上线规划和开发者模式怎么衔接？"
- "比较两个方向的差异"

优先路径：
1. `synthesis/`
2. `sources/`
3. `capabilities/` / `concepts/`

#### 6. 数据 / 表格问题
例子：
- "UI展示需求表里有哪些Rive动画？"
- "多维表格的结构是什么？"

优先路径：
1. `datasets/`
2. `sources/`

#### 7. 实体 / 是什么问题
例子：
- "OpenClaw是什么？"
- "Slack在Loona中扮演什么角色？"

优先路径：
1. `entities/`
2. `concepts/`
3. `sources/`

#### 8. 映射 / 对应关系问题
例子：
- "消息澄清机制在UI层面是怎么实现的？"
- "抽象概念和具体UI之间怎么对应？"

优先路径：
1. `synthesis/`（映射关系通常沉淀在synthesis中）
2. `concepts/`
3. `capabilities/`

## 搜索 SOP

### 标准 Query 步骤
1. **读取 Wiki Index**（必须，不可跳过）
2. 根据问题类型决定优先查哪个目录
3. 读取最相关的 1-3 个页面
4. 如果已有 wiki 足够，就直接回答
5. 如果已有 wiki 不足，再回原始资料或 source 页面补证据
6. 普通 query 不默认写文档

### 当 wiki 不足时
如果现有 wiki 不能充分回答：
- 先补读相关 `sources/`
- 若 source 仍不足，再考虑回到原始飞书文档
- 如果补完后形成了稳定新结论，建议创建或更新 `synthesis/` 或相关页面

## 回答格式规范

### 必须包含的元素

每次 Query 回答必须包含以下三个部分（按顺序）：

1. **回答正文**：直接回答用户的问题，内容完整、结构清晰
2. **引用来源**：列出本次回答依据了哪些 Wiki 页面，统一格式如下：
3. **补充说明**（可选）：知识缺口或归档建议

### 引用来源格式

所有引用来源必须使用**可点击的 Markdown 链接**格式，并附上时间字段：

- source页：显示 `source_modified_at`（原文最后修改时间）
- 非source页：显示 `last_reviewed`（wiki页最后审视时间）

```
**引用来源**：
- 目录/[页面标题](飞书URL) — 一句话说明 | source_modified_at: 2026-04-27T04:05:25Z
- 目录/[页面标题](飞书URL) — 一句话说明 | last_reviewed: 2026-04-27
```

示例：
```
**引用来源**：
- concepts/[Agent-UI三层层级体系](https://f4x6dn8llc.feishu.cn/docx/xxx) — 三层统一设计原则 | last_reviewed: 2026-04-27
- capabilities/[日程与邮件UI能力](https://f4x6dn8llc.feishu.cn/docx/xxx) — 日程查询链路具体节点定义 | last_reviewed: 2026-04-27
- sources/[用户协议Loona Deskmate](https://f4x6dn8llc.feishu.cn/docx/xxx) — 免责声明与高风险用途限制 | source_modified_at: 2026-04-22T04:00:50Z
```

### 知识缺口格式

当 Wiki 中缺少相关知识时，必须如实报告：

```
**知识缺口**：
- Wiki 中目前缺少「XX」的内容，如有相关资料可以做一轮 ingest 补充
```

示例：
```
**知识缺口**：
- Wiki 中目前缺少「手机App与Loona DM连接协议」的内容，如有配对流程文档可以做一轮 ingest 补充
```

### 归档建议格式

当回答综合了多个 Wiki 页面的信息，具有长期沉淀价值时：

```
**归档建议**：本次回答综合了 3 个 Wiki 页面，适合沉淀为 synthesis 页。需要归档吗？
```

### 完整回答模板

```
（回答正文）

---

**引用来源**：
- `concepts/xxx` — xxx说明
- `capabilities/xxx` — xxx说明

**知识缺口**：（如有）
- Wiki 中目前缺少「XX」的内容

**归档建议**：（如有沉淀价值）
- 本次回答综合了 N 个页面，适合沉淀为 synthesis 页
```

### 格式注意事项
- 引用来源中每个条目必须包含：目录类型 + **可点击Markdown链接** + 贡献说明 + 时间字段
- source页用 `source_modified_at`，非source页用 `last_reviewed`
- 不要用纯文本代码块包裹页面标题（如 `concepts/xxx`），必须用链接格式
- 不要只写页面名而不说明贡献了什么
- 不要省略时间字段
- 不要把引用来源混在正文中，放在末尾独立区块
- 知识缺口和归档建议不是每次都有，只在符合条件时才出现
- 归档建议不要主动执行，只向用户建议，等用户确认后再 archive

## Archive SOP

当用户明确要求：
- "保存到 wiki"
- "把这个总结沉淀进去"
- "归档成知识库文档"

执行规则：
1. 默认新建到 `synthesis/`
2. 这是新的综合页，不直接覆盖已有页面
3. 页面应包含：
   - 这次回答的问题
   - 当前结论
   - 依据哪些现有 wiki 页面
   - 还存在什么不确定性
4. Archive 后必须更新：
   - `Wiki Index`
   - `Wiki Log`

## 搜索中的禁止事项
- 不要跳过 `Wiki Index` 直接回原始资料
- 不要把 query 退化成重新阅读所有 source
- 不要在没有用户要求时把每次 query 都写成文档
- 不要把"当前 wiki 没写清楚"误说成"没有相关知识"
- 不要在引用来源中只写页面名而不说明贡献了什么
- 不要把引用来源混在正文中间而不是放在末尾独立区块