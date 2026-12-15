# 문제 기록 (초안) — bakerydemo를 Wagtail 8.1 · Django 6 · Python 3.12로 올리기

작성 2026-12-15. 출처는 `notes/gap.md`의 표 35줄이다. 비교 기준은 `notes/request.md`와 `notes/keep.md`다.
**초안이다. 어떤 문제를 올릴지는 사람이 고른다.** 코드는 고치지 않았다.

## 고른 기준
- **올린 줄:** 올리기를 막는 줄(gap.md의 「막음」)과, `keep.md`의 기능을 깨뜨릴 수 있는 줄
- **올리지 않은 줄:** 막지도 않고 체크리스트 기능을 깨뜨릴 근거도 없는 줄. 맨 아래에 이유를 한 줄씩 적었다
- 같은 원인을 가진 줄은 문제 하나로 묶었다. gap.md의 모든 줄이 어디로 갔는지는 「gap.md 줄 → 문제」 표에 있다
- gap.md에서 **추측**이었던 내용은 여기서도 **추측**으로 남겼다

## 표기
- 경로: `R/`=`requirements/`, `M/`=`bakerydemo/`(앱 패키지), `T/`=`M/templates/`
- `<py>`: 그 단계에서 쓰는 가상환경의 python. 지금 판은 `.\.venv\Scripts\python.exe`다
- 서버 주소: http://127.0.0.1:8040/ (`<py> manage.py runserver 8040`)
- DB에 쓰는 확인(문의 제출 등)은 CLAUDE.md 규칙대로 **DB 복사본에서** 한다

---

## 요약

| ID | 문제 | 분류 | 영향 기능(keep.md) | 이 판으로 가기 전에 풀어야 함 | 함께 풀 문제 |
|---|---|---|---|---|---|
| P-01 | Python 3.12 실행 환경 | 막음 | 전체 | Django 6.0 · Wagtail 8.1 | P-02, P-03 |
| P-02 | Django 핀이 4.0에 묶임 | 막음 | 전체 | Wagtail 6.0(Django ≥4.2), 7.4(Django ≥5.2) | P-01, P-03, P-04 |
| P-03 | Wagtail 핀과 판별 단계 올리기, 하위 의존성 | 막음 | 전체 | 모든 단계 | P-01, P-02, P-07~P-11 |
| P-04 | debug-toolbar가 구판에 묶이고 어디서나 로드됨 | 막음 | 전체(서버 기동) | Django를 4.x 위로 올릴 때(추측) | P-02 |
| P-05 | wagtailfontawesome과 아이콘 | 위험 | 모든 화면(아이콘), 서버 기동(추측) | Python 3.12 venv(추측) | P-01, P-03 |
| P-06 | modeladmin 코어 제거 | 막음 | 서버 기동 | Wagtail 6.0 | P-03 |
| P-07 | `wagtail.core.*` import | 막음 | 전체(서버 기동) | Wagtail 5.0 | P-08, P-09 |
| P-08 | `edit_handlers`와 옛 패널 클래스 | 막음 | 전체(서버 기동) | Wagtail 5.0 | P-07 |
| P-09 | 마이그레이션 파일이 옛 경로를 import | 막음 | 데이터, 전체(`migrate`) | Wagtail 5.0 | P-07, P-10, P-11 |
| P-10 | StreamField 저장 방식 변환과 본문 보존 | 막음 | 모든 본문, 데이터 | Wagtail 5.0 | P-09, P-11 |
| P-11 | DB를 판마다 순서대로 마이그레이션하고 페이지 · 이미지 보존 | 위험 | 데이터 | 모든 단계 | P-03, P-09, P-10, P-12 |
| P-12 | 문의 폼 제출 · 감사 화면 · 제출 데이터 | 위험 | 문의 | Wagtail 3.0(`form_data` JSON 변환) | P-11 |
| P-13 | 검색 Query 모델 이동과 검색 설정 | 위험 | 검색 | Wagtail 5.0(Query 이동), 8.0(`INDEX` 제거) | P-03 |
| P-14 | 페이지 API v2 응답 | 위험 | 외부 연동 API | 각 단계 | P-11 |
| P-15 | `get_context` · `@route` | 위험 | 블로그 태그, 빵 목록, 매장 | 각 단계 | — |
| P-16 | 템플릿의 `self` 변수 | 위험 | 메뉴, 브레드크럼, 제목, 히어로 이미지 | 각 단계 | — |
| P-17 | sitemap 범위 | 위험 | 공개 URL `/sitemap.xml` | Wagtail 8.1 | — |
| P-18 | 운영: Elasticsearch 5 백엔드 | 막음(운영, ES 사용 시) | 검색(운영) | Wagtail 6.0 | P-13 |
| P-19 | 운영: 정적 · 미디어 저장소 설정 | 막음(운영) | 정적 파일 · 이미지(운영), ☰ 메뉴(간접) | Django 5.1 | P-02 |

P-18 · P-19는 **운영 배포가 이번 범위에 들어갈 때만** 문제다. gap.md 「먼저 정할 것」 4번이 아직 정해지지 않았다.

