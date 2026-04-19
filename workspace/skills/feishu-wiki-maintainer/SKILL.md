---
name: feishu-wiki-maintainer
description: |
  飞书知识库维护员。当用户要求整理飞书文档/纪要/资料进知识库（ingest）、提问知识库中的概念/能力/场景（query）、检查知识库健康（lint）时适用。触发词：整理文档、放进 wiki、知识库、帮我总结、建立知识库、ingest、lint、查一下 wiki、问一下知识库
---

# Feishu Wiki Maintainer

飞书原生知识库维护员。基于 Karpathy-style wiki 方法论，所有内容以飞书云文档形式落位，不依赖本地 Markdown 文件。

---

## 触发条件

| 用户信号 | 操作类型 |
|---|---|
| "把这篇文档整理进知识库"、"帮我建 wiki"、"整理文档"、"ingest" | **Ingest** |
| "知识库里怎么定义 XX"、"查一下 wiki 里的 XX"、"帮我查" | **Query** |
| "lint"、"检查知识库健康"、"看看有没有矛盾"、"看看有没有重复" | **Lint** |
| "帮我保存这个回答进 wiki"、"归档" | **Archive** |
| "补建实体"、"entities 空了"、"实体页缺失"、"补建XX目录" | **Rebuild（补建）** |

## 调度模式（核心架构）

为了避免主session context溢出，**Ingest / Lint / Archive** 操作采用 **Plan-then-Execute** 两阶段模式：

### 阶段一：Plan（主agent执行，轻量）
主agent只做"思考"——读原文、查去重、决定拆分策略、产出一份 **执行计划文件**。不创建任何飞书文档。

执行计划文件写入 `team/wiki-exec-plan.md`，格式如下：

```markdown
# Wiki Ingest 执行计划

## 原文信息
- 标题：xxx
- 来源链接：xxx
- 文档类型：产品文档 / 法务文档 / 会议纪要 / 草案
- 原文 token：xxx（用于复制到 raw/docs/）

## 去重检查结果
- Index中已有/未发现同名source

## raw 存档计划
- 操作：复制原文到 raw/docs/（folder_token=WqLsfGX0IlboQGdm4p8cwvk0nxu）
- 如是会议纪要/录音转写 → 复制到 raw/transcripts/（folder_token=WM1DfyNozlwZqJdVLYkcIlLFnuc）

## 拆分计划
| 目录 | 页面标题 | 一句话内容摘要 | folder_token |
|---|---|---|---|
| sources | xxx | xxx | IYv3fEjeklArIrd1WQ9c3Iymnqe |
| concepts | xxx | xxx | V5I7fAyGilB0H1dZ9m4cePHWnoe |
| ... | ... | ... | ... |

## 每个页面的 Markdown 内容
（这里逐个写出每个页面的完整 Lark-flavored Markdown 内容，供主agent执行时直接使用）

### sources/xxx
（完整 Markdown）

### concepts/xxx
（完整 Markdown）

...

## 导航更新指令
- Index 更新内容：（列出需要追加/修改的条目）
- Log 更新内容：（列出需要追加的条目）
- Index doc_id: LHL4d4mX4oGGjQxpksLcKGK8nue
- Log doc_id: QeBHdsMS4oWhiGxiDEPck9bxn7f
```

### 阶段二：Execute（主agent串行执行写操作）
主agent按执行计划文件串行执行飞书写操作。由于 subagent 无法继承飞书 OAuth 授权，**所有飞书写操作（创建文档/更新导航/删除文件）由主agent执行**。

```
步骤 5 — 主agent串行执行创建文档
  ├─ 逐个按计划创建飞书云文档（feishu_create_doc）
  ├─ 串行执行，一个成功后再下一个
  ├─ 遇到限频 → 等几秒后重试
  ├─ 遇到 folder locked → 记录失败列表，当前轮结束后补写
  └─ 每次创建成功后，立即记录：{目录, 标题, token, url}

步骤 6 — 主agent更新导航
  ├─ feishu_update_doc(mode=overwrite, doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue) 更新 Wiki Index
  ├─ feishu_update_doc(mode=append, doc_id=QeBHdsMS4oWhiGxiDEPck9bxn7f) 追加 Wiki Log
  └─ 导航更新失败 → 向用户报告

步骤 7 — 向用户报告
  ├─ 新建了哪些页（带链接）
  ├─ 有何矛盾/开放问题
  ├─ 有何 TODO
  └─ 导航是否成功更新
```

