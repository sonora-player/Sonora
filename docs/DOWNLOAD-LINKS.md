# 下载链接维护

- README、手册和官网底部的最新版入口使用 `https://github.com/sonora-player/Sonora/releases/latest`。如果 Windows 和 Mac 分批发布，单独标明另一平台已有的版本并链接到相应发行页。
- 官网从 GitHub 的 `/repos/sonora-player/Sonora/releases/latest` 获取附件，只识别本仓库中名称、版本和下载地址一致的安装版、便携版与通用 DMG。未启用 JavaScript 时，Windows 按钮打开最新版发行页。
- 接口超时、限流或缺少某个文件时，Windows 对应按钮会标出 `CONFIG.windowsFallback` 的具体版本并直达已核验的附件。Mac 按钮保留 `dl-mac` 中标明的可用版本。备用地址不宣称是最新版。
- 安装包与校验文件都带版本号。不要拼接 `/releases/latest/download/Sonora_1.0.10_…`，GitHub 不会自动替换文件名中的版本号。

## 后续发布

1. 上传实际构建并测试过的安装包及其校验文件。命名沿用 `Sonora_*_x64-setup.exe`、`Sonora_*_portable.exe`、`Sonora_*_universal.dmg`，星号代表版本号。
2. 将正式版标为 Latest。用未登录的浏览器下载并核对 SHA-256，再更新官网 `docs/index.html` 中相应平台的备用版本。分批发布时保留缺席平台的可用链接。
3. 查看官网和两份手册，在正常请求、接口限流、禁用 JavaScript 三种情况下检查下载入口。补齐另一平台的附件后，更新发布说明及各处适用版本。

GitHub 官方说明：[Linking to releases](https://docs.github.com/en/repositories/releasing-projects-on-github/linking-to-releases)。