### 함께 풀어야 하는 묶음
- **묶음 A — 판 올리기 사슬:** P-01 · P-02 · P-03 · P-04. Python, Django, Wagtail은 서로의 지원 범위 안에서만 움직인다. 문서는 Django · Python 업그레이드를 Wagtail과 **따로** 하라고 권한다. 판마다 세 가지 판을 지원 표에 맞춰야 한다.
- **묶음 B — Wagtail 5.0 직전 정리:** P-07 · P-08 · P-09 · P-10. 5.0이 옛 경로, 옛 패널, TextField 방식 StreamField를 한꺼번에 없앤다. 3.0 ~ 4.x 구간에서 넷을 같이 끝내야 5.0으로 갈 수 있다.
- **묶음 C — 데이터 보존:** P-09 · P-10 · P-11 · P-12. 마이그레이션 import, 본문 JSON 변환, 제출 데이터 JSON 변환이 모두 같은 `migrate` 흐름에서 일어난다.
- **묶음 D — 검색:** P-13 · P-18. 7.2의 modelsearch 이전과 8.0의 `INDEX` 제거가 같은 설정(`WAGTAILSEARCH_BACKENDS`)을 건드린다.

---

## 공통 준비 — 올리기 전에 기준선 저장
여러 문제의 「확인 방법」이 **올리기 전과 후의 비교**다. 지금 판(2.16.3)에서 먼저 저장해 둔다.

```powershell
cd C:\Users\ga02k\Downloads\project1215\lab\modernize\bakerydemo
mkdir baseline
curl.exe -s "http://127.0.0.1:8040/api/v2/pages/?limit=20&offset=0"  -o baseline\pages-0.json
curl.exe -s "http://127.0.0.1:8040/api/v2/pages/?limit=20&offset=20" -o baseline\pages-20.json
curl.exe -s "http://127.0.0.1:8040/api/v2/images/?limit=20&offset=0" -o baseline\images-0.json
curl.exe -s "http://127.0.0.1:8040/api/v2/images/?limit=20&offset=20" -o baseline\images-20.json
curl.exe -s "http://127.0.0.1:8040/api/v2/documents/" -o baseline\documents.json
curl.exe -s "http://127.0.0.1:8040/sitemap.xml" -o baseline\sitemap.xml
curl.exe -s "http://127.0.0.1:8040/search/?q=bread" -o baseline\search-bread.html
copy bakerydemodb baseline\bakerydemodb.2.16.3
```

비교는 `git diff --no-index baseline\pages-0.json after\pages-0.json`처럼 한다.
`baseline/`은 커밋하지 않는다(필요하면 `.gitignore`에 추가할지 따로 정한다).

---

## 문제

### P-01 Python 3.12 실행 환경
- **분류:** 막음
- **근거:** gap.md #1. `Dockerfile:1,33`(python 3.9), `runtime.txt:1`(python-3.10.2), 현재 venv 3.10. Wagtail 8.1.1은 Python `>=3.11`(PyPI), Django 6.0은 `>=3.12`(Django 6.0 릴리스 노트). Wagtail 8.1은 Python 3.10을 지원하지 않는다(8.1 릴리스 노트)
- **영향 기능:** 전체
- **완료 상태:** 목표 판을 돌리는 가상환경이 Python 3.12.x다. `Dockerfile`과 `runtime.txt`가 같은 판을 가리킨다(운영 범위가 아니면 둘을 어떻게 둘지 결정해 기록한다)
- **확인 방법:**
  1. `<py> --version` → `Python 3.12.x`
  2. `Select-String -Path Dockerfile,runtime.txt -Pattern "3\.\d+"`로 두 파일의 판을 본다
- **함께 풀 문제:** P-02, P-03. Wagtail 2.16은 Python 3.10까지만 지원한다(지원 표). **몇 판부터 3.12를 지원하는지는 확인하지 못했다**(지원 표에서 7.3 행이 3.12를 포함하는 것만 봤다)

### P-02 Django 핀이 4.0에 묶임
- **분류:** 막음
- **근거:** gap.md #2. `R/base.txt:1` `Django>=4.0,<4.1`, 설치 4.0.10. Wagtail 8.1.1은 `Django>=5.2`(PyPI). 지원 표: 8.1 → Django 5.2 · 6.0 · 6.1. Wagtail 6.0은 Django 4.2 미만, 7.4는 Django 4.2를 지원하지 않는다(릴리스 노트)
- **영향 기능:** 전체
- **완료 상태:** `R/base.txt`의 Django 핀이 목표 판(6.0 또는 6.1 — 아직 미정)을 허용하고, 설치판이 그 판이다
- **확인 방법:**
  1. `py -3.12 ..\setup\kituv.py pip list -p <목표 venv>`에서 `django` 판을 본다
  2. `<py> -Wa manage.py check` → 오류 0. 경고는 목록으로 남긴다(문서는 판을 올리기 전에 deprecation 경고를 먼저 풀라고 한다)
- **함께 풀 문제:** P-01(Django 6.0은 Python 3.12 이상), P-03(Wagtail 판마다 허용하는 Django 범위가 다르다), P-04

