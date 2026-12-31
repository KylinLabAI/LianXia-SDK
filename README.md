# LianXia SDK

An embeddable licensing and device-identity SDK for multi-platform apps — device fingerprinting, PoW human-verification, license evaluation (fail-closed signature checks), anonymous sessions, and upgrade management — over a uniform C ABI with thin bindings for TypeScript, Go, Swift, Kotlin (JNI), and Rust.

可嵌入多端应用的授权与设备身份 SDK：设备指纹、PoW 人机校验、许可证评估（fail-closed 签名校验）、匿名会话与升级管理，通过统一 C ABI 提供 TypeScript / Go / Swift / Kotlin (JNI) / Rust 薄绑定。

## Install / 安装

Pick your language bundle from the [latest release](https://github.com/KylinLabAI/LianXia-SDK/releases/latest) (the `-any` wrapper), and let the tooling resolve the native core slice for your platform (`darwin-x64`, `darwin-arm64`, `ios-arm64`, `android-arm64`, `windows-x64`, `ohos-arm64`, `linux-x64`):

```bash
# central binary store (KylinArtifacts)
kyart pull --product lianxia --version v0.1.17 --platform ts-any
```

Or download the bundle directly from the release page and extract it into your project's `vendor/lianxia/` — the archive layout follows the Kylin package standard (`include/`, `lib/<os>-<arch>/`, root `LICENSE` / `README.md` / `lianxia.json`).

**iOS Simulator / Android emulator:** the installable packages ship the device cores (`ios-arm64`, `android-arm64`). Official releases also publish verification-only CI slices — `ios-sim-arm64` (Apple Silicon simulators), `ios-sim-x64` (Intel simulators) and `android-x64` (x86_64 emulator images) — as `<product>-<version>-<platform>.slices.tar.gz` on the release page and in the KylinArtifacts CI-slice channel (`kyart slice --check`). See the Flutter SDK README (`sdk/flutter/README.md`) for the architecture-aware static-load recipe.

## Quick start / 快速开始

```java
// Kotlin (JNI) — full lifecycle
try (LianXiaClient c = new LianXiaClient(
        "https://api.example.com/api/v1",      // baseUrl (required)
        "9b2f5c1e-0000-4000-8000-000000000001", // appId  (required)
        null, null, null)) {                    // userToken / appSecret / publicKeyHex
    String fp = LianXiaSdk.deriveFingerprint("macos", "SN-XXXX");
    String view = c.licenseGetView();           // JSON in / JSON out
}   // close() releases the native handle (idempotent)
```

```typescript
// TypeScript (koffi over the Rust C ABI)
import { LianXiaClient, powHash } from "@lianxia/sdk";
const client = new LianXiaClient({ baseUrl, appId });  // JSON in / JSON out
powHash(token, salt, nonce);           // deterministic PoW layout hash
```

See the [API reference](user_manual/API_REFERENCE.md) for the full surface: device identity (S6), PoW (S3), license (S8) and license recovery, session (S7), account licenses, service instances, upgrade (S1), config validation (S4/S16), health check, and the host Storage/LogSink adapters (S9).

## App credentials / 应用凭证

The admin console shows an app's `app_id`, `app_secret`, and signing public key **once** when the app is created — the server stores only the `app_secret`'s Argon2 hash, so the secret can never be read back. If the one-time dialog was missed, the owning AppAdmin can regenerate the secret from the app detail page's credential card (`重新生成密钥`): the old secret stops working immediately, the new secret is shown only once, and the `app_id` and signing public key do not change. Every regeneration records an `app_credentials.regenerate` audit event.

## Service instances / 服务实例

Self-hosted service deployments do not hold the app-level `app_secret`. An AppAdmin issues a one-time, app-bound bootstrap code (valid 24 hours, single use) — from the app detail page's **Service Instances** (`服务实例`) tab or with app credentials — and the deployment redeems it once on first boot with its stable `device_sn` (`bootstrapServiceInstance`). The response returns the instance credential (`instance_id` / `instance_secret`, bound to the installation fingerprint) only once; store it in the deployment's secret store immediately. Licensing calls then authenticate with `X-Instance-Id` + `X-Instance-Secret` instead of `X-App-Secret` (`checkLicenseForInstance` / `activateLicenseForInstance`); the Rust SDK mirrors the same surface. Registered instances can be listed, rotated (the previous credential stays valid during a 7-day overlap), and revoked from the console or the management API.

## Verification / 校验

Every release asset's `sha256` is published with the artifact and pinned in the KylinArtifacts manifest; verify before linking.

## License / 许可

See [LICENSE](https://github.com/KylinLabAI/LianXia-SDK/blob/main/LICENSE).
