# Migration Notes: Karpathy-style Wiki → Feishu-native Wiki

## 核心迁移原则

把 `karpathy-llm-wiki` 里的方法论迁移到飞书原生文档工作流时，保留的是 **知识编译思路**，替换的是 **最终载体**。

- 保留：ingest / query / lint 的思路
- 保留：source / concept / scenario / capability / synthesis 的页面分类
- 保留：不臆造、可追溯、持续演进、小步勤更
- 替换：最终产物不落 `.md` 文件为主，而是优先落飞书云文档 / 知识库节点 / 云盘目录

## 新工作流约束

1. **飞书原生文档优先**
   - 最终交付默认是飞书文档，而非本地 Markdown
   - Markdown 仅可作为中间草稿，不应作为主要结果汇报给用户

2. **目录映射仍保留**
   - `sources/` → 飞书文件夹中的 source 文档
   - `concepts/` → 飞书文件夹中的 concept 文档
   - `scenarios/` → 飞书文件夹中的 scenario 文档
   - `capabilities/` → 飞书文件夹中的 capability 文档
   - `synthesis/` → 飞书文件夹中的综合分析文档

3. **日志与索引也文档化**
   - `index.md` → 飞书文档版 index
   - `log.md` → 飞书文档版 log

4. **引用策略调整**
   - 原 Karpathy 风格偏 Markdown 双链
   - 飞书版默认写成“目录/页面名”或直接附飞书文档链接
   - 若未来用户需要，可进一步演化成知识库节点互链

## 适配场景

这个 skill 特别适用于：
- 用户已经在飞书云盘/知识库里组织 wiki
- 用户希望把飞书文档持续整理为知识库
- 用户强调“最终交付应在飞书中可直接查看和协作”
- 用户需要 Karpathy-style 知识编译，但不想落本地 md 文件

## 暂不默认做的事

- 不默认删除已上传的 `.md` 文件，除非用户明确要求清理
- 不默认修改用户自己的 CLAUDE.md / 工作手册，除非用户明确要求
- 不默认把飞书文档再同步回本地 raw/wiki 目录，除非用户明确要求保留本地镜像
