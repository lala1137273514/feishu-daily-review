# Feishu Wiki Archive SOP

## 触发条件

### 严格触发
- 用户明确说"保存进 wiki"、"归档"、"沉淀这个回答"、"写成知识库文档"

### 弱触发（只建议，不执行）
- Query 回答综合了 ≥3 个 wiki 页且有长期沉淀价值 → 可以建议 Archive
- 建议格式：≤ 1 句

## 流程

### 步骤 1 — 查 Index 确认去重
feishu_fetch_doc(doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue)

- 发现已有同名 synthesis → 问用户：更新已有页 or 并存
- 未发现重复 → 继续

**澄清长度限制**：≤ 2 句 + 2 个选项

### 步骤 2 — 整理回答内容为 synthesis 页
页面必须包含：
- 本页回答了什么问题
- 当前结论
- 依据哪些已有 wiki 页面
- 还存在什么不确定性

写出完整 Markdown。

### 步骤 3 — 创建飞书云文档
feishu_create_doc(title, markdown, folder_token=SGBVfTYlXlCSNqdsS1BcLjJnnid)

**轻量模式**（1-2 个页）：主 agent 直接串行执行
**重量模式**（超过 3 个页）：改用 Plan-then-Execute，写 team/wiki-exec-plan.md

### 步骤 4 — 更新导航
1. feishu_update_doc(mode=overwrite, doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue) 更新 Wiki Index
2. feishu_update_doc(mode=append, doc_id=QeBHdsMS4oWhiGxiDEPck9bxn7f) 追加 Wiki Log

### 步骤 5 — 向用户报告
新建了哪个 synthesis 页（带链接）。