### P-03 Wagtail 핀과 판별 단계 올리기, 하위 의존성
- **분류:** 막음
- **근거:** gap.md #3, #4. `R/base.txt:3` `wagtail>=2.16,<2.17`, 설치 2.16.3. 문서(upgrading.html): "한 feature release씩" 올리고, 판마다 DB 백업 → 핀 변경 → `makemigrations` · `migrate` → 테스트. Wagtail 8.1.1이 요구하는 하위 판이 지금 설치판보다 높다:
  modelcluster 5.3→`>=6.5,<7`, taggit 2.1.0→`>=5,<7`, treebeard 4.7.1→`>=4.8`, DRF 3.15.1→`>=3.18.0`, draftjs-exporter 2.1.7→`>=7.3,<8`, beautifulsoup4 4.9.3→`>=4.13.3`, Willow 1.4.1→`>=1.11`, django-filter 21.1→`>=23.3`.
  새로 필요한 패키지: django-ninja, pydantic, laces, django-tasks, modelsearch, swapper, django-permissionedforms
- **영향 기능:** 전체
- **완료 상태:** `R/base.txt`의 Wagtail 핀이 8.1을 허용하고, 설치판이 8.1.x다. 하위 패키지가 모두 위 범위 안이다. 거쳐 간 각 판에서 `manage.py check`와 기능 테스트를 통과한 기록이 있다
- **확인 방법:**
  1. `py -3.12 ..\setup\kituv.py pip list -p <목표 venv>`에서 위 패키지 판을 본다
  2. `<py> -m pip check` → "No broken requirements found."
  3. `<py> manage.py showmigrations` → 모든 줄이 `[X]`
- **함께 풀 문제:** P-01, P-02, 그리고 판마다 풀어야 하는 P-07 ~ P-11. 2.16 → 3.0 이후 거쳐야 할 중간 판 목록은 **일부만 확인했다**(추측). 지원 표 전체를 다시 봐야 한다

### P-04 debug-toolbar가 구판에 묶이고 어디서나 로드됨
- **분류:** 막음
- **근거:** gap.md #5. `R/base.txt:5` `django-debug-toolbar>=3.2,<4`, 설치 3.8.1. `M/settings/base.py:66`(INSTALLED_APPS), `:78`(MIDDLEWARE), `M/urls.py:5,24`(무조건 import와 `__debug__/` 경로). 최신 9.0.0은 `Django>=5.2`(PyPI). 3.8.1이 Django 6에서 도는지는 **추측**(안 돌 가능성 높음)
- **영향 기능:** 전체(운영 설정에서도 import되어 서버 기동에 걸림)
- **완료 상태:** 목표 판에서 서버가 뜬다. 툴바는 핀을 올려 유지하든 개발 설정에서만 로드하든 둘 중 하나로 정해져 있다
- **확인 방법:**
  1. `<py> manage.py check` → 오류 0
  2. `<py> manage.py runserver 8040` 후 http://127.0.0.1:8040/ 이 200
  3. 운영 설정으로도 확인: `$env:DJANGO_SETTINGS_MODULE="bakerydemo.settings.production"; <py> manage.py check`
- **함께 풀 문제:** P-02. 툴바를 개발 전용으로 바꾸면 `/__debug__/` 경로의 노출이 달라진다(체크리스트 기능은 아님)

### P-05 wagtailfontawesome과 아이콘
- **분류:** 위험
- **근거:** gap.md #6, #29(아이콘 부분). `R/base.txt:4` `<1.2`, 설치 1.1.4. 지금 서버 로그에 이 패키지의 `wagtail_hooks.py:2`에서 `pkg_resources` 폐기 경고가 나온다(관측). 최신 1.2.1은 `wagtail>=1.4.0`만 선언해 8.1과 실제로 맞는지는 **추측**. Python 3.12 새 venv에 setuptools가 없으면 ImportError가 날 수 있다(**추측**). `T/includes/head.html:30-31`이 모든 화면에서 이 패키지의 `{% fontawesome_css %}`를 부른다
- **영향 기능:** 모든 화면. 아이콘이 쓰이는 곳은 푸터 링크(`T/includes/footer.html:10-27`)와 브레드크럼 홈(`T/tags/breadcrumbs.html:11`). 템플릿 태그를 못 불러오면 화면 전체가 오류(추측)
- **완료 상태:** 목표 판에서 모든 화면이 200이고, 푸터 아이콘 3개와 브레드크럼 홈 아이콘이 지금처럼 보인다. 서버 로그에 이 패키지의 ImportError가 없다
- **확인 방법:**
  1. `<py> manage.py check` → 오류 0
  2. 브라우저에서 `/`의 푸터(GitHub · Twitter · 링크 아이콘)와 `/breads/anpan/`의 브레드크럼 홈 아이콘을 지금 화면과 견준다
  3. `curl.exe -s http://127.0.0.1:8040/ | Select-String "font-awesome"`로 CSS 링크가 남아 있는지 본다
- **함께 풀 문제:** P-01, P-03

### P-06 modeladmin 코어 제거
- **분류:** 막음
- **근거:** gap.md #7. `M/settings/base.py:57`(`wagtail.contrib.modeladmin`), `M/base/wagtail_hooks.py:1,71`. Wagtail 6.0에서 코어에서 제거되고 외부 패키지 `wagtail-modeladmin`으로 분리됐다(6.0 릴리스 노트). 최신 `wagtail-modeladmin` 2.5.0은 `Wagtail>=7.0`(PyPI). 바꿀 앱 이름 · import 경로는 **추측**이라 패키지 문서로 확인해야 한다
- **영향 기능:** 관리자 화면은 범위 밖이지만, import가 깨지면 **서버가 뜨지 않아** 모든 화면이 멈춘다
- **완료 상태:** Wagtail 6.0 이상에서 서버가 뜬다. 관리자의 빵 · 베이커리 메뉴 그룹은 `wagtail-modeladmin`으로 유지하든 다른 방식으로 바꾸든 걷어내든 정해져 있다(사람이 정할 것)
- **확인 방법:**
  1. `git grep -n "contrib.modeladmin" -- bakerydemo` → 결과 0줄(또는 새 패키지 경로만)
  2. `<py> manage.py check` → 오류 0
  3. `/`가 200