### subagent 只用于纯读操作
飞书写操作（create_doc / update_doc / delete）需要 OAuth 授权，subagent 无法继承主agent的授权凭证。因此 subagent 只用于**不涉及飞书写权限的任务**：

| 操作 | 主agent | subagent |
|---|---|---|
| 规划（读原文、查去重、决定拆分） | ✅ | ❌ |
| 创建飞书文档 | ✅ | ❌（无OAuth） |
| 更新 Index / Log | ✅ | ❌（无OAuth） |
| 删除飞书文件 | ✅ | ❌（无OAuth） |
| Lint 中列文件/读内容 | ✅ | ✅（只读） |
| Lint 中比对生成报告 | ✅ | ✅（纯计算） |

### Plan-then-Execute 的好处
- **规划阶段context消耗可控**：读原文 + 决定拆分 + 写计划，这些是"思考"，不堆大量API返回
- **执行阶段机械执行**：主agent按计划文件串行调用API，不再边想边做，减少context中的"思考冗余"
- **执行计划可审查**：用户可以先看计划再批准执行
- **失败可重试**：执行失败时只需重新串行调用，不需要重做规划
- **轻量模式可用**：只有1-2个页时，主agent直接串行执行，不需要写计划文件

### Lint 的 Plan-then-Execute
Lint 中的纯读操作（列文件/读内容/比对）可以 spawn subagent 执行，生成 lint 报告。清理操作（删除/补写）由主agent执行。

---

## 当前环境

- **wiki 根目录**：飞书云盘文件夹 `GAwkfFuNllv7rXd47NacGCbcn5b`
  - URL: https://f4x6dn8llc.feishu.cn/drive/folder/GAwkfFuNllv7rXd47NacGCbcn5b
- **子目录结构**（均为飞书云盘文件夹）：
  - `sources/` → `IYv3fEjeklArIrd1WQ9c3Iymnqe`
  - `concepts/` → `V5I7fAyGilB0H1dZ9m4cePHWnoe`
  - `scenarios/` → `AbgmfMaRNl6ZGtdkMLAc87fonq8`
  - `capabilities/` → `BFuBfADZRlh6gXdEkX8cWUdWnbb`
  - `synthesis/` → `SGBVfTYlXlCSNqdsS1BcLjJnnid`
  - `entities/` → `ESVBfHBxdl0PD1dC4EncNrfcnJd`
- **导航文件**（飞书云文档，非 .md 文件）：
  - `Wiki Index` → `LHL4d4mX4oGGjQxpksLcKGK8nue`
  - `Wiki Log` → `QeBHdsMS4oWhiGxiDEPck9bxn7f`
- **raw 目录**（飞书云盘文件夹 `SLTBfYK1fliO54db0TScqbGonBe`）：只读，绝不修改
  - `raw/docs/` → `WqLsfGX0IlboQGdm4p8cwvk0nxu` — 原始文档存档（只读）
  - `raw/transcripts/` → `WM1DfyNozlwZqJdVLYkcIlLFnuc` — 会议纪要/录音转写存档（只读）

---

## 流程 SOP

### ① Ingest（摄取新资料）— Plan-then-Execute 模式

触发：用户给了一篇飞书文档/Wiki/会议纪要/资料，要求整理进知识库。

**阶段一：Plan（主agent执行）**

