# NOTICE

本脚本 fork 自 **OCS 网课助手**：

- 上游仓库：https://github.com/ocsjs/ocsjs
- 上游版本：v5.10.5
- 上游作者：enncy
- 上游协议：MIT License（见同目录 LICENSE）

## 本版本（xeit · v1.1.2）的改动

1. 脚本元数据与更新源指向本仓库，补齐 `@updateURL` / `@downloadURL`，明确上游归属与第三方许可声明（详见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)）
2. 安全与隐私加固：
   - 对多处 `innerHTML` 与链接输出统一使用 `escapeHtml()` / `DOMPurify` (`sanitizeHtml()`) 防护 XSS
   - 无条件清理旧版遗留在页面 `localStorage` 中的配置副本，并对请求日志中的敏感鉴权头做脱敏处理
   - 设置面板挂载至闭源 Shadow DOM（`mode: "closed"`），使用遮罩密码输入框替代明文 `window.prompt()`
   - 移除开发者面板中的 `unsafeWindow.OCS_CONTEXT` 注入入口
   - 默认禁用上游 CDN 通知轮询与本机 `localhost:15319` 自动探测，并收窄 `@match` / `@connect` 范围
   - 内置适配层改用原生函数回调，不再通过动态 `Function()` 编译代码字符串
3. 传输与稳定性修复：
   - 版本检查与更新日志改用 `raw.githubusercontent.com` 并增加 12 小时本地缓存与异常兜底
   - `request()` 放宽 2xx 状态判定、补充超时与中止回调，并保留原始 HTTP 错误摘要
   - 支持本地回环服务（Ollama / LM Studio / `localhost` / `127.0.0.1` / `::1`）空 API Key 且不发送空 `Authorization` 头
   - 更新 MiniMax 默认接口域名为 `https://api.minimaxi.com/v1`，按服务商动态设置主页链接，修复代码块围栏语言标签残留与调用异常保护
   - 将窗口保活逻辑限定在顶层窗口并移除对内部清理监听的全局拦截