- **함께 풀 문제:** P-03(6.0으로 가기 전에 풀어야 한다)

### P-07 `wagtail.core.*` import
- **분류:** 막음
- **근거:** gap.md #13. `M/base/models.py:16-17`, `M/blog/models.py:14-15`, `M/breads/models.py:10-11`, `M/locations/models.py:9,11`, `M/base/blocks.py:3`, `M/search/views.py:5`, `M/urls.py:9`, `M/base/templatetags/navigation_tags.py:3`, `M/base/management/commands/load_initial_data.py:8`, `M/settings/base.py:60`. Wagtail 3.0에서 `wagtail`로 이름이 바뀌고, 5.0에서 `wagtail.core`가 제거됐다(3.0 · 5.0 릴리스 노트). 3.0 노트에 경로를 고쳐 주는 `wagtail updatemodulepaths` 명령이 있다. `wagtail.core.urls`의 새 경로는 문서에 없다(**추측**: `wagtail.urls`)
- **영향 기능:** 전체(서버 기동)
- **완료 상태:** 마이그레이션을 뺀 앱 코드와 설정에 `wagtail.core`가 없다. Wagtail 5.0 이상에서 서버가 뜬다
- **확인 방법:**
  1. `git grep -n "wagtail\.core" -- bakerydemo ":!bakerydemo/*/migrations/*"` → 결과 0줄
  2. `<py> manage.py check` → 오류 0
- **함께 풀 문제:** P-08, P-09(같은 이름 변경. 마이그레이션 파일은 P-09에서 다룬다)

### P-08 `edit_handlers`와 옛 패널 클래스
- **분류:** 막음
- **근거:** gap.md #14. `M/base/models.py:8-19`(사용 60, 129-130, 253-277, 320-321, 356-357), `M/blog/models.py:13,18`(38, 82-83, 156), `M/breads/models.py:7-14`(127-128, 174), `M/locations/models.py:10,13`(123, 169-170). 3.0에서 `wagtail.admin.panels`로 이름이 바뀌고, 5.0에서 `edit_handlers`와 `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel`이 제거됐다(→ `FieldPanel`). `PageChooserPanel`은 5.0 제거 목록에 없다(존속 **추측**). `images.edit_handlers` · `snippets.edit_handlers`는 문서에서 보지 못했다(**추측**: 함께 제거)
- **영향 기능:** 전체(모델 import가 깨지면 서버 기동 불가). 패널은 관리자 편집 화면용이라 유저 화면의 표시는 바뀌지 않는다
- **완료 상태:** 앱 코드에 `edit_handlers`와 제거된 패널 클래스가 없다. 서버가 뜨고, 관리자에서 각 페이지 편집 화면이 열린다(관리자는 범위 밖이지만 저장 확인용)
- **확인 방법:**
  1. `git grep -nE "edit_handlers|StreamFieldPanel|ImageChooserPanel|SnippetChooserPanel" -- bakerydemo ":!bakerydemo/*/migrations/*"` → 결과 0줄
  2. `<py> manage.py check` → 오류 0
- **함께 풀 문제:** P-07(같은 3.0 이름 변경 묶음)

### P-09 마이그레이션 파일이 옛 경로를 import
- **분류:** 막음
- **근거:** gap.md #15. `M/base/migrations/0001_initial.py:8-9`, `M/base/migrations/0002_auto_20170329_0055.py:6-7`, `M/blog/migrations/0001_initial.py:10-11`, `M/blog/migrations/0003_auto_20170329_0055.py:6-7`, `M/breads/migrations/0001_initial.py:8-9`, `M/breads/migrations/0003_auto_20170329_0055.py:6-7`, `M/locations/migrations/0001_initial.py:9-10`, `M/locations/migrations/0003_auto_20170329_0055.py:6-7`. `wagtail.core`가 5.0에서 제거되면 이 파일들을 불러오는 순간 실패한다. 문서에 마이그레이션 파일을 어떻게 고칠지는 없다(**추측**: 경로만 고친다)
- **영향 기능:** 데이터, 전체(`migrate`가 시작되지 않는다)
- **완료 상태:** 마이그레이션 파일에도 `wagtail.core`가 없다. 새 DB에서 처음부터 `migrate`가 끝까지 돈다. 기존 DB 복사본에서도 `migrate`가 끝까지 돈다
- **확인 방법:**
  1. `git grep -n "wagtail\.core" -- "bakerydemo/*/migrations/*"` → 결과 0줄
  2. `<py> manage.py migrate --plan` → 오류 없이 계획이 출력된다
  3. 빈 DB로 처음부터: `$env:DATABASE_URL` 등 설정 없이 임시 DB 파일을 지정해 `migrate` → 끝까지 성공(방법은 단계 계획 때 정한다)
  4. `<py> manage.py makemigrations --check --dry-run` → "No changes detected"(`.travis.yml:24`가 쓰는 검사)
