# docs/ —— 下载页

线上地址：<https://jiuyue-al.github.io/suiji-free/>

- `index.html`：单文件下载页，自动读取本仓库最新 Release 的版本号与安装包大小，并按访客系统推荐对应安装包。
- `qq-group.png`：交流群二维码（群号 1136295775）。
- `icon.png`：站点图标，与仓库根目录同名文件一致。
- `screenshots/`：预留，可放页面用的截图。

## 改这个页面

直接改 `docs/index.html`，提交到 `main` 即可。`.github/workflows/pages.yml` 会在 1 分钟内自动重新部署，不需要手动操作。

换成一整页新设计也行：把新页面写成 `docs/index.html`（配套的 css / js / 图片一起放进 `docs/`），推上去就生效。

## 下载按钮怎么来的

页面运行时请求 `https://api.github.com/repos/jiuyue-al/suiji-free/releases/latest`，把资产文件名按后缀归类：

| 平台 | 匹配的资产后缀 |
|---|---|
| Windows 安装版 | `-windows-setup.exe` |
| Windows 便携版 | `-windows-portable.exe` |
| macOS Apple 芯片 | `-macos-arm64.dmg` |
| macOS Intel | `-macos-x64.dmg` |
| Linux AppImage | `-linux-x86_64.AppImage` |
| Linux deb | `-linux-amd64.deb` |
| Android | `-android.apk` |
| iOS | `-ios-unsigned.ipa` |

所以只要走 `Build Free Edition` 工作流并勾选 `publish_release`，页面上的「安装包即将发布」会自动变成真实的下载按钮，不用改代码。
