# 下载链接维护

- README、手册和官网底部的最新版入口使用 `https://github.com/sonora-player/Sonora/releases/latest`。如果 Windows 和 Mac 分批发布，单独标明另一平台已有的版本并链接到相应发行页。
- 官网从 GitHub 的 `/repos/sonora-player/Sonora/releases/latest` 获取附件，只识别本仓库中名称、版本和下载地址一致的安装版、便携版与通用 DMG。未启用 JavaScript 时，Windows 按钮打开最新版发行页。
- 接口超时、限流或缺少某个文件时，Windows 对应按钮会标出 `CONFIG.windowsFallback` 的具体版本并直达已核验的附件。Mac 按钮和校验链接（`dl-mac`、`dl-mac-sha`）成对更新。缺少其中任意一个附件时，两个链接都保留上次核验的版本。备用地址不宣称是最新版。官网忽略草稿、预发布及低于对应平台备用版本的响应。
- 安装包与校验文件都带版本号。不要拼接 `/releases/latest/download/Sonora_1.1.2_…`，GitHub 不会自动替换文件名中的版本号。

## Mac 版本查询

[Mac 公开下载信息](https://sonora-player.github.io/Sonora/mac-release.json) 只记录当前可下载的 macOS Universal 版本、官方 DMG 直链和 SHA-256。GitHub API 限流或暂时不可用时，播放器可从官网读取这份信息。播放器仅打开 GitHub 发行页，安装仍由用户完成。

每次发布 Mac 版，在匿名回下载并复核校验值后，将 `docs/mac-release.json` 与官网 `CONFIG.macFallback`、Mac 下载按钮和校验文件链接一起更新。Windows 单独发布时保留这些 Mac 信息。请勿在此文件中加入开发配置或凭据。

## 后续发布

1. 上传实际构建并测试过的安装包及其校验文件。命名沿用 `Sonora_*_x64-setup.exe`、`Sonora_*_portable.exe`、`Sonora_*_universal.dmg`，星号代表版本号。
2. 发布较新的正式版时更新 Latest。给旧版本补传另一平台的附件时保留当前 Latest。用未登录的浏览器下载并核对 SHA-256，再更新官网 `docs/index.html` 中相应平台的备用版本。分批发布时保留缺席平台的可用链接。
3. 查看官网和两份手册，在正常请求、接口限流、禁用 JavaScript 三种情况下检查下载入口。补齐另一平台的附件后，更新发布说明及各处适用版本。

GitHub 官方说明：[Linking to releases](https://docs.github.com/en/repositories/releasing-projects-on-github/linking-to-releases)。
