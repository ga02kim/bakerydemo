# bakerydemo 현행 판 올리기 검증 기준 — 목표 · 유지할 기능 · 완료 기준 · 변경 범위

- 검증 기준 = 올리기 전후에 바뀌면 안 되는 기능(회귀 테스트)과, 「됐다」고 볼 조건과, 고쳐도 되는 파일의 목록이다.
- 요청: `notes/request.md` · 지킬 기능 체크리스트: `notes/keep.md` · 문제 기록: `notes/problems.md`
- **테스트가 「맞다」고 볼 값은 2022년 원본(태그 `legacy-start`)이 실제로 낸 출력이다.** 업무 규칙으로 계산한 값이 아니다. 기대값 파일은 `tests/expected/`에 둔다(CLAUDE.md 「폴더」 — 고치지 않는다).
- 표의 번호(K1 …)는 「기능 한 줄 → 테스트 → 테스트 출력」을 잇는 고리다. 테스트 이름에 번호를 붙이는 법은 CLAUDE.md에 아직 없다(미정).

| 이 문서의 절 | 채우는 때 | 채우는 사람 |
|---|---|---|
| 목표 · 완료 기준 · 변경 범위 | 올리기 전 | 사람이 정하고 Claude가 받아 적는다 |
| 유지할 기능 표의 「기대값 파일」 칸 | 기대값 파일이 생긴 뒤 | 미정(기대값 파일을 누가 만드는지 CLAUDE.md에 없다) |

## 목표

| 항목 | 지금(2022년 원본) | 목표 |
|---|---|---|
| Python | 3.10.22 | 3.12.x |
| Django | 4.0.10 | 6.1.x |
| Wagtail | 2.16.3 | 8.1.x |
| 올리는 방법 | — | 목표 판으로 한 번에 올린다. 의존성 충돌 · `migrate` 실패 · StreamField 변환 실패로 막히면 멈추고 판별 단계로 바꿀지 사람에게 묻는다(CLAUDE.md 「공통 규칙」) |
| 지킬 것 | — | 유저가 쓰는 기능은 그대로(`notes/request.md`). 아래 「유지할 기능」 표 |

## 유지할 기능 (회귀 테스트: 올리기 전후 모두 통과)

- K1~K8은 `notes/request.md` 「유지할 기능」 그대로, K9~K11은 `notes/keep.md` 2절(유저 화면 8종 · 공개 URL 4개 · 읽기 전용 API 3개)이다.
- 「원본에서 본 값」은 2026-12-15에 2022년 원본 서버(8040)에서 직접 본 값이다. 참고용이며, 테스트의 기대값은 `tests/expected/`의 파일이다.
- 테스트는 별도 테스트 DB를 쓴다(SQLite라 메모리 DB). 기대값을 낸 원본과 같은 데이터를 테스트 DB에 싣는 방법은 미정이다.

| 번호 | 유지할 기능 (사람이 읽는 이름) | 확인할 화면 · 주소 | 원본에서 본 값 (참고) | 기대값 파일 |
|---|---|---|---|---|
| K1 | 홈과 위 메뉴로 모든 화면에 간다. 좁은 화면에서는 ☰ 단추로 메뉴가 열린다 | `/` 와 각 화면의 상단 메뉴, ☰ 단추 | 메뉴 6개: Breads · Locations · Blog · Gallery · Contact Us · About. ☰ 단추가 `#main-navigation`을 연다(`bakerydemo/templates/includes/header.html:8,23`) | 미정 |
| K2 | 블로그 글 목록의 순서가 그대로이고, 태그를 누르면 그 태그의 글만 남는다 | `/blog/`, `/blog/tags/<태그>/` | 태그 8개. `/blog/tags/yeast/` → 글 3개와 "Viewing all blog posts by" 문구. 없는 태그는 `/blog/`로 302 | 미정 |
| K3 | 빵마다 원산지와 종류가 보인다 | `/breads/`, `/breads/<slug>/` | 목록 11개 모두 Origin · Type 표시 | 미정 |
| K4 | 매장의 영업시간과 영업 상태 문구가 보인다 | `/locations/<slug>/` | 영업시간 7행, 상태 문구 "This location is currently open" / "Sorry, this location is currently closed". 문구는 서버 시각에 따라 달라진다 | 미정 |
| K5 | 검색하면 맞는 글 · 빵 · 매장이 나온다 | `/search/?q=<검색어>` | `q=bread` → 결과 있음(유형 접두어 "Blog post:" · "Location:" · "Bread"). 결과 없음 "No results found", 검색어 없음 "You didn't search for anything!" | 미정 |
| K6 | 문의를 보내면 감사 화면이 뜬다 | `/contact-us/` POST | 필드 5개(Subject · Your Name · Your Email · Purpose · Body). 감사 화면은 `thank_you_text` | 미정 |
| K7 | `/api/v2/pages/` 응답의 항목 이름과 값이 그대로다 | `/api/v2/pages/`, `/api/v2/pages/<id>/` | 30건. 항목 `id` · `meta` · `title`. `meta.html_url` 호스트 `127.0.0.1:8000`. `limit` 최대 20(초과 시 400 "limit cannot be higher than 20") | 미정 |
| K8 | DB의 페이지와 이미지가 그대로다 | DB(복사본), `/api/v2/images/` | 페이지 31개(루트 포함, API 30건), 이미지 37개, 문서 0개 | 미정 |
| K9 | 유저 화면 8종이 열린다 | `/` · `/breads/` · `/blog/` · `/locations/` · `/gallery/` · `/about/` · `/contact-us/` · `/search/` 와 각 상세 | 모두 200 | 미정 |
| K10 | 공개 URL 4개가 그대로다 | `/sitemap.xml` · `/documents/…` · `/media/…` · 리다이렉트 | sitemap 200. 이미지 원본 `/media/original_images/roberta_johnson.jpeg` 200. 리다이렉트 0건 | 미정 |
| K11 | 읽기 전용 API 3개가 그대로다 | `/api/v2/images/` · `/api/v2/documents/` (pages는 K7) | images 37건, documents 0건 | 미정 |

