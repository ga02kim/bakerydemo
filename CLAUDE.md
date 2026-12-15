# bakerydemo — 현행 판으로 올리기

2022년 Wagtail 사이트를 **Wagtail 8.1 · Django 6.1 · Python 3.12**로 올린다. 유저가 쓰는 기능은 그대로 둔다. 지킬 것은 `notes/request.md`를 따른다.

## 폴더

| 폴더 · 파일 | Claude 권한 |
|---|---|
| `notes/` | 묻지 않고 쓴다 |
| `tests/expected/` | 고치지 않는다 |
| `requirements/` | 고치기 전에 묻는다 |
| `.claude/` | 고치기 전에 묻는다 |
| `bakerydemo/` (앱 코드) | 묻지 않고 고친다 |
| `bakerydemodb` (DB) | 바꾸는 명령(`migrate` 등)은 실행 전에 묻는다 |

## 실행 환경

가상환경을 활성화하지 않고 가상환경의 Python을 직접 부른다. 명령은 이 폴더에서 실행한다.

| 하는 일 | 명령 (Windows PowerShell) |
|---|---|
| 앱 Python | `.\.venv\Scripts\python.exe` |
| 서버 | `.\.venv\Scripts\python.exe manage.py runserver 8040` |
| 테스트 | `.\.venv\Scripts\python.exe manage.py test` |

## 보고 형식

1. 결론 한 줄
2. 근거가 있는 표 (근거는 파일:줄 또는 명령 출력)
3. 내가 판단할 것

- 직접 확인하지 못한 것은 「추측」이라고 쓴다.

## 공통 규칙

- 목표 판으로 한 번에 올린다. 의존성 충돌, `migrate` 실패, StreamField 변환 실패 같은 이유로 막히면 멈추고, 판별 단계 올리기로 바꿀지 묻는다.
- 테스트가 실패하면 테스트와 기대값은 고치지 않고 멈춘다.
- 커밋과 태그는 사람이 한다. 요청받지 않으면 `git commit` · `git tag`를 하지 않는다.
