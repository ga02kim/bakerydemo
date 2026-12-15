# 올리기를 막는 것과 깨질 위험 — Wagtail 2.16 · Django 4.0 · Python 3.10 → Wagtail 8.1 · Django 6 · Python 3.12

조사일 2026-12-15. 고치지도 설치하지도 않고 읽기만 했다.

## 결론
- Wagtail 8.1 + Django 6.0(또는 6.1) + Python 3.12는 **공식 지원 표에 있는 조합**이다. 막는 것은 조합이 아니라 이 저장소의 구버전 핀과 제거된 API다.
- 공식 지원 표(upgrading.html): 8.1은 Django 5.2·6.0·6.1, Python 3.11~3.15. Django 6.0은 Python ≥3.12를 요구한다. Python 3.10은 8.1에서 지원되지 않는다.
- 업그레이드 경로: 문서는 "한 feature release씩" 올리라고 한다. 2.16에서 8.1로 한 번에 점프하는 것은 권장되지 않는다.
- Django "6"가 6.0인지 6.1인지는 확정이 필요하다(6.0은 Python ≥3.12, 6.1은 SQLite ≥3.37).

## 근거 표기
- 코드는 줄을 직접 읽었다. DB는 읽기 전용으로 조회했다(**관측**).
- 공식 문서는 하위 에이전트가 읽어 요약했다. Wagtail 4.0 · 5.0 페이지와 Django 6.1의 제거 목록은 요약을 한 번 더 거쳤다(검증 수준이 한 단계 낮다).
- 패키지의 요구 범위는 PyPI 메타데이터(requires_dist, requires_python)다.
- 직접 확인하지 못한 것은 **추측**이라고 적었다.
- 경로: `R/`=`requirements/`, `M/`=`bakerydemo/`(앱 패키지), `T/`=`M/templates/`

## 표

