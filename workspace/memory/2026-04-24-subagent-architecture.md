# Session: 2026-04-24 17:25:19 UTC

- **Session Key**: agent:main:main
- **Session ID**: a51f03a7-1fbd-4695-8c1b-ccf06b22a3bf
- **Source**: webchat

## Conversation Summary

assistant: 好问题，两个痛点都是真实踩过的坑。逐一拆解。

---

## 问题一：上下文窗口溢出

### 原来的设计回顾

原 skill 的 Plan-then-Execute 里有个关键拆法：
> subagent 只用于纯读操作（列文件/读内容/比对），主 agent 做写操作

### 对独立 wiki agent 还能复用吗？

**能，而且应该更好用。** 因为原来最扭曲的点是「subagent 读完 → 跨 session 传结果给主 agent 写」，中间有信息损耗和协调成本。现在 wiki agent 自己就是「读写一体」的，它不需要跨 agent 传结果了。

新模型：

```
用户发来一篇长文档要 ingest
        │
        ▼
wiki agent 自己读原文（用 feishu_fetch_doc）
        │
        ▼
文档太长（> 5000 字） → spawn subagent 做分析
  task: "这份文档讲了什么？提取核心概念、关键实体、操作流程"
  给 subagent 传入文档内容（task 里贴关键段落）
        │
        ▼
subagent 返回结构化摘要（几百字）
        │
        ▼
wiki agent 基于摘要 + 原文 token 信息 → 规划拆分 → 自己写 wiki 页
```

| 对比 | 原来（skill 模式） | 现在（独立 agent） |
|---|---|---|
| 谁读原文 | main agent | wiki agent 自己 |
| 谁分析 | subagent | subagent（一样） |
| 结果传递 | 跨 session 传回 main | 直接返回给 wiki agent |
| 谁写 wiki | main agent | wiki agent 自己 |
| OAuth 坑 | subagent 不能写 | wiki agent 自己能写，subagent 不碰 API |

**结论：这个模式不仅能复用，而且因为 wiki agent 自己就是 OAuth 持有者，比原来更简洁。**

---

## 问题二：长任务"卡住了？"

Ingest 串行创建 5 个飞书文档，每个 2-3 秒就是 10-15 秒。用户等得心慌。

### 方案：进度播报

在 skill SOP 里加一条规则——**每个写操作后发一条飞书消息播报进度**。

```python
# 伪代码
创建 sources/xxx → 发消息 "📝 已创建 sources/Loona-Deskmate-设计文档 (1/5)"
创建 concepts/xxx → 发消息 "📝 已创建 concepts/交互层级体系 (2/5)"  
创建 capabilities/xxx → "📝 已创建 capabilities (3/5)"
...
全部完成 → "✅ Ingest 完成，共创建 5 个页面，Index & Log 已更新"
```

这样用户看到消息在滚动，就知道没卡。消息间隔就是创建耗时，自然透传了进度。

### 再进阶：超时告警

如果某个操作超过 30 秒没进展（比如飞书 API 挂了），主动发一条：

> ⚠️ 创建页面超时，正在重试...

然后重试一次，还是不行就告诉用户具体哪个 API 报的什么错，用户知道问题在哪而不是干等。

---

## 要不要落地？

改动很小——就是在 skill 的 SOP 里塞几条进度播报规则。核心逻辑不动。

要我现在直接更新 skill 文件吗？🦞📚
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 16:48 UTC] 方案二可以方案一，这个subagent怎么去理解呢？能不能用一些更清凉的方式？因为我怕使用洒水 agent，它的一个能力好像也不太够。能不能另开一个会话？还是这个 agent 只不过是借用了另一个会话的一个 ID
assistant: 你问得很对，让我把架构说清楚。

---

## Subagent 的本质

`subagent` 不是什么「能力弱一点的 agent」——它用的就是同一个 agent 配置（同一个 model、同一个 workspace、同一套 skill）。它唯一的短板是：

> **subagent 没有当前用户的飞书 OAuth 上下文** → 不能调飞书 API

但这恰好不是问题——因为它的任务本来就是「纯读+分析」，不需要调 API。

---

## 三种替代方案对比

| 方案 | 原理 | 轻量程度 | 能力 |
|---|---|---|---|
| **A. subagent spawn**（现方案） | 每次 spawn 一个新 session，干完销毁 | ⭐⭐ 中等 | 能读文件、搜网、分析，无 OAuth |
| **B. 持久 reader session** | 创建一个长期活着的"读稿员" session，wiki agent 通过 `sessions_send` 把长文档扔给它分析，复用不销毁 | ⭐⭐⭐ 更轻 | 同 A，但免去重复加载 bootstrap |
| **C. 什么都不做，wiki agent 自己硬扛** | 自己读全文，赌上下文不爆 | ⭐⭐ 最简 | 有 OAuth，但长文档容易爆上下文 |

---

## 我推荐方案 B：持久 reader session

像雇了个兼职读稿员，不发工资，随叫随到：

