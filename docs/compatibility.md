# 兼容性

## 测试基线

- Android 17 / One UI
- LSPosed 2.2.1+，libxposed API 102
- KernelSU（需要的模块）
- Shizuku（Weather 开发者选项）
- 设备基线：SM-S9480 / arm64-v8a

## 注意事项

- 非基线设备、其他 Android 版本或其他 One UI 版本可能不适用。
- Xposed API 调用保护、root 方案和系统更新可能改变 Hook 行为。
- 作用域应在 LSPosed 中只保留目标应用；修改作用域后重启目标应用。
- 管理 App 的正式版不提供从旧测试版自动迁移路径，直接从官方 1.0.0 开始使用。
- Samsung、One UI、LSPosed、KernelSU、Shizuku 均为各自权利人的名称；本项目与其官方无关联。
