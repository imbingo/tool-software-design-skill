# 工程软件设计与 AI 协作

原有 [Tool Software Design Skill](SKILL.md) 继续独立使用。LSM、SOMA 和 Surface 共用以下规范，具体测量标准、数据限制和测试命令由项目维护。

## 启动一次协作

1. 选定一个项目和一个 PR，写清需求、范围、验收条件和是否需要试用包。
2. 将[评审提示词](collaboration/Antigravity启动提示词.md)发给 Antigravity，收到本轮 `[AG:READY]` 后再将[开发提示词](collaboration/Codex启动提示词.md)发给 Codex。
3. 按[协作协议](collaboration/AI协作开发协议.md)核对提交和评审。最多三轮，有分歧交给负责人。导入文档不会启动监听或授权合并。

## 按任务查阅

- 设计 · [工程原则](design/工程软件设计原则.md) / [界面](design/UI设计规范.md) / [交互](design/交互设计规范.md)
- 工程 · [审查](engineering/代码审查规范.md) / [测试](engineering/测试规范.md) / [分级](engineering/缺陷分级规范.md)
- 交付 · [试用验收](release/试用版本验收规范.md) / [版本发布](release/版本发布规范.md)

## 接入项目

选定完整提交 SHA。将四个规范目录中的 Markdown 平铺到项目 docs/ai-dev-workflow/，把跨目录链接改为同目录文件名。保留项目专属说明，在 AGENTS.md 记录来源 SHA。升级时单独提交差异。

按需合并[项目约定](templates/AGENTS.md)、[任务单](templates/.github/ISSUE_TEMPLATE/task.md)和[PR 模板](templates/.github/pull_request_template.md)，保留已有内容。离线使用项目内的固定副本。
