# 生态矩阵

| 生态 | 产物 | 构建位置 | 签名/公证 | 当前验证重点 |
| --- | --- | --- | --- | --- |
| Ubuntu / Debian | `.deb` | Linux + Docker | 本地分发无需签名，仓库可选 GPG | 干净容器安装、服务运行、SHA256 |
| RPM Linux | `.rpm` | Linux + Docker | 仓库分发可选 GPG | `rpm -Uvh` 安装、运行、包内容检查 |
| Linux AppImage | `.AppImage` | Linux + Docker | 可额外提供签名和 SHA256 | AppRun/extract-and-run 启动 |
| Windows | `.msi` | `windows-latest` | Authenticode；需要用户证书或 Trusted Signing | `signtool verify`、静默安装/卸载 |
| macOS | `.dmg` / `.pkg` | `macos-14` | Developer ID + notarization | `codesign`、`spctl`、`notarytool`、`stapler` |
| HarmonyOS | `.hap` / `.app` | DevEco Linux/Windows runner | AGC 正式签名 | `hvigorw`、`hdc install`、真机/云手机 |

## 选型原则

- 需要服务器安装和 systemd：优先 `.deb`。
- 目标是 RHEL/Rocky/Fedora：优先 `.rpm`。
- 需要单文件便携分发：选择 AppImage。
- 需要桌面端可发布安装程序：生成 Windows MSI 或 macOS DMG/PKG，并把签名工作派到对应 runner。
- 需要 AppGallery 上架：选择 HarmonyOS `.app`，不要用 debug `.hap` 代替发布产物。

## 相关知识包

知识包保存在仓库的 `src/knowledge/ecosystems/`，由 MCP 工具 `get_ecosystem_knowledge` 加载和校验：

- [Ubuntu / Debian](https://github.com/muzimu217/DeliverKit/blob/main/src/knowledge/ecosystems/linux-ubuntu.yaml)
- [RPM Linux](https://github.com/muzimu217/DeliverKit/blob/main/src/knowledge/ecosystems/linux-rpm.yaml)
- [AppImage](https://github.com/muzimu217/DeliverKit/blob/main/src/knowledge/ecosystems/linux-appimage.yaml)
- [Windows](https://github.com/muzimu217/DeliverKit/blob/main/src/knowledge/ecosystems/windows.yaml)
- [macOS](https://github.com/muzimu217/DeliverKit/blob/main/src/knowledge/ecosystems/macos.yaml)
- [HarmonyOS](https://github.com/muzimu217/DeliverKit/blob/main/src/knowledge/ecosystems/harmonyos.yaml)
