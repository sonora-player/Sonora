# 下载链接维护

- README 与中英文手册统一链接到 `https://github.com/sonora-player/Sonora/releases/latest`，由 GitHub 指向最新正式发行版。包名使用 `Sonora_*_x64-setup.exe`、`Sonora_*_portable.exe`、`Sonora_*_universal.dmg`，不写具体下载版本号。
- 官网通过 GitHub REST API 的 `/repos/sonora-player/Sonora/releases/latest` 获取该版本的实际资产地址；API 失败、限流或缺少某个平台的包时，对应按钮回退到最新发行版页面。禁用 JavaScript 时，下载区按钮也使用该页面。
- 保留带版本号的安装包名称与 SHA-256 校验文件。不要改成 `/releases/latest/download/Sonora_1.0.10_…`：`latest` 只负责选择发行版，后面的资产名称仍须完全匹配。只有每次发布都提供同名资产时，固定名称的直链才可用。
- 历史发行版、更新日志和手册适用版本可以保留明确版本号；它们不作为“下载最新版”的入口。

## 后续发布

1. 上传版本化的安装包及校验文件，检查 Windows 安装版、便携版和 macOS Universal 包齐全。沿用以上命名格式，官网才能识别对应包。
2. 完成正式发布，并将该发行版设为 GitHub 的 Latest；测试版不替代正式下载入口。
3. 打开 `/releases/latest` 确认指向新版本，检查官网三个下载按钮，以及中英文手册的下载入口。下载链接无需逐页改版号。

GitHub 官方说明：[Linking to releases](https://docs.github.com/en/repositories/releasing-projects-on-github/linking-to-releases)。
