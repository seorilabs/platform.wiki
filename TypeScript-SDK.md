# TypeScript SDK

React Native, Web, Node용 `@seorilabs/platform-sdk`. 현재 권장 버전은 **0.4.0**입니다.

- source: [`packages/sdk-ts`](https://github.com/seorilabs/platform/tree/main/packages/sdk-ts)
- 버전 정본: `package.json`과 `src/version.ts`의 `SDK_VERSION`
- 요구: Node 20 이상, `fetch` 전역. 의존성 없음

## 설치

**GitHub Release tarball** — 인증 없이 됩니다.

```bash
pnpm add https://github.com/seorilabs/platform/releases/download/v0.6.7/seorilabs-platform-sdk-0.4.0.tgz
```

무결성을 고정하려면 `platform-release.json`의 sha256과 대조합니다
(`0.4.0`: `8d7151f6ec7ff0c0fe8c9fe6fee2e6aa5a1158bd394dc03cc09a4e40f5a6abd7`).

**GitHub Packages** — `read:packages` 토큰이 필요합니다. `.npmrc`에는 registry만 둡니다.

```ini
@seorilabs:registry=https://npm.pkg.github.com
```

```bash
pnpm add @seorilabs/platform-sdk@0.4.0
```

`NODE_AUTH_TOKEN` 값은 파일, 로그, 앱 번들에 넣지 않습니다.

## 조립

```ts
import { createPlatform } from "@seorilabs/platform-sdk";

export const platform = createPlatform({
  baseUrl: PLATFORM_API_URL,
  iapBaseUrl: PLATFORM_IAP_URL,
  ingestBaseUrl: PLATFORM_INGEST_URL,
  adsBaseUrl: PLATFORM_ADS_URL,
  appId: "my-app",
  eventContext: () => ({
    platform: "android",
    appVersion: "1.2.3",
    locale: "ko-KR",
  }),
  sessionStore: new MySessionStore(),
  presenceEnabled: false,
});

platform.start();
```

### 옵션

| 옵션 | 기본 | 의미 |
|---|---|---|
| `baseUrl` | 필수 | `api` 역할 URL |
| `appId` | 필수 | 레지스트리의 `app_id` |
| `iapBaseUrl` `ingestBaseUrl` `adsBaseUrl` | `baseUrl` | 역할별 URL. production은 전부 지정. `adsBaseUrl`을 주면 **세션 발급도 그리로** 간다 — AppsInToss mTLS 자격증명이 `ads`/`iap` 역할에 격리돼 있기 때문 |
| `eventContext` | `{}` | 배치 공통 환경. 객체 또는 함수. 함수면 flush 시점에 평가 |
| `eventAllowlist` | 전부 허용 | 플랫폼으로 보낼 이벤트 이름. 목록 밖은 조용히 버림 |
| `eventFlushIntervalMs` | `10000` | 자동 전송 주기. `0`이면 수동 flush만 |
| `sessionStore` | 메모리 | 세션 영속화. 앱 재시작 후 로그인 유지 |
| `eventOutbox` | 메모리 500건 | 실패 배치 보관소 |
| `configTtlMs` | SDK 기본 | Remote Config 캐시 수명 |
| `presenceEnabled` | `false` | RPI edge heartbeat. 명시적으로 켠 앱만 |
| `presenceContext` | `eventContext`의 `platform`·`appVersion` | heartbeat에 실을 환경 |
| `maxRetries` `timeoutMs` | SDK 기본 | 전송 계층 재시도·제한 시간 |
| `appCheckToken` | 없음 | Firebase App Check 토큰 공급자. `require_app_check` 앱에 필수 |
| `fetchImpl` `now` `random` `sleep` | 전역 | 테스트 주입점 |

`Platform` 인스턴스는 `session` `events` `iap` `config` `ads` `identity`
`content` `presence` 모듈을 갖습니다. 전부 같은 전송 계층과 세션을 공유합니다.

## 인증

### 자격증명 종류

```ts
type Credential = {
  kind: "firebase-id-token" | "ait-login" | "anonymous";
  value: string;
  referrer?: "DEFAULT" | "SANDBOX";   // ait-login에서 appLogin이 준 값
};
```

| kind | value | 결제 |
|---|---|---|
| `firebase-id-token` | 앱 Firebase Auth의 ID 토큰 | 가능 |
| `ait-login` | AppsInToss `appLogin()`의 authorization code | 가능 |
| `anonymous` | `getAnonymousKey()` 해시 | **불가** — bearer가 아니라 사칭 가능 |

```ts
const session = await platform.signIn({ kind: "firebase-id-token", value: idToken });
session.platformUserId;   // pu_...
session.supportCode;      // CS 화면에 보여줄 코드
session.isAnonymous;
session.isLinkedAccount;  // Kakao·Apple 연결 또는 AppsInToss 세션
session.expiresAt;        // epoch ms
```

세션은 만료 전에 SDK가 refresh 토큰으로 갱신합니다. 앱은 `platform.session.token()`을
직접 부를 일이 거의 없습니다 — 각 모듈이 알아서 붙입니다.

### Firebase 계정이 아직 없을 때 — custom token bridge

플랫폼이 앱 Firebase 프로젝트용 custom token을 발급합니다. 레지스트리에
`features.firebase_custom_token_bridge`가 켜져 있어야 합니다.

```ts
// 1. 플랫폼에서 custom token을 받는다 (세션 불필요)
const { firebaseCustomToken, appUserId } = await platform.identity.firebaseCustomToken();
// 2. Firebase에 로그인한다
await auth().signInWithCustomToken(firebaseCustomToken);
// 3. ID 토큰으로 플랫폼 세션을 연다
const idToken = await auth().currentUser!.getIdToken();
await platform.signIn({ kind: "firebase-id-token", value: idToken });
```

이미 Firebase 계정이 있는 사용자를 이전할 때는 `firebaseCustomToken(existingIdToken)`으로
기존 uid를 보존합니다. **신규 발급 요청은 자동 재시도하지 않습니다** — 응답이 유실된
뒤 다시 부르면 다른 uid가 생길 수 있습니다. custom token은 한 번 쓰고 저장하지 않습니다.

### 계정 연결 — Kakao, Apple

유료 접근(`iap.require_linked_account`)이 켜진 앱은 연결 세션에서만 결제할 수 있습니다.

```ts
const challenge = await platform.identity.beginAccountLink("kakao");
// 로그인 SDK에 challenge.nonce를 넣어 OIDC ID 토큰을 받는다
const result = await platform.identity.completeAccountLink("kakao", oidcIdToken, challenge.nonce);
result.session;              // 교체된 세션. SDK가 이미 adopt했다
result.restored;             // 기존 계정으로 복원됐는지
result.firebaseCustomToken;  // 앱 Firebase도 같은 계정으로 맞출 때
```

`completeAccountLink`는 자동 재시도하지 않습니다. 레지스트리의
`auth.account_providers`에 provider audience가 등록돼 있어야 합니다.

### App Check

레지스트리에 `require_app_check`가 켜진 앱은 custom token 발급과 계정 삭제 경계에서
`X-Firebase-AppCheck`를 요구합니다.

```ts
createPlatform({
  ...,
  appCheckToken: () => appCheck().getToken().then(r => r.token),
});
```

## 이벤트

```ts
platform.events.track({ name: "level_complete", params: { level: 3, is_new: true } });
```

- **던지지 않습니다.** 계측 때문에 제품 흐름이 멈추면 안 됩니다
- 즉시 보내지 않습니다. 20건이 쌓이거나 주기가 되면 배치로 나갑니다
- 실패 배치는 outbox에 남아 다음 주기에 다시 시도합니다
- 세션이 없어도 익명으로 수집됩니다

이름은 [`spec/events.md`](https://github.com/seorilabs/platform/blob/main/spec/events.md)의
3층 구조를 따릅니다. `seori_*`는 SDK 예약입니다.

### 파라미터 정규화

두 SDK가 [`spec/conformance/param-normalization.json`](https://github.com/seorilabs/platform/blob/main/spec/conformance/param-normalization.json)을
동일하게 통과합니다.

| 입력 | 출력 |
|---|---|
| `true` / `false` | `1` / `0` |
| `NaN`, `Infinity` | `0` |
| `null`, `undefined` | 파라미터 자체를 버림 |
| 객체, 배열 | **버림** — 문자열로 바꾸지 않음 |
| 100자 초과 문자열 | 잘림 |
| PII 키(`email`, `phone` 등, `PII_KEYS`) | 버림 |
| 파라미터 수 | `MAX_PARAMS` 초과분 버림 |

### 수명주기

```ts
platform.start();                       // 자동 flush 시작
await platform.events.flush();          // 백그라운드 진입 시
await platform.shutdown();              // 종료 — 남은 것을 보내고 타이머 정지
```

React Native:

```ts
AppState.addEventListener("change", (state) => {
  if (state === "active") { platform.start(); platform.presence.resume(); return; }
  platform.presence.stop();
  void platform.events.flush();
});
```

Web은 SDK가 `document.visibilityState`를 감지합니다.

## 결제 (IAP)

```ts
const outcome = await platform.iap.verifyPurchase({
  platform: "google_play",           // "google_play" | "app_store" | "apps_in_toss"
  productId: "gecko_galaxy",
  token: purchase.purchaseToken,
});
outcome.status;            // "verified" | "pending" | "revoked"
outcome.entitlements;      // 현재 보유 전체
outcome.granted;           // 이번 호출로 지급됐는지. alreadyGranted와 배타
outcome.completion;        // { action, orderId }
```

| 마켓 | `token` |
|---|---|
| Google Play | `purchaseToken` |
| App Store | `transactionId` |
| AppsInToss | `orderId` |

`completion.action`이 `none`이 아니면 앱이 마켓 쪽 마무리를 해야 합니다.

| action | 할 일 |
|---|---|
| `apps_in_toss_complete_product_grant` | AppsInToss SDK로 `orderId`의 지급 완료를 호출 |
| `retry_server_completion` | 서버 완료 처리 대기 중. 잠시 후 `verifyPurchase` 재호출 |
| `app_store_sync_after_sandbox_reset` | sandbox 초기화 후 StoreKit 동기화 |

**자동 재시도하지 않습니다.** 호출 전에 `session.token()`이 만료 임박 세션을 선제
갱신하고, 응답이 실패하면 그대로 던집니다 — 서버가 멱등이어도 응답을 기다리는 사이
사용자에게는 두 번 결제한 것처럼 보입니다. 재시도는 사용자가 정합니다.

### 구매 전 — 계정 참조

다른 사용자가 시작한 구매를 가로채지 못하게 마켓 결제 화면에 계정 참조를 넣습니다.

```ts
const refs = await platform.iap.accountReferences();
refs.googlePlayObfuscatedAccountId;   // Play obfuscatedAccountId
refs.appStoreAppAccountToken;         // StoreKit appAccountToken
```

### 복원

```ts
const owned = await platform.iap.listEntitlements();   // string[]
```

## Remote Config

```ts
const config = await platform.config.fetch({
  appVersion: "1.2.3",
  platform: "android",   // "android" | "ios" | "web"
  locale: "ko-KR",
});
config.values;                 // Record<string, unknown>
config.features;               // Record<string, boolean>
config.sdk.status;             // "ok" | "deprecated" | "blocked"
config.sdk.updateUrl;
config.maintenance.active;     // 점검 모드
config.maintenance.until;
config.minSupportedVersion;
```

**실패하면 마지막 캐시, 그것도 없으면 열린 기본값**을 줍니다. 차단은 서버가
`blocked`나 `maintenance.active`를 명시할 때만 합니다. 네트워크 없이 마지막 값을
보려면 `platform.config.current()`.

## 광고 — reward claim

레지스트리에 `features.ads`와 placement가 등록돼 있어야 합니다.

```ts
const policy = await platform.ads.policy();
if (!policy.adsEnabled) return;   // disabledBy: "operator" | "ad_free"

const claim = await platform.ads.createClaim({
  requestId: localId,             // 앱이 만든 멱등 키
  placement: "hint_reward",
  provider: "admob",              // "admob" | "apps_in_toss"
  clientPlatform: "android",
  reward: { key: "hint", amount: 3 },
});
claim.admobSsv;                   // { customData, userId } → 네이티브 SDK의 SSV 옵션에 그대로
```

| 상태 | 뜻 |
|---|---|
| `accepted` | claim 생성. 광고 노출 전 |
| `confirmed` | 보상 확인됨 (`assurance`: `server_verified` = SSV, `client_confirmed` = 클라이언트 보고) |
| `delivered` | 앱이 `ack` — 로컬 지급 완료 |
| `expired` | 만료 |

```ts
await platform.ads.confirm(claim.claimId, transactionId);   // SSV가 없는 provider에서 클라이언트 확인
const latest = await platform.ads.claim(claim.claimId);      // 상태 조회
await platform.ads.ack(claim.claimId);                       // 로컬 exactly-once 지급 후
```

정책 조회 실패를 광고 허용으로 바꾸지 않습니다. 상태를 바꾸는 호출은 자동 반복하지
않습니다.

## Presence (opt-in)

최근 활성 세션 heartbeat입니다. `presenceEnabled: true`이고 레지스트리에
`features.presence`가 켜진 앱만 동작합니다. fail-open — 실패를 던지지도, 저장해서
재전송하지도 않습니다. 앱 시작·로그인·결제를 기다리게 하면 안 됩니다.

```ts
platform.presence.start();    // platform.start()가 함께 부른다
platform.presence.stop();
platform.presence.resume();   // foreground 복귀
```

heartbeat에는 익명 세션 ID, sequence, `platform`, `appVersion`만 실립니다.

## Content

`platform.content.version()` / `resolve()` / `term()`은 운글(`ungeul`) 전용
private 콘텐츠 계약(`schemaVersion: 1`)입니다. 일반 앱은 쓰지 않습니다.

## 오류 처리

모든 실패는 `PlatformError`로 던집니다.

```ts
import { PlatformError } from "@seorilabs/platform-sdk";

try { ... } catch (err) {
  if (err instanceof PlatformError) {
    err.code;    // "session_expired" — 분기는 이 값으로만
    err.status;  // HTTP 상태
    err.local;   // true면 서버에 닿지 못했다 (network_error 등)
  }
}
```

전체 목록과 권장 대응은 [Error Codes](Error-Codes). SDK가 로컬에서 만드는 코드는
`network_error`, `auth_required`, `purchase_proof_invalid`, `request_invalid`,
`iap_response_invalid`, `internal`입니다.

## 세션 저장소 구현

```ts
import type { Session, SessionStore } from "@seorilabs/platform-sdk";

class KeychainSessionStore implements SessionStore {
  async load(): Promise<Session | null> { ... }
  async save(session: Session): Promise<void> { ... }
  async clear(): Promise<void> { ... }
}
```

`refreshToken`이 들어갑니다. 탈취되면 세션을 계속 갱신할 수 있으므로 Keychain·Keystore를
권장합니다. AsyncStorage 예시는
[레퍼런스](https://github.com/seorilabs/platform/blob/main/examples/reference-rn/README.md)에 있습니다.

## 버전 문서

- [0.4.0](TypeScript-SDK-0.4.0) — 현재 권장. Presence 추가
- [0.3.0](TypeScript-SDK-0.3.0) — Ads, Content, Identity
- [0.1.0](TypeScript-SDK-0.1.0) — 인증, 이벤트, IAP, Config
