# 二级开发者指南

本公开仓库不包含应用或模块源代码，只提供接口、元数据、兼容性与发布约定，供二级开发者了解模块边界与发布流程。

## 模块元数据

模块必须在 `META-INF/xposed/module.prop` 中声明：

```properties
minApiVersion=102
targetApiVersion=102
staticScope=true
```

并在 `META-INF/xposed/java_init.list` 中声明入口类。

## 作用域

- 普通目标模块：显式列出目标包。
- system_server 模块：使用 `system`；设置提供方使用 `com.android.providers.settings`。
- 修改作用域后必须重启目标应用或设备。

## 签名与索引

- 模块 APK 使用维护者的正式证书链。
- 模块索引包含包名、签名 SHA-256、版本、APK 地址和 APK SHA-256。
- 客户端会校验模块签名和索引；不接受未收录或被吊销的模块。

## 权限 Sh

PermissionShim 规则包含目标包、gate、授权项和启用状态。支持的 gate 包括 permission、settings、gid、clipboard。模块应最小化作用域和授权项。

## 兼容性

- API 102 目标模块不能调用 legacy `de.robv.android.xposed` API。
- 动态加载代码不应依赖 Xposed API；否则可能被 API 调用保护拦截。
- 目标类应通过目标进程的 ClassLoader 加载，不要使用模块 / payload 自身 ClassLoader 去加载系统服务类。

## 发布

请通过 GitHub Issue 提交文档修订或兼容性报告。不要在公开 Issue 中提交私钥、服务器密钥、设备序列号、未脱敏日志或内部测试凭据。
