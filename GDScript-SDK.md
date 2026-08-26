# GDScript SDK

Godot 앱용 source-vendored addon입니다. 현재 권장 버전은 `0.6.5`입니다.

- source: [`sdk-gdscript`](https://github.com/seorilabs/platform/tree/main/sdk-gdscript)
- version: `sdk-gdscript/VERSION`
- integrity: `sdk-gdscript/CHECKSUM`
- 전체 이력: [GDScript SDK 버전 이력](GDScript-SDK-Versions)

## 가져오기

소비 앱 저장소에서 Platform checkout을 기준으로 실행합니다.

```bash
<platform>/scripts/vendor_sdk_gdscript.sh \
  --target "$PWD/game/addons/seorilabs_platform"
```

`SOURCE`, `VERSION`, `CHECKSUM`을 addon과 같은 커밋에 넣습니다. SDK 파일을 직접
복사하거나 일부만 수정해 vendoring drift를 만들지 않습니다.

```bash
scripts/sdk_gdscript_checksum.sh --check
```

## 최소 구성

```gdscript
var platform := SeoriPlatformClient.new()
platform.configure({
    "base_url": PLATFORM_API_URL,
    "auth_base_url": PLATFORM_AUTH_URL,
    "ingest_base_url": PLATFORM_INGEST_URL,
    "iap_base_url": PLATFORM_IAP_URL,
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
add_child(platform)
```

`configure()`를 `add_child()` 전에 호출해도 되며, Presence는 명시적으로 켠 앱만
시작합니다. Godot의 focus-in은 자동 감지하고 host가 별도 foreground 이벤트를
가진 경우 `platform.resume_presence()`를 호출할 수 있습니다.

## 공개 기능

- 인증과 session refresh
- 이벤트 batch와 context
- IAP verify, entitlement, account reference
- Remote Config
- 광고 정책과 reward claim
- Firebase identity, AdMob rewarded claim 표준 adapter
- opt-in fail-open Presence

콜백 응답은 `ok`, `result`, `code`, `message`, `local`, `http_status` envelope를
사용합니다. 분기는 `code`로만 합니다.

## Presence 안전 규칙

`presence_enabled: false`로 먼저 vendoring과 회귀 검증을 끝냅니다. 앱 registry와
canary가 승인된 뒤에만 `true`로 바꿉니다. Presence는 제품 요청과 별도
`HTTPRequest`를 사용하고 Edge timeout은 2초, token timeout은 5초이며 실패를
인증·결제 흐름에 전달하지 않습니다.

## 검증

```bash
scripts/sdk_gdscript_checksum.sh --check
scripts/check_sdk_gdscript.sh
```

exit code뿐 아니라 `SCRIPT ERROR`와 `ERROR:` 로그도 확인합니다.