```
创建一次（初始化）:
  sessions_spawn(agentId: "niuma-reviewer", mode: "session", label: "wiki-reader")
  → 得到一个 sessionKey，存下来

每次 ingest 长文档:
  wiki agent 读原文 → 太长（>5000字）
    ↓
  sessions_send(sessionKey, "帮我分析这篇文档，提取：
    1. 核心概念 2. 关键实体 3. 主要流程 4. 与其他文档的关联")
    ↓
  reader 返回结构化摘要（几百字）
    ↓
  wiki agent 基于摘要规划拆分 → 自己写 wiki
```

**好处：**
- 不重复加载 SKILL.md、SOUL.md（session 保持活跃）
- wiki agent 上下文始终干净（只装摘要，不装原文）
- reader 可以记住之前读过什么，跨文档做关联
- 没有 OAuth 问题（reader 不需要调 API）

**和 subagent spawn 的本质区别：**

```
spawn: 每次召唤 → 念咒语（bootstrap）→ 干一件事 → 消失 ✨
               ↑ 浪费 token

session: 召唤一次 → 念一次咒语 → 一直在旁边待命 → 叫一声就干 📚
                                                  ↑ 不浪费
```

---

要我把这个设计写进 skill SOP 里吗？改动点：在 ingest 流程的「读原文」步骤后加一条——「若文档 >5000 字，sessions_send 给 wiki-reader 做分析，等返回摘要后再规划拆分」。

这样 wiki agent 的上下文永远控制在几百字的摘要 + 规划，不会被原文撑爆。🦞
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 16:49 UTC] 我觉得可以，那就按这两个方案来吧
assistant: 动手。先看需要改的 reference 文件。






assistant: 最后在主 SKILL.md 架构总览里加上这两项。






assistant: 同步到主 workspace 的 skill。






assistant: 搞定 ✅ 改了三处：

---

## 变更清单

| 文件 | 改动 |
|---|---|
| **SKILL.md** | `subagent 使用规则` → 新增「长文档处理」+「进度播报」两节 |
| **feishu-ingest-sop.md** | 步骤 2 → 加入 wiki-reader 持久 session 使用流程 |
| **feishu-write-strategy.md** | 新增「进度播报规则」+「超时告警规则」 |

---

## 两个方案的落地细节

### 📡 进度播报

```
创建每个页面后：
  📝 已创建 sources/Loona-设计文档 (1/5)
  📝 已创建 concepts/交互层级 (2/5)
  ...

全部完成：
  ✅ Ingest 完成，共创建 5 个页面，Index & Log 已更新

如果卡住：
  ⏳ 正在创建 entities/xxx，飞书 API 响应较慢...
  超过 60 秒 → 跳过，记录失败，最后回补
  连续 3 次超时 → 停止本轮，报告用户
```

### 📚 wiki-reader 持久 session

```
首次 ingest → sessions_spawn(mode="session", label="wiki-reader")
              创建一个长期存活的"读稿员"

每次遇到 >5000 字的文档：
  sessions_send(reader, "帮我分析这篇...")
  → reader 返回 ≤500 字结构化摘要
  → wiki agent 基于摘要规划，上下文始终干净

reader 不用念咒语（不重复加载 bootstrap）
reader 不碰飞书 API（纯文本分析，不需 OAuth）
reader 能记住之前读过的，做跨文档关联
```

---

主 workspace 也同步了。现在链路是：**长文档自动分流 → reader 消化 → 摘要回传 → wiki agent 规划 → 串行写 → 逐页播报 → 完成**。等你飞书 OAuth 跑通，这个就能全链路验证 🦞📚
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 16:53 UTC] 测试一下
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 16:53 UTC] 测试一下
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 17:05 UTC] 为什么老是会断啊？
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 17:05 UTC] 为什么老是会断啊？
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 17:10 UTC] ？
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 17:22 UTC] 回复 秦宇龙: 
所以你完成了吗？
文档太大太复杂，用本地处理+全量覆写更稳妥。
那你完成了吗？我不是我用不了本地处理呀，你直接帮我操作呀
回复 秦宇龙: 
为什么不说话
文档太大太复杂，用本地处理+全量覆写更稳妥。
回复 秦宇龙: 
那你完成了吗？我不是我用不了本地处理呀，你直接帮我操作呀
文档太大太复杂，用本地处理+全量覆写更稳妥。
user: Sender (untrusted metadata):
```json
{
  "label": "openclaw-control-ui",
  "id": "openclaw-control-ui"
}
```

[Fri 2026-04-24 17:22 UTC] 回复 秦宇龙: 
所以你完成了吗？
文档太大太复杂，用本地处理+全量覆写更稳妥。
那你完成了吗？我不是我用不了本地处理呀，你直接帮我操作呀
回复 秦宇龙: 
为什么不说话
文档太大太复杂，用本地处理+全量覆写更稳妥。
回复 秦宇龙: 
那你完成了吗？我不是我用不了本地处理呀，你直接帮我操作呀
文档太大太复杂，用本地处理+全量覆写更稳妥。
