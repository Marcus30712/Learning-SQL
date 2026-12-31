# TEST_REPORT — Learning-SQL

> Claude → ChatGPT 개발환경 이전을 위한 인계 문서입니다. 작성일 2026-12-31.
> 조사 기준 커밋: `11ac29565fbd7ca5a4c242f11d79f8fde228c681` (`main`, 2026-12-21T12:48:28Z). 이 커밋의 파일과 GitHub 기록, 그리고 이날 실제로 실행한 결과만 적었습니다.
> 확인하지 못한 것은 **미확인**, 실행하지 않은 것은 **NOT RUN**으로 적었습니다.

- **PASS**: 실제 실행 후 통과 · **FAIL**: 실제 실행 후 실패 · **BLOCKED**: 환경이나 의존성 문제로 실행 불가 · **NOT RUN**: 아직 실행하지 않음
- 아래 「이번 실행」 표는 모두 **2026-12-31에 실제로 실행한 결과**입니다. 저장소 문서(LOG.md 등)에 적힌 과거의 테스트 기록은 「문서상 기록」 절에 따로 두었습니다.

## 실행 환경

Ubuntu 24.04.5 (리눅스 클라우드 작업 공간, CPU 2코어 · 메모리 7GB) · Node v22.24.0 · Python 3.13.18 · npm 10.9.9 · Playwright 1.63.0 + Chromium(Chrome for Testing 159) · WebKit 없음 · 실제 휴대폰 없음

대상: 커밋 `11ac29565fbd7ca5a4c242f11d79f8fde228c681` (조사용 사본, 수정 없음)

## 이번 실행

| 종류 | 테스트 | 실행 명령 | 결과 | 내용 |
|---|---|---|---|---|
| 설치 | 의존성 설치 | `npm ci` | **PASS** |  |
| 단위 | 규칙 단위 테스트 | `npm test` | **PASS** | tests 776 · pass 776 · fail 0 |
| 내용 | 레슨 85개 전체 검증(컴퓨터가 한가할 때) | `node tests/content.js --full 17` | **PASS** | 「장 17개, 레슨 85, 문제 1113, 심화 36레슨·451문제, 문제점 0 · SQL 32,520번 실행」. 한가한 상태에서 6번 돌려 6번 모두 문제점 0 |
| 내용 | 레슨 85개 전체 검증(컴퓨터가 바쁠 때) | `node tests/content.js --full 17` | **FAIL** | 다른 무거운 작업과 함께 돌리면 「문제점 1」로 끝남(일부러 부하를 준 5번 모두, 그리고 올리기 직전의 한 번). 오류 메시지: `[swap-extra] 11-1 items[11] build 11-1-b2: 카드 6번 "ON i.item_id = oi.item_id"을 헷갈림 카드 "JOIN order_items oi"로 바꿔도 실행이 시간 초과(1500ms)`. 원인: 그 조합이 ON 없는 세 표의 곱(약 6,160만 행)을 세는 쿼리가 되어 이 컴퓨터에서 1.1~1.7초가 걸림 — 점검기의 제한 1.5초에 걸쳐 있음. 해결하지 않음(이관: 내용 변경이라 소유자 승인 필요) |
| 내용 | 분석 보고서 5편 | `node tests/reports.js` | **PASS** | 「보고서 5편, 절 15개, 문제점 0」 |
| 내용 | 가게 의뢰 15개 | `node tests/stall_requests.js` | **PASS** | 「의뢰 15/15 통과」 |
| 문서 | README가 데이터와 맞는지 | `python3 tools/readme_gen.py --check` | **PASS** | 「최신 상태, 어긋남 0」 |
| 단위 | README 생성기(pytest) | `python3 -m pytest tests/py -q` | **PASS** | 37 passed |
| 빌드 | 배포 파일 만들기 | `python3 build.py` | **PASS** |  |
| 빌드 | 배포 파일 검사(크기·CSP·오프라인·라이선스 고지) | `python3 tests/build_test.py` | **PASS** | 38 passed, 0 failed |
| 브라우저 | 브라우저 안 sql.js 작업자 | `python3 tests/engine_browser.py` | **PASS** | OK 5/5 |
| 브라우저 | 화면 순회(XSS·CSP·바깥 요청 포함) | `python3 tests/flow.py` | **PASS** | 71 passed, 0 failed, 0 skipped (852초 — 다른 테스트와 함께 돌려 느림) |
| 의존성 | 취약점 점검 | `npm audit` | **PASS** | 0건 |
| 브라우저 | 글자 대비 | `python3 tests/contrast.py --theme dark --strict --skip-art-text` | **NOT RUN** | 시간 제약 |
| 시뮬레이션 | 엽전 경제·가게 자동 플레이 | `node tests/sim/economy.js / node tests/sim/stall.js` | **NOT RUN** |  |
| 데이터 | 장터 데이터 재현(다시 만들어 같은지) | `node tools/gen_market.js` | **NOT RUN** | 추적 파일을 다시 쓰는 명령이라 실행하지 않음. 단위 테스트(`market.test.js`)가 데이터 무늬를 확인 |
| 브라우저 | WebKit(사파리 엔진) 확인 | - | **BLOCKED** | 이 환경에 Playwright WebKit이 설치돼 있지 않음. 설치 뒤 `*_wk.py`/`wk.py` 실행 |
| 기기 | 실제 휴대폰(아이폰·안드로이드) 확인 | - | **NOT RUN** | 이 환경에 실제 기기가 없음. 소유자가 직접 확인 |

