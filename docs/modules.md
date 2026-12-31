# 模块说明

| 模块 | 主要能力 | 作用域 / 前提 |
|---|---|---|
| cons0leCscMask | 按目标包覆盖 CSC、销售代码、区域、机型与 `CscFeature_*` | LSPosed；目标应用重启 |
| cons0lePFID | shared-user / appId 修复 | LSPosed；system 作用域 |
| cons0leSreminderLL | 生活助手窗口类型、录制与 Settings 访问兼容 | LSPosed；SReminder |
| cons0lePermissionShim | 权限检查、Settings、gid、剪贴板放行 | LSPosed；system + SettingsProvider |
| cons0leKsuOTCH | OneTouch 长按补全载体 | KernelSU |
| WeatherDevopts | Weather 开发者选项前置包 | Shizuku |

模块的版本号保持不变；管理 App 正式版为 1.0.0。请在 LSPosed / KernelSU 中使用对应模块 App 的官方签名版本。

模块日志尽量保存在模块 App 本地；目标进程 Hook 日志由 LSPosed 记录。请勿在公开 Issue 中提交设备序列号、账号、私钥、未脱敏日志或内部测试密钥。