- **함께 풀 문제:** P-07, P-10, P-11

### P-10 StreamField 저장 방식 변환과 본문 보존
- **분류:** 막음
- **근거:** gap.md #16, #32. `M/base/models.py:124,174,306,350`, `M/blog/models.py:70`, `M/breads/models.py:101`, `M/locations/models.py:142`. 모두 `use_json_field`가 없다. 3.0은 `use_json_field=True`를 권했고, **5.0에서 필수**가 됐다. 옛 TextField 방식 데이터는 5.0 전에 변환해야 한다. 6.0부터 이 인자는 효과가 없다(3.0 · 5.0 · 6.0 릴리스 노트). DB의 본문은 지금 `[{"type": "paragraph_block", "value": ...}]` 꼴 문자열이다(`blog_blogpage.body`, 관측)
- **영향 기능:** 모든 본문(홈 · 빵 · 블로그 · 매장 · 갤러리 · 소개 · 문의의 StreamField 블록 5종), 데이터
- **완료 상태:** 모든 StreamField가 JSON 저장으로 바뀌었다. 변환 뒤 30개 페이지의 본문 HTML이 기준선과 같다(제목 · 문단 · 이미지 · 인용 · 임베드 블록이 모두 그대로)
- **확인 방법:**
  1. `<py> manage.py makemigrations --check --dry-run` → "No changes detected"
  2. 기준선과 비교: 올리기 전과 후에 같은 페이지의 본문 영역을 저장해 `git diff --no-index`로 견준다. 최소한 `/blog/wild-yeast/`, `/breads/anpan/`, `/locations/hofn/`, `/about/`, `/contact-us/`, `/`
  3. 브라우저에서 위 페이지의 이미지 블록 캡션 · 인용 블록 · 임베드(YouTube 등)가 보이는지 본다
- **함께 풀 문제:** P-09, P-11(같은 `migrate` 흐름에서 데이터가 변환된다)

### P-11 DB를 판마다 순서대로 마이그레이션하고 페이지 · 이미지 보존
- **분류:** 위험
- **근거:** gap.md #30. 지금 DB는 2.16.3 상태다(관측): `wagtailcore` 마지막 `0066_collection_management_permissions`, `wagtailimages 0023`, `wagtailforms 0004`, `wagtailsearch 0006`. 페이지 31개(루트 포함), 이미지 37개, 렌디션 60개, 리비전 0건, 로그 1건, 제출 1건. 문서는 판마다 DB를 백업하고, 한 번에 너무 많은 스키마 변경을 넣으면 실패하기 쉽다고 경고한다(upgrading.html)
- **영향 기능:** 데이터(「DB의 페이지와 이미지가 그대로다」)
- **완료 상태:** 2.16.3 DB 복사본이 목표 판까지 단계별 `migrate`를 모두 통과했다. 페이지 31개(API 기준 30개), 이미지 37개, 문서 0개, 제출 1건이 그대로다. 각 페이지의 제목 · slug · URL · 게시 상태가 기준선과 같다
- **확인 방법:**
  1. 단계마다 `copy bakerydemodb baseline\bakerydemodb.<판>`으로 백업한 뒤 `<py> manage.py migrate`
  2. `<py> manage.py shell -c "from wagtail.models import Page; from wagtail.images.models import Image; print(Page.objects.count(), Image.objects.count())"` → `31 37`
  3. API 기준선 비교: `curl.exe -s "http://127.0.0.1:8040/api/v2/pages/?limit=20&offset=0" -o after\pages-0.json` 후 `git diff --no-index baseline\pages-0.json after\pages-0.json`
  4. `/media/original_images/roberta_johnson.jpeg`가 200
- **함께 풀 문제:** P-03, P-09, P-10, P-12

### P-12 문의 폼 제출 · 감사 화면 · 제출 데이터
- **분류:** 위험
- **근거:** gap.md #21, #31. `M/base/models.py:342`(`FormPage(AbstractEmailForm)`), `:350`(본문 필수), `:355-363`(보내는 · 받는 주소, 제목). 이메일은 콘솔 출력이다(`M/settings/dev.py:5`, `M/settings/production.py:31`). Wagtail 3.0에서 `form_data`가 JSONField로 바뀌었다(3.0 릴리스 노트). DB에 기존 제출 1건이 있다(관측). `AbstractEmailForm` 자체의 변경은 문서에서 보지 못했다(**추측**: 호환). Django 6.0의 메일 API 현대화가 콘솔 백엔드 출력을 바꾸는지는 보지 못했다(**추측**)
- **영향 기능:** 문의(「문의를 보내면 감사 화면이 뜬다」), 화면에 안 보이는 결과(제출 저장 · 메일)
- **완료 상태:** `/contact-us/`에서 필드 5개(Subject, Your Name, Your Email, Purpose, Body)가 보이고, 모두 채워 보내면 감사 화면(`thank_you_text`)이 뜬다. 제출이 DB에 1건 늘고, runserver 창에 메일 내용이 찍힌다. 기존 제출 1건의 내용(purpose, subject, body 등)이 그대로 읽힌다
- **확인 방법(DB 복사본에서):**
  1. 브라우저에서 `/contact-us/`를 열어 다섯 칸을 채우고 제출 → 감사 문구가 보이는지 본다
  2. runserver 창에 `Subject: Contact message from Wagtail Demo site` 메일이 찍히는지 본다
  3. `<py> manage.py shell -c "from wagtail.contrib.forms.models import FormSubmission as F; print(F.objects.count()); print(F.objects.order_by('id').first().get_data())"` → 개수 2, 첫 건 내용이 기존 값
