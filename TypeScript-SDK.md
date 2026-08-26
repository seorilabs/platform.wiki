# TypeScript SDK

React Native, Web, TypeScript 앱용 private package입니다. 현재 권장 버전은
`@seorilabs/platform-sdk@0.4.0`입니다.

## 설치

소비 저장소의 `.npmrc`에는 registry만 둡니다.

```ini
@seorilabs:registry=https://npm.pkg.github.com
```

```bash
pnpm add @seorilabs/platform-sdk@0.4.0
```

로컬과 CI에는 `read:packages` 권한이 있는 인증이 필요합니다. `NODE_AUTH_TOKEN` 값은
파일, 로그, 앱 번들에 넣지 않습니다.

## 최소 구성

```ts
import { createPlatform } from "@seorilabs/platform-sdk";

export const platform = createPlatform({
  baseUrl: PLATFORM_API_URL,
  ingestBaseUrl: PLATFORM_INGEST_URL,
  iapBaseUrl: PLATFORM_IAP_URL,
  adsBaseUrl: PLATFORM_ADS_URL,
  appId: "my-app",
  eventContext: {
    platform: "android",
    appVersion: "1.0.0",
    locale: "ko-KR",
  },
  presenceEnabled: false,
});

platform.start();
```

역할별 URL을 생략하면 `baseUrl`로 fallback합니다. URL은 Secret이 아니지만 환경별
값을 한 composition root에서 주입해 staging/production 혼선을 막습니다.

## 공개 모듈

| 모듈 | 용도 | 실패 원칙 |
|---|---|---|
| `session` | Firebase, AppsInToss, anonymous 세션 | 인증 오류를 호출자에게 반환 |
| `events` | 저빈도 운영 이벤트 batch | 제품 흐름에 throw하지 않음 |
| `iap` | 구매 검증, entitlement, account reference | 일반 오류 자동 재시도 안 함 |
| `config` | 기능 플래그, 점검, SDK 상태 | 마지막 cache 또는 열린 기본값 |
| `ads` | 광고 정책과 reward claim | 정책 조회 실패 시 광고 중단 |
| `identity` | Firebase Custom Token bridge | 앱별 Firebase 경계 유지 |
| `content` | 인증된 private content | 서버 계약 오류를 호출자에게 반환 |
| `presence` | 최근 활성 heartbeat | opt-in, fail-open, 저장·재전송 없음 |

## React Native 수명주기

```ts
import { AppState } from "react-native";

platform.start();

const subscription = AppState.addEventListener("change", (state) => {
  if (state === "active") {
    platform.start();
    platform.presence.resume();
    return;
  }

  platform.presence.stop();
  void platform.events.flush();
});

// 앱 composition root 정리 시
subscription.remove();
await platform.shutdown();
```

Web에서는 SDK가 `document.visibilityState` 변화를 감지합니다. 앱 런타임의 별도
lifecycle 이벤트가 있으면 foreground에서 `resume()`, 종료에서 `shutdown()`을
명시적으로 연결합니다.

## Presence 도입 규칙

Phase A에서는 `presenceEnabled: false`로 SDK를 탑재하고 기존 기능 회귀만 확인합니다.
Platform registry에서 해당 앱의 `features.presence=true`가 준비되고 단일 canary가
승인된 뒤에 앱 설정을 `true`로 바꿉니다.

RPI나 네트워크가 내려가도 heartbeat는 별도 timeout과 backoff 안에서 종료되며 앱 시작,
로그인, 결제, 콘텐츠를 기다리게 해서는 안 됩니다.

## 버전 문서

- [0.4.0](TypeScript-SDK-0.4.0)
- [0.3.0](TypeScript-SDK-0.3.0)
- [0.1.0](TypeScript-SDK-0.1.0)
