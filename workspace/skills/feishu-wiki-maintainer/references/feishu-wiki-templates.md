# Feishu Wiki Templates

## Source Page Template

用于整理单篇原始资料（飞书文档、纪要、说明文档）到 `sources/` 对应目录。

```markdown
<callout emoji="📌" background-color="light-blue">
这是基于原始资料整理出的 source 页，采用飞书云文档原生格式呈现，便于后续协作与补充。
</callout>

## 定义 / 摘要
用 3-5 句写清这篇资料讲什么、属于什么范围、它的核心约束是什么。

## 关键事实 / 详细说明
- 事实 1
- 事实 2
- 事实 3

## 关联
- capabilities/某能力 — 关系说明
- concepts/某概念 — 关系说明
- scenarios/某场景 — 关系说明

## 开放问题
- 待核验问题 1
- 待补充问题 2
```

## Capability Page Template

用于整理某项 Agent 能力。

```markdown
<callout emoji="🧠" background-color="light-green">
这是从 source 文档中抽象出的能力页，强调 Agent 在某场景下能做什么、不能做什么、如何安全地做。
</callout>

## 定义 / 摘要
一句话说明能力边界与作用。

## 关键事实 / 详细说明
- 这个能力覆盖哪些动作
- 哪些动作受权限/API/工具限制
- 用户表达不清时如何处理
- 风险任务何时要确认

## 关联
- sources/对应资料
- concepts/相关概念
- scenarios/相关场景

## 开放问题
- 后续还要验证或补齐的点
```

## Concept Page Template

用于整理抽象规则、术语、机制。

```markdown
## 定义 / 摘要
一句话说明这个概念是什么。

## 关键事实 / 详细说明
- 规则 1
- 规则 2
- 规则 3

## 关联
- capabilities/对应能力
- scenarios/对应场景
```

## Scenario Page Template

用于整理用户使用场景。

```markdown
## 定义 / 摘要
说明这个场景里用户在做什么，Agent 需要完成什么。

## 关键事实 / 详细说明
- 常见输入是什么
- 处理流程是什么
- 风险点在哪里
- 结果应该如何返回

## 关联
- capabilities/对应能力
- concepts/支撑概念
```

## Index Update Template

```markdown
## Sources（原始资料摘要）
- sources/页面名 — 一句话说明

## Concepts（概念）
- concepts/页面名 — 一句话说明

## Scenarios（场景）
- scenarios/页面名 — 一句话说明

## Capabilities（能力）
- capabilities/页面名 — 一句话说明
```

## Log Update Template

```markdown
## [YYYY-MM-DD] ingest | 标题

- source:
  - 飞书文档链接或标题
- new pages:
  - sources/xxx
  - capabilities/xxx
  - concepts/xxx
  - scenarios/xxx
- key findings:
  - 发现 1
  - 发现 2
- TODO:
  - 待处理事项 1
```
