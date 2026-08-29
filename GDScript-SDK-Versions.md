# GDScript SDK 버전 이력

GDScript SDK는 package registry가 아니라 GitHub Release tarball로 배포됩니다.
`0.6.6`부터는 통합 릴리스 `vX.Y.Z`의 `seorilabs-platform-gdscript-X.Y.Z.tar.gz`와
`.sha256`이 정식 배포본이고, 그 이전 버전은 아래 commit의 `sdk-gdscript/` snapshot입니다.
`VERSION`만 같고 checksum이 다르면 동일 배포본으로 보지 않습니다.

| 버전 | 날짜 | 핵심 변경 | 원본 snapshot |
|---:|---|---|---|
| **`0.6.7`** | 2026-08-28 | **현재 권장.** `SOURCE`를 불변 Release asset URL로 고정, contract-additive (admin·content 계약 추가). tarball sha256 `88214135…6008` | [`33a3314`](https://github.com/seorilabs/platform/tree/33a33143b1e99bdfbab073c657a4b69ca80aa3a3/sdk-gdscript) · [release](https://github.com/seorilabs/platform/releases/tag/v0.6.7) |
| `0.6.6` | 2026-08-28 | 계약 변경 없는 implementation-only 패치. 철회된 0.6.5를 대체 | [`97f046c`](https://github.com/seorilabs/platform/tree/97f046ce2d9df5d72bc7a49fc81bb7c366ebaa17/sdk-gdscript) · [release](https://github.com/seorilabs/platform/releases/tag/v0.6.6) |
| ~~`0.6.5`~~ | 2026-08-26 | **철회.** Release 자산이 발행되지 않았다. 사용 금지 | [`c23e771`](https://github.com/seorilabs/platform/tree/c23e7717286bd34c2a89eba2f3f445f3989be6f2/sdk-gdscript) |
| `0.6.4` | 2026-08-26 | epoch 기반 만료, single-flight refresh, IAP 401 1회 replay | [`2a501d4`](https://github.com/seorilabs/platform/tree/2a501d489d9b9502655a16870be103a8f9bf185c/sdk-gdscript) |
| `0.6.3` | 2026-08-17 | canonical event ID 보존과 분석 이벤트 계약 보강 | [`24a026a`](https://github.com/seorilabs/platform/tree/24a026a2243fa8496881adf88c95b08dcbd3000b/sdk-gdscript) |
| `0.6.2` | 2026-08-16 | 종결 claim 정리, ack 대기 보호, ID token 메모리 전용 | [`f0ae65f`](https://github.com/seorilabs/platform/tree/f0ae65f6f182f16672ea1a82081c1f34ac8f3539/sdk-gdscript) |
| `0.6.1` | 2026-08-14 | rewarded adapter 필수 계약 fail-closed | [`52a8d7d`](https://github.com/seorilabs/platform/tree/52a8d7d672868bd9977c4751d6c858a186cec2f5/sdk-gdscript) |
| `0.6.0` | 2026-08-14 | Firebase identity와 rewarded claim 표준 adapter, SOURCE 계약 | [`49400f7`](https://github.com/seorilabs/platform/tree/49400f76db7cdc75dc18ad477399daeeda8fc896/sdk-gdscript) |
| `0.5.2` | 2026-08-13 | AppsInToss 세션 발급을 분리된 auth host로 라우팅 | [`4401a13`](https://github.com/seorilabs/platform/tree/4401a136ee2d0eb2f4ec4a29aa57fcee19239a3a/sdk-gdscript) |
| `0.5.1` | 2026-08-11 | Firebase Custom Token bridge와 App Check header 경계 | [`c765548`](https://github.com/seorilabs/platform/tree/c7655480fa2704305a5b7ede313a83594cc351d7/sdk-gdscript) |
| `0.5.0` | 2026-08-10 | event context와 canonical Platform Events 계약 | [`82b0533`](https://github.com/seorilabs/platform/tree/82b0533224aaa1695fff1685563d5c81528b51fe/sdk-gdscript) |
| `0.4.0` | 2026-08-09 | 광고 policy/reward claim과 app-scoped IAP | [`667ffc0`](https://github.com/seorilabs/platform/tree/667ffc0023c4279f9e925bb7f9d1160f79201d71/sdk-gdscript) |
| `0.3.0` | 2026-08-02 | session 응답 support code | [`3147994`](https://github.com/seorilabs/platform/tree/31479942a8c8e4f1486dc7294f369f6f788ed739/sdk-gdscript) |
| `0.2.1` | 2026-08-02 | 본문 없는 POST에 `{}`를 보내 411 방지 | [`0305785`](https://github.com/seorilabs/platform/tree/0305785529190026db72863373357c9ef6ce61e6/sdk-gdscript) |
| `0.2.0` | 2026-08-01 | 역할별 host, 익명 판정 분리, account reference 계약 수정 | [`2104c1d`](https://github.com/seorilabs/platform/tree/2104c1da27458aed5671d16890dcfe588891c725/sdk-gdscript) |
| `0.1.0` | 2026-07-31 | 최초 addon, TS conformance, checksum vendoring | [`b85ab19`](https://github.com/seorilabs/platform/tree/b85ab1924e076ff93229da734f22d3751a91bb0d/sdk-gdscript) |

## 업그레이드

중간 버전 파일을 수동으로 겹쳐 쓰지 말고 최신 Release tarball로 addon 디렉토리를
통째로 바꿉니다. 변경 후 `SOURCE`, `VERSION`, `CHECKSUM`과 소비 앱의 adapter 호출부를
함께 검토합니다.

`0.6.4` 이전 앱은 IAP session 만료 복구 동작이 다르므로 결제 회귀 테스트를 반드시
다시 수행합니다. Presence(`0.6.5`에서 도입, `0.6.6`부터 정식 배포)는 기본 비활성이며
registry/canary 승인 전에는 활성화하지 않습니다. `0.6.5`를 vendoring한 앱이 있으면
`0.6.7`로 교체합니다.
