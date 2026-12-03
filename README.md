# 随记 · 免费版（Suiji Free）

[![Release](https://img.shields.io/github/v/release/jiuyue-al/suiji-free?label=release)](https://github.com/jiuyue-al/suiji-free/releases)
[![License](https://img.shields.io/badge/license-freeware-blue)](LICENSE)

<p align="center">
  <b><a href="https://jiuyue-al.github.io/suiji-free/">下载安装</a></b> ·
  <a href="https://github.com/jiuyue-al/suiji-free/releases">所有版本</a> ·
  <a href="#-反馈">问题反馈</a> ·
  <a href="#-交流群">交流群</a> ·
  <a href="https://github.com/jiuyue-al/suiji">完整版（Pro）</a>
</p>

> **本地优先**的大纲笔记：大纲 × 思维导图 × 基础白板 × 页内便利贴。
> 纯本地、零广告、零订阅、不登录，打开就能写。

随记免费版是「随记」的免费发行版本，基于完整版 v1.6.8 内核构建，保留最常用的笔记能力，
去掉 AI、看板、P2P 等需要 Pro 许可证的高阶模块。安装包完全免费，可直接下载使用。

> 完整版（Pro）与免费版使用**同一套应用标识与本地数据目录**，日后获得 Pro 许可证可直接覆盖安装，
> 数据不迁移、不丢失。

---

## 📦 下载

**👉 [打开下载页](https://jiuyue-al.github.io/suiji-free/)** — 自动识别你的系统，直接给出对应的安装包，不用在下面这张表里找。

**当前版本 v1.0.0** · **[全部版本与历史包（Releases）](https://github.com/jiuyue-al/suiji-free/releases)**

| 平台 | 文件 | 说明 |
|---|---|---|
| Windows 10/11 x64 | `suiji-free-1.0.0-windows-setup.exe` | NSIS 安装版 |
| Windows 10/11 x64 | `suiji-free-1.0.0-windows-portable.exe` | 便携版，双击即用 |
| macOS（Apple 芯片 M1–M4） | `suiji-free-1.0.0-macos-arm64.dmg` | 未签名，见下方提示 |
| macOS（Intel） | `suiji-free-1.0.0-macos-x64.dmg` | 未签名，见下方提示 |
| Linux x64 | `suiji-free-1.0.0-linux-x86_64.AppImage` | `chmod +x` 后运行（Ubuntu 24.04 需 `--no-sandbox`） |
| Linux x64 | `suiji-free-1.0.0-linux-amd64.deb` | Debian / Ubuntu：`sudo apt install ./xxx.deb` |
| Android 8.0+ | `suiji-free-1.0.0-android.apk` | debug 签名，可直装 |
| iOS 14+ | `suiji-free-1.0.0-ios-unsigned.ipa` | **未签名**，需 Sideloadly / AltStore 侧载 |

### 安装提示

- **macOS**：未签名，首次打开请右键 App →「打开」，或执行
  `xattr -dr com.apple.quarantine /Applications/随记.app`
- **Linux**：AppImage 需要执行权限；Ubuntu 24.04 若报沙箱错误，用 `--no-sandbox` 启动。
- **Android**：debug 签名，可直装；与完整版同包名，二者只能装一个（覆盖安装会保留数据）。
- **iOS**：未签名 ipa 不能直装，需自备个人 Apple ID 通过 Sideloadly / AltStore 侧载（7 天有效）。

---

## ✨ 免费版包含

- **大纲笔记**：块级大纲、`Enter` 同级 / `Tab` 缩进 / `Ctrl/⌘ + .` 折叠、跨行拖拽框选、多选批量操作
- **思维导图**：与大纲实时双向同步，右键切换布局（向右 / 双向 / 组织架构图）
- **分屏视图**：左大纲 + 右导图同屏
- **基础白板**：内置 Excalidraw 自由画板（绘图 / 框选 / 连线 / 文字）
- **页内便利贴与待办清单**
- **文档总览**：网格 / 画廊 / 表格 / 列表四种视图，文件夹、标签、星标、模板中心、回收站
- **本地存储**：Markdown / PDF / Word / TXT 导入，Markdown 与 `.suiji` 备份包导出
- **多语言**：简体中文 / 繁體中文 / English / 中英混合
- **桌面端 + 手机端**：Windows / macOS / Linux / Android / iOS 同一份数据格式

## 🔓 Pro 版解锁（与免费版的差别）

| 能力 | 免费版 | Pro 版 |
|---|:---:|:---:|
| 大纲 / 思维导图 / 分屏 | ✅ | ✅ |
| 基础白板 / 页内便利贴 / 待办 | ✅ | ✅ |
| 文档总览 / 模板 / 回收站 / 导入导出 | ✅ | ✅ |
| 随记星芒 AI（对话、整理、生成大纲、语音转写、文档提取） | — | ✅ |
| 大纲一键整理 | — | ✅ |
| 高阶画板（手账排版、艺术画笔、音视频外链卡片） | — | ✅ |
| 项目看板 / 时间轴 / 日历排期 | — | ✅ |
| 页面关系图谱 | — | ✅ |
| 桌面浮动便利贴、全局悬浮速记窗、截屏贴图、参考图看板 | — | ✅ |
| 毛玻璃 / 亚克力 / 液态玻璃材质 | — | ✅ |
| 成就系统 / 黑胶唱片机 / 隐藏彩蛋 | — | ✅ |
| P2P 局域网跨端同步 | — | ✅ |
| 密码管理保险箱 | — | ✅ |

> Pro 版为独立发行版本，通过离线许可证解锁；免费版不包含 Pro 模块，界面内会有升级入口。
> 许可证的获取方式以应用内「关于 / 升级」提示为准。

---

## 🔒 数据与隐私

- 所有笔记、图片、附件默认保存在**本机**（Windows `%APPDATA%/随记`，macOS `~/Library/Application Support/随记`，
  Linux `~/.config/随记`），不经过随记服务器。
- 免费版**不含 AI 模块**，不会把你的笔记内容发往任何大模型服务。
- 应用内「反馈与支持」只有在你主动提交时才会发送内容（GitHub Issue 通道）。
- 数据目录可在设置中迁移；换机时可用内置迁移包（.zip）整体搬运。

---

## ❓ 常见问题

**免费版和完整版能共存吗？**
桌面端同包名，同一时间只能装一个；覆盖安装会保留本地数据。Android / iOS 同理。

**以后想升级到 Pro 会丢数据吗？**
不会。二者共用数据目录与文件格式，直接覆盖安装即可。

**为什么免费版里看不到检查更新？**
免费版的应用内更新入口暂时关闭，新版本统一在本仓库 [Releases](https://github.com/jiuyue-al/suiji-free/releases) 发布。

**手机端功能为什么比桌面端少？**
文件导入导出、字体导入、本地离线语音模型依赖桌面端（Electron）能力，移动端暂不可用，
数据保存在应用本地存储中。

---

## 💬 交流群

安装失败、数据迁移、想加功能，都可以直接在群里说。最新安装包和更新通知也会同步到群。

**QQ 群：1136295775**（随记｜开发售后）

<p align="center">
  <img src="docs/qq-group.png" width="300" alt="随记开发售后 QQ 群二维码，群号 1136295775">
</p>

---

## 🐞 反馈

- 在本仓库 [新建 Issue](https://github.com/jiuyue-al/suiji-free/issues/new/choose) 报 Bug 或提需求。
- 提交前请先搜索是否已有同类 Issue；附上系统版本、随记版本与复现步骤。

---

## 🧱 开源与版权

- **本仓库为免费版的发布与下载仓库**，不包含客户端源码；免费版安装包由作者私有源码仓库构建。
- 底层数据结构、`.suiji` 包格式与迁移工具已开源：[jiuyue-al/suiji-core](https://github.com/jiuyue-al/suiji-core)。
- 「随记」名称、图标、界面与安装包版权归作者九月所有，授权范围见 [LICENSE](LICENSE)。
- 完整版（Pro）发行页：[jiuyue-al/suiji](https://github.com/jiuyue-al/suiji)。

---

<sub>随记免费版 v1.0.0 · 基于完整版 v1.6.8 内核 · 构建于 2026-12-03</sub>
