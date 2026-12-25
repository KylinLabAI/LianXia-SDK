# LianXia SDK — API Reference (v0.1.15)

Language bindings: **TypeScript** (`ts-any`), **Go** (`go-any`), **Swift** (`swift-any`), **Kotlin/Java** (`kotlin-any`), **Rust** (core slices per platform). All bindings are thin wrappers over the Rust C ABI (`lianxia_sdk.h`); JSON in / JSON out, error codes mapped to language exceptions/returns.

## Lifecycle

| Call | Notes |
|---|---|
| `client_new(base_url, app_id, user_token, app_secret, public_key_hex, app_slug, data_dir)` | Creates the client handle. `base_url` and `app_id` are required; the rest optional. `data_dir` enables file-backed persistence (empty/NULL → in-memory storage). |
| `client_free(handle)` | Releases the handle. Idempotent at the language-wrapper level (`close()` is safe to call twice). |
| `version()` | Returns the semantic version string. |

## Device identity (S6)

- `device_identity_get_or_create(handle)` — stable device identity; persisted through the Storage adapter.
- `derive_fingerprint(os, serial)` / `get_fingerprint(handle, platform)` — deterministic `lx1-<os>-<sn>` fingerprint.

## PoW human-verification (S3)

- `pow_hash(token, salt, nonce)` — deterministic SHA-256 layout hash.
- `pow_solve(token, salt, difficulty, max_iterations)` — returns the solving nonce.

## License (S8)

- `license_init / set_license_id / restore / refresh / trial_check / evaluate / get_view / activate`
- `license_request_activation_key(app_slug, plan_id, email, name, phone, payment_method, payment_ref, payment_amount, poll_interval_ms, timeout_ms)` — S12 closed loop (submit → poll → delivered key code); blocks while polling (`0` = defaults: 5s interval / 10min timeout); `payment_amount` is an optional decimal string. The steps are also exported separately: `license_list_plans / license_submit_key_request / license_get_key_request_status`.
- Signature verification is **fail-closed**: a missing/invalid signature never evaluates as licensed.
- `verify_license_signature(license_id, app_id, status, trial_expires_at, fingerprint, key_id, signature_hex, public_key_hex)` — pure, no I/O; `1` valid / `0` invalid / `LX_ERR_ARG` on missing or malformed arguments; `public_key_hex` accepts one 64-char hex key or a comma-separated trust set (any match validates).
- `license_adopt_rebound(license_id, status, fingerprint, license_signature, key_id)` — adopt a re-bound license returned by `recovery_rebind` / `account_license_rebind`; `license_id` / `status` / `fingerprint` / `license_signature` are required, `key_id` optional. The signature is verified against the trust set and the fingerprint must be this device; the cache is written only on success.

## License recovery (S8, public — credential-free)

Self-service calls against the app's license recovery endpoints. They never carry an app secret; do not log the `email`, `code` or `key_code` arguments.

- `recovery_challenge(app_slug, email)` — request a recovery email challenge (`challenge_id` is returned).
- `recovery_verify(app_slug, challenge_id, code)` — verify the emailed code.
- `recovery_keys(app_slug, challenge_id)` — list the recovered key codes.
- `recovery_rebind(app_slug, challenge_id, key_code, fingerprint)` — rebind a recovered license to this device fingerprint; the returned license document is adopted through `license_adopt_rebound`.

## Account licenses (S8, session-authorized)

Bearer-authorized calls: the signed-in account's formal session token is required. Responses carry no key code, token, app secret or raw `device_sn` field.

- `account_licenses(handle)` — the signed-in account's licenses across all apps: `{"licenses":[{app_id, app_slug, license_id, status, activated_at, expires_at, key_id, reason}]}`.
- `app_account_licenses(handle, app_slug)` — app-scoped list: `{"licenses":[{license_id, status, activated_at, expires_at, key_id, current_fingerprint, rebindable, reason}]}`. The session token's `app_id` claim must match the requested app, plus `X-App-Id` (taken from the handle's `app_id`).
- `account_license_rebind(handle, app_slug, license_id, fingerprint, device_sn, os_type)` — rebind an account license to this device; returns the same license-document shape as `recovery_rebind`, verify and adopt it via `license_adopt_rebound`.

## Session (S7)

