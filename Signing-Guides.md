# 签名与公证指南

这页回答一个核心问题：用户需要提供什么，DeliverKit 能做什么。

## 个人用户可以提供自己的账号吗？

可以作为材料提供方，但“个人账号能否申请某种证书/发布资格”由平台和 CA 的最新政策决定，不能由 DeliverKit 保证：

- Apple 支持个人开发者计划，但 Developer ID、分发和公证仍受 Apple 资格和审核规则限制。
- Windows 证书是否向个人签发、是否能获得公开信任，取决于 CA 或 Microsoft Trusted Signing 的身份要求。
- HarmonyOS 需要华为开发者账号和实名认证，并遵守 AGC 的应用与上架要求。

DeliverKit 不绕过这些条件，也不会在没有材料时伪造“已签名”。

## Windows Authenticode

### 需要的材料

- 代码签名证书导出的 PFX。
- PFX 密码。
- 证书链和时间戳服务可用。

### 获取入口

- [Microsoft Trusted Signing 快速开始](https://learn.microsoft.com/en-us/azure/trusted-signing/quickstart)
- 也可以向受信任 CA 购买代码签名证书。

### 注入方式

把以下内容配置为 GitHub Actions secrets：

```text
DELIVERKIT_WINDOWS_PFX_BASE64
DELIVERKIT_WINDOWS_PFX_PASSWORD
```

Windows runner 使用 WiX 构建 MSI，再用 `signtool` 签名和验证，最后执行 `msiexec` 静默安装/卸载。

## Apple Developer 与公证

### 需要的材料

- Apple Developer Program 会员资格。
- Developer ID Application 证书导出的 P12 和密码。
- Team ID。
- `notarytool` 使用的 Apple ID 或 App Store Connect API 凭据。
- PKG 额外需要 Developer ID Installer identity。

### 获取入口

- [Apple Developer Program](https://developer.apple.com/programs/)
- [Apple 会员类型说明](https://developer.apple.com/support/compare-memberships/)

### 注入方式

材料只进入 macOS runner 的临时 keychain。构建链路是 `codesign` → `hdiutil/productbuild` → `notarytool` → `stapler` → `spctl`。

## HarmonyOS AGC

### 需要的材料

- 华为开发者账号和实名认证。
- 本地生成的 release `.p12` 和密码。
- AGC 签发的 `.cer`。
- 发布 Profile `.p7b`。
- 已注册的真机或可用云手机，用于 `hdc` 安装验证。

### 获取入口

- [AppGallery Connect](https://developer.huawei.com/consumer/en/agconnect)

### 注入方式

把证书和 Profile 作为 CI secret 或 runner 本地安全文件提供：

```text
AGC_CERT_P12
AGC_RELEASE_PROFILE_P7B
```

`assembleHap` 适合调试/内部分发，准备上架时必须使用 `assembleApp` 和 AGC 正式签名。

## Linux GPG（可选）

Linux 本地构建不强制签名。需要仓库信任链时，用户可以用自己的 GPG 密钥签署仓库元数据，并公开公钥指纹和 SHA256。

- [GnuPG 文档](https://gnupg.org/documentation/)

## 安全底线

- 私钥、P12/PFX、Profile、密码永不提交到 Git。
- secret 只在 runner 环境中注入，日志必须脱敏。
- 丢失 release 私钥可能导致已发布应用无法更新，应离线备份。
