# 验证证据

DeliverKit 的“成功”不是命令返回 0，而是可以复核的交付证据。

## 必须记录的证据

| 证据 | 说明 |
| --- | --- |
| 构建来源 | Git commit、Forge.md、目标平台和工具链版本 |
| 安装结果 | 干净环境中的安装命令、日志和退出码 |
| 运行结果 | 真实入口/服务启动结果和运行日志 |
| 身份结果 | 签名、公证、证书链或 GPG 校验结果 |
| 完整性 | 产物 SHA256 |

## 平台检查

### Linux

- `.deb`：`dpkg -c`、`dpkg -I`、干净容器 `dpkg -i`、入口/服务运行。
- `.rpm`：`rpm -qlp`、`rpm -qip`、干净容器 `rpm -Uvh`、入口运行。
- AppImage：执行权限、`--appimage-extract-and-run`、AppRun 启动。

### Windows

- `signtool verify /pa /all <package>.msi`。
- `msiexec /i <package>.msi /qn /norestart`。
- `msiexec /x <package>.msi /qn /norestart`。

### macOS

- `codesign --verify --deep --strict`。
- `xcrun notarytool submit ... --wait` 返回 accepted。
- `xcrun stapler validate`。
- `spctl --assess`。

### HarmonyOS

- `hvigorw assembleApp` 或 `assembleHap`。
- `hdc install <artifact>`。
- 真机/云手机安装后启动，并保存设备日志。

## Release Manifest

所有平台结果汇总为 `ReleaseManifest.json`，每个 artifact 至少包含：

```json
{
  "status": "verified",
  "artifact": "demo-0.1.0.deb",
  "sha256": "...",
  "verified_checks": ["install", "run", "checksum"]
}
```

没有真实安装、运行和身份证据时，状态应保持 `pending` 或 `blocked`，不要标为 `verified`。