- `session_ensure_anonymous(device_sn, os_type)` / `session_ensure_anonymous_with_slider(device_sn, os_type, solution_json)` — registration; slider escalation surfaces `SliderRequiredException` / a `slider_required` envelope (`code: "slider_required"`).
- `session_restore / session_get_view / session_logout`.
- Formal auth: `session_register(email, phone, password, display_name)` / `session_login(email, phone, password, app_slug)` / `session_refresh` / `session_get_current_user` (email or phone, NULL otherwise).
- `session_upgrade_anonymous(email, phone, password, display_name)` (+ `_with_slider` continuation) — upgrades the anonymous session into a full account in place; on a merge into an existing account the local session is cleared.
- OAuth: `session_oauth_authorize_url(provider)` / `session_oauth_callback(provider, code, state)`.

## Upgrade (S1)

- `upgrade_init(handle, github_repo, github_token)` — both optional; consulted after the server's declared sources.
- `upgrade_check(current_version, platform, channel, fingerprint, force)` — evaluates the newest release (`channel` defaults to `stable`; non-zero `force` bypasses the cache and jitter delay); honors force-update floors.
- `upgrade_check_orchestrated(current_version, platform, channel, cache_path, github_repo_fallback)` — app-facing check: tiered file cache (a known update is trusted 7 days, `no_update` 1 hour) → server path → GitHub-redirect consumption → network fallback; normalized camelCase result (`action` / `version` / `downloadUrl` / `isForceUpgrade` / …).
- `upgrade_download(url, dest_path, expected_checksum, progress_cb)` — https-only streamed download into `<dest>.part` with Range resume and sha256 verification; download-level failures return `LX_OK` with `{"ok": false, "error": ...}`.

## Health check

- `health_check(handle)` — unauthenticated, session-independent probe of `GET <base_url>/health`. Sends only `X-App-Id` (never `Authorization` or `X-App-Secret`), is bounded to 5 seconds with no retry, and touches no session/license cache. The success JSON preserves the server fields and adds a derived boolean: `{"status":"ok"|"degraded"|…, "database":"…", "filesystem":"…", "uptime_secs":N, "server_version":"…", "server_git_sha":"…", "healthy":true|false}` — `server_version` and `server_git_sha` are the server binary's compiled version and the short source commit baked into the release image (`unknown` when not injected); `healthy` is true only when `status == "ok"`. Non-2xx responses, malformed bodies and DNS/TLS/timeout failures return `LX_ERR` with the normalized error in `out_err`.

TypeScript binding names: `requestRecoveryChallenge`, `verifyRecoveryChallenge`, `listRecoveredKeys`, `rebindRecoveryLicense`, `listAccountLicenses`, `listAppAccountLicenses`, `rebindAccountLicense`, `checkHealth`.

## Service instances (self-hosted deployments)

A self-hosted Layer 2 deployment does not hold the app-level `app_secret`: it gets its own fingerprint-bound instance credential and authenticates licensing calls with `X-Instance-Id` + `X-Instance-Secret` (plus `X-App-Id`) instead of `X-App-Secret`; no `Authorization: Bearer` header is sent. The plaintext `instance_secret` is returned only once — persist it in the deployment's secret store immediately and never log it. Copying the credential to another installation fails with `401`.

- `bootstrapServiceInstance(baseUrl, slug, { code, device_sn })` — redeem a one-time, app-bound bootstrap code (valid 24 hours, single use) for a fresh installation; returns `InstanceCredential { instance_id, device_id, fingerprint, instance_secret }`. The derived identity is `device_id = sha256("{deviceSn}:service")` and `fingerprint = lx1-service-{deviceSn}`.
- `registerServiceInstance(baseUrl, slug, { appId, appSecret }, { device_sn, display_name?, owner_user_id? })` — AppAdmin-side registration (automation): the app secret stays on the AppAdmin side, only the returned one-time credential reaches the deployment.
- `checkLicenseForInstance(baseUrl, appId, credential, fingerprint, userId?)` — `POST /licensing/check` with the instance credential; `fingerprint` must be the credential's registered installation fingerprint.
- `activateLicenseForInstance(baseUrl, appId, credential, fingerprint, keyCode, userId?)` — `POST /licensing/activate` with the instance credential.

