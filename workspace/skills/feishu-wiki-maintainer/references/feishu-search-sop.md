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
  - `Wiki Index`
  - `Wiki Log`

如果用户没有显式指定根目录，则默认使用当前正在维护的 wiki 根目录。

## Query / Search 的目标

Query 不是“去原始资料里重新研究一遍”，而是：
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
- “我们现在怎么定义 Slack 消息管理？”
- “Loona Developer 模式有哪些能力？”

优先路径：
1. `capabilities/`
2. `concepts/`
3. `sources/`
4. `synthesis/`（如果问题是综合比较）

#### 2. 场景问题
例子：
- “Loona 在桌面陪伴场景下有哪些典型用法？”
- “主动服务有哪些具体场景？”

优先路径：
1. `scenarios/`
2. `capabilities/`
3. `concepts/`
4. `sources/`

#### 3. 概念 / 边界问题
例子：
- “什么叫发送前确认？”
- “开发者模式协议边界是什么？”

优先路径：
1. `concepts/`
2. `synthesis/`
3. `sources/`

#### 4. 法务 / 合规问题
例子：
- “隐私政策里对图片和文档是怎么处理的？”
- “用户协议里怎么限定高风险用途？”

优先路径：
1. `concepts/`
2. `synthesis/`
3. `sources/`

#### 5. 版本 / 路线图 / 综合问题
例子：
- “国内版上线规划和开发者模式怎么衔接？”
- “比较两个方向的差异”

优先路径：
1. `synthesis/`
2. `sources/`
3. `capabilities/` / `concepts/`

## 搜索 SOP

### 标准 Query 步骤
1. 读取 `Wiki Index`
2. 根据问题类型决定优先查哪个目录
3. 读取最相关的 1-3 个页面
4. 如果已有 wiki 足够，就直接回答
5. 如果已有 wiki 不足，再回原始资料或 source 页面补证据
6. 回答时尽量说明依据了哪些页面
7. 普通 query 不默认写文档

### 当 wiki 不足时
如果现有 wiki 不能充分回答：
- 先补读相关 `sources/`
- 若 source 仍不足，再考虑回到原始飞书文档
- 如果补完后形成了稳定新结论，建议创建或更新 `synthesis/` 或相关页面

## Archive SOP

当用户明确要求：
- “保存到 wiki”
- “把这个总结沉淀进去”
- “归档成知识库文档”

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
- 不要把“当前 wiki 没写清楚”误说成“没有相关知识”
