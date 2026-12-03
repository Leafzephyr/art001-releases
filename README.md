# Art001

本地优先的 Agent 工作台：无限画布、便签、独立工具与宿主模型网关。

> 版本 `1.66.0` · Windows / Linux 便携包 · 源码私有，发布包单独分发。

![工作台](screenshots/workbench.png)

## 下载与启动

从本仓库的 **Releases** 页面下载对应平台：

- `art001-1.66.0-win-x64.zip`（Windows 10/11 x64）
- `art001-1.66.0-linux-x64.tar.gz`（Linux x64，glibc 2.28+）

解压到**可写目录**，然后：

- **Windows**：双击 `start.cmd`
- **Linux**：`./start.sh`

启动器会打开系统浏览器并访问 `http://127.0.0.1:50180/?token=...`。
如果浏览器没有自动打开，复制控制台里的 Art001 链接。关闭控制台窗口即可停止。

内置 Node 24.22.1，不需要另外安装 Node。包未做代码签名，Windows
可能出现 SmartScreen 提示；下载后请用 `SHA256SUMS` 校验。

## 功能

- 无限画布：图片/视频/文字节点、素材拖入/粘贴、吸附对齐、图层、锁定/隐藏、
  本地素材库、图片与视频生成、撤销与重跑。
- 素材加工：变体对比、连通实色背景去背、色边清理、尺寸/像素预设、图集
  PNG + JSON 导出。
- Agent：底部命令缝、多轮对话、视觉排版、后台生图、可恢复错误、快捷预设。
- 模型网关：ModelScope / APIMart / 任意 OpenAI 兼容通道；文本生成支持参考图
  与推理强度。
- 便签：双栏、自动保存、Agent 操作与预设。
- 应用平台：签名应用、安装/更新/回滚/卸载、权限清单、应用商店与主题商店。
- 系统主题：Carbon / Paper / Midnight，工作台壁纸；壳、画布、便签同步切换。
- 本地优先：无遥测，运行在 127.0.0.1，数据留在本机。

![画布](screenshots/canvas.png)

![主题商店](screenshots/theme-store.png)

## 隐私与安全

- 无遥测、无统计上报。
- API Key 只保存在你的浏览器本地；工具运行在独立 origin，读不到宿主 Key。
- 本地服务只监听 `127.0.0.1`，随机 token，不使用公网服务器。
- 模型请求只经本地代理转发到你配置的提供方；代理无状态，不落盘、不记录 Key。
- 发布包不包含你的 API Key、浏览器数据、部署令牌或签名私钥。

详见 [PRIVACY.md](./PRIVACY.md) 与 [SECURITY.md](./SECURITY.md)。

## 系统要求

- Windows 10/11 x64
- Linux x64，glibc 2.28+（Ubuntu 20.04+/Debian 11+ 等）
- 系统浏览器（Chrome/Edge/Firefox 等）

本地数据默认在 `~/.art001`（Windows 为 `%USERPROFILE%\.art001`），可用
`ART001_DATA` 覆盖。浏览器项目/Key 存在对应本地 origin 的浏览器存储中。
默认端口 `50180`（壳）和 `50182`（工具源）；端口变更会改变浏览器存储 origin。

## 许可证

Art001 自有代码为专有软件（All rights reserved），详见 [LICENSE](./LICENSE)。
画布组件是 MIT 许可的 basketikun/infinite-canvas fork；第三方组件保留各自
许可证。完整归属与许可证文本见 [NOTICE.md](./NOTICE.md)、
[THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) 与 `licenses/`。

源码仓库为私有；本仓库只提供发布包和许可证说明。

## 已知限制

- 便携包不是原生安装器；没有自动更新、系统托盘或系统密钥链。
- Windows 包未签名；SmartScreen 可能提示。
- 仅支持本地使用，不应把端口暴露到局域网或公网。
- 画布是上游 MIT 项目 fork；部分上游高级能力仍未接入宿主（见 NOTICE）。
