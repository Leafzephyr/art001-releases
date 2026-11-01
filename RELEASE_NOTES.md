# Art001 1.36.0

本地优先的 Agent 工作台首个可下载版本。

## 下载

- `art001-1.36.0-win-x64.zip` — Windows 10/11 x64
- `art001-1.36.0-linux-x64.tar.gz` — Linux x64（glibc 2.28+）

解压到可写目录后运行 `start.cmd` / `./start.sh`。内置 Node 24.22.1。
校验和见 `SHA256SUMS`。

## 本次亮点

- Carbon 暗色系统主题：工作台、画布、Agent、设置、便签共享一套语义 token。
- 无限画布：素材、生图/生视频、吸附对齐、图层、锁定/隐藏。
- Agent：多轮对话、视觉排版、后台生图、可恢复错误、快捷预设。
- 工具平台：签名、安装/更新/回滚/卸载、权限清单、工具商店。
- 本地优先：API Key 只存浏览器，本地服务只监听 127.0.0.1。

## 隐私

无遥测；Key 不经 Art001 服务器；本地代理无状态、不记录 Key。发布包不含
用户数据、API Key、部署令牌或签名私钥。

## 许可证

Art001 自有代码为专有软件（All rights reserved）。画布组件是 MIT 许可的
basketikun/infinite-canvas fork；第三方组件保留各自许可证。完整文本见
`LICENSE`、`NOTICE.md`、`THIRD_PARTY_NOTICES.md` 与 `licenses/`。

## 已知限制

- 便携包不是原生安装器，无自动更新/系统托盘/系统密钥链。
- Windows 包未签名，可能出现 SmartScreen 提示。
- 仅限本地使用，不要把端口暴露到局域网或公网。
