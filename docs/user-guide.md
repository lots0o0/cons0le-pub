# 用户指南

## 1. 安装管理 App

从 GitHub Releases 下载 `cons0le-1.0.0.apk` 并安装。安装后打开管理 App。

## 2. 导入版本安全校验文件

1. 打开「我的 → 设备管理」。
2. 点击「导入版本完整性校验文件」。
3. 选择 Release 中提供的 `cons0le-license-90d.json`。
4. 状态显示有效后，模块能力才会启用。

校验文件由维护者签名，不绑定设备，不需要账号。请确认文件来自官方 Release。

## 3. 安装模块

按需从 Release 下载并安装对应模块 App：

- `CscMask`
- `PFID`
- `SreminderLL`
- `PermissionShim`
- `KsuOTCH`（KernelSU 载体）
- `WeatherDevopts`

## 4. 在 LSPosed / KernelSU 中启用

- LSPosed 模块需要启用并配置正确作用域。
- PermissionShim 使用 `system` 与 `com.android.providers.settings` 作用域。
- KsuOTCH 与其他 KernelSU 载体按 KernelSU 要求启用。
- 修改作用域或模块 APK 后，按系统要求重启目标应用或设备。

## 5. 授权模块

在管理 App 中启用模块后，仍需打开模块独立 App 点击“授权”。授权会生成模块运行时所需的临时会话，并将加密载荷和版本安全校验信息写入模块 App 自己的本地缓存与 LSPosed 远程存储。

开机加载不依赖管理 App 运行。

## 6. Weather 开发者选项

天气前置包需要 Shizuku。若目标设备限制了 Shizuku 的后台权限，请在 Shizuku 中授权管理 App，并在系统电池设置中允许管理 App 自启动。

在「Shizuku 授权管理」中关闭 Weather 的 Shizuku 开关后，管理 App 不会调用 Shizuku 打开 Weather 开发者选项。

## 7. 更新

- 管理 App 启动时会检查签名更新清单。
- 设置 → 版本更新 可手动检查；检测到新版本后可下载并交给 Android 系统安装器确认安装。
- 请只从官方 Release 下载，安装前核对 SHA-256。

## 8. 卸载

卸载模块 App 后，相关 LSPosed / KernelSU 配置不会自动清除；请同时在对应管理器中禁用或移除作用域。卸载管理 App 不会自动删除模块 App。

## 9. 故障排查

- 先确认版本安全校验文件有效。
- 确认模块 App 已授权，且模块在管理 App 中没有被关闭。
- 确认 LSPosed 中作用域与模块选择正确。
- 查看模块诊断中的日志；目标进程 Hook 日志可在 LSPosed 日志中查看。


## 10. 赞赏与退款

管理 App 的「我的 → 关于 → 致谢与打赏」提供以下方式：

- PayPal
- 微信赞赏码
- 支付宝邮箱转账
- 支付宝 Vibe Pay 赞赏

Vibe Pay 赞赏使用应用安装匿名 ID，赞赏页会显示该 ID，请截图保存。赞赏后 45 天内如需退款，请同时提供该 ID 与支付凭证。Vibe Pay 只用于支持项目，不提供会员、权益或功能解锁。
