# GDScript SDK

Godot 4.3 앱용 addon. 현재 권장 버전은 **0.6.7**입니다.

- source: [`sdk-gdscript`](https://github.com/seorilabs/platform/tree/main/sdk-gdscript)
- 버전 정본: `sdk-gdscript/VERSION`
- 배포본: GitHub Release [`v0.6.7`](https://github.com/seorilabs/platform/releases/tag/v0.6.7)의 `seorilabs-platform-gdscript-0.6.7.tar.gz`
- 전체 이력: [GDScript SDK 버전 이력](GDScript-SDK-Versions)

> `0.6.5`는 철회됐습니다. `0.6.4` 이하에서 올릴 때는 `0.6.7`로 바로 갑니다.

## 가져오기

GDScript에는 패키지 매니저가 없습니다. Release tarball을 받아 sha256을 검증하고
`addons/` 아래에 풉니다.

```bash
V=0.6.7
B=https://github.com/seorilabs/platform/releases/download/v$V
curl -fsSLO "$B/seorilabs-platform-gdscript-$V.tar.gz"
curl -fsSLO "$B/seorilabs-platform-gdscript-$V.tar.gz.sha256"
sha256sum -c "seorilabs-platform-gdscript-$V.tar.gz.sha256"    # macOS: shasum -a 256 -c
tar -xzf "seorilabs-platform-gdscript-$V.tar.gz" -C addons/
```

풀면 `addons/seorilabs_platform/`이 생깁니다.

```text
addons/seorilabs_platform/
  platform_client.gd         진입점. class_name SeoriPlatformClient
  core/                      전송, envelope, 백오프, 정규화, presence
  adapters/                  Firebase identity, AdMob rewarded claim 표준 어댑터
  tools/                     SDK 자체 검증. 지워도 된다
  SOURCE  VERSION  CHECKSUM  출처 고정. addon과 같은 커밋에 넣는다
```

`SOURCE`는 다운로드한 Release asset URL을 가리킵니다. `VERSION`만 같고 `CHECKSUM`이
다르면 같은 배포본이 아닙니다 — 파일을 직접 고치지 말고, 올릴 때는 새 tarball로
통째로 바꿉니다.

symlink나 런타임 네트워크 의존으로 연결하지 않습니다. 모바일 export와 격리된 CI
checkout에서도 같은 코드가 들어가야 합니다.

## 조립

```gdscript
var platform := SeoriPlatformClient.new()
platform.configure({
    "base_url": PLATFORM_API_URL,
    "iap_base_url": PLATFORM_IAP_URL,
    "ingest_base_url": PLATFORM_INGEST_URL,
    "ads_base_url": PLATFORM_ADS_URL,
    "app_id": "my-app",
    "event_context": func():
        return {
            "platform": "android",
            "appVersion": ProjectSettings.get_setting("application/config/version"),
            "locale": TranslationServer.get_locale(),
        },
    "presence_enabled": false,
})
add_child(platform)   # HTTPRequest가 동작하려면 트리에 있어야 한다
```

### configure 키

| 키 | 기본 | 의미 |
|---|---|---|
| `base_url` | 필수 | `api` 역할 URL |
| `app_id` | 필수 | 레지스트리의 `app_id` |
| `iap_base_url` `ingest_base_url` `ads_base_url` | `base_url` | 역할별 URL. production은 전부 지정 |
| `auth_base_url` | `base_url` | 세션 발급 host. AppsInToss처럼 mTLS 자격증명이 `iap`에 격리된 앱만 지정 |
| `event_context` | `{}` | `Dictionary` 또는 `Callable`. Callable은 flush 시점에 평가 — 언어가 바뀌어도 다음 배치부터 반영 |
| `presence_enabled` | `false` | RPI edge heartbeat. 명시적으로 켠 앱만 |
| `max_retries` | SDK 기본 | 전송 계층 재시도 |

`event_context`에는 OpenAPI에 선언된 `platform`, `appVersion`, `locale`,
`ga4ClientId`만 들어갑니다. `sdkVersion`은 배포본 버전으로 SDK가 고정합니다.

## 콜백 envelope

모든 콜백은 `Dictionary` 하나를 받습니다.

| 키 | 뜻 |
|---|---|
| `ok` | 성공 여부 |
| `result` | 성공 결과 |
| `code` | 오류 코드. **분기는 이 값으로만** → [Error Codes](Error-Codes) |
| `message` | 사람이 읽는 메시지. 분기에 쓰지 않는다 |
| `local` | 로컬 판정인가. 서버에 닿지 못한 경우 |
| `http_status` | HTTP 상태 |

응답의 모르는 필드는 무시합니다. 키 개수를 세지 않습니다 — 서버가 필드 하나를
추가해도 마켓에 배포된 구버전이 깨지면 안 됩니다.

## 인증

```gdscript
platform.sign_in({"kind": "firebase-id-token", "value": id_token},
    func(res: Dictionary) -> void:
        if not res["ok"]:
            push_warning("로그인 실패: %s" % res["code"])
            return
        _on_signed_in(res["result"])
)
```

| kind | value | 결제 |
|---|---|---|
| `firebase-id-token` | 앱 Firebase Auth의 ID 토큰 | 가능 |
| `ait-login` | AppsInToss `appLogin()` 결과 | 가능 |
| `anonymous` | `getAnonymousKey()` 해시 | **불가** — 사칭 가능 |

`sign_in`은 자격증명을 보관해 refresh가 실패했을 때 다시 로그인합니다. Godot에서
매번 Firebase 토큰을 다시 받아오게 하면 호출 앞에 왕복이 두 번씩 붙기 때문입니다.

| 조회 | |
|---|---|
| `current_session()` | 세션 Dictionary. `expiresAt`은 epoch ms |
| `is_signed_in()` `is_anonymous()` | |
| `session_changed` 시그널 | 세션이 바뀔 때. 로그아웃이면 빈 Dictionary |
| `with_token(cb)` | 유효한 토큰으로 콜백. 만료 60초 전부터 선제 refresh |

### Firebase 계정이 아직 없을 때 — custom token bridge

```gdscript
platform.create_firebase_custom_token("", app_check_token, func(bridge):
    if not bridge["ok"]:
        return
    # bridge.result.firebaseCustomToken → Firebase signInWithCustomToken에 한 번 쓰고 저장하지 않는다
    # 그 뒤 ID 토큰으로 sign_in
)
```

첫 인자에 기존 Firebase ID 토큰을 넣으면 uid를 보존합니다. **신규 발급은 자동
재시도하지 않습니다** — 응답 유실 뒤 재시도하면 다른 uid가 생길 수 있습니다.

이 흐름 전체를 `adapters/firebase_identity_adapter.gd`가 표준으로 구현합니다.
직접 Firebase 익명 가입으로 우회하지 않고, 기존 UID 이전이 실패하면 fail-closed합니다.
UID와 refresh token만 원자적으로 저장하고 Custom Token과 ID token은 메모리에만 둡니다.

```gdscript
const FirebaseIdentity := preload("res://addons/seorilabs_platform/adapters/firebase_identity_adapter.gd")

var identity := FirebaseIdentity.new()
add_child(identity)
identity.configure({
    "firebase_api_key": firebase_api_key,
    "platform_client": platform,
    "state_path": "user://firebase_auth.json",
})
var who: Dictionary = await identity.ensure_identity()
```

## 이벤트

```gdscript
platform.track("level_complete", {"level": 3, "is_new": true})
platform.flush_events()   # 백그라운드 진입, 종료 전
```

- 즉시 보내지 않고 모았다가 배치로 보냅니다
- 실패한 배치는 outbox에 남아 다시 시도합니다
- 던지지 않습니다. 계측이 게임을 멈추면 안 됩니다
- `pending_event_count()`로 남은 수를 봅니다

앱이 이미 canonical envelope(eventId, 발생 시각)를 갖고 있으면 `track_event(event)`로
그대로 보존합니다.

파라미터 정규화는 TypeScript SDK와 **같은 출력**을 냅니다 —
[`spec/conformance/param-normalization.json`](https://github.com/seorilabs/platform/blob/main/spec/conformance/param-normalization.json)이
정본입니다. boolean은 `1/0`, 객체·배열은 버리고, PII 키는 버립니다.

GA4를 대체하지 않고 병행합니다. GA4는 마케팅·잔존율, 플랫폼은 운영·CS·결제 근거입니다.
**이벤트명을 한쪽만 바꾸지 않습니다.**

## 결제 (IAP)

```gdscript
platform.verify_purchase(
    {"platform": "google_play", "product_id": "gecko_galaxy", "token": purchase_token},
    func(res: Dictionary) -> void:
        if not res["ok"]:
            _show_purchase_error(res["code"])
            return
        var result: Dictionary = res["result"]
        _apply_entitlements(result["entitlements"])
        var completion: Dictionary = result.get("completion", {})
        if String(completion.get("action", "none")) == "apps_in_toss_complete_product_grant":
            _ait_complete_product_grant(String(completion.get("orderId", "")))
)
```

| 마켓 | `token` |
|---|---|
| Google Play | `purchaseToken` |
| App Store | `transactionId` |
| AppsInToss | `orderId` |

`verify_purchase`, `list_entitlements`, `account_references`는 전송 계층의 일반
재시도를 모두 끕니다. 첫 응답이 정확히 `401 session_expired`일 때만 refresh를 한 번
요청하고 새 토큰으로 원 요청을 한 번 replay합니다. refresh 실패, 두 번째 401, 403,
5xx, timeout은 그대로 한 번 반환합니다.

익명 세션은 SDK가 서버에 가기 전에 `anonymous_not_allowed`로 막습니다.

구매 전 계정 참조:

```gdscript
platform.account_references(func(res):
    # res.result.googlePlayObfuscatedAccountId / appStoreAppAccountToken
    # 마켓 결제 화면에 넣어 다른 사용자의 구매 가로채기를 막는다
)
```

## Remote Config

```gdscript
platform.fetch_config({"app_version": "1.2.3", "platform": "android", "locale": "ko-KR"},
    func(res):
        var config: Dictionary = res["result"]
        if config.get("maintenance", {}).get("active", false):
            _show_maintenance()
)
platform.current_config()        # 마지막 값. 네트워크를 타지 않는다
platform.is_under_maintenance()
platform.is_sdk_blocked()
```

`fetch_config`는 **항상 `ok: true`**입니다. 실패하면 마지막 캐시, 그것도 없으면 열린
기본값을 돌려줍니다. 설정 조회 실패가 앱 시작을 막으면 서버 장애가 전체 중단으로
번집니다. `config_changed` 시그널로 갱신을 받을 수 있습니다.

## 광고 — reward claim

저수준 API는 `get_ads_policy`, `create_reward_claim`, `get_reward_claim`,
`confirm_reward_claim`, `ack_reward_claim`입니다. 게임은 이걸 직접 쓰지 않고
`adapters/rewarded_claim_adapter.gd`를 씁니다. Custom Token 교환과 claim 상태 전이를
다시 구현하지 않고, 네이티브 AdMob 표시 코드에는 `custom_data`와 `user_id`만 넘깁니다.

```gdscript
const RewardedClaims := preload("res://addons/seorilabs_platform/adapters/rewarded_claim_adapter.gd")

var rewards := RewardedClaims.new()
add_child(rewards)
rewards.configure({
    "platform_client": platform,
    "identity_adapter": identity,
    "client_platform": "android",
})

var policy: Dictionary = await rewards.policy()
if not policy.get("allowed", false):
    return
var created: Dictionary = await rewards.create_admob_claim({
    "request_id": local_claim_id,
    "placement": "hint_reward",
    "reward_key": "hint",
    "reward_amount": 3,
})
var ssv := rewards.ssv_options(local_claim_id)
# 네이티브 SDK의 ServerSideVerificationOptions에 ssv 값을 설정한다

# recover_admob_claim이 server_verified이면 로컬 exactly-once 보상을 정산하고,
# 정산이 끝난 뒤에만 acknowledge한다
await rewards.acknowledge(local_claim_id)

# 광고 미노출·미보상 종료, 또는 recover가 final failed로 끝난 경우에만
rewards.discard_unsettled_claim(local_claim_id)
```

정책 조회 실패를 광고 허용으로 바꾸지 않습니다. pending claim 참조와 ack 재시도는
로컬에 보존합니다. 이미 로컬 정산 후 ack 대기열에 든 claim은 폐기하지 않습니다.
광고 unit, placement, reward 범위는 앱 레지스트리가 원장입니다.

## Presence (opt-in)

`presence_enabled: true`이고 레지스트리에 `features.presence`가 켜진 앱만 heartbeat를
보냅니다. 제품 요청과 별도 `HTTPRequest`를 쓰고, edge timeout 2초·token timeout 5초
안에서 끝나며 실패를 인증·결제 흐름에 전달하지 않습니다. Godot focus-in은 자동
감지하고, host가 별도 foreground 이벤트를 주면 `resume_presence()`를 부릅니다.

## 제약

- HTTP 요청은 직렬로 흐릅니다. Godot `HTTPRequest`가 한 번에 하나만 처리합니다. 플랫폼 호출은 빈도가 낮아 충분합니다
- `Retry-After`는 초 단위 숫자만 읽습니다. Godot에 HTTP-date 파서가 없습니다
- 세션 만료 기준은 monotonic tick이 아니라 `expiresAt`(epoch ms)입니다. 기기 sleep 중 멈추는 tick은 쓰지 않습니다

## 검증

```bash
sha256sum -c seorilabs-platform-gdscript-0.6.7.tar.gz.sha256   # 가져올 때
godot --headless --script addons/seorilabs_platform/tools/conformance_probe.gd
godot --headless --script addons/seorilabs_platform/tools/smoke_probe.gd
```

exit code만 보면 안 됩니다. Godot은 `SCRIPT ERROR`가 나도 실행을 계속하므로 로그에서
`SCRIPT ERROR`와 `ERROR:`를 함께 찾습니다.

레퍼런스 배선은
[examples/reference-godot](https://github.com/seorilabs/platform/blob/main/examples/reference-godot/README.md)에 있습니다.