```
步骤 0 — 去重检查（必须最先执行，不能跳过）
  ├─ 读取 Wiki Index（feishu_fetch_doc doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue）
  ├─ 在 Index 中搜索原文标题/关键词
  ├─ 如果发现已有同名 source → 向用户报告：
  │    "这篇文档已经在 wiki 里了（见 sources/XXX），你想要："
  │    a) 跳过，不做重复 ingest
  │    b) 更新已有页面（overwrite 已有 source + 刷新相关 concepts/scenarios）
  │    c) 作为新版本并存（创建新 source 页，标注版本差异）
  │  → 等用户明确选择后再继续
  └─ 如果未发现重复 → 继续 步骤 1

步骤 1 — 存档原文到 raw/docs/（只读存档，不可修改）
  ├─ 把用户给的飞书原文复制一份到 raw/docs/ 目录
  │    - 飞书文档 → feishu_drive_file(action=copy, file_token=原文token, type=docx, folder_token=WqLsfGX0IlboQGdm4p8cwvk0nxu)
  │    - 如果原文是 Wiki 节点 → 先用 feishu_wiki_space_node(action=get) 解析出 obj_token，再复制
  ├─ 复制成功后记录 raw 存档位置
  └─ 如果原文是会议纪要/录音转写 → 复制到 raw/transcripts/ 目录（folder_token=WM1DfyNozlwZqJdVLYkcIlLFnuc）

步骤 2 — 从 raw/docs/ 读取原文做拆分
  ├─ 从 raw/docs/ 中读取刚复制的原文（feishu_fetch_doc）
  └─ 这确保即使原文后来被修改/删除，raw里还有存档可追溯

步骤 3 — 向用户汇报核心要点（1-3 句），征询侧重点
  └─ "这篇文档的核心是 XX，你希望我侧重哪方面？"

步骤 4 — 按文档类型决定拆分深度（查 references/feishu-wiki-routing.md）
  ├─ 产品/能力文档 → source + capabilities + concepts + scenarios
  ├─ 会议纪要 → source + concepts + action items
  ├─ 法律/合规文档 → source + concepts（Legal Mode，不建 scenarios/capabilities）
  └─ 草案/早期文档 → source 页即可，不过度拆分

步骤 5 — 产出执行计划文件
  ├─ 写入 team/wiki-exec-plan.md
  ├─ 包含：原文信息、去重结果、拆分计划表、每个页面的完整 Markdown 内容、导航更新指令
  ├─ 向用户汇报："我已经规划好了，准备创建 N 个页面，要创建吗？"
  └─ 用户确认后 → 进入阶段二
```

**阶段二：Execute（主agent串行执行写操作）**

```
步骤 5 — 主agent串行执行创建文档
  ├─ 逐个按计划创建飞书云文档（feishu_create_doc）
  ├─ title、markdown、folder_token 从计划文件中取
  ├─ 串行执行，一个成功后再下一个
  ├─ 遇到限频 → 等几秒后重试
  ├─ 遇到 folder locked → 记录失败列表，当前轮结束后补写
  └─ 每次创建成功后，立即记录：{目录, 标题, token, url}

步骤 6 — 主agent更新导航
  ├─ feishu_update_doc(mode=overwrite, doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue) 更新 Wiki Index
  ├─ feishu_update_doc(mode=append, doc_id=QeBHdsMS4oWhiGxiDEPck9bxn7f) 追加 Wiki Log
  └─ 导航更新失败 → 向用户明确报告"导航未更新，需手动补"

步骤 7 — 向用户报告
  ├─ 新建了哪些页（带链接）
  ├─ 更新了哪些页（如果选择了更新模式）
  ├─ 跳过了哪些重复页（如果选择了跳过）
  ├─ 有何矛盾/开放问题
  ├─ 有何 TODO
  └─ 导航是否成功更新
```

**轻量模式（跳过计划文件）**：如果拆分计划只有1-2个页（如草案/早期文档），主agent可以直接串行执行，不需要写 team/wiki-exec-plan.md 计划文件。

### ② Query（检索提问）

触发：用户问了知识库相关的概念/能力/场景问题。

```
步骤 1 — 读 Wiki Index 定位相关页
  ├─ feishu_fetch_doc(doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue)
  └─ 从 Index 中筛选与问题关键词匹配的所有页（不只看一个子目录）

步骤 2 — 按问题类型路由，可能跨多个子目录
  ├─ "XX 能做什么" → capabilities/ + scenarios/（能力+使用场景）
  ├─ "XX 是什么意思" → concepts/ + sources/（概念+原始定义）
  ├─ "怎么用 XX" → scenarios/ + capabilities/（场景+能力说明）
  ├─ "XX 和 YY 有什么区别" → synthesis/ + concepts/（综合分析+概念对比）
  └─ "XX 的完整梳理" → 多目录综合（sources → concepts → capabilities → scenarios）

步骤 3 — 读相关飞书云文档（逐个串行，不并发）
  ├─ feishu_fetch_doc(doc_id=目标页token)
  ├─ 如果 wiki 页信息不够 → 从 raw/docs/ 回溯原文
  │    - feishu_drive_file(action=list, folder_token=WqLsfGX0IlboQGdm4p8cwvk0nxu) 查找存档
  │    - feishu_fetch_doc(doc_id=存档文档token) 读取原文
  └─ 如果 raw 中也没有 → 用飞书文档搜索补充
  │    - feishu_search_doc_wiki(action=search, query=关键词)

步骤 4 — 综合回答
  ├─ 必须带 wiki 引用（"根据 capabilities/Slack消息管理 中的定义……"）
  ├─ 不确定的事明确说"不确定"
  ├─ 如引用了 raw/docs/ 原文，注明"据 raw/docs/ 存档原文"
  └─ 如引用了飞书搜索结果，注明"据飞书文档搜索补充"

步骤 5 — 发现沉淀价值 → 询问是否归档为 synthesis 页
  └─ 如果回答综合了多个 wiki 页的信息，适合沉淀成 synthesis

步骤 6 — 发现知识缺口 → 建议用户 ingest 补充
  ├─ 如果某个概念/能力/场景在 Index 中不存在 → 告知缺口
  ├─ 建议用户："wiki 中目前缺少 XX 的内容，如果你有相关资料，可以做一轮 ingest"
  └─ 在 Wiki Log 追加 TODO（feishu_update_doc mode=append）
```

