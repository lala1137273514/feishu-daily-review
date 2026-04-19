# Feishu Write Strategy

## 写入调度规则

Feishu-native wiki 的最终结果要落在飞书云文档中。写入时默认遵循“稳态优先”原则，而不是吞吐优先。

### 默认策略
- 默认 **串行写入**，不要先并发 burst 再补救
- 单轮 ingest 先写 `source`
- 再按价值顺序写：`concepts/` → `capabilities/` → `scenarios/` → `synthesis/`
- 最后更新 `index` 与 `log`

### 限流处理

#### 1. request trigger frequency limit
如果飞书返回频率限制：
- 立即停止并发写入
- 改为单页串行继续
- 失败项记录到本轮待补清单
- 优先保证核心页先成功（source > concepts > 其他）

#### 2. folder locked
如果飞书返回 folder locked：
- 不要整轮中断
- 跳过当前页，继续其他可写页
- 最后回补失败项
- 给用户明确说明：是目标文件夹临时锁住，不是内容失败

### 部分成功的汇报规则
- 只能汇报真实成功创建的页面
- 失败项单独列出
- 若本轮未完成，明确说“待补页”而不是说“已完成”

## index / log 必更新规则

只要本轮属于正式 ingest，就必须处理导航层：

### index
至少更新：
- 本轮新增的 source
- 本轮新增的 concept / capability / scenario / synthesis

### log
至少记录：
- ingest 的资料标题
- 新增页面
- 更新页面（如有）
- 关键发现
- 待补页 / TODO

如果飞书限流导致本轮不能立即完成 index / log：
- 优先先把 log 补上“部分完成”记录
- 下轮继续补 index

## 推荐顺序模板

1. 创建/更新 source
2. 创建 concept
3. 创建 capability / scenario（如果适用）
4. 创建 synthesis（如果适用）
5. 更新 log
6. 更新 index
