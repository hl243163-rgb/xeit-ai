# xeit 网课助手 · AI 答题版

基于 [OCS](https://github.com/ocsjs/ocsjs)（MIT）修改的浏览器用户脚本，当前版本 **xeit v1.1.2**：
在保留上游基础能力的同时接入自定义 OpenAI 兼容 AI 接口，并完成了防御性安全加固、隐私保护、自动更新与开源协议合规整改。

> 安装前请先关闭/删除官方 OCS 脚本，两个脚本同时运行会互相抢操作。

## 特性

| 功能 | 说明 |
|---|---|
| 视频 / 音频 | 自动播放、倍速、静音、播完自动下一节 |
| PPT / 书籍 | 自动翻阅、滚动，完成后自动切章 |
| 作业 / 考试 / 章节测验 | 自动答题、自动保存 / 提交（可设提交率） |
| **AI 答题** | 内置 24 家 OpenAI 兼容服务商，也可自定义 Base URL |
| **防最小化休眠** | 窗口最小化、被遮挡、切屏时照常运行 |
| 多平台 | 超星学习通、知到智慧树、职教云、智慧职教、中国大学 MOOC、雨课堂等 |

## 安装

1. 安装脚本管理器：[Tampermonkey](https://www.tampermonkey.net/) 或 [ScriptCat](https://docs.scriptcat.org)
   - Edge 用户装完要在 `edge://extensions` → 篡改猴「详细信息」→ 打开 **「允许用户脚本」**
2. 安装本脚本：点 [xeit-ai.user.js](./xeit-ai.user.js) → 选 Raw / 安装
3. 打开学习通课程页，出现 **xeit** 悬浮窗即成功（没出现按 `Ctrl + O`）

## 配置 AI

点页面左下角 **「AI 答题设置」**：

| 项 | 说明 |
|---|---|
| 启用 | 用 AI 替代题库 |
| 服务商 | 下拉选一个（自动填 Base URL 与默认模型） |
| API Key | 在隔离弹窗的密码框中输入，由脚本管理器持久保存（Ollama / LM Studio 等本地回环服务可留空） |
| 模型 | 想换模型直接改这一栏 |
| 温度 / max_tokens | 一般保持默认 |

填好后点 **「测试连通」**，看到模型返回答案后点 **「保存」**。在同一浏览器和脚本管理器里重新打开课程页，配置会自动读取。

已内置的服务商（都走 `POST {baseUrl}/chat/completions`）：

深度求索 DeepSeek、OpenAI、通义千问（阿里云百炼）、智谱 GLM、月之暗面 Kimi、硅基流动、火山方舟（豆包）、百度千帆（文心）、腾讯混元、讯飞星火、MiniMax、阶跃星辰、零一万物、百川智能、商汤日日新、Google Gemini（OpenAI 兼容）、xAI Grok、Mistral、Groq、OpenRouter、Together、Ollama（本地）、LM Studio（本地）、自定义。

切换服务商会分别记住各自的 Key 与模型。升级时请覆盖安装，保留原脚本的管理器存储。只预填在旧脚本源码里的 Key 需要初次设置；已经保存在管理器里的配置会自动读取。旧版在当前课程站点留下的配置副本会在读取管理器配置或保存成功时清理。

## 提交方式

「通用 → 全局设置 → 提交方式（提交率）」：

- `save` 只保存不提交
- `80` 答出 80% 就提交（默认）
- `100` 全部答出才提交
- `force` 强制提交

## 说明

- 本脚本 fork 自 OCS（© enncy，MIT），改动点见 [NOTICE.md](./NOTICE.md)，内置第三方开源组件许可声明见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)
- 已配置 `@updateURL` / `@downloadURL`，支持通过脚本管理器从本仓库自动检查更新
- 请妥善保管个人 API Key，不要外借
- AI 答案不保证正确，建议先小范围试用再开启自动提交