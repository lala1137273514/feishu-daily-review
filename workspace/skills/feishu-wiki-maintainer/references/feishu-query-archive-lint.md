# Feishu Query / Archive / Lint Rules

## Query

### 触发场景
- “我们之前怎么定义 X？”
- “总结一下和 Y 相关的内容”
- “基于 wiki 比较 A 和 B”
- “现在知识库里关于 Z 有哪些结论？”

### 查询流程
1. 先读 `index`
2. 根据问题类型定位相关页面：
   - 能力问题 → `capabilities/` 优先，再看 `concepts/` 与 `sources/`
   - 场景问题 → `scenarios/` 优先，再看 `capabilities/` 与 `sources/`
   - 法务 / 边界问题 → `concepts/` 优先，再看 `synthesis/` 与 `sources/`
   - 路线图 / 综合问题 → `synthesis/` 优先，再回 `sources/`
3. 优先使用现有 wiki 页回答，不足时再回原始资料
4. 回答时尽量点明依据了哪些 wiki 页面
5. 普通 query 默认不写文档

## Archive

### 何时归档
当用户明确要求以下动作时，执行 archive：
- “保存到 wiki”
- “归档这个总结”
- “把这个结论沉淀进去”
- “写成一篇知识库文档”

### 归档规则
- Archive 产物默认写入 `synthesis/`
- Archive 是新的综合页，不默认覆盖已有页
- Archive 页面需要说明：
  - 本页回答了什么问题
  - 基于哪些已存在 wiki 页
  - 当前结论是什么
  - 哪些地方仍有不确定性

### Archive 后动作
- 更新 `index`
- 更新 `log`
- 在 `log` 中标明本次属于 query/archive

## Lint

### 目标
Lint 用来检查知识库是否“越来越像一个能复用的知识系统”，而不只是堆文档。

### 自动修复（可执行）
- `index` 缺失已存在页面 → 补 entry
- `index` 指向不存在页面 → 标记缺失，不直接删
- 明显重复命名但标题表达不一致 → 报告并建议统一
- 已知失败页在本轮补成功后 → 从待补列表中移除

### 报告优先（默认不直接改）
- 重复概念
- 孤儿页
- source 页很多，但没有沉淀出 capability / concept / synthesis
- 页面过长或承载多个主题
- 法务页被误拆成产品场景页
- 旧页面结论被新 source 影响但未刷新
- Archive 页面引用的基础知识已明显变化

### Lint 后动作
- 更新 `log`
- 若变更了 `index`，同步记录
- 默认向用户报告，不直接大改页面结构

## 导航层约束

### index
至少包含：
- 按目录分类的页面列表
- 每页一句话说明
- 当前知识覆盖范围一眼可扫

### log
至少记录：
- 日期
- 操作类型（ingest / query / archive / lint / workflow-upgrade）
- 本轮新增页
- 本轮关键发现
- TODO / 待补页

## Initialization

首次正式 ingest 时，如果还没有完整导航层：
- 创建飞书文档版 `Wiki Index`
- 创建飞书文档版 `Wiki Log`
- 后续所有正式 ingest / archive / lint 都优先更新这两个文档

若用户只是 query 或 lint，而导航层尚未建立：
- 先提示“建议先完成至少一轮 ingest 初始化 wiki”
- 不要为了 query 临时伪造完整知识库