- **함께 풀 문제:** P-11(`form_data` 변환이 같은 `migrate` 흐름에서 일어난다)

### P-13 검색 Query 모델 이동과 검색 설정
- **분류:** 위험
- **근거:** gap.md #17, #18. `M/search/views.py:6`(`from wagtail.search.models import Query`), `:38,41`(`Query.get` · `add_hit`). Wagtail 5.0에서 `Query`가 `wagtail.contrib.search_promotions`로 옮겨졌다. 옛 import는 경고와 함께 동작하다가 "추후 버전"에 제거된다(5.0 릴리스 노트). `search_promotions`는 이미 `M/settings/base.py:44`에 있다. `M/settings/base.py:179-182`의 `'INDEX': 'bakerydemo'`는 7.2에서 deprecated, 8.0에서 제거됐다(→ `INDEX_PREFIX`). 7.2부터 검색 엔진이 외부 `modelsearch` 라이브러리로 넘어갔다. 검색 결과 순서 · 일치 범위가 달라지는지는 **추측**
- **영향 기능:** 검색(「검색하면 맞는 글 · 빵 · 매장이 나온다」), 검색어 기록
- **완료 상태:** 목표 판에서 `/search/?q=bread`의 결과 목록(유형 접두어와 링크)이 기준선과 같다. 결과가 없을 때와 검색어가 없을 때의 문구가 그대로다. 검색할 때마다 검색어 기록이 늘어난다. 서버 로그에 검색 관련 deprecation 경고가 없다
- **확인 방법:**
  1. `curl.exe -s "http://127.0.0.1:8040/search/?q=bread" -o after\search-bread.html` 후 기준선과 결과 목록 부분을 견준다
  2. `/search/?q=zzzqqq` → "No results found", `/search/` → "You didn't search for anything!"
  3. 같은 검색을 한 번 더 한 뒤 검색어 기록 수가 느는지 본다(관리자 「검색어 승격」 화면, 또는 `shell`로 Query 수 조회)
  4. `<py> -Wa manage.py check`에 `Query`, `INDEX` 관련 경고가 없다
- **함께 풀 문제:** P-03(5.0 · 7.2 · 8.0 단계에서 각각 손댄다), P-18(같은 `WAGTAILSEARCH_BACKENDS` 설정)

### P-14 페이지 API v2 응답
- **분류:** 위험
- **근거:** gap.md #22. `M/api.py:1-14`(pages · images · documents 엔드포인트, `api_fields` 없음). 8.1에서 v2는 바뀌지 않았고, 8.2부터 deprecation 경고, 9.0에서 제거 예고(8.1 릴리스 노트). 7.4에서 비공개 컬렉션 항목이 images · documents 목록에서 빠지도록 수정됐다. 지금 DB의 컬렉션 제한은 0건이라 영향이 없다(관측). `meta`에 새 항목이 생기는지는 보지 못했다(**추측**)
- **영향 기능:** 외부 연동 API(「/api/v2/pages/ 응답의 항목 이름과 값이 그대로다」)
- **완료 상태:** `/api/v2/pages/`, `/api/v2/images/`, `/api/v2/documents/` 응답이 기준선과 항목 이름 · 값 모두 같다. 특히 pages 30건, 항목은 `id` · `meta` · `title`, `meta.html_url`의 호스트 `127.0.0.1:8000`, `limit` 최대 20(초과 시 400 `"limit cannot be higher than 20"`)
- **확인 방법:**
  1. 공통 준비에서 저장한 기준선과 `git diff --no-index`로 비교 → 차이 없음
  2. `curl.exe -s "http://127.0.0.1:8040/api/v2/pages/?limit=21"` → 400과 같은 오류 문구
  3. `curl.exe -s "http://127.0.0.1:8040/api/v2/pages/3/"` → 키가 `id`, `meta`, `title`뿐
- **함께 풀 문제:** P-11(값이 데이터에서 나오므로 데이터 보존이 먼저다)

### P-15 `get_context` · `@route`
- **분류:** 위험
- **근거:** gap.md #23. `M/blog/models.py:170`(`get_context(self, request)`), `:181-182`(같은 이름의 `@route` 두 개), `M/breads/models.py:208`, `M/locations/models.py:114,201`. `route` 데코레이터는 4.0에서 제거 계획이 없다고 밝혔다(4.0 릴리스 노트). `get_context` 시그니처 변경은 문서에서 보지 못했다(**추측**: 호환)
- **영향 기능:** 블로그(「태그를 누르면 그 태그의 글만 남는다」, 글 목록 순서), 빵 목록, 매장 목록 · 상세
- **완료 상태:** 아래 화면이 기준선과 같다:
  `/blog/`(글 순서 = `date_published` 내림차순), `/blog/tags/yeast/`(그 태그 글만, "Viewing all blog posts by" 문구), `/blog/tags/nonexistent/`(302로 `/blog/` 이동과 안내 메시지), `/breads/`(11개, 원산지 · 종류), `/locations/`(제목순 6개), `/locations/hofn/`(영업시간 · 영업 상태 문구)
