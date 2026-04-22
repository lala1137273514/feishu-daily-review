# Feishu Wiki Query 规则

## 触发条件

### 严格触发
- 用户的问题关键词出现在 Wiki Index 中 → 执行 Query 流程

### 不触发
- 用户的问题与 wiki 已沉淀知识无交集 → 正常回答，不走 Query SOP
- 用户只是分享了一个链接 → 先问意图，不自动 ingest 或 query

## 查询流程

1. **读 Wiki Index**（必须，不可跳过）
2. 判断问题类型，选择搜索优先路径：
   - 能力问题 → capabilities → concepts → sources
   - 场景问题 → scenarios → capabilities → sources
   - 概念/边界 → concepts → synthesis → sources
   - 法务/合规 → concepts → synthesis → sources
   - 综合/路线图 → synthesis → sources → capabilities/concepts
   - 数据/表格 → datasets → sources
   - 实体/是什么 → entities → concepts → sources
   - 映射/对应关系 → synthesis → concepts → capabilities
3. 读取最相关的 1-3 个 wiki 页面（feishu_fetch_doc）
4. wiki 足够 → 直接回答；不足 → 回溯 source/原始资料
5. 普通 query 不默认写文档

## 回答格式

每次 Query 回答必须包含以下部分（按顺序）：

### 1. 回答正文
直接回答用户的问题，内容完整、结构清晰。

### 2. 引用来源（必须）
```
**引用来源**：
- `目录/页面标题` — 一句话说明该页面贡献了什么信息
```
每个条目必须包含：目录类型 + 页面标题 + 贡献说明。
不要只写页面名而不说明贡献了什么，不要把引用混在正文中。

### 3. 知识缺口（条件触发）
Wiki 中缺少相关知识时如实报告：
```
**知识缺口**：
- Wiki 中目前缺少「XX」的内容，如有相关资料可以做一轮 ingest 补充
```

### 4. 归档建议（条件触发）
回答综合了 ≥3 个 wiki 页且有长期沉淀价值时：
```
**归档建议**：本次回答综合了 N 个页面，适合沉淀为 synthesis 页。需要归档吗？
```
归档建议不主动执行，只向用户提议，确认后才进入 Archive 流程。

## 搜索中的禁止事项
- 不要跳过 Wiki Index 直接回原始资料
- 不要把 query 退化成重新阅读所有 source
- 不要在没有用户要求时把每次 query 都写成文档
- 不要把"当前 wiki 没写清楚"误说成"没有相关知识"
- 不要在引用来源中只写页面名而不说明贡献了什么
- 不要把引用来源混在正文中间而不是放在末尾独立区块