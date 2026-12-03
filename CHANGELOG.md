# 版本变更记录

本文件记录面向用户的版本变化。更新器的详细机制见 [docs/UPDATE.md](docs/UPDATE.md)。

## 3.2.0 · UPLINK · 2026-12-04

### 修复

- 修复内置浏览器打开必应等搜索引擎时结果区空白、图片不显示、搜索按钮无响应的问题。根因是代理页与系统 API 同源且沙箱未放开 `allow-same-origin`，页面运行在空源（opaque origin）中，`document.cookie`/`localStorage`/`sessionStorage` 全部抛 `SecurityError`，依赖这些 API 的页面脚本初始化中断。现在代理改由独立回环端口（默认主端口 +1，可用 `--proxy-port`/`BATCAVE_PROXY_PORT` 指定）提供服务，仅该独立源放开沙箱同源；系统 API 仍在主端口并保持与页面跨源隔离，bootstrap token 不受影响。
- 百度搜索改为顶层独立窗口运行：Edge 等浏览器的跟踪防护会以 `ERR_BLOCKED_BY_CLIENT` 拦截第三方嵌入的百度页面，页面侧无法绕过；服务端抓取又会被百度的安全验证拦截。现在百度在独立窗口中顶层加载，搜索、登录与全部功能原生可用，内置浏览器提供“聚焦 / 重新打开 / 尝试内嵌 / 关闭”控制面板。

### 变更

- `--port` 与 `BATCAVE_PORT` 现在同样只作为起始端口：该端口被占用时继续自动顺延（最多尝试 12 个候选），不再因为"显式指定端口"而直接启动失败。README 与用户手册中"被占用时自动顺延"的描述至此对显式端口同样成立。
- 内置浏览器默认搜索引擎从必应改为百度（仅地址栏输入非网址文本时生效），首页快捷入口的 DuckDuckGo 替换为百度；此前默认的必应在空源沙箱中不可用，DuckDuckGo 在部分网络不可达。百度链接与搜索统一走顶层独立窗口。
- 启动横幅新增 `PROXY` 行，显示浏览器代理源的实际地址。
- 版本号升级为 3.2.0；README、用户手册、架构文档、更新说明、ISO 构建说明、启动画面、开始菜单构建标记、关于页与虚拟 README 的当前版本统一为 3.2.0。

### 验证

- `node --check server.js / public/js/api.js / public/js/browser.js` 通过。
- 无头 Edge 实测：同一代理页在旧沙箱（无 `allow-same-origin`）下必应结果区空白；新独立源 + 沙箱同源下必应搜索结果、站点图标与页签完整渲染。空源探针确认 `cookie`/`localStorage`/`sessionStorage` 均抛 `SecurityError`，新源中不再受限。
- 安全回归：主端口代理响应 CSP 仍不含 `allow-same-origin`；代理端口除 `/api/proxy` 外一律 404；代理端口对 `http://127.0.0.1:7777` 等本机目标仍返回 SECURITY GATE 拦截页。

> 本文件只保留当前 3.2.0 的版本记录；旧版发行包与旧版说明已停止分发。