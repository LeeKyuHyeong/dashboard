# itsm 을 감시·compose 에서 빼고 mystar 를 감시에 추가 (이직 준비 모드)

- 날짜: 2026-12-08 · 유형: 수정(설정) · 우선순위: P2
- 판정: **조건부** — 설정 변경분은 컴파일·테스트 회귀에 영향 없음(아래). 기존 실패 1건(SpaFallbackTest, O-013)이 변경 전 코드에서도 같은 환경에서 실패. 서버 반영은 🙋
- 배경: career 이직 준비 모드를 dashboard·quiz·**account·mystar** 로 바꿈(itsm 은 이력서 제외 중이라 서버에서 내림 — career decisions 2026-12-08). 그대로 두면 ① compose 의 `itsm_backend`(external) 네트워크가 없어 dashboard 가 기동하지 못하고(추정 — 직접 본 적 없음) ② expected 의 itsm 5개가 MISSING, mystar 2개가 unexpected 로 잡힌다.

## 변경

| 파일 | 내용 |
|---|---|
| `docker-compose.yml` | dashboard 서비스의 `itsm_backend` 네트워크와 최상위 `itsm_backend: external: true` 삭제. HTTP 폴링 제거(2026-09-05) 뒤로 이 네트워크로 통신하는 코드는 없다(`grep -rn itsm backend/src/main/java` 0건) |
| `backend/src/main/resources/application.yml` | `monitoring.expected` 11 → 8개: itsm-api·batch·frontend·db·fail2ban 제외, mystar-api·mystar-db 추가. services(화면 카드)는 그대로(Song Quiz·Account) |
| `CLAUDE.md` | 위 두 가지에 맞춰 개요·설정 사본 갱신 |

inventory(expected/unexpected 판정)는 공개 화면이 아니라 로그·전이 알림(`TransitionService`)에서만 쓴다 — 화면 카드에는 영향 없음(코드 grep 확인).

## 검증

| 항목 | 실행 | 결과 | 상태 |
|---|---|---|---|
| 백엔드 전체 테스트 | `backend/` `./gradlew test`(로컬 Java 21 런타임) | 38 tests, **1 failed** — `SpaFallbackTest.깊은_경로와_루트도_index_html_이다`(`GET /` 본문이 빈 문자열) | ❌(기존) |
| 실패가 이번 변경 때문인가 | `git stash` 로 변경 전 코드에서 같은 테스트만 실행 | 변경 전에도 같은 1건 실패 → 이번 변경과 무관. O-013 등록 | ✅ |
| compose 문법·서버 반영 | 서버 `/root/dashboard/docker-compose.yml` 에서 `itsm_backend` 3줄 삭제(백업 `/root/backup/dashboard-compose-261208.yml`) → `docker compose config -q` | `diff` = 48행·91~92행 삭제뿐, COMPOSE_OK(경고는 `version` obsolete 하나) | ✅ |
| itsm 없이 기동 | `cd /root/dashboard && docker compose up -d`(수정 전 이미지) | `dashboard_dashboard-net` Created · db Healthy · app `(healthy)`, `Started DashboardApplication in 19.968 seconds` — itsm 네트워크 없이 뜸. 구 이미지라 로그 `판정 대상 11개` · 기준선 `이상 5건, unexpected 2건`(itsm 5 MISSING · mystar 2) = 예상대로 | ✅ |
| 공개 도메인 | nginx 를 안내 페이지 → `dashboard.conf` 로 되돌림, `nginx -t` ok | `https://kyuhyeong.com/` 200 · `/api/monitoring/health/self` = `{"lastCheckAgeSec":32,"ok":true}` | ✅ |
| 새 이미지 배포 | CI(`Deploy to VPS`) enable 후 이 기록 갱신 커밋의 push 로 배포 — application.yml 은 이미지에 들어간다 | 배포 후 확인 | 🙋 |
| 운영 확인 | 기동 로그 `expected=8`, `/api/monitoring/health/self` 200, 화면 카드 Song Quiz·Account UP | 🙋 |
