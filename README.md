# monitor-test-targets

site-pulse-monitor 의 점검 단계 (8 step) 트리거 검증용 정적 페이지 모음.

## 페이지

| 파일 | URL 패턴 | 트리거 에러 코드 | 점검 step |
|---|---|---|---|
| `index.html` | `/` | (없음 — 안내 페이지) | - |
| `js-error.html` | `/js-error.html` | `JAVASCRIPT_ERROR` | BROWSER_RENDER (Quality) |
| `blank.html` | `/blank.html` | `BLANK_SCREEN_DETECTED` | BROWSER_RENDER (Quality) |
| `content-invalid.html` | `/content-invalid.html` | `BODY_INVALID` | CONTENT (Quality) |

## GitHub Pages 활성화 가이드

1. GitHub 에 새 repo 만들기 (예: `monitor-test-targets`, public)
2. 본 폴더의 4개 파일 (`index.html` / `js-error.html` / `blank.html` / `content-invalid.html`) 을 repo root 에 push
3. repo `Settings → Pages → Source: Deploy from a branch → Branch: main / (root)`
4. 1~2 분 후 활성화. URL: `https://<your-id>.github.io/monitor-test-targets/`
5. monitor 의 사이트 등록에 아래 URL 추가:
   - `https://<your-id>.github.io/monitor-test-targets/js-error.html`
   - `https://<your-id>.github.io/monitor-test-targets/blank.html`
   - `https://<your-id>.github.io/monitor-test-targets/content-invalid.html`
6. env=DEV 로 등록 + 본인 텔레그램만 받는 정책 분리 권장 (운영 chat 노이즈 방지)

## 외부 공개 사이트 (별도 repo 불필요)

나머지 5 step 은 외부 공개 사이트로 검증 가능:

| step | 계층 | URL | 에러 코드 |
|---|---|---|---|
| DNS | Availability | `https://nonexistent-test-12345.invalid` | `DNS_RESOLVE_FAILED` |
| TCP | Availability | `http://example.com:9999` | `TCP_CONNECTION_REFUSED` |
| TLS | Connectivity | `https://expired.badssl.com` | `CERT_EXPIRED` |
| TLS | Connectivity | `https://wrong.host.badssl.com` | `CERT_HOSTNAME_MISMATCH` |
| TLS | Connectivity | `https://self-signed.badssl.com` | `CERT_UNTRUSTED` + v2.42 self-signed 진단 |
| TLS | Connectivity | `https://incomplete-chain.badssl.com` | `CERT_CHAIN_INCOMPLETE` + v2.42 fullchain 진단 |
| HTTP | Service | `https://httpbin.org/status/500` | `HTTP_5XX` |
| REDIRECT | Service | `https://httpbin.org/redirect/15` | `TOO_MANY_REDIRECTS` |
| RESPONSE_TIME | Quality | `https://httpbin.org/delay/10` | `RESPONSE_TIME_CRITICAL` |

## v2.46 신규 기능 검증 시나리오

| # | 검증 대상 | 방법 |
|---|---|---|
| 1 | **PENDING incident 이력** (옵션 A) | 5xx 사이트 1~2 cycle fail → `/incidents` 토글 "포함" 시 PENDING 보임 |
| 2 | **CONSECUTIVE 3회 promote** | 5xx 사이트 3 cycle 연속 fail → 🚨 [장애] 알림 1번 |
| 3 | **⏰ [미해결] 15분 주기** (v2.46c) | fail 상태 15분 유지 → 텔레그램 알림 |
| 4 | **대칭 복구 룰** (v2.46d) | fail 사이트의 URL 을 정상으로 변경 → 3 cycle 후 [복구] 1번 |
| 5 | **JS 에러 본문 + 스크린샷** | `js-error.html` 등록 → 알림 + 사진 첨부 |
| 6 | **장애 계층 메시지** (v2.46e) | 알림 양식에 `장애 계층: Availability (DNS)` 4계층 + 8 step 표시 |
| 7 | **시도 이력 cap=3** (v2.46b) | reopen 흐름에서도 메시지 길이 정상 (수십 줄 폭주 X) |

## 주의

본 페이지들은 의도적으로 비정상 동작을 트리거합니다. 운영 모니터링 대상이 아닙니다.

GitHub Pages 의 무료 플랜은 monthly traffic 100GB / build 10 회 제한 — 1분 cycle monitor 가 24시간 점검해도 영향 미미.
