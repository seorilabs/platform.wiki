# Platform SDK Wiki

Seorilabs 앱과 게임이 공통 Platform API를 연결할 때 사용하는 SDK 문서입니다.
Wiki는 통합 가이드이고, API 계약과 구현의 정본은 Platform 저장소의
`spec/`, `packages/sdk-ts/`, `sdk-gdscript/`입니다.

## 현재 권장 버전

| 런타임 | 권장 버전 | 배포 방식 | 문서 |
|---|---:|---|---|
| TypeScript / React Native / Web | `0.4.0` | private GitHub Packages | [TypeScript SDK](TypeScript-SDK) · [0.4.0](TypeScript-SDK-0.4.0) |
| Godot / GDScript | `0.6.5` | source vendoring + checksum | [GDScript SDK](GDScript-SDK) · [버전 이력](GDScript-SDK-Versions) |

확인 기준일은 2026-08-27입니다. 새 버전을 배포할 때는
[SDK 버전 정책](SDK-Version-Policy)의 문서 갱신 게이트도 함께 통과해야 합니다.

## TypeScript 공개 버전

- [0.4.0](TypeScript-SDK-0.4.0) — 현재 권장. 선택적 fail-open Presence 추가
- [0.3.0](TypeScript-SDK-0.3.0) — Ads, Content, Firebase Custom Token bridge
- [0.1.0](TypeScript-SDK-0.1.0) — 인증, 이벤트, IAP, Remote Config 기반

`0.2.x`는 공개 tag/package가 없습니다. 존재하지 않는 버전을 설치 대상으로
문서화하지 않습니다.

## 안전한 도입 순서

1. 정확한 SDK 버전을 고정 설치하거나 vendoring합니다.
2. 앱 구성과 CI에서 SDK 인증·빌드·회귀 검증을 통과시킵니다.
3. 신규 기능 스위치는 기본값을 끈 상태로 병합합니다.
4. Platform app registry와 서버 준비 상태를 확인합니다.
5. 단일 canary에서 관찰한 뒤 앱별로 확대합니다.

Presence는 특히 `presenceEnabled: false` 또는 `presence_enabled: false`로 먼저
통합합니다. SDK 탑재와 동접 수집 활성화는 서로 다른 gate입니다.

## 공통 보안 규칙

- GitHub Packages token, Firebase token, 마켓 증명값을 저장소나 앱 번들에 넣지 않습니다.
- 오류 분기는 사람이 읽는 `message`가 아니라 안정적인 `code`를 사용합니다.
- 이벤트와 Presence 실패가 제품 흐름, 인증, 결제를 막지 않게 유지합니다.
- 익명·세션·광고 식별자를 분석 목적의 원시 사용자 ID로 재사용하지 않습니다.

## 바로가기

- [SDK 버전 정책](SDK-Version-Policy)
- [TypeScript SDK](TypeScript-SDK)
- [GDScript SDK](GDScript-SDK)
- [Platform 저장소](https://github.com/seorilabs/platform)
- [OpenAPI 계약](https://github.com/seorilabs/platform/blob/main/spec/openapi.yaml)