- **확인 방법:**
  1. 위 URL을 브라우저로 열어 기준선 화면과 견준다
  2. `curl.exe -s -o NUL -w "%{http_code} %{redirect_url}" http://127.0.0.1:8040/blog/tags/nonexistent/` → `302 .../blog/`
- **함께 풀 문제:** 없음

### P-16 템플릿의 `self` 변수
- **분류:** 위험
- **근거:** gap.md #25. `T/base.html:7`(body 클래스), `:12`(헤더에 `calling_page=self`), `T/includes/head.html:16-23`(제목 · 설명), `M/base/templatetags/navigation_tags.py:81`(브레드크럼이 `context.get('self')`), `T/base/gallery_page.html:5`, `T/blog/blog_page.html:6`, `T/locations/location_page.html:14`(히어로 이미지). 공식 문서 어디에도 `self`의 폐지 · 제거가 나오지 않았다(3.0 ~ 8.1 노트). 소스를 읽지 않았으므로 존속 여부는 **추측**. 없어지면 네 가지가 한꺼번에 사라진다
- **영향 기능:** 메뉴(「홈과 위 메뉴로 모든 화면에 간다」의 현재 위치 강조), 브레드크럼, 브라우저 제목, 갤러리 · 블로그 · 매장 히어로 이미지, 매장 상세 스타일(`static/css/main.css:522`의 `.template-location-page`)
- **완료 상태:** 아래가 기준선과 같다: `/breads/anpan/`의 브레드크럼(홈 아이콘 › Breads › Anpan), 상단 메뉴 "Breads"의 `active` 표시, 브라우저 탭 제목("Wagtail demo bakery Anpan"), `/gallery/` · `/blog/wild-yeast/` · `/locations/hofn/`의 히어로 이미지, `/locations/hofn/`의 `<body class="template-location-page">`
- **확인 방법:**
  1. `curl.exe -s http://127.0.0.1:8040/breads/anpan/ | Select-String "breadcrumb|<title>|active"`
  2. `curl.exe -s http://127.0.0.1:8040/locations/hofn/ | Select-String "template-location-page|hero"`
  3. 브라우저로 위 페이지를 열어 기준선 화면과 견준다
- **함께 풀 문제:** 없음(다만 P-05 아이콘과 같은 화면에서 함께 본다)

### P-17 sitemap 범위
- **분류:** 위험
- **근거:** gap.md #33. `M/settings/base.py:189`(`WAGTAIL_I18N_ENABLED = True`), `M/urls.py:21`(`sitemap.xml`). Wagtail 8.1부터 `WAGTAIL_I18N_ENABLED`가 True면 sitemap에 모든 로케일의 페이지가 들어간다(8.1 릴리스 노트). 지금 로케일은 1개라 차이가 없을 가능성이 높다(**추측**)
- **영향 기능:** 공개 URL `/sitemap.xml`
- **완료 상태:** `/sitemap.xml`이 200이고, `<loc>` 목록과 개수 · 호스트가 기준선과 같다
- **확인 방법:**
  1. `curl.exe -s http://127.0.0.1:8040/sitemap.xml -o after\sitemap.xml` 후 `git diff --no-index baseline\sitemap.xml after\sitemap.xml`
  2. `(Select-String -Path after\sitemap.xml -Pattern "<loc>" -AllMatches).Matches.Count`를 기준선과 견준다
- **함께 풀 문제:** 없음

### P-18 운영: Elasticsearch 5 백엔드
- **분류:** 막음(운영에서 ES를 쓸 때만)
- **근거:** gap.md #8. `R/production.txt:2` `elasticsearch==5.5.3`, `M/settings/production.py:50-54`(`ELASTICSEARCH_ENDPOINT`가 있으면 `wagtail.search.backends.elasticsearch5`). ES 5 · 6 백엔드는 Wagtail 6.0에서 제거됐다(6.0 릴리스 노트). 7.2에서 ES9 · OpenSearch 백엔드가 생겼다. 최신 `elasticsearch`는 9.6.1(PyPI)
- **영향 기능:** 검색(운영)
- **완료 상태:** 운영에서 ES를 쓰지 않기로 하면 핀과 설정 분기를 정리했다는 결정 기록이 있다. 쓰기로 하면 지원되는 백엔드로 바꾸고, `update_index` 뒤 운영 설정에서 P-13과 같은 결과가 나온다
- **확인 방법:**
  1. 운영 설정으로 `manage.py check`(ES 환경변수를 줬을 때와 안 줬을 때 둘 다)
  2. ES를 쓰는 경우 `<py> manage.py update_index` 후 P-13의 확인 1 ~ 2
- **함께 풀 문제:** P-13. **gap.md 「먼저 정할 것」 3 · 4번(ES 사용 여부, 운영 범위)이 먼저다**