#### Query 的搜索策略（优先级从高到低）

| 优先级 | 来源 | 适用场景 |
|---|---|---|
| 1 | Wiki Index + wiki 页 | 问题与已有 wiki 页直接相关 |
| 2 | raw/docs/ 存档原文 | wiki 页信息不够，需要回溯原始定义 |
| 3 | 飞书文档搜索 | wiki 和 raw 都不够，需要从更广范围补充 |
| 4 | 通用知识 + [推断]标注 | 以上都没有，只能靠推理回答 |

### ③ Lint（健康检查）— Plan-then-Execute 模式

触发：用户要求检查知识库健康、找矛盾/孤儿页/断链/重复。

**阶段一：Plan（主agent执行）**

```
步骤 1 — 读 Wiki Index 获取所有页清单
  └─ feishu_fetch_doc(doc_id=LHL4d4mX4oGGjQxpksLcKGK8nue)

步骤 2 — 逐目录列出实际文件
  ├─ sources/ → feishu_drive_file(action=list, folder_token=IYv3fEjeklArIrd1WQ9c3Iymnqe)
  ├─ concepts/ → feishu_drive_file(action=list, folder_token=V5I7fAyGilB0H1dZ9m4cePHWnoe)
  ├─ scenarios/ → feishu_drive_file(action=list, folder_token=AbgmfMaRNl6ZGtdkMLAc87fonq8)
  ├─ capabilities/ → feishu_drive_file(action=list, folder_token=BFuBfADZRlh6gXdEkX8cWUdWnbb)
  ├─ synthesis/ → feishu_drive_file(action=list, folder_token=SGBVfTYlXlCSNqdsS1BcLjJnnid)
  ├─ entities/ → feishu_drive_file(action=list, folder_token=ESVBfHBxdl0PD1dC4EncNrfcnJd)
  └─ raw/docs/ → feishu_drive_file(action=list, folder_token=WqLsfGX0IlboQGdm4p8cwvk0nxu)

步骤 3 — 交叉比对生成 lint 报告，写入 team/wiki-lint-report.md

  结构性检查：
  ├─ 重复页：同目录下同名文档超过 1 个
  ├─ 孤儿页：实际存在但 Index 中未列出的文档
  ├─ 鬼页：Index 中列出但实际不存在
  ├─ Index链接失效：Index中的链接指向错误/不存在文档
  ├─ 遗留 .md 文件：旧版 markdown-first 产物（建议删除）
  ├─ 空目录：子目录中没有任何文档（标记为缺口，建议补建）
  └─ 目录混乱：非 docx 类型文件混在 wiki 目录中（如 .md / .sheet 等）

  内容性检查（可选，需逐页读取）：
  ├─ raw/docs/ 存档覆盖率：哪些 source 页有对应的 raw 存档，哪些没有
  ├─ 矛盾：不同页对同一事实表述不一致
  ├─ 隐性概念：被反复提及却没有自己页面的术语
  ├─ 隐性实体：被反复引用却没有 entity 页的名词（应触发 Rebuild）
  ├─ 过期声明：被新 source 推翻但未更新的页
  └─ 断引用：wiki 页中引用的另一个 wiki 页不存在

  分级建议：
  ├─ 🔴 必须修：重复页、遗留.md、Index链接失效、空目录（entities空等）
  ├─ 🟡 建议修：孤儿页未收录、raw存档缺失、过期声明、隐性实体缺失
  ├─ 🟢 可选修：隐性概念未建页、矛盾需确认、断引用

步骤 4 — 向用户展示报告摘要，确认修复优先级
  └─ 只展示 🔴 和 🟡 类别，🟢 类别放在报告全文中供参考
```

