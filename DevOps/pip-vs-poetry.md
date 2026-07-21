# pip vs poetry: 의존성 관리와 Lock 파일

## 가상환경(venv)이 필요한 이유

프로젝트마다 필요한 패키지 버전이 다를 수 있어서, 시스템 파이썬에 전부 설치하면 프로젝트 간 충돌이 난다. `python3 -m venv .venv` 같은 명령으로 프로젝트 전용 격리 공간을 만들고 그 안에 패키지를 설치한다.

**핵심**: venv는 "실행 결과물"이다. 언제든 `pip install`로 재생성 가능하므로 git에 커밋하면 안 되고 `.gitignore`에 항상 포함시켜야 한다. IDE가 자동으로 만들어주는 경우도 있는데 이럴 때 실수로 같이 커밋되는 사고가 잦다(프로젝트에서 `.venv-py39-backup` 폴더가 통째로 레포에 올라갔었음)

## pip 기반 워크플로우

- `pyproject.toml`(또는 예전 방식의 `requirements.txt`)에 의존성을 적어둔다. 보통 `kiwipiepy>=0.20,<1`처럼 범위로 지정
- `pip install -e .` 또는 `pip install -r requirements.txt`로 설치.
- 문제: 범위 지정이라 오늘 설치한 버전과 6개월 뒤 설치한 버전이 다를 수 있다. "내 컴퓨터에서는 되는데 다른 사람 컴퓨터에서는 안 되는" 문제의 흔한 원인 중 하나
- 재현성을 확실히 하려면 `pip freeze > requirements.txt`로 그 순간의 정확한 버전을 따로 고정해두는 관행을 쓰기도 함

## Poetry 워크플로우

- 의존성 관리 + 가상환경 관리 + 버전 고정을 하나로 묶은 도구
- `poetry install`: `poetry.lock`에 적힌 정확한 버전(+해시값)대로 설치. 가상환경도 자동 생성/관리
- `poetry add 패키지명`: 의존성 추가하면서 `pyproject.toml`과 `poetry.lock`을 동시에 갱신
- `poetry.lock`은 "이 프로젝트가 실제로 검증된 정확한 버전 조합"을 기록한 스냅샷이라, pip의 범위 지정과 달리 언제 설치하든 동일한 결과를 보장한다

## pip vs Poetry 요약

| | pip | Poetry |
|---|---|---|
| 버전 관리 | 범위 지정, 설치 시점마다 달라질 수 있음 | lock 파일로 정확히 고정 |
| 가상환경 | 직접 만들고 관리 | 자동 생성/관리 |
| 설치 명령 | `pip install -e .` | `poetry install` |
| 진입장벽 | 낮음(파이썬만 있으면 됨) | Poetry 자체를 별도로 설치해야 함 |

포트폴리오/데모 프로젝트처럼 "아무나 클론해서 바로 돌려봐야 하는" 경우엔 진입장벽이 낮은 pip가 유리하고, 팀 프로젝트나 배포 환경 재현성이 중요한 경우엔 Poetry가 유리하다

## lock 파일은 어느 언어에나 있는 개념

같은 문제(범위 지정만으로는 재현성이 없음)를 각 생태계가 lock 파일로 해결한다

- Python: `poetry.lock`, `Pipfile.lock`(pipenv)
- Node.js: `package-lock.json`(npm), `yarn.lock`(yarn)
- Rust: `Cargo.lock`
- Ruby: `Gemfile.lock`

**공통 원칙**: lock 파일은 "정확한 재현"을 위한 매니페스트이므로 반드시 커밋한다. 반대로 실제 설치된 바이너리/모듈 디렉터리(`venv`, `node_modules`, `target/` 등)는 로컬에서 재생성 가능한 산출물이므로 커밋하지 않는다

## .gitignore 체크리스트

커밋하면 안 되는 것:
- 가상환경 폴더 (`.venv/`, `venv/`, `env/`)
- 설치된 의존성 디렉터리 (`node_modules/`)
- 캐시/컴파일 산출물 (`__pycache__/`, `*.pyc`)
- 환경변수/시크릿 파일 (`.env`, API 키 포함 파일)

커밋해야 하는 것:
- 의존성 매니페스트 (`pyproject.toml`, `requirements.txt`, `package.json`)
- lock 파일 (`poetry.lock`, `package-lock.json`)
- 환경변수 예시 파일 (`.env.example` — 실제 값 없이 키 목록만)

## 실제 겪은 사례 (SlangChat 프로젝트)

같은 "의존성 관련 파일이 git에 올라갔다"는 상황인데 정반대로 처리해야 했던 두 사례:

1. `.venv-py39-backup/` 폴더가 통째로 커밋됨 → **삭제 대상**. 재생성 가능한 실행 환경이라 `git rm -r --cached`로 추적 해제
2. `poetry.lock`이 IDE에 의해 자동 생성되어 커밋됨 → **유지 대상**. 처음엔 venv와 비슷한 문제로 착각했지만 이건 버전 고정 매니페스트라 오히려 커밋하는 게 맞음. 다만 프로젝트가 pip와 Poetry 중 어느 쪽을 표준으로 쓸지는 별도로 정리해야 하는 문제로 남음

같은 "git status에 낯선 파일이 떴다"는 상황이라도 그게 실행 산출물인지 매니페스트인지 구분하는 게 먼저다