### P-19 운영: 정적 · 미디어 저장소 설정
- **분류:** 막음(운영)
- **근거:** gap.md #9, #20(운영 부분). `R/production.txt:7`(`whitenoise>=5.0,<5.1`), `:10`(`django-storages>=1.8,<1.9`), `M/settings/production.py:92`(`STATICFILES_STORAGE`), `:101,110`(`DEFAULT_FILE_STORAGE`). Django 5.1에서 두 설정이 제거됐다(→ `STORAGES`, Django 5.1 릴리스 노트). 최신 whitenoise 6.12.0은 Django 6.0까지 분류되어 있다. 최신 django-storages 1.14.6은 Django 5.1까지만 분류되어 있어 Django 6 지원은 **추측**
- **영향 기능:** 운영의 정적 파일(CSS · JS — ☰ 메뉴의 jQuery · Bootstrap JS 포함)과 이미지 · 미디어
- **완료 상태:** 운영 설정에서 정적 파일이 whitenoise로, 미디어가 정해진 저장소로 서빙된다. `collectstatic`이 성공한다
- **확인 방법:**
  1. `$env:DJANGO_SETTINGS_MODULE="bakerydemo.settings.production"; <py> manage.py collectstatic --noinput --dry-run`
  2. 운영 설정으로 띄운 서버에서 `/static/css/main.css`, `/static/js/bootstrap.min.js`가 200이고, 좁은 화면에서 ☰ 단추가 메뉴를 연다
- **함께 풀 문제:** P-02. **gap.md 「먼저 정할 것」 4번(운영 범위)이 먼저다**

---

## gap.md 줄 → 문제

| gap.md # | 들어간 곳 |
|---|---|
| 1 | P-01 |
| 2 | P-02 |
| 3, 4 | P-03 |
| 5 | P-04 |
| 6 | P-05 |
| 7 | P-06 |
| 8 | P-18 |
| 9 | P-19 |
| 10, 11, 12 | 올리지 않음 |
| 13 | P-07 |
| 14 | P-08 |
| 15 | P-09 |
| 16 | P-10 |
| 17, 18 | P-13 |
| 19 | 올리지 않음 |
| 20 | 운영 부분은 P-19, `USE_L10N` 부분은 올리지 않음 |
| 21 | P-12 |
| 22 | P-14 |
| 23 | P-15 |
| 24 | 올리지 않음 |
| 25 | P-16 |
| 26, 27, 28 | 올리지 않음 |
| 29 | 아이콘 부분은 P-05, 사용자바 부분은 올리지 않음 |
| 30 | P-11 |
| 31 | P-12 |
| 32 | P-10 |
| 33 | P-17 |
| 34, 35 | 올리지 않음 |

## 올리지 않은 줄

| gap.md # | 내용 | 올리지 않은 이유 |
|---|---|---|
| 10 | boto3 · botocore · google-cloud-storage 구판 | 운영 전용이고 3.12 동작 불가도 추측이다. 운영 범위가 정해지면 P-19와 함께 다시 본다 |
| 11 | dj-database-url · django-redis · django-cache-url 구판 | 운영 전용이고 Django 6 동작 여부가 추측이다. 로컬의 체크리스트 기능과 연결되지 않는다 |
| 12 | uwsgi · psycopg2 | psycopg2 2.9.x는 Django 6.0 문서의 호환 목록에 있다. uwsgi는 운영 서버 전용이다 |
| 19 | `BASE_URL` 설정명 | 관리자 알림 메일 링크에만 쓰인다. 문의 폼의 제출 · 감사 화면 · 메일과는 무관하고, 인식되지 않을 뿐 기동을 막지 않는다 |
| 20 (일부) | `USE_L10N` | Django 5.0에서 제거돼 값이 무시될 뿐이다. 동작을 바꾸지 않는다 |
| 24 | 영업 상태가 `datetime.now()`에 의존 | 업그레이드로 깨진다는 근거가 없는 기존 결함이다. 테스트를 쓸 때 시각을 고정하는 문제로 다룬다 |
| 26 | Django 템플릿 제거 항목(`length_is` 등) | 이 저장소의 템플릿은 그 항목을 쓰지 않는다(관측) |
| 27 | 이미지 렌디션 품질 기본값(JPEG 85→76) | 새로 만드는 렌디션의 화질만 바뀐다. DB의 원본 이미지와 API 값은 그대로라 「이미지가 그대로다」를 깨뜨리지 않는다. 화면 비교 기준을 정할 때만 참고 |
| 28 | jQuery 1.12.4 · Bootstrap 3 | 정적 파일이라 판 업그레이드와 무관하다. ☰ 메뉴가 깨질 수 있는 경로(운영 정적 서빙)는 P-19에서 본다 |
| 29 (일부) | 사용자바 항목 API 변경 | 커스텀 사용자바 항목을 쓸 때만 해당하는데, 이 저장소는 쓰지 않는다. 편집자 전용이라 체크리스트 밖이다 |
| 34 | 자동 리다이렉트 규칙 변경 | 드래프트를 옮기거나 이름을 바꿀 때만 해당하고, 지금 리다이렉트는 0건이다 |
| 35 | SQLite 최소 판 | 시스템 Python 3.12의 SQLite 3.49.1이 Django 6.0(≥3.31)과 6.1(≥3.37)을 모두 충족한다(관측) |

## 남은 결정 (gap.md 「먼저 정할 것」)
1. Django 6.0과 6.1 중 어느 쪽인지 → P-02의 완료 상태가 정해진다
2. ModelAdmin을 유지할지 걷어낼지 → P-06의 완료 상태가 정해진다
3. 운영에서 Elasticsearch를 쓰는지 → P-18을 올릴지가 정해진다
4. 운영 배포가 이번 범위인지 → P-18 · P-19와 올리지 않은 #10 ~ #12의 처리가 정해진다