## 완료 기준 — 「됐다」고 볼 상태와 확인 명령

모두 채워야 완료다. `<목표 py>`는 목표 판 가상환경의 Python이다. **그 가상환경의 자리는 미정이다**(CLAUDE.md 「실행 환경」의 앱 Python은 원본 `.venv` 하나뿐이다).

| 번호 | 완료 상태 | 확인 명령 또는 방법 |
|---|---|---|
| D1 | 목표 판이 깔렸다: Python 3.12.x · Django 6.1.x · Wagtail 8.1.x | `py -3.12 ..\setup\kituv.py pip list -p <목표 가상환경>` 에서 `django` · `wagtail` 판, `<목표 py> --version` |
| D2 | 설정 점검에 오류가 없다 | `<목표 py> manage.py check` → `System check identified no issues` |
| D3 | 모델과 마이그레이션이 맞다 | `<목표 py> manage.py makemigrations --check --dry-run` → `No changes detected` |
| D4 | 실제 DB의 복사본이 목표 판까지 마이그레이션된다 | 복사본에서 `<목표 py> manage.py migrate` 가 끝까지 성공(DB를 바꾸는 명령이라 실행 전에 묻는다) |
| D5 | 유지할 기능 K1~K11의 테스트가 모두 통과한다 | `<목표 py> manage.py test` → `OK`. 테스트 수(`Ran N tests`)가 원본에서 돌린 수보다 줄지 않았다 |
| D6 | 같은 테스트가 원본에서도 통과한다 | `.\.venv\Scripts\python.exe manage.py test` → `OK` |
| D7 | 기대값 파일이 그대로다 | `git diff --exit-code <기준 커밋> -- tests/expected/` 출력 없음. 기준 커밋은 미정(테스트와 기대값을 커밋한 뒤 사람이 정한다) |
| D8 | 원본 가상환경이 그대로다 | `py -3.12 ..\setup\kituv.py pip list -p .venv` 가 `django 4.0.10` · `wagtail 2.16.3` |
| D9 | 실제 DB가 그대로다 | 미정(아래 「하네스 점검」 3) |
| D10 | `notes/problems.md`의 문제 가운데 사람이 고른 것의 「완료 상태」를 채웠다 | 각 문제의 「확인 방법」 |

## 변경 범위

### 고칠 파일

`notes/problems.md`의 근거에 나온 파일이다. 앱 코드(`bakerydemo/`)는 CLAUDE.md 「폴더」대로 묻지 않고 고친다.

| 파일 | 고칠 이유(문제) |
|---|---|
| `requirements/base.txt` | 판 핀(P-02 · P-03 · P-04 · P-05). **고치기 전에 묻는다** |
| `requirements/production.txt` | 운영 범위일 때만(P-18 · P-19). **고치기 전에 묻는다** |
| `bakerydemo/settings/base.py` | `wagtail.core` · modeladmin · debug-toolbar · 검색 `INDEX`(P-04 · P-06 · P-07 · P-13) |
| `bakerydemo/settings/production.py` | 운영 범위일 때만(P-18 · P-19) |
| `bakerydemo/urls.py` | `wagtail.core.urls` · debug-toolbar(P-04 · P-07) |
| `bakerydemo/base/models.py` · `bakerydemo/blog/models.py` · `bakerydemo/breads/models.py` · `bakerydemo/locations/models.py` | import · 패널 · StreamField(P-07 · P-08 · P-10) |
| `bakerydemo/base/blocks.py` · `bakerydemo/base/templatetags/navigation_tags.py` · `bakerydemo/base/management/commands/load_initial_data.py` | `wagtail.core` import(P-07) |
| `bakerydemo/base/wagtail_hooks.py` | modeladmin(P-06) |
| `bakerydemo/search/views.py` | `wagtail.core` · `Query` 이동(P-07 · P-13) |
| `bakerydemo/*/migrations/` 의 기존 파일과 새 마이그레이션 | 옛 경로 import · StreamField 변환(P-09 · P-10) |
| `bakerydemo/templates/` | 출력이 2022년 원본과 달라질 때만(예: P-16 `self`) |
| `Dockerfile` · `runtime.txt` | Python 판(P-01). 둘을 어떻게 둘지는 사람이 정한다 |
| `tests/` (기대값 폴더 `tests/expected/`는 빼고) | 새 회귀 테스트 |

### 고치지 않을 파일

| 파일 · 폴더 | 이유 |
|---|---|
| `tests/expected/` | 2022년 원본 출력 = 기대값(CLAUDE.md 「폴더」) |
| `.venv/` | 2022년 원본 가상환경. 원본 출력과 D6 · D8의 기준 |
| `bakerydemodb` | 실제 DB. 마이그레이션은 복사본에서 한다(D4) |
| `bakerydemo/media/` | 실제 미디어(이미지 원본 · 렌디션). K8 · K10의 기준 |
| `bakerydemo/base/fixtures/` | 예제 데이터 원본(`load_initial_data`가 싣는다) |
| `bakerydemo/static/` | 프런트(jQuery 1.12.4 · Bootstrap 3)는 이번 범위 밖 |
| `bakerydemo/api.py` | API 응답을 그대로 두는 것이 목표(K7 · K11). `api_fields`를 더하지 않는다 |
| `../setup/` | 실습 키트 셋업. 저장소 밖 |