| # | 구분 | 막음/위험 | 근거 | 요구 범위·내용 | 영향 기능(keep.md) |
|---|---|---|---|---|---|
| 1 | 패키지 | **막음** Python | `Dockerfile:1,33`(3.9), `runtime.txt:1`(3.10.2), 현재 venv 3.10 | Wagtail 8.1.1 `>=3.11`(PyPI), Django 6.0 `>=3.12`. 목표 3.12는 충족 | 전체 |
| 2 | 패키지 | **막음** Django | `R/base.txt:1` `>=4.0,<4.1`, 설치 4.0.10 | Wagtail 8.1.1이 `Django>=5.2`(상한 없음) 요구. 표: 5.2/6.0/6.1 | 전체 |
| 3 | 패키지 | **막음** Wagtail | `R/base.txt:3` `<2.17`, 설치 2.16.3 | 문서: 한 feature release씩. 2.16→3.0 이후의 중간 minor 전체 목록은 **일부만 봄**(추측) | 전체 |
| 4 | 패키지 | **막음** Wagtail 8.1.1의 하위 요구가 설치판보다 높음 | 설치판은 `pip list`(kituv) | modelcluster 5.3→`>=6.5,<7` / taggit 2.1.0→`>=5,<7` / treebeard 4.7.1→`>=4.8` / DRF 3.15.1→`>=3.18.0` / draftjs-exporter 2.1.7→`>=7.3,<8` / beautifulsoup4 4.9.3→`>=4.13.3` / Willow 1.4.1→`>=1.11` / django-filter 21.1→`>=23.3`. **신규 필수:** django-ninja, pydantic, laces, django-tasks(0.9~0.12), modelsearch(1.3.x), swapper, django-permissionedforms | 전체 (핀이 아닌 간접 의존이라 Wagtail을 올리면 같이 바뀜) |
| 5 | 패키지 | **막음** debug-toolbar | `R/base.txt:5` `<4`, 설치 3.8.1. `M/settings/base.py:66,78`, `M/urls.py:5,24`가 앱·미들웨어·URL에 무조건 의존 | 최신 9.0.0이 `Django>=5.2`. 3.8.1의 Django 6 지원 여부는 **추측**(미지원 가능성 높음) | 전체(운영에서도 import됨) |
| 6 | 패키지 | **위험** wagtailfontawesome | `R/base.txt:4` `<1.2`, 설치 1.1.4. 서버 로그에서 `wagtail_hooks.py:2`의 `pkg_resources` 폐기 경고를 직접 관측 | 최신 1.2.1은 `wagtail>=1.4.0`만 선언(실제 8.1 호환은 **추측**). 3.12 새 venv에 setuptools가 없으면 ImportError 가능(**추측**) | 메뉴·푸터 아이콘(`T/includes/head.html:30-31`) |
| 7 | 패키지 | **막음** modeladmin | `M/settings/base.py:57`, `M/base/wagtail_hooks.py:1,71` | 6.0에서 코어 제거 → 외부 패키지 `wagtail-modeladmin`(최신 2.5.0, `Wagtail>=7.0`). 앱 이름·import 경로 변경은 **추측**(패키지 문서 확인) | 관리자(범위 밖), 단 import 실패 시 서버 기동 불가 |
| 8 | 패키지 | **막음(운영, ES 사용 시)** Elasticsearch | `R/production.txt:2` `==5.5.3`, `M/settings/production.py:50-54` | 6.0에서 ES5·6 백엔드 제거. 7.2에서 ES9/OpenSearch 백엔드 추가. 최신 `elasticsearch` 9.6.1 | 검색(운영) |
| 9 | 패키지 | **막음(운영)** storages / whitenoise | `R/production.txt:10` `<1.9`, `:7` `<5.1`. 설정 `M/settings/production.py:92,101,110` | Django 5.1에서 `STATICFILES_STORAGE`·`DEFAULT_FILE_STORAGE` 제거(Django 문서 5.1). 최신: storages 1.14.6(분류 Django ≤5.1, 6.0 미표기 → **추측**), whitenoise 6.12.0(6.0까지 분류) | 정적·미디어, 이미지 |
| 10 | 패키지 | **위험(운영)** boto3·botocore·google-cloud-storage | `R/production.txt:8,12,9` (`1.9.189`, `<1.13`, `1.20.0`) | 최신은 모두 Python ≥3.10. 구판이 3.12에서 동작하는지는 **추측**(불가 가능성 높음) | 미디어 저장소(운영) |
| 11 | 패키지 | **위험(운영)** dj-database-url / django-redis / django-cache-url | `R/production.txt:4,14,15` (`0.4.1`, `5.2.0`, `2.0.0`) | 최신: 3.1.2(Django≥4.2, 6 분류), 7.0.0(`Django>=5.2,<7`), 3.4.6(6.0 분류). 구판의 Django 6 동작은 **추측** | DB·캐시(운영) |
| 12 | 패키지 | **위험** uwsgi / psycopg2 | `R/production.txt:5,6` | psycopg2 2.9.x는 Django 6.0 문서의 호환 목록에 있음. uwsgi 2.0.x의 3.12 빌드와 Windows 설치는 **추측**(Windows 불가 가능성) | 운영 서버 |
| 13 | 코드 | **막음** `wagtail.core.*` import | `M/base/models.py:16-17`, `M/blog/models.py:14-15`, `M/breads/models.py:10-11`, `M/locations/models.py:9,11`, `M/base/blocks.py:3`, `M/search/views.py:5`, `M/urls.py:9`, `M/base/templatetags/navigation_tags.py:3`, `M/base/management/commands/load_initial_data.py:8`, `M/settings/base.py:60` | 3.0에서 `wagtail`로 이름 변경, **5.0에서 `wagtail.core` 제거**. 3.0 노트에 `wagtail updatemodulepaths` 명령이 있음. `wagtail.core.urls` 대체는 문서에 명시 없음(**추측**: `wagtail.urls`) | 전 기능(서버 기동) |
| 14 | 코드 | **막음** `edit_handlers`와 패널 클래스 | `M/base/models.py:8-19`(사용 60,129-130,253-277,320-321,356-357), `M/blog/models.py:13,18`(38,82-83,156), `M/breads/models.py:7-14`(127-128,174), `M/locations/models.py:10,13`(123,169-170) | 3.0에서 `wagtail.admin.panels`로 이름 변경, 5.0에서 `edit_handlers`와 `StreamFieldPanel`·`ImageChooserPanel`·`SnippetChooserPanel` 제거(→`FieldPanel`). `PageChooserPanel`은 5.0 제거 목록에 없음(존속 **추측**). `images.edit_handlers`·`snippets.edit_handlers`는 문서에서 못 봄(**추측**: 함께 제거) | 전 기능(서버 기동) |
| 15 | 코드 | **막음** 마이그레이션이 옛 경로 import | `M/base/migrations/0001_initial.py:8-9`, `0002_auto_20170329_0055.py:6-7`, `M/blog/migrations/0001:10-11`, `0003:6-7`, `M/breads/migrations/0001:8-9`, `0003:6-7`, `M/locations/migrations/0001:9-10`, `0003:6-7` | `wagtail.core` 제거(5.0)로 import 실패. 문서에 마이그레이션 수정 지침 없음(**추측**: 3.0 이후에 경로를 고치는 방식) | 전 기능(`migrate`) |
| 16 | 코드·데이터 | **막음** StreamField 저장 방식 | `M/base/models.py:124,174,306,350`, `M/blog/models.py:70`, `M/breads/models.py:101`, `M/locations/models.py:142`. 모두 `use_json_field` 없음 | 3.0: `use_json_field=True` 권장, **5.0: 필수**(옛 TextField 방식은 5.0 전에 변환해야 함), 6.0: 인자는 무효. 따라서 3.x~4.x를 거쳐 변환 마이그레이션이 필요 | 모든 본문 렌더링 |
| 17 | 코드 | **위험** 검색 Query 모델 이동 | `M/search/views.py:6,38,41` | 5.0에서 `wagtailsearch.Query`가 `wagtail.contrib.search_promotions`로 이동(옛 import는 경고와 함께 동작하다 "추후 버전"에서 제거). `search_promotions`는 이미 `M/settings/base.py:44`에 있음 | 검색 히트 기록 |
| 18 | 코드 | **위험** 검색 엔진 설정 | `M/settings/base.py:179-182` (`'INDEX': 'bakerydemo'`) | 7.2에서 검색이 외부 `modelsearch`로 이전. `INDEX`는 7.2에서 deprecated, **8.0에서 `INDEX_PREFIX`로 대체(제거)** | 검색 |
| 19 | 코드 | **위험** `BASE_URL` 설정명 | `M/settings/dev.py:8`, `M/settings/production.py:34` | 3.0에서 `WAGTAILADMIN_BASE_URL`로 이름 변경, 5.0부터 `BASE_URL`은 인식 안 됨. 알림 메일 링크용 | 문의 이메일(간접) |
| 20 | 코드 | **위험** Django 설정 제거 | `M/settings/production.py:92,101,110`(→`STORAGES`), `M/settings/base.py:152`(`USE_L10N`) | `STATICFILES_STORAGE`·`DEFAULT_FILE_STORAGE` 5.1 제거, `USE_L10N` 5.0 제거(무해, 값이 무시됨). `DEFAULT_AUTO_FIELD`는 6.0에서 기본값이 BigAutoField로 바뀌지만 이 저장소는 `base.py:91`에서 AutoField로 명시해 영향 없음 | 정적·미디어(운영) |
| 21 | 코드 | **위험** 문의 폼·이메일 | `M/base/models.py:342,350,355-363`, `M/settings/production.py:31`(console 백엔드) | `AbstractEmailForm` 변경은 못 봄(**추측**: 호환). 3.0에서 `form_data`가 JSONField로 변경 → DB 제출 1건 변환 필요(#31). Django 6.0 메일 API 현대화는 콘솔 백엔드 동작 변화를 못 봄(**추측**) | 문의 |
| 22 | 코드 | **위험** 페이지 API v2 | `M/api.py:1-14`(`api_fields` 없음) | 8.1에서 v2는 변경 없이 유지, 8.2부터 deprecation 경고·9.0 제거 예고. 7.4에서 비공개 컬렉션 항목이 API 목록에서 제외되도록 수정됨(현재 DB 제한 0건 → 영향 없음 **관측**). `meta`에 새 항목이 생기는지는 못 봄(**추측**) | API(pages/images/documents) |
| 23 | 코드 | **위험** `get_context` 시그니처·`@route` | `M/blog/models.py:170,181-182`, `M/breads/models.py:208`, `M/locations/models.py:114,201` | `routable_page`의 `route`는 4.0에서 유지 확정(제거 계획 없음). `get_context` 변경은 문서에서 못 봄(**추측**: 호환) | 블로그 태그, 빵 목록, 매장 |
| 24 | 코드 | **위험** 영업 상태 판정 | `M/locations/models.py:186` (`datetime.now()`), `M/settings/base.py:148,154` | 업그레이드로 깨지는 근거는 문서에서 못 봄. 서버 로컬 시각 의존이라 테스트가 흔들림(기존 결함) | 매장 영업 상태 |
| 25 | 템플릿 | **위험** `self` 컨텍스트 변수 | `T/base.html:7,12`, `T/includes/head.html:16-23`, `M/base/templatetags/navigation_tags.py:81`, `T/base/gallery_page.html:5`, `T/blog/blog_page.html:6`, `T/locations/location_page.html:14` | **공식 문서 어디에도 `self`의 폐지·제거가 안 나옴**(5.0·6.0·7.x·8.x 노트 모두 "not seen"). 소스를 읽지 않았으므로 존속 여부는 **추측** | 메뉴 강조, 브레드크럼, 제목, 히어로 이미지 |
| 26 | 템플릿 | **낮음** Django 템플릿 제거 항목 | `T/` 전체 grep: `length_is`·`ifequal`·`{% load staticfiles %}` 사용 없음 | `length_is`는 Django 5.1에서 제거 → 영향 없음(**관측**) | 없음 |
| 27 | 템플릿 | **위험** 이미지 렌디션 품질 | `T/` 전반의 `{% image fill-... %}` (예: `T/base/home_page.html:7,31,49`), `M/base/models.py:73` | 7.3: `WAGTAILIMAGES_JPEG_QUALITY` 85→76(**새로 생성되는 렌디션만**). 렌더 구문 변경은 못 봄. DB에 렌디션 60건 있음 | 모든 이미지 화면(화질·용량 차이) |
| 28 | 프런트 | **낮음** jQuery 1.12.4 / Bootstrap 3 | `T/base.html:42-43`, `T/includes/header.html:8-13,23`(☰ `data-toggle="collapse"`), `T/tags/top_menu.html:7` | 정적 파일이라 Python·Django·Wagtail 판과 무관. 문서에도 front 사이트 번들 변경 없음(관리자 쪽 jQuery 제거만 있음) | ☰ 메뉴(판 변경으로는 안 깨짐, 정적 파일 서빙이 깨지면 같이 깨짐) |
| 29 | 프런트 | **위험** 사용자바와 폰트 아이콘 | `T/base.html:1,8`, `T/includes/footer.html:10-27`, `T/tags/breadcrumbs.html:11` | 7.3에서 userbar 항목 API 변경(템플릿 컴포넌트화)은 **커스텀 항목을 쓸 때만 해당**(이 저장소는 사용 안 함). 아이콘은 #6에 연동 | 푸터·브레드크럼 아이콘, 편집자 userbar |
| 30 | 데이터 | **위험** DB 상태가 2.16.3 | `wagtailcore` 마지막 `0066_collection_management_permissions`. `wagtailimages 0023`, `wagtailforms 0004`, `wagtailsearch 0006` (**관측**) | 마이그레이션은 한 단계씩 순서대로 적용해야 함. 페이지 리비전 0건, 로그 1건이라 변환 부담은 작음 | 데이터(페이지 31·이미지 37) |
| 31 | 데이터 | **위험** 문의 제출 1건 | DB `wagtailforms_formsubmission` 1건 (**관측**) | 3.0에서 `form_data`가 JSONField로 변경. 기존 값이 변환 후에도 읽히는지 검증 필요 | 문의 데이터 보존 |
| 32 | 데이터 | **위험** 본문 JSON 보존 | `blog_blogpage.body`가 `[{"type": "paragraph_block", ...}]` 형태의 문자열로 저장됨 (**관측**) | #16의 변환 마이그레이션 후 렌더링이 같은 HTML인지 확인 | 모든 본문 |
| 33 | 데이터 | **위험** 사이트맵 범위 | `M/settings/base.py:189`(`WAGTAIL_I18N_ENABLED = True`), `M/urls.py:21` | **8.1: `WAGTAIL_I18N_ENABLED`가 True면 sitemap에 모든 로케일 페이지가 포함**됨. 현재 로케일은 1개라 차이가 없을 가능성이 높음(**추측**) | `/sitemap.xml` |
| 34 | 데이터 | **낮음** 자동 리다이렉트 | 현재 리다이렉트 0건(**관측**) | 8.1: 드래프트 이동·이름변경 시 자동 리다이렉트를 만들지 않음(`WAGTAILREDIRECTS_AUTO_CREATE`). 읽기 전용 화면에는 영향 없음 | 리다이렉트 |
| 35 | 데이터 | **낮음** SQLite 버전 | 시스템 `py -3.12`의 SQLite 3.49.1, 현재 venv의 3.53.1 (**관측**) | Django 5.1부터 SQLite ≥3.31, 6.1은 ≥3.37 → 충족 | DB 전체 |

## 기능별 요약 (keep.md 기준)
- **메뉴·☰:** 판 업그레이드로 직접 깨지는 근거는 없다. 다만 `self` 변수(#25)에 의존하는 메뉴 강조가 위험하고, 아이콘 패키지(#6)와 같이 확인해야 한다.
- **블로그(순서·태그):** 위험은 `@route`·`get_context`(#23), 태그 URL 문자열 조립, 본문 변환(#16)이다. 문서상 막는 항목은 없다.
- **빵(원산지·종류):** 모델이 단순한 ForeignKey라 문서상 위험은 없다. 본문 변환(#16)만 걸린다.
- **매장(영업시간·상태):** 영업 상태가 서버 시각에 의존한다는 기존 결함(#24)이 있고, 지도 키는 업그레이드와 무관하다.
- **검색:** #17(Query 이동), #18(INDEX 설정), 운영의 ES(#8)가 있다. 검색 순위 변화는 modelsearch 이전(7.2) 탓에 달라질 수 있다(**추측**).
- **문의:** #21(폼), #31(제출 데이터 JSON 변환), #19(`BASE_URL`)다. 이메일은 현재 콘솔 출력이다.
- **API:** #22다. v2는 8.1까지 유지되고, 8.2부터 deprecation, 9.0에서 제거 예고가 있다. 응답 계약은 업그레이드 전후 JSON을 비교해야 한다.
- **데이터:** #30~#32다. 페이지 31·이미지 37의 보존은 변환 마이그레이션 검증이 핵심이다.
- **공개 URL:** sitemap은 #33, media·documents는 #9·#10(운영 저장소), 리다이렉트는 #34다.

## 먼저 정할 것
1. Django 6.0과 6.1 중 어느 쪽인지.
2. ModelAdmin 관리자 화면을 `wagtail-modeladmin` 패키지로 유지할지, 걷어낼지.
3. 운영에서 Elasticsearch를 쓰는지(쓰지 않으면 #8과 #18의 부담이 줄어든다).
4. 운영 배포(uwsgi, S3/GCS, Redis)가 이번 범위에 포함되는지. 포함하면 #9~#12가 모두 막는 항목이 된다.
