# NOTICE

本脚本 fork 自 **OCS 网课助手**：

- 上游仓库：https://github.com/ocsjs/ocsjs
- 上游版本：v5.10.5
- 上游作者：enncy
- 上游协议：MIT License（见同目录 LICENSE）

## 本版本（xeit 网课助手 · 5.10.6-ai.5）的改动

1. `@name` 改为 `xeit 网课助手 · AI 答题版`，面板标题的 `OCS` 改为 `xeit`
2. 新增 `cxAiCfg()` / `cxAiWrappers()`：读取 AI 配置并生成内置「AI 题库」wrapper
3. `getWorkOptions()`：配置了 AI 时用 AI wrapper 替换题库列表
4. `defaultAnswerWrapperHandler()`：入口检测到 AI 配置时直接走 AI
5. 「题库为空」两处误报：有 AI 配置时不再弹出
6. 末尾追加「AI 答题设置」面板：24 家 OpenAI 兼容服务商 + 自定义，按服务商记忆 Key/模型
7. 末尾追加防最小化/切屏休眠：伪装 `visibilityState`/`hidden`/`hasFocus`，屏蔽 `visibilitychange`，用极低音量 AudioContext 避免后台定时器节流
8. 删除「使用教程」里的「🌐快捷访问」整行（官网教程 / 交流群 / 更新日志 / 如何关闭脚本）
9. 删除提示里的「禁止最小化浏览器、切屏」与「交流群反馈」两条
10. 更新链接、版本检查（`version.json`）与更新日志（`CHANGELOG.md`）指向本仓库

视频播放、PPT/书籍自动完成、章节测验自动答题、自动提交等逻辑未改动。