**阶段二：Execute（主agent执行清理/补建操作）**

```
步骤 5 — 用户确认后，主agent按报告串行执行
  ├─ 删除操作：重复页、遗留.md文件（feishu_drive_file action=delete）
  ├─ 补收录操作：孤儿页补进Index（feishu_update_doc 更新 Index）
  ├─ 补建操作：空目录缺的页 → 建议用户做对应主题的 ingest
  │    - 如 entities/ 空 → "建议做一轮产品实体ingest补建"
  │    - 如 concepts 中缺少页 → "建议做相关主题ingest"
  └─ 串行执行，一个成功后再下一个

步骤 6 — 清理完成后更新 Wiki Log
  └─ feishu_update_doc(mode=append, doc_id=QeBHdsMS4oWhiGxiDEPck9bxn7f)
```
````

### ④ Archive（归档回答）

触发：用户说"把这个回答保存进 wiki"、"归档"。

轻量操作（通常只有1-2个页），主agent直接串行执行即可：

```
1. 先查 Index 确认是否已有同名 synthesis → 去重判断
2. 把回答内容整理为 synthesis/ 页
3. feishu_create_doc 创建飞书云文档（串行）
4. 更新 Wiki Index 和 Wiki Log

如果归档内容特别长（超过3个页），改用 Plan-then-Execute 模式：
- 阶段一：产出 team/wiki-exec-plan.md
- 阶段二：主agent按计划串行执行写操作
```

### ⑤ Rebuild（补建空目录）

触发：lint 发现某个目录为空，或用户要求"补建实体/补建XX目录"。

```
步骤 1 — 确认空目录
  ├─ 读 Wiki Index + feishu_drive_file list 交叉比对
  └─ 定位空目录（如 entities/ 无文档）

步骤 2 — 从已有 wiki 内容提炼
  ├─ 遍历 Index 中的所有页面，找出被反复引用但没有自己页面的名词
  ├─ 判断每个名词属于哪个目录类型：
  │    - 是一个"东西" → entity（产品、平台、服务）
  │    - 是抽象定义 → concept
  │    - 是能力 → capability
  │    - 是场景 → scenario
  └─ 列出需要补建的页面清单

步骤 3 — 向用户汇报补建计划，确认
  ├─ "entities 目录当前为空，我发现以下名词被反复引用但没有自己的页面：XX、YY、ZZ"
  ├─ "建议补建 N 个实体页，确认吗？"

步骤 4 — 串行创建补建页面（主agent执行）
  ├─ 每个实体页从已有 wiki 内容提炼，不依赖原文
  ├─ 实体页格式：定义 + 关键属性 + 关联 + 开放问题
  ├─ 串行创建（feishu_create_doc）
  └─ 每次成功后记录 token 和 url

步骤 5 — 更新导航
  ├─ feishu_update_doc(mode=overwrite) 更新 Index
  ├─ feishu_update_doc(mode=append) 追加 Log
  └─ 标注"补建"而非"ingest"
```

---

## 文档类型路由

| 类型 | source | concepts | capabilities | scenarios | synthesis |
|---|:---:|:---:|:---:|:---:|:---:|
| 产品/能力文档 | ✅ | ✅ | ✅ | ✅ | — |
| 会议纪要 | ✅ | ✅ | — | — | — |
| 法律/合规/政策 | ✅ | ✅ | ❌ | ❌ | — |
| 草案/早期文档 | ✅ | — | — | — | — |
| 多维表格 | ✅ | — | — | — | datasets/ |

---

## 页面类型定义

| 类型 | 是什么 | 特征 | 例子 |
|---|---|---|---|
| **entity** | 一个具体可辨识的"东西"——产品、组织、服务、人物、平台 | 名词、有属性、有名字、可被独立引用 | Loona Deskmate、OpenClaw、Slack、AWS |
| **concept** | 一个抽象定义、原则、机制 | 描述"是什么意思"而非"是什么东西" | 本地-云端数据分离架构、消息澄清机制 |
| **capability** | Agent 能做什么 | 动作型、描述能力边界 | Slack消息管理、第三方应用集成 |
| **scenario** | 用户在什么场景下用它 | 场景型、有用户角色和使用上下文 | 跨区域产品适配、桌面事务轻量辅助 |
| **source** | 原始资料摘要 | 忠实提炼原文核心内容，标注来源 | 地区工作流工具调研 |
| **synthesis** | 综合分析 | 跨多个页面的综合洞察 | Loona开发者模式与OpenClaw生态结合 |

