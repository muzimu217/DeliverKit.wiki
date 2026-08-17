# 第一阶段公开预览

第一阶段宣发聚焦三个明确主题：

1. Linux `.deb`、`.rpm`、AppImage 的真实构建/安装/运行矩阵。
2. Windows、Apple、HarmonyOS 的签名边界：需要用户身份和官方工具链，不能由单机工具伪造。
3. 可复用的生态知识包：让 Agent 能告诉用户去哪里申请材料、怎样保存、如何安全注入和验证。

## 对外入口

- [DeliverKit 百科站源码](https://github.com/muzimu217/DeliverKit/tree/main/site)
- [GitHub 仓库](https://github.com/muzimu217/DeliverKit)
- [交付路线图](https://github.com/muzimu217/DeliverKit/blob/main/docs/ROADMAP.md)

## 当前边界

- Wiki 和百科站不保存用户邮箱、账号、证书或私钥。
- 站点的发布名单表单在接入真实订阅服务前只写浏览器本地存储。
- Windows 签名、Apple 公证、HarmonyOS AGC/设备验证仍需要用户提供真实凭据和对应 runner。

## 宣发前检查

- 接入正式邮件/社区订阅服务，并发布隐私政策。
- 绑定正式域名和站点分析方案，避免把个人凭据放进前端代码。
- 每次教程更新同步知识包的 `updated_at` 和官方入口。
- 对外案例只使用脱敏的 Release Manifest，不发布构建日志中的 secret。
