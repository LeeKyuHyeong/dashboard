# itsm 을 감시·compose 에서 빼고 mystar 를 감시에 추가 (이직 준비 모드)

- 날짜: 2026-12-08 · 유형: 수정(설정) · 우선순위: P2
- 판정: **수용 가능** — 서버 반영·새 이미지 배포·운영 확인 ✅, 기존 테스트 실패 1건(O-013)은 원인 확정 후 테스트 수정으로 닫음(39 passed)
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
| 새 이미지 배포 | CI(`Deploy to VPS`) enable 후 `b51f0da` push → 1차 ❌(서버에서 직접 고친 compose 때문에 배포 스크립트의 `git pull --ff-only` 중단 — 서버 `git checkout -- docker-compose.yml && git pull --ff-only` 로 해소) → `gh run rerun` ✅(run 48067541351) | ✅ |
| 운영 확인 | 서버 로그(22:17, 새 이미지) `판정 대상 8개, 의도적 제외 2개, 화면 카드 2개` · 기준선 `현재 이상 0건, unexpected 0건` · SSE 카드 Song Quiz UP·Account UP · 브라우저로 `https://kyuhyeong.com/`·`/projects/account` 직접 열람 정상 | ✅ |
| O-013 처리 | `andDo(print())` 로 `GET /` 결과 확인: Handler `ParameterizableViewController`(welcome page) · Body 빈 값 · `Forwarded URL = index.html` → MockMvc 가 forward 를 실행하지 않는 것이 원인. 루트 검증을 `루트는_index_html_로_forward_한다`(forwardedUrl)로 분리 — 운영 `/` 는 실제 컨테이너가 forward 를 실행해 200. 이후 `./gradlew test` | **39 passed, 0 failed** | ✅ |
