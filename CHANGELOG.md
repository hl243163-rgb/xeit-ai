# 更新日志

## 1.1.2

- **安全防护（XSS）**：对结果列表、Tooltip、官网链接以及富文本写入统一进行 `escapeHtml()` / `DOMPurify` (`sanitizeHtml()`) 消毒与 `https?://` 协议校验
- **密钥与隔离保护**：
  - 修复 `xeitAiSettings.load()` 早退导致旧版页面 `localStorage` 密钥未清理的问题
  - 对开发者请求记录与控制台输出中的 `Authorization`、`API-Key`、`X-API-Key`、`Auth-Token`、`Cookie` 等敏感头做 `[REDACTED]` 脱敏
  - 设置按钮与弹窗迁入闭源 Shadow DOM（`attachShadow({ mode: "closed" })`），以遮罩 `<input type="password">` 替换明文 `window.prompt()`
  - 移除开发者调试面板中的 `unsafeWindow.OCS_CONTEXT` 全局注入按钮
- **隐私与最小权限**：默认禁用上游 `cdn.ocsjs.com` 通知自动轮询与 `localhost:15319` 本地探测；移除未使用的 `*://*.org.cn/*` 匹配及过宽 `@connect` 规则，新增 `raw.githubusercontent.com` 与 `::1`
- **消除动态代码执行**：内置 AI 适配器改用原生函数回调，移除动态 `Function()` 字符串编译
- **更新与传输稳定性**：
  - 补齐 `@namespace` / `@homepage` / `@source` / `@updateURL` / `@downloadURL`，更新检查与更新日志切至 `raw.githubusercontent.com` 并增加 12 小时缓存与 `try/catch` 兜底
  - `request()` 接受全部 2xx 状态码，补充 30 秒默认超时、`ontimeout`/`onabort` 回调，并保留具体 HTTP 错误摘要
  - 支持 Ollama / LM Studio 及本机回环地址空 API Key（不发送空 `Authorization` 头），并为 `cxAiWrappers()` 调用点补齐异常捕获
  - 更新 MiniMax 默认接口地址为 `https://api.minimaxi.com/v1`，按服务商动态生成主页地址，修复 Markdown 代码围栏语言标识残留，并将保活逻辑限定在顶层窗口执行
- **开源许可合规**：新增 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)，补全 BSD-3-Clause、Apache-2.0 / MPL-2.0 与 MIT 第三方声明，更新 `LICENSE` 与 `NOTICE.md`

## 1.1.1

- **API Key 持久保存**：改由脚本管理器存储（`GM_getValue` / `GM_setValue`），刷新课程页、重启浏览器、切换服务商后都不需要重新填写
- **按服务商分别记忆**：每个服务商的 Key 与模型各存一份，切过去自动带出；面板新增 Key 状态显示与「清除」按钮
- **清理旧副本**：读到已保存配置或保存成功时，清掉课程站点 localStorage 里的旧配置副本，避免旧 Key 覆盖新设置
- 更新 DeepSeek 默认模型
- 补齐全部预设服务商的域名权限（`@connect`），「测试连通」不再因为域名未授权而误报失败
- 修复「测试连通」误报

## 1.1.0

- 版本号改为 **xeit v1.1**（面板标题显示 `xeit v1.1`）
- AI 答题设置支持 24 家 OpenAI 兼容服务商，可自定义 Base URL，按服务商分别记忆 Key / 模型
- 新增防最小化 / 切屏休眠，窗口最小化或被遮挡时仍继续运行
- 面板标题 `OCS` → `xeit`；移除「快捷访问」整行与「交流群」入口
- 更新链接、版本检查、更新日志均指向本仓库

## 历史（fork 内部迭代）

- 5.10.6-ai.4 移除快捷访问、交流群、提示里的禁最小化条目，更新链接指向 GitHub
- 5.10.5-ai.4 新增防最小化 / 切屏休眠
- 5.10.5-ai.3 AI 设置面板只在顶层页面创建，配置跨 frame 同步
- 5.10.5-ai.1 首个版本：题库接口替换为 AI（DeepSeek）