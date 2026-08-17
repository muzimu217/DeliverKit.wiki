# DeliverKit 交付百科

DeliverKit 是给 Agent 使用的全生态交付大脑：先读生态知识，再生成 `Forge.md` 契约，把每个产物派到合法的构建环境，最后用安装、运行、签名和 SHA256 证据确认交付完成。

## 从这里开始

- [[Ecosystem-Matrix|生态矩阵]]：选择目标生态、产物和构建位置。
- [[Signing-Guides|签名与公证指南]]：用户需要自行申请什么账号和材料，以及如何安全注入 CI。
- [[Verification-Evidence|验证证据]]：什么结果才算“装得上、跑得起来、身份有效”。
- [[First-Phase-Launch|第一阶段公开预览]]：百科站点、宣发内容和当前边界。

## 合法交付链

```mermaid
flowchart LR
    A[项目源码] --> B[Forge.md 契约]
    B --> C{平台编排}
    C --> L[Linux Docker]
    C --> W[Windows runner]
    C --> M[macOS runner]
    C --> H[DevEco runner]
    L --> R[ReleaseManifest]
    W --> R
    M --> R
    H --> R
```

## 三条硬规则

1. 计划先行：没有经过审查的 `Forge.md`，不开始构建。
2. 用户身份：DeliverKit 不代办账号、不生成证书、不保存私钥，只读取用户提供的环境变量或 CI secret。
3. 真实验证：不只看退出码；必须记录安装、运行、签名/公证和 SHA256 证据。

## 项目入口

- [GitHub 仓库](https://github.com/muzimu217/DeliverKit)
- [百科站源码](https://github.com/muzimu217/DeliverKit/tree/main/site)
- [路线图](https://github.com/muzimu217/DeliverKit/blob/main/docs/ROADMAP.md)

> Wiki 内容是公开教程和边界说明，不包含任何账号、证书、私钥、密码或真实 secret。
