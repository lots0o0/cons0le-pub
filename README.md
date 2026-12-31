# cons0le

**cons0le** 是一个面向三星 One UI 设备的本地模块管理与系统能力补充工具，由 [lots0o0](https://github.com/lots0o0) 维护。

当前正式版本：**1.0.0**（管理 App versionCode 10001）。

> 本仓库是公开文档与 Release 二进制仓库，不包含应用源代码。源代码维护在私有仓库，发布包由维护者签名。

## 项目信息

- 官网：<https://cons0le.usim.online>
- 模块中心：<https://hub.usim.online>
- 致谢与打赏：<https://donate.usim.online>
- 公开仓库：<https://github.com/lots0o0/cons0le-pub>
- 生产服务：`api.hautwall.cn`，认证服务：`auth.hautwall.cn`

## 已实现能力

- **cons0leCscMask**：按目标应用覆盖 CSC / 区域 / 机型字段与 `CscFeature_*`，支持 LSPosed 作用域同步。
- **cons0lePFID**：系统 shared-user / appId 修复与运行时规则下发。
- **cons0leSreminderLL**：三星生活助手 / SReminder 的窗口类型、录制与配置兼容处理。
- **cons0lePermissionShim**：系统权限、AppOps / 系统服务权限补充、Settings 写入和剪贴板访问。
- **cons0leKsuOTCH**：OneTouch 长按补全的 KernelSU 载体。
- **Weather 开发者选项前置包**：通过 Shizuku 打开 Weather 开发者选项入口。
- **管理 App**：模块发现、授权、规则编辑、作用域同步、诊断、版本安全校验与更新检查。
- **版本安全校验**：使用签名文件进行离线校验，不绑定设备、不依赖账号；有效期内允许模块使用。
- **在线更新**：管理 App 启动时检查签名更新清单，支持从设置页检查、下载并交给 Android 系统安装器。
- **赞赏支持**：管理 App 支持 PayPal、微信赞赏码、支付宝邮箱转账与支付宝 Vibe Pay 赞赏；Vibe Pay 仅用于赞赏，不提供会员、权益或解锁功能。
- **退款凭证**：赞赏页显示安装匿名 ID，用户需截图保存，赞赏后 45 天内退款使用。
- **双界面**：NewUI 液态玻璃 / ClassicUI One UI，本地主题与壁纸设置。

## 安装前提

- Android 13 及以上；当前测试基线为 Android 17 / One UI。
- LSPosed 2.2.1 及以上；API 102 模块；建议关闭或确认 Xposed API 调用保护与目标模块兼容。
- 部分模块需要 KernelSU 或其他 root 方案。
- Weather 前置包需要 Shizuku 授权。
- 使用 LSPosed 模块时请自行确认设备、系统版本与使用场景符合当地法律和软件许可。

## 下载

正式版二进制只通过 GitHub Releases 发布：

<https://github.com/lots0o0/cons0le-pub/releases>

每个 Release 包含应用、模块、通用版本安全校验文件、发布清单和 SHA-256。请确认下载文件的 SHA-256 与 `release.json` 一致，并只从本仓库或官网下载。

## 文档

- [用户指南](docs/user-guide.md)
- [模块说明](docs/modules.md)
- [兼容性](docs/compatibility.md)
- [隐私说明](docs/privacy.md)
- [安全说明](docs/security.md)
- [二级开发者指南](docs/developer-guide.md)
- [版本历史](docs/release-notes.md)
- [常见问题](docs/faq.md)

## 历史项目

旧仓库 `go2servicemode` 已经停止维护。ServiceMode 相关能力已迁移到 cons0le 体系，不再依赖临时 SU / DirtyFrag 提权，改用 Shizuku 通道完成系统服务调用。旧仓库仅保留历史 README 以提示迁移。

## 许可证

- 本公开仓库的文档与发布包：MIT，见 [LICENSE](LICENSE)。
- 第三方组件与许可证：见 [NOTICE](NOTICE)。
- Samsung、One UI、Bixby、Galaxy 等名称归 Samsung Electronics 所有；本项目与 Samsung 无关联。
- LSPosed、KernelSU、Shizuku 等名称归各自项目所有；本项目与其官方无关联。
