# 安全说明

## 发布完整性

- APK 采用 Android APK Signature Scheme v1 / v2 / v3 / v3.2 hybrid 签名。
- Release 附 SHA-256；请与 `release.json` 核对。
- 更新清单使用 Ed25519 签名；客户端验证签名后再显示版本信息。
- 不从非官方镜像、IM、网盘或未知构建下载安装。

## 安全边界

- LSPosed / KernelSU / Shizuku 属于系统级能力，使用前请确认设备、系统和用途合法。
- 模块仅作用于用户配置的目标包与作用域；不要将作用域扩大到你不需要的应用。
- PermissionShim 会按规则放行系统权限检查；请只安装官方版本并核对模块签名。
- 本公开仓库不发布源代码、私钥、payload 加密密钥或服务器凭据。
- 不提供临时 SU、DirtyFrag 或漏洞利用服务；旧 go2servicemode 仓库仅为历史归档。

## 漏洞报告

请使用 GitHub Security Advisory 或通过维护者公开的联系方式私下报告；不要在公开 Issue 中披露未修复漏洞、密钥或设备敏感信息。
