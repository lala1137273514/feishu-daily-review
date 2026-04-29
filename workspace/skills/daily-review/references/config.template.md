# 配置（模板）

> ⚠️ 此文件是模板。实际运行时的配置保存在 `references/config.md`（已加入 .gitignore，不提交）。
> 首次使用请运行初始化流程，详见 `references/setup.md`。

## 存储

```yaml
# 复盘文档存放位置
folder_token: "{{FOLDER_TOKEN}}"          # 飞书文件夹 token
storage_type: "{{STORAGE_TYPE}}"          # my_space | specified_folder | new_folder
```

## 多维表格

```yaml
# 由初始化流程自动创建
bitable_app_token: "{{BITABLE_APP_TOKEN}}"
bitable_url: "{{BITABLE_URL}}"

# 表ID（自动创建后填入）
table_review_calendar: "{{TABLE_REVIEW_CALENDAR}}"
table_okr: "{{TABLE_OKR}}"
table_projects: "{{TABLE_PROJECTS}}"
table_progress_log: "{{TABLE_PROGRESS_LOG}}"
table_weekly_review: "{{TABLE_WEEKLY_REVIEW}}"
```

## Owner

```yaml
open_id: "{{OWNER_OPEN_ID}}"              # 从飞书消息上下文获取
timezone: "{{TIMEZONE}}"                  # 默认 Asia/Shanghai (UTC+8)
```

## 时间

```yaml
morning_cron: "{{MORNING_CRON}}"          # 默认 9:30
evening_cron: "{{EVENING_CRON}}"          # 默认 18:00
skip_weekend: "{{SKIP_WEEKEND}}"          # true | false | saturday_only
```

## 语音转文字常见错误对照

> 此对照表在本地维护，可包含用户名/项目名等敏感词，不提交。

```yaml
corrections:
  # 示例（本地 config.md 中填写）：
  # - wrong: "拓展屋"
  #   correct: "拓展坞"
  # - wrong: "codecs"
  #   correct: "Codex"
```