Rust mirrors the same surface: `bootstrap_service_instance`, `register_service_instance`, `check_license_for_instance`, `activate_license_for_instance`.

Server-side management (AppAdmin session or app credentials): `POST /api/v1/apps/{slug}/service-instances/bootstrap-codes` issues a one-time code (`display_name` / `owner_user_id` optional; returns `code` and `expires_at`), `POST /api/v1/apps/{slug}/service-instances/bootstrap` redeems it, `POST /api/v1/apps/{slug}/service-instances/register` registers an instance directly, `GET /api/v1/apps/{slug}/service-instances` lists instances (no secret fields), `POST /api/v1/apps/{slug}/service-instances/{instance_id}/rotate` rotates the credential (the previous credential stays valid during a 7-day overlap window), and `DELETE /api/v1/apps/{slug}/service-instances/{instance_id}` revokes the instance. The admin console exposes the same flow in the app detail page's **Service Instances** (`服务实例`) tab. The app's license list and activation-key list also show a **Service Instance** (`服务实例`) column attributing each license or redeemed key to the instance credential behind its device key — the instance's display name, or an abbreviated instance id (full UUID on hover) when it has none; the API responses carry the same attribution as optional `instance_id` / `instance_name` fields (omitted for unused or voided keys and non-instance devices), while the account columns keep showing only bound account identity.

## Config (S4/S16)

- `validate_config(base_url, app_id, public_key_hex, client_mode, app_secret)` — pure; `client_mode` is `pure_client` (default) or `app_service`; a `pure_client` config carrying `app_secret` fails with a desensitized error.
- `resolve_config(baked_json, dev_json, is_packaged)` — pure (no handle); baked > dev field-wise precedence; packaged builds ignore the dev doc entirely (anti-redirect); returns the resolved canonical config JSON.

## Host adapters (S9)

Register **once**, before first use of the handle:

- `storage_set_callbacks(get_fn, set_fn, delete_fn, kind, ctx)` — host Storage backend (`kind`: `memory` / `keychain` / `app-data`). Callbacks stay valid until `client_free`; `ctx` ownership stays with the host (the SDK never frees it). The `get` callback returns values allocated with `lianxia_sdk_string_alloc`; the SDK releases them with `lianxia_sdk_string_free`.
- `log_sink_set_callback(log_fn, ctx)` — metadata-only events (desensitized in the core); never installed → the core stays silent.

## Network calls (L0, JSON in / JSON out)

Single-round-trip endpoints the managers wrap, also exported directly:

- `register_anonymous(device_sn, os_type)` / `register_anonymous_with_slider(device_sn, os_type, solution_json)` — the PoW ticket is acquired internally.
- `check_license(fingerprint, user_id)` / `anonymous_trial_check(device_id)` / `anonymous_trial_check_with_slider(device_id, solution_json)`. The `/licensing/check` response carries `license_id` (the authoritative id bound by the signature) alongside `status`, `license_signature` and `key_id`, so clients can rebuild the canonical message `{license_id}|{app_id}|{status}|{trial_expires_at}|{fingerprint}|{key_id}` and verify `license_signature` offline with `verify_license_signature`; responses with no license row (trial disabled) omit the field.
- `check_upgrade(current_version, platform, channel, fingerprint)`.
- `get_crl(app_slug)` — license revocation list.
- `get_signing_key(app_slug, key_id)` — the app's public signing keys (empty `key_id` returns the current + transition keys).

## Errors

JSON results return `LX_OK (0)` with `out_json`; failures return a non-zero code with `out_err` (JSON `{"code": ..., "message": ...}`): `LX_ERR (1)` operation failed (read `out_err`), `LX_ERR_PANIC (2)` a Rust panic was caught at the FFI boundary, `LX_ERR_ARG (-1)` invalid arguments. Language wrappers map codes to `LxException` / `LxError`; `slider_required` maps to `SliderRequiredException`.

## Concurrency & memory contract

- The handle is safe to call from any thread; callbacks must be (register before multi-threaded use, never concurrently with another call on the same handle).
- Strings returned through `out_*` parameters are owned by the caller and released with `lianxia_sdk_string_free` (wrappers handle this internally).
- The client owns its own tokio runtime; `close()`/`client_free` shuts it down — do not use the handle afterwards (wrappers throw `IllegalStateException`).
