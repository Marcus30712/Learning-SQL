# HANDOVER_TO_CHATGPT — Learning-SQL

> Claude → ChatGPT 개발환경 이전을 위한 인계 문서입니다. 작성일 2026-12-31.
> 조사 기준 커밋: `11ac29565fbd7ca5a4c242f11d79f8fde228c681` (`main`, 2026-12-21T12:48:28Z). 이 커밋의 파일과 GitHub 기록, 그리고 이날 실제로 실행한 결과만 적었습니다.
> 확인하지 못한 것은 **미확인**, 실행하지 않은 것은 **NOT RUN**으로 적었습니다.

## 30초 요약

- **무엇**: 두억이와 SQL! (Learning-SQL) — 휴대폰 브라우저에서 카드 조립으로 SQL을 배우는 무료 학습 웹앱
- **어디**: https://github.com/Marcus30712/Learning-SQL · https://marcus30712.github.io/Learning-SQL/
- **지금**: v0.5.1 (앱 2026-11-30 배포, 그 뒤 문서만 변경). 열린 PR·이슈 없음. 기준 커밋 `11ac295`.
- **상태**: READY — 이전 및 후속 개발 준비 완료
- **가장 급한 것**: 배포 절차 문서화(소유자에게 확인)

## 먼저 읽을 것 (이 순서로)

1. 이 문서
2. `README.md`
3. `docs/develop.md`
4. `docs/lesson-writing-guide.md`
5. `docs/curriculum.md`
6. `data/schema.js`와 `data/market.sql`의 앞 5줄(표 구조)
7. `docs/device-checklist.md`

## 일을 시작하는 순서

1. `docs/develop.md`와 `docs/lesson-writing-guide.md`를 읽는다
2. `npm install` 뒤 `npm test`, `node tests/content.js --full 17`
3. 문제를 고치면 `data/` 표만 고치고 `python3 tools/readme_gen.py`
4. `data/market.sql`의 생성 규칙은 바꾸지 않는다

## 꼭 지킬 것

- README와 `docs/curriculum.md`·`play.md`·`develop.md`를 손으로 고치지 않는다
- 실행해 보지 않은 쿼리를 문제나 정답으로 넣지 않는다
- 장터 데이터 생성 규칙을 바꾸지 않는다(모든 문제의 숫자가 바뀜)
- LICENSE를 임의로 고치지 않는다

## 자주 쓰는 명령

```bash
npm install                       # 처음 한 번
npm test                          # 규칙 단위 테스트
node tests/content.js --full 17   # 레슨 85개 전체 검증
node tests/reports.js             # 분석 보고서 5편
node tests/stall_requests.js      # 가게 의뢰 15개
python3 -m pytest tests/py -q     # README 생성기
python3 build.py                  # dist/ 만들기
python3 tests/build_test.py && python3 tests/engine_browser.py && python3 tests/flow.py   # Playwright 필요
python3 tools/readme_gen.py --check
node tools/gen_market.js          # data/market.sql 다시 만들기(결과가 같아야 함)
```

## 소유자와 일하는 방법

- 소유자는 프로그래머가 아닙니다. **한국어, 일상적인 말**로 설명하고, 기술 용어는 처음 나올 때 풀어 씁니다.
- 승인 단어는 둘입니다. **「커밋」** = 작업 브랜치에 저장까지. **「푸시」** = GitHub에 올리고 PR을 열어 `main`에 합쳐 사이트에 반영하는 것까지 한 번에. PR은 기록으로 남깁니다.
- 커밋, 푸시, 합치기, 배포, 삭제, 되돌릴 수 없는 일은 **하기 전에 묻습니다.** 승인 한 번은 한 가지 일에만 해당합니다.
- 브랜치 삭제, 커밋 히스토리 다시 쓰기, 강제 푸시는 하지 않습니다.
- 확인하지 않은 것을 「됐다」고 말하지 않습니다. 실행한 테스트와 문서에 적힌 기록을 구분해서 말합니다.

## 아직 확인되지 않은 것

- 저작권자 표기: 미확인(같은 사람임을 밝힌 문서가 저장소 안에 없음)
- 바탕 코드: 확인 필요 — 같은 소유자의 저장소이지만, 원본에 라이선스가 없는 상태에서 파생물만 MIT입니다. 소유자가 원본의 라이선스를 정하면 정리됩니다.
- 글자 대비: NOT RUN
- 엽전 경제·가게 자동 플레이: NOT RUN
- 장터 데이터 재현(다시 만들어 같은지): NOT RUN
- WebKit(사파리 엔진) 확인: BLOCKED
- 실제 휴대폰(아이폰·안드로이드) 확인: NOT RUN

## 이 저장소 밖의 자료

8개 저장소를 함께 다루는 통합 문서(`MASTER_PROJECT_PLAN.md`, `CHATGPT_PROJECT_GUIDE.md`, `DEVELOPMENT_WORKFLOW.md`, `CROSS_PROJECT_DEPENDENCIES.md`, `GLOBAL_SECURITY_POLICY.md`, `GLOBAL_LICENSE_POLICY.md`, `CHATGPT_HANDOVER_CHECKLIST.md`, `CHATGPT_HANDOVER_SUMMARY.md`)는 소유자가 따로 가지고 있는 **통합 인계 묶음**에 있습니다.
