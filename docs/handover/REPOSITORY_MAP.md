# REPOSITORY_MAP — Learning-SQL

> Claude → ChatGPT 개발환경 이전을 위한 인계 문서입니다. 작성일 2026-12-31.
> 조사 기준 커밋: `11ac29565fbd7ca5a4c242f11d79f8fde228c681` (`main`, 2026-12-21T12:48:28Z). 이 커밋의 파일과 GitHub 기록, 그리고 이날 실제로 실행한 결과만 적었습니다.
> 확인하지 못한 것은 **미확인**, 실행하지 않은 것은 **NOT RUN**으로 적었습니다.

전체 파일 242개, 7.8MB (git에 올라 있는 파일 기준). 파일 하나하나의 목록은 같은 폴더의 **`FILE_INVENTORY.csv`**에 있습니다(경로 · 유형 · 크기 · 역할 · 관리 메모).

## 폴더별 요약

| 폴더 | 파일 수 | 크기 |
|---|---:|---:|
| `tests/` | 89 | 1.2MB |
| `src/` | 71 | 585KB |
| `docs/` | 37 | 4.5MB |
| `data/` | 28 | 1.2MB |
| `(루트)` | 10 | 217KB |
| `tools/` | 7 | 103KB |

## 파일 유형별 수

| 유형 | 파일 수 |
|---|---:|
| 자바스크립트 | 179 |
| 문서(Markdown) | 23 |
| 그림(PNG) | 17 |
| 파이썬 | 13 |
| JSON 데이터 | 3 |
| HTML | 2 |
| gitignore | 1 |
| 기타 | 1 |
| SQL | 1 |
| 앱 매니페스트 | 1 |
| CSS | 1 |

## 역할별 묶음

| 역할 | 파일 수 | 크기 | 있는 곳 | 관리 메모 |
|---|---:|---:|---|---|
| 앱 코드(화면·규칙·실행기) | 71 | 585KB | `src/` | - |
| 규칙 단위 테스트 | 62 | 477KB | `tests/` | - |
| 설계·계획·기기 점검표 등 문서 | 34 | 4.4MB | `docs/` | - |
| 내용 점검·브라우저·빌드 테스트 | 27 | 778KB | `tests/` | - |
| 레슨 내용(장별 문제·설명) | 17 | 1.1MB | `data/` | tests/content 로 정답 실행 검증 |
| 학습 데이터 표(레슨 밖: 배지·퀘스트·놀이 등) | 10 | 86KB | `data/` | - |
| 생성·개발 도구 | 7 | 103KB | `tools/` | - |
| 커리큘럼·놀이·개발 안내(생성물) | 3 | 80KB | `docs/` | 손으로 고치지 않음. tools/readme_gen.py |
| 저장소 소개(생성물) | 2 | 12KB | `README.en.md`, `README.md` | 손으로 고치지 않음. tools/readme_gen.py |
| Git 제외 목록 | 1 | 0KB | `.gitignore` | - |
| 라이선스 원문 | 1 | 1KB | `LICENSE` | 임의로 바꾸지 않음 |
| 작업 기록(판·변경마다) | 1 | 150KB | `LOG.md` | 변경마다 항목 추가 |
| 빌드 스크립트(dist/ 배포 파일 만들기) | 1 | 31KB | `build.py` | - |
| 실습용 장터 데이터(생성물, 고정 씨앗) | 1 | 39KB | `data/` | node tools/gen_market.js. 다시 만들면 문제 숫자가 바뀜 |
| 홈 화면 앱 정보 | 1 | 1KB | `manifest.webmanifest` | - |
| 의존성 잠금 파일 | 1 | 14KB | `package-lock.json` | npm ci가 사용. 손으로 고치지 않음 |
| Node 설정(테스트 명령·의존성) | 1 | 0KB | `package.json` | - |
| 서비스 워커 원본 | 1 | 7KB | `sw.js` | - |

## 직접 고치면 안 되거나 도구로 다시 만드는 것

(같은 종류는 대표 파일 하나만 적었습니다.)

| 대표 파일 | 무엇 | 메모 |
|---|---|---|
| `README.en.md` | 저장소 소개(생성물) | 손으로 고치지 않음. tools/readme_gen.py |
| `data/market.sql` | 실습용 장터 데이터(생성물, 고정 씨앗) | node tools/gen_market.js. 다시 만들면 문제 숫자가 바뀜 |
| `docs/curriculum.md` | 커리큘럼·놀이·개발 안내(생성물) | 손으로 고치지 않음. tools/readme_gen.py |
| `package-lock.json` | 의존성 잠금 파일 | npm ci가 사용. 손으로 고치지 않음 |

## 큰 파일 12개

| 파일 | 크기 | 역할 |
|---|---:|---|
| `docs/img/dueogi-sheet.png` | 422KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/screen-done.png` | 381KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/card-en-04.png` | 328KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/card-en-01.png` | 307KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/card-04.png` | 299KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/card-en-02.png` | 292KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/card-01.png` | 282KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/card-02.png` | 275KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/screen-card.png` | 270KB | 설계·계획·기기 점검표 등 문서 |
| `tests/flow.py` | 270KB | 내용 점검·브라우저·빌드 테스트 |
| `docs/img/screen-build.png` | 267KB | 설계·계획·기기 점검표 등 문서 |
| `docs/img/card-en-03.png` | 250KB | 설계·계획·기기 점검표 등 문서 |