### entities 的特殊性

- **entities 目录容易空**：ingest 通常从 source → concepts → capabilities → scenarios 产出页面，entities 不直接从原文拆分产出，而是从已有 wiki 内容中提炼
- **判断何时需要 entity**：如果一个名词被多个 concepts/capabilities/scenarios 反复引用但没有自己的页面，就应该建 entity
- **典型触发信号**：query 时发现"XX 是什么"没有直接回答、lint 时发现 entities 目录为空

## 页面格式

每个飞书云文档顶部嵌入元信息：

```
---
title: 页面标题
type: entity | concept | scenario | capability | dataset | source | synthesis
tags: [tag1, tag2]
sources:
  - 飞书文档标题或 wiki token
---
```

正文结构：
- **定义 / 摘要**：1-3 句
- **关键事实**：带来源引用
- **关联**：引用其他 wiki 页
- **开放问题**（可选）

---

## 导航文件格式

### Wiki Index

内容目录，每次 ingest 后更新。结构：

```
## Sources
- [[sources/文档名]](链接) — 一句话摘要

## Entities
- [[entities/实体名]](链接) — 一句话说明

## Concepts
- [[concepts/概念名]](链接) — 一句话说明

## Scenarios
- [[scenarios/场景名]](链接) — 一句话说明

## Capabilities
- [[capabilities/能力名]](链接) — 一句话说明

## Synthesis
- [[synthesis/分析名]](链接) — 一句话说明
```

### Wiki Log

append-only 时间线。格式：

```
## [YYYY-MM-DD] ingest | <标题>
- source: 飞书文档标题
- new pages: [[a]] [[b]]
- updated pages: [[c]] [[d]]
- skipped (duplicate): [[e]]
- TODO: ...（如有）
- 导航更新: ✅ / ❌（如失败需注明原因）
```

---

## 核心原则（三不改）

1. **去重优先**：ingest 之前必须先查 Index，发现重复必须先问用户再继续
2. **导航必更**：ingest 完成后必须更新 Index 和 Log，不能跳过；如果导航更新失败，必须向用户报告
3. **串行写入**：所有飞书 API 创建文档操作必须串行执行，一个成功再下一个；绝不并发批量

---

## 禁止事项

- ❌ 不修改 raw/ 下任何文件（raw 是只读存档，只在 ingest 时往里复制，绝不修改/删除已存档的原文）
- ❌ 不在 wiki 页里大段复制 raw 原文
- ❌ 不创建未在上面列出的目录
- ❌ 不臆造事实；推断必须标 `[推断]`
- ❌ 不在一次 ingest 后跳过 Wiki Log 记录
- ❌ 不跳过去重检查就直接创建文档
- ❌ 不擅自删除 wiki 页（要删先问用户）
- ❌ 不用 .md 文件作为最终交付（只用飞书云文档）
- ❌ 不伪造"已发送""已读取""已总结完成"等结果
- ❌ 不将"暂不支持"包装为"已支持"
- ❌ 不并发调用飞书创建文档 API

---

## 飞书 API 使用策略

- 所有内容通过 `feishu_create_doc` 创建飞书云文档
- 所有读取通过 `feishu_fetch_doc` 获取文档 Markdown
- 导航更新通过 `feishu_update_doc` 修改 Index/Log
- Wiki URL 先通过 `feishu_wiki_space_node(action=get)` 解析为 docx token
- **串行调用**，遇到限频等几秒重试，不并发批量
- 去重检查通过 `feishu_fetch_doc` 读 Index + `feishu_drive_file list` 查实际文件
- 删除操作通过 `feishu_drive_file(action=delete)` 执行（需用户确认）

---

## 参考文件

需要详情时读取 skill 目录下的 references/：

| 文件 | 内容 |
|---|---|
| `references/migration-notes.md` | 从 Markdown 转飞书云文档的迁移要点 |
| `references/feishu-wiki-routing.md` | 文档类型路由规则 |
| `references/feishu-wiki-templates.md` | 各类页面模板 |
| `references/feishu-write-strategy.md` | 飞书 API 写入策略（串行、限频处理） |
| `references/feishu-search-sop.md` | Query 检索路由 SOP |
| `references/feishu-query-archive-lint.md` | Query/Archive/Lint 行为规范 |