# Security Review Companion: Android POS (Kotlin)

> **Version:** 1.1 — **Date:** 2026-07-14 — agentic design-preflight and post-implementation revision
> **Mode:** REVIEW / VERIFY / ENFORCE — audit-mode counterpart of [android_pos_expertise.md](android_pos_expertise.md). Rolls up to [security_expertise.md](security_expertise.md).
> **Use:** run against any POS app change. Framing: **the device lives in hostile retail environments** — shared hands, theft, rooted tablets, hostile Wi-Fi. It holds money records, PIN verification material, and a device identity key. Verify against OWASP MASVS. Verdict format in §7.

---

## Session Operating Contract (AI + human)

This companion is usable by itself and has two mandatory passes: **design-time preflight** before implementation and **post-implementation audit** before completion. Follow [agentic_sdd_workflow.md](agentic_sdd_workflow.md) when available.

- Inspect the SDD, POS/offline/domain docs, device/server trust flow, Room and operation queue, auth/PoP code, APIs, build configuration, dependencies, tests, and diff.
- At design time, produce MASVS/MASTG mappings plus applicable OWASP/API/ASVS abuse cases, required controls/negative tests, and a security uncertainty register.
- After implementation, verify controls and failure paths on the complete offline/online path, run applicable checks, and report `SEVERITY | file:line | class | risk | fix` with evidence.
- The AI does not accept risk. Humans may accept it only through an owned, justified, compensating, expiring exception. Unresolved CRITICAL/HIGH findings block implementation or release.
- For OMS/money operations, test queue tampering, replay/reordering, clock rollback, provisional-ID collisions, revoked principals/devices, stale balance, authorization, and reconciliation.

## 1. Threat Surface

Stolen/lost device with queued financial ops; malicious staff on a legitimate device (PIN brute force, void/refund abuse); rooted/tampered device; hostile network (MITM, replay); malicious apps on the same device (exported components, backups, clipboard); offline sync fabrication; PSP boundary.

## 2. Platform Vulnerability Classes (MASVS-aligned watchlist)

| Class | Where it bites | Check |
|-------|---------------|-------|
| **Insecure local storage** | Room, DataStore, files, logs | SQLCipher on Room; no tokens/PII in SharedPreferences; `allowBackup=false` + no sensitive data in auto-backup; external storage never used for app data |
| **Key management** | device PoP key, DB key | Keystore, non-exportable, `setUserAuthenticationRequired` where UX allows; StrongBox when available; DB key wrapped by Keystore key — hardcoded keys = CRITICAL |
| **Exported components** | activities/services/receivers/providers | everything `exported=false` unless justified; deep links validated; no grant-uri leaks from FileProvider paths |
| **WebView risks** | any WebView (PSP pages? help?) | avoid entirely if possible; if present: no `addJavascriptInterface` to app objects, `file://` access off, JS only if required |
| **Network security** | TLS, cleartext | `networkSecurityConfig`: cleartext forbidden; no `HostnameVerifier`/`TrustManager` overrides. Pinning is not default Android guidance—require a threat decision plus backup pins, rotation, and recovery tests before adding it |
| **Tapjacking/overlay** | money confirmation screens | `filterTouchesWhenObscured` on sensitive confirm buttons |
| **Screen exposure** | money/PII screens | `FLAG_SECURE` per spec; recent-apps snapshot masked; no PII in notifications |
| **Logging/clipboard** | debug leftovers | no PII/token/PIN in Logcat (release strips debug logs); clipboard never used for sensitive values |
| **Intent redirection** | receiving intents with URIs/extras | validate caller + payload; PendingIntents `FLAG_IMMUTABLE` |
| **Dependency/SDK CVEs** | PSP SDKs, OkHttp, transitive libs | Gradle dependency verification, OSV/Play Integrity API reports, SDK versions patched |

## 3. Auth & Device-Trust Checks (Hawk-specific)

- [ ] **PIN handling:** bcrypt verify only against server-synced hashes; PIN never stored (even encrypted), never logged, never in a savedInstanceState; input field `importantForAutofill=no`, no keyboard learning; lockout counters tamper-resistant (persisted + synced; clearing app data ≠ resetting server-side aggregation)
- [ ] **Credential age (48 h)** enforced from server-anchored time received at last sync, not pure device clock (clock rollback must not extend offline auth — verify with a clock-skew test)
- [ ] **PoP signing:** every authenticated request signed (method+path+body-hash+nonce+timestamp); private key operations only via Keystore; signature code has no test-mode bypass in release builds
- [ ] **DST lifecycle:** cached per staff session, cleared on staff switch/logout; device revocation (`DEVICE_REVOKED` push) wipes session state and blocks operation immediately (test the handler)
- [ ] **Staff switch hygiene:** in-memory state, caches, and UI backstack cleared between cashiers — cashier B must not see cashier A's screens or drafts
- [ ] **Play Integrity:** checked at enrollment + periodically; failure → policy-driven degradation (online-only mode), decision logged/synced

## 4. Offline & Sync Integrity Checks

- [ ] Every queued op carries stable `client_operation_id`, persistent device operation sequence, `performed_by`, device/branch binding, `authenticated_via`, and timestamp evidence—and is **immutable once enqueued** except an atomic provisional-ID mapping protocol
- [ ] Queue storage is encrypted with SQLCipher for confidentiality, but integrity does not rely on encryption: server verifies PoP/device/actor, idempotency, sequence/dependencies, authorization, invariants, replay/reordering, and reconciliation outcomes
- [ ] Sync push is authenticated + PoP-signed; batch cannot mix `device_id`s; server-assigned mappings applied atomically (partial mapping application = data corruption risk — transaction test exists)
- [ ] Void/refund offline require manager PIN — approval capture stored with the op (approver id + authenticated_via), not just a boolean
- [ ] Receipt/report data cached on device follows retention policy (30 days) — no indefinite financial data accumulation

## 5. Greppable Alert Patterns

| Pattern | Severity | Why |
|---------|----------|-----|
| `getSharedPreferences` storing `token\|pin\|jwt\|key` | **BLOCK** | insecure storage |
| hardcoded key/secret material (`"AES"`, byte-array keys, base64 blobs in code) | **CRITICAL** | key compromise |
| `TrustManager\|HostnameVerifier` custom impls; `cleartextTrafficPermitted="true"` | **BLOCK** | MITM |
| `android:exported="true"` on new components without justification | HIGH | component abuse |
| `addJavascriptInterface` | **BLOCK** | WebView RCE-class |
| `Log\.[dvie].*\(.*pin\|token\|phone\|customer` | **BLOCK** | PII/credential leak |
| `allowBackup="true"` or missing backup rules | HIGH | data extraction |
| `FLAG_SECURE` removed/absent on money screens | HIGH | shoulder-surf/screen capture |
| `System.currentTimeMillis()` used for credential-age/lockout decisions | HIGH | clock-rollback bypass |
| `PendingIntent` without `FLAG_IMMUTABLE` | WARN | intent hijack |
| debug/test bypass flags (`if (BuildConfig.DEBUG)` skipping auth/signing) reachable in release logic | **BLOCK** | backdoor |
| PAN/CVV-like variables anywhere (`cardNumber`, `cvv`) | **CRITICAL** | PCI boundary breach |

## 6. Verification Commands

```bash
./gradlew lintRelease                        # Android lint security checks on
./gradlew dependencyCheckAnalyze             # or OSV scan of Gradle lockfile
gitleaks detect --source .
grep -rn "exported=\"true\"" app/src/main/AndroidManifest.xml
grep -rn "SharedPreferences\|addJavascriptInterface\|TrustManager" app/src/
# MobSF static scan of the release APK/AAB:
docker run -p 8000:8000 opensecurity/mobile-security-framework-mobsf   # upload build
# Verify network config + backup rules exist:
cat app/src/main/res/xml/network_security_config.xml
# Release build must strip debug logs — decompile spot-check (apktool/jadx) for Log calls & endpoints
```

## 7. Verdict Format

`SEVERITY | file:line | class | one-line risk | required fix` — CRITICAL/HIGH block merge (CRITICAL also triggers: check git history, rotate exposed material, assess shipped builds); MEDIUM ticketed with owner+deadline; LOW advisory. Suppressions: inline justification + `SECURITY_EXCEPTIONS.md` with expiry. Findings that are really server-side gaps (e.g., server accepts an unsigned batch) are filed against the backend with this review as evidence.

## 8. Sources

- **OWASP MASVS / MASTG** — mas.owasp.org (the verification standard + testing guide this companion instantiates)
- **OWASP Top 10:2025, ASVS 5.0.0, API Security Top 10:2023** for the server/API half of mobile flows
- **Android security docs** — developer.android.com/privacy-and-security (Keystore, network security config, backup rules, FLAG_SECURE, Play Integrity)
- **MobSF** — github.com/MobSF/Mobile-Security-Framework-MobSF
- **SQLCipher for Android** docs; Android Keystore attestation docs
- **NIST SP 800-63B** (PIN/lockout grounding); PCI MPoC guidance awareness for PSP SDK integrations
- osv.dev / GitHub Advisory DB (Maven/Gradle ecosystem)