합계: PASS 12 · FAIL 1 · NOT RUN 4 · BLOCKED 1

## 실패와 오류

- 레슨 85개 전체 검증(컴퓨터가 바쁠 때): 다른 무거운 작업과 함께 돌리면 「문제점 1」로 끝남(일부러 부하를 준 5번 모두, 그리고 올리기 직전의 한 번). 오류 메시지: `[swap-extra] 11-1 items[11] build 11-1-b2: 카드 6번 "ON i.item_id = oi.item_id"을 헷갈림 카드 "JOIN order_items oi"로 바꿔도 실행이 시간 초과(1500ms)`. 원인: 그 조합이 ON 없는 세 표의 곱(약 6,160만 행)을 세는 쿼리가 되어 이 컴퓨터에서 1.1~1.7초가 걸림 — 점검기의 제한 1.5초에 걸쳐 있음. 해결하지 않음(이관: 내용 변경이라 소유자 승인 필요)

## 실행하지 못한 것과 후속 실행 방법

- 글자 대비 (NOT RUN): 시간 제약 → `python3 tests/contrast.py --theme dark --strict --skip-art-text`
- 엽전 경제·가게 자동 플레이 (NOT RUN):  → `node tests/sim/economy.js / node tests/sim/stall.js`
- 장터 데이터 재현(다시 만들어 같은지) (NOT RUN): 추적 파일을 다시 쓰는 명령이라 실행하지 않음. 단위 테스트(`market.test.js`)가 데이터 무늬를 확인 → `node tools/gen_market.js`
- WebKit(사파리 엔진) 확인 (BLOCKED): 이 환경에 Playwright WebKit이 설치돼 있지 않음. 설치 뒤 `*_wk.py`/`wk.py` 실행
- 실제 휴대폰(아이폰·안드로이드) 확인 (NOT RUN): 이 환경에 실제 기기가 없음. 소유자가 직접 확인

## CI(GitHub Actions) 최종 결과

| 작업 | 브랜치 | 계기 | 결과 | 커밋 | 시각(UTC) |
|---|---|---|---|---|---|
| pages build and deployment | gh-pages | dynamic | success | ca9777d | 2026-11-30T05:07:44Z |
| pages build and deployment | gh-pages | dynamic | success | 3962fd8 | 2026-11-29T21:41:13Z |
| pages build and deployment | gh-pages | dynamic | success | 4e27db9 | 2026-11-18T08:16:54Z |

**이 저장소에는 CI가 없습니다.** Actions 기록은 Pages 배포뿐입니다.

## 문서상 기록 (이번에 다시 확인하지 않은 과거 기록)

- LOG.md의 판마다 「검증」 절이 있습니다.
- `docs/device-checklist.md`: 실제 아이폰 확인 목록(확인하지 않았다고 LOG에 적힘).
