# LianXia SDK

面向多端应用的可嵌入授权与设备身份 SDK —— 设备指纹、PoW 人机校验、许可证评估（fail-closed 签名校验）、匿名会话与升级管理，通过统一 C ABI 提供 TypeScript / Go / Swift / Kotlin (JNI) / Rust 薄绑定。

## 安装

从[最新发布页](https://gitee.com/KylinLab/LianXia-SDK/releases/latest)选择语言包（`-any` 薄包装），工具链会按平台自动解析原生核心切片（`darwin-x64`、`darwin-arm64`、`ios-arm64`、`android-arm64`、`windows-x64`、`ohos-arm64`、`linux-x64`）：

```bash
# 中央二进制仓库（KylinArtifacts）
kyart pull --product lianxia --version v0.1.17 --platform ts-any
```

或从发布页直接下载语言包，解压到项目的 `vendor/lianxia/` 目录 —— 包内布局遵循 Kylin 包标准（`include/`、`lib/<os>-<arch>/`，包根含 `LICENSE` / `README.md` / `lianxia.json`）。

**iOS 模拟器 / Android 模拟器：** 可安装包只包含设备版核心（`ios-arm64`、`android-arm64`）。正式发布同时提供仅用于验证的 CI 切片——`ios-sim-arm64`（Apple Silicon 模拟器）、`ios-sim-x64`（Intel 模拟器）与 `android-x64`（x86_64 模拟器镜像）——以 `<product>-<version>-<platform>.slices.tar.gz` 形式附在发布页并提供于 KylinArtifacts CI 切片通道（`kyart slice --check`）。按架构区分的静态加载步骤见 Flutter SDK README（`sdk/flutter/README.md`）。

## 快速开始

```java
// Kotlin (JNI) —— 完整生命周期
try (LianXiaClient c = new LianXiaClient(
        "https://api.example.com/api/v1",       // baseUrl（必填）
        "9b2f5c1e-0000-4000-8000-000000000001", // appId（必填）
        null, null, null)) {                     // userToken / appSecret / publicKeyHex
    String fp = LianXiaSdk.deriveFingerprint("macos", "SN-XXXX");
    String view = c.licenseGetView();            // JSON 进 / JSON 出
}   // close() 释放原生句柄（幂等）
```

完整接口面（设备身份 S6、PoW S3、许可证 S8 与许可证找回、会话 S7、账号许可证、服务实例、升级 S1、配置校验 S4/S16、健康检查及宿主 Storage/LogSink 适配器 S9）见 [API 参考](user_manual/API_REFERENCE.md)。

## 应用凭证

创建应用时，管理后台会**一次性**展示应用的 `app_id`、`app_secret` 与签名公钥 —— 服务端只保存 `app_secret` 的 Argon2 哈希，因此该密钥之后无法再次读取。如果错过了这次弹窗，应用管理员可在应用详情页的凭证卡片点击"重新生成密钥"：旧密钥立即失效，新密钥只展示一次，`app_id` 与签名公钥保持不变。每次重新生成都会记录一条 `app_credentials.regenerate` 审计事件。

## 服务实例

自托管服务部署无需持有应用级 `app_secret`。应用管理员可签发绑定应用的一次性引导码（24 小时内有效、仅可使用一次）——可在应用详情页的**服务实例**页签生成，也可通过应用凭据调用管理接口签发——部署实例首次启动时凭稳定的 `device_sn` 兑换一次（`bootstrapServiceInstance`）。响应只在此时返回实例凭据（`instance_id` / `instance_secret`，与安装指纹绑定），请立即保存到部署自己的密钥存储。之后的授权调用以 `X-Instance-Id` + `X-Instance-Secret` 代替 `X-App-Secret`（`checkLicenseForInstance` / `activateLicenseForInstance`），Rust SDK 提供同名接口。已注册实例可在控制台或管理接口中查看列表、轮换凭据（旧凭据在 7 天重叠期内仍有效）以及吊销。

## 许可

见 [LICENSE](https://gitee.com/KylinLab/LianXia-SDK/blob/master/LICENSE)。
