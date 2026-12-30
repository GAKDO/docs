# HANDOFF: TRACE 이어받기 안내

이 문서는 지금까지 Claude Code와 함께 개발한 TRACE를 **다른 AI 도구나 새 개발자가 이전 대화 없이 바로 이어받도록** 쓴 인수인계서입니다. 2026-12-30에 GAKDO 레포 15개의 `develop`(docs는 `main`) 코드를 받아 대조했습니다.

- 표기: **확인** = 이번에 코드·명령으로 직접 확인함 / **기록** = 11월 문서·작업 기록에 있으나 이번에 다시 확인하지 않음 / **미확인** = 확인할 방법이 없었음.
- 비밀번호·토큰·키 값은 이 문서에 없습니다. 필요한 **환경 변수 이름만** 적었습니다. 값은 운영 서버의 `.env`, Jetson의 `~/.config/trace-booth.env`, GitHub Secret에 있고 사람(민서·A)에게 직접 받아야 합니다.
- 이 레포(GAKDO/docs)는 **공개 레포**입니다. 내부 IP·서버 계정·기기 일련번호 같은 것은 여기 적지 말고 사람에게 물어보세요.

---

## 1. 프로젝트 목적

TRACE는 **노트북 렌탈의 출고(OUT)·수령(RCV)·반납(RET) 세 시점**에 같은 기준으로 외관 사진·AI 흠집 검사·내부 진단(배터리·SSD·부품·벤치마크)을 기록하고, 그 기록을 **해시 체인(SHA-256 + Ed25519 서명)으로 봉인**해 "이 흠집이 언제 생겼나" 분쟁을 증거로 끝내는 서비스입니다.

- 시작: AI응용프로젝트 최종 프로젝트 3팀(팀원 A·B·C 3명). 조선대 IT Festival 캡스톤 경진대회(11/16 제출, 11/19 본선)에 냈고, 11/20 강사님 리뷰까지 마쳤습니다.
- 공개 주소: https://gakdo.site (지금도 떠 있는지는 **미확인**. 이 세션에서는 바깥 접속이 막혀 있음)
- 이 레포를 넘기는 사람: **민서 = 팀원 B**(부스 Jetson 앱, 진단 에이전트, 학습 데이터, 챗봇). A는 서버·인프라·계약·ML 학습, C는 웹 화면 담당이었습니다. 11/10부터 민서는 A와 같은 GitHub 권한으로 A 쪽 작업(계약·gateway·gitops)도 직접 해 왔습니다.

### 전체 흐름 (한 장 요약)

```
[출고] 관리자가 렌탈 생성 → 부스(Jetson)가 카메라 2대 × 조명 3개 × 아랫면·윗면 = 12장 촬영
       → capture-server가 사전 서명 URL 발급 → 사진은 MinIO로 직접 업로드
       → Jetson TensorRT(YOLO11-seg)로 흠집 탐지 → 결과 REST 업로드
       → 관리자가 AI 후보를 확정·기각(사람 검수) → 등급 A~D → report-server가 해시 체인에 봉인
[수령] 관리자가 수령 QR(30분) 발급 → 고객 폰 로그인 → 폰으로 촬영 → inspect-worker(학교 서버, ONNX CPU)가 정합·탐지 → 검수 → 등급 → 봉인
[반납] 부스에서 출고와 같은 방식으로 촬영 → 앞 시점 흠집과 5 mm 기준 비교 → 새 흠집만 정산 → 봉인 → RETURNED
[진단] 관리자 화면의 페어링 코드(5분) → 진단 에이전트가 노트북 상태를 읽어 보여 주고, 동의하면 업로드
```

시점 상태는 `OPEN → CAPTURED → GRADED → SEALED`, 시점 순서는 `OUT → RCV → RET`입니다. 앞 시점이 봉인돼야 다음 시점을 봉인합니다.

---

## 2. 기술 스택 (확인: 각 레포 pom.xml·pyproject.toml·package.json)

| 영역 | 기술 |
| --- | --- |
| 업무 서버 5개 + gateway | Java 21, Spring Boot 3.5.7, Maven Wrapper(`mvnw`/`mvnw.cmd`), Spring Web MVC, Spring Data JPA, Flyway, Spring Security OAuth2 리소스 서버(JWKS), Spring AMQP, ProblemDetail(RFC 9457). gateway는 Spring Cloud Gateway 2025.0.3(WebFlux) + Redis 요청 제한 |
| 웹 | React 18, TypeScript, Vite, React Router, TanStack Query, React Three Fiber + drei(3D), MSW(목), Vitest + Testing Library. API 타입은 contracts OpenAPI에서 `openapi-typescript`로 생성 |
| 부스 | Python 3.10(Jetson Orin Nano, JetPack 6), OpenCV + `v4l2-ctl`, TensorRT FP16 엔진, Logitech C920 2대 |
| 진단 에이전트 | Python 3.11 이상(표준 라이브러리 위주 + jsonschema). macOS: system_profiler·ioreg·smartctl·pmset / Windows: PowerShell(Get-CimInstance)·powercfg·smartctl. 사용자용 로컬 MCP 서버 `trace-mcp`도 이 레포 |
| ML | Python 3.12, PyTorch, Ultralytics YOLO11-seg, ONNX Runtime, OpenCV, SuperPoint+LightGlue(선택), pika, boto3, Optuna(`trace-ml tune`) |
| 챗봇 | Python 3.12, FastAPI + uvicorn(`trace-chat`, 8080), Gemini 무료 API → 실패·한도 시 Ollama `qwen2.5:3b` |
| 계약 | OpenAPI 3.1(6개), JSON Schema 2020-12(이벤트·진단), `codes.yaml`(코드 값의 유일한 원본) |
| 인프라(운영) | 학교 서버 1대의 Docker Compose: PostgreSQL 16, RabbitMQ, Redis, MinIO, Ollama + 앱 컨테이너 9개. 앞단은 강사님 nginx(TLS) |
| CI/CD | GitHub Actions → GHCR 이미지 `ghcr.io/gakdo/<앱>:develop` → 학교 서버 `autodeploy.sh`가 3분마다 받아 교체. gitleaks, JaCoCo, 커버리지 관문 |
| 쓰지 않게 된 것 | Kubernetes(Rancher·Argo CD) 클러스터, InfluxDB·Grafana, Cloudflare Tunnel, Elasticsearch, 3DGS (아래 6장) |

---

## 3. 레포와 폴더 구조

GitHub 조직 **GAKDO** 아래 레포 15개입니다. 로컬에서는 보통 한 폴더 아래 나란히 클론합니다(예: `C:\work\gakdo\<레포>`). 레포 이름은 `_server`(밑줄), 컨테이너·이미지 이름은 `-server`(하이픈)입니다(예: 레포 `auth_server` → 이미지 `auth-server`).

| 레포 | 하는 일 | 원래 담당 |
| --- | --- | --- |
| `docs` | 요구사항·설계·결정·리뷰 문서. **이 파일이 있는 곳.** `develop` 브랜치 없이 `main`만 씀 | 전원 |
| `contracts` | OpenAPI(`openapi/`)·이벤트 스키마(`events/`)·진단 스키마(`diagnostics/`)·`codes.yaml`·예시(`examples/`)·검사 스크립트(`scripts/`) | A |
| `gateway` | JWT 검증·역할 × 경로 접근 정책·라우팅·요청 제한 | A |
| `auth_server` | 회원·로그인(소셜 포함)·JWT 발급·JWKS·QR 링크·페어링 코드·봉인 영수증 메일 | A |
| `rental_server` | 렌탈·기기·기종·시점·부스 코드·파일럿 등록 API | A |
| `capture_server` | 촬영 세트·사전 서명 URL·검사 결과·사람 검수·등급·반납 정산 | A |
| `diagnostics_server` | 진단 JSON 검증·저장·비교·점검 플래그 | A |
| `report_server` | 타임라인·해시 체인·봉인·공개 검증·진행률 SSE | A |
| `web` | 관리자 화면, 고객 화면, 폰 수령 촬영, 3D 리포트, 검증 페이지, 챗봇 위젯, 에이전트 설치 스크립트 302(nginx) | C |
| `booth` | 부스 Jetson 앱(`trace-booth`: 빠른 검사·전체 검사·학습 데이터 촬영·엔진 빌드) | B |
| `agent` | 진단 에이전트(`trace-agent`), 한 줄 설치 스크립트(`install/agent.sh`·`agent.ps1`), `trace-mcp` | B |
| `ml` | 데이터셋 빌더·학습·평가(`trace-ml`), inspect-worker, Label Studio 연동, 자동 재학습·튜닝 | A (ML3는 B) |
| `chat-server` | 사이트 도우미 챗봇(`trace-chat`) | B |
| `gitops` | **지금 운영:** `compose/`(docker-compose.yml, `.env` 만들기, 자동 배포·백업·장애 알림 `compose/ops/`). 클러스터용 Kustomize `base/`·`overlays/school`·`argocd/`는 보관만 | A |
| `.github` | 조직 첫 화면 README(`profile/`) | A |

### 자주 보는 폴더

- 자바 서버(5개 공통): `src/main/java/com/gakdo/trace/<서비스>/<기능>/{api,application,domain,infra}`, 마이그레이션 `src/main/resources/db/migration/V<번호>__<설명>.sql`, 테스트 `src/test/java/...`
- 파이썬(booth·agent·ml·chat-server): `src/<패키지>/`(`trace_booth`, `trace_agent`·`trace_mcp`, `trace_ml`, `trace_chat`), 테스트 `tests/`
- 웹: `src/features/<기능>/(components|api|hooks)`, 공통 `src/shared/`, 생성된 API 타입 `src/shared/api/generated/`, 계약 사본 `contracts/`
- 모든 레포: `specs/<번호>-<이름>/`(Spec Kit 명세·계획·작업), `.specify/memory/constitution.md`(헌법 사본), `CLAUDE.md`, `CHANGELOG.md`
- docs: `decisions.md`(날짜별 결정), `design/`(설계서·DDL·ERD·요구사항 상태), `review/`(11/20 리뷰 문서, `review/README.md`가 총정리), `speckit/`(헌법·백로그), `team/`(보드·컨벤션, 11/19 이후 갱신 안 함), `contest/`(대회 자료)

---

## 4. 윈도우에서 실행·빌드·테스트

**중요:** 이 세션(리눅스 클라우드 컨테이너)에서는 윈도우 명령을 직접 돌려 보지 못했습니다. 아래 윈도우 명령은 리눅스에서 확인한 명령을 윈도우 문법으로 옮긴 것이라, 따로 적지 않은 것은 모두 **미확인**입니다. 윈도우에서 실제로 돌려 본 기록이 있는 것은 진단 에이전트(`agent.ps1`, 11/10 갤럭시 북)와 ML 학습(집 PC, Windows + RTX 4070 Ti)뿐입니다.

### 4-0. 준비물

| 도구 | 쓰는 곳 | 비고 |
| --- | --- | --- |
| Git for Windows | 전부 | **클론 전에 `git config --global core.autocrlf input` 권장.** 레포에 `.gitattributes`가 하나도 없어서(확인), 기본 설정(`true`)이면 `.sh` 파일이 CRLF로 바뀌고 컨테이너 안에서 도는 `compose/init-db.sh`·`compose/ops/*.sh`가 깨질 수 있습니다(추론, 미확인) |
| JDK 21 | 자바 서버 6개 | `JAVA_HOME` 설정. Maven은 `mvnw.cmd`가 받아 옴 |
| Node.js 22 | web | 이번 확인은 Node 22.24 |
| Python 3.12 (`py` 런처) | agent·ml·chat-server | booth는 3.10 문법만 써야 함(Jetson). 3.12에서 테스트 가능 |
| Docker Desktop | Compose 전체 실행, 자바 Testcontainers 통합 테스트 | 없으면 통합 테스트는 자동으로 건너뜀 |
| Git Bash 또는 WSL | `compose/init-env.sh`(bash + openssl), 각종 `scripts/*.sh` | 윈도우 기본 셸에서는 안 돕니다 |

### 4-1. 자바 서버 (gateway, auth_server, rental_server, capture_server, diagnostics_server, report_server)

```powershell
cd C:\work\gakdo\rental_server
.\mvnw.cmd verify            # 테스트 + JaCoCo 줄 커버리지 40% 관문
.\mvnw.cmd test              # 테스트만 빨리
.\mvnw.cmd spring-boot:run   # 실행 (PostgreSQL·RabbitMQ 주소 등은 환경 변수, 4-6 참고)
```

- 확인(12/30, 리눅스, Docker 없음): 6개 모두 `./mvnw -B verify` 결과를 아래 "4-7 이번 실행 결과"에 적었습니다.
- Testcontainers 통합 테스트는 `@Testcontainers(disabledWithoutDocker = true)`라 Docker가 없으면 건너뜁니다. GitHub Actions에서는 전부 돕니다.
- auth_server는 `TRACE_IT_LOCAL=1` + 로컬 PostgreSQL(`trace_it` DB) + Redis DB 15로 Docker 없이 통합 테스트 일부를 돌릴 수 있고, diagnostics_server는 `TRACE_IT_LOCAL=1`이면 진단 IT만 돕니다(기록, docs `review/tests.md`).
- 서버 하나만 단독 실행하면 DB·RabbitMQ·JWKS가 필요해서 실제로는 4-5의 Compose로 같이 띄우는 편이 쉽습니다.

### 4-2. 웹 (web)

```powershell
cd C:\work\gakdo\web
npm ci
npm run typecheck; npm test     # 검사
npm run build                   # 빌드
$env:VITE_USE_MOCK = "true"; npm run dev   # 서버 없이 MSW 목으로 화면 띄우기
```

- 확인(12/30, 리눅스): `npm ci` → `typecheck` 통과 → `npm test` 82개 파일 **584개 통과**.
- `VITE_USE_MOCK === "true"`일 때 목 서버를 켭니다(확인: `src/main.tsx`). 대회 발표용 화면도 이 목 모드로 찍었습니다(기록).
- 실서버에 붙일 때는 `VITE_API_BASE`. 그 밖의 빌드 변수: `VITE_ARCHIVED_FEATURES`(보관 기능 링크 숨김), `VITE_DEMO_CUSTOMER_EMAILS`, `VITE_PILOT_DASHBOARD_URL`.
- API 타입 다시 만들기: `npm run gen:api` (web 안의 `contracts/openapi/*.yaml` 사본에서 생성).
- 폰 카메라(getUserMedia)는 HTTPS에서만 됩니다.

### 4-3. 파이썬 레포 (agent, ml, chat-server, booth)

```powershell
cd C:\work\gakdo\chat-server
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m pytest -q
```

- 윈도우 "스마트 앱 컨트롤"이 가상환경의 `.exe`(예: `trace-agent.exe`)를 막은 적이 있습니다. 그럴 때는 `.\.venv\Scripts\python.exe -m trace_agent run`처럼 `python -m`으로 부릅니다(기록, 11/4).
- **agent**: 윈도우 진단은 실제로 됩니다(기록, 11/10 갤럭시 북에서 수집기 전부 정상, 페어링 코드 없이 진단만). 한 줄 설치: `& ([scriptblock]::Create((irm https://gakdo.site/agent.ps1))) <6자리 페어링 코드>`. 관리자 권한이면 SSD 수명까지 읽습니다. 개발 중에는 `python -m trace_agent run`. MCP 도구 테스트는 `pip install -e ".[dev,mcp]"`.
- **ml**: 학습·평가는 원래 윈도우 집 PC(RTX 4070 Ti, CUDA torch)에서 했습니다(기록). README의 `tune` 예시도 PowerShell 경로(`D:\trace\...`)로 적혀 있습니다. 배포 스크립트 테스트는 윈도우에서 건너뜁니다(bash·sha256sum 필요).
- **chat-server**: `trace-chat`(8080). 테스트는 Gemini·Ollama를 MockTransport로 바꿔 끼워 네트워크 없이 돕니다.
- **booth**: 테스트는 가짜 카메라·가짜 엔진이라 윈도우에서도 돌 것으로 봅니다(미확인). 하지만 **실제 부스 실행(`trace-booth serve`)은 윈도우에서 안 됩니다**: 카메라를 `/dev/v4l/by-path/...` 경로와 `v4l2-ctl`로 다루고, 탐지는 Jetson에서 만든 TensorRT 엔진을 씁니다. `TRACE_BOOTH_DETECTOR=none`(탐지 없이 흐름만)이나 `trace-booth bench --engine best.onnx`(ONNX로 같은 결과 맞춰 보기)는 GPU 없는 PC용 기능이지만 윈도우 카메라 지원은 없습니다(코드상 v4l2 전제, 윈도우 실행은 미확인).

### 4-4. 계약·매니페스트 검사 (contracts, gitops)

```powershell
cd C:\work\gakdo\contracts
python -m pip install yamllint check-jsonschema pyyaml jsonschema
yamllint -d "{extends: relaxed, rules: {line-length: {max: 160}}}" .
python scripts\check_breaking.py      # 직전 릴리스와 비교해 깨지는 변경 검사
python scripts\check_events.py
npx -y @redocly/cli@2 lint openapi\*.yaml
# scripts/check_diagnostics_examples.sh 는 bash 필요(Git Bash)
```

```powershell
cd C:\work\gakdo\gitops
kustomize build overlays/school | kubeconform -strict -summary -ignore-missing-schemas -kubernetes-version 1.33.0 -
# CI와 같은 버전: kustomize 5.7.1, kubeconform 0.7.0. scripts/check-no-secrets.sh는 bash 필요
```

(정확한 단계는 `contracts/.github/workflows/contracts-ci.yml`, `gitops/.github/workflows/validate.yml`과 같습니다. 윈도우 실행은 미확인)

### 4-5. 전체 시스템을 로컬에서 띄우기 (gitops Compose)

운영과 같은 파일로 노트북에서도 띄울 수 있습니다(기록: 11/2 첫 기동, 운영이 이 파일로 돔).

```bash
# Git Bash에서
cd gitops/compose
./init-env.sh              # .env를 만들고 빈 비밀 값을 무작위로 채움(JWT 키·체인 서명 키는 openssl로 생성). 커밋 금지
# .env에 PUBLIC_BASE_URL(예: http://localhost:8315)과 필요하면 ADMIN_EMAIL·DEMO_CUSTOMER_EMAIL·SMTP_* 를 채움
docker login ghcr.io       # GHCR 패키지가 비공개면 read:packages 토큰으로 한 번
docker compose up -d
docker compose ps          # minio-init이 Exited (0)이면 정상
docker compose exec ollama ollama pull qwen2.5:3b   # 챗봇 예비 모델, 처음 한 번
```

- 입구는 web nginx(기본 8315): `/` 화면, `/api/` gateway, `/trace-captures/`·`/trace-derived/` MinIO, `/agent.sh`·`/agent.ps1` 에이전트 설치 스크립트(GitHub 원본으로 302).
- 이미지 태그 기본은 `develop`. `TRACE_TAG=latest`면 main 릴리스, 앱 하나만 바꾸려면 `<앱>_TAG`(예: `CAPTURE_SERVER_TAG`).
- 처음부터 다시: `docker compose down -v`(데이터 전부 삭제).
- GHCR 이미지는 amd64만 있습니다(기록). 윈도우 x64 Docker Desktop은 그대로 돌 것으로 봅니다(미확인).
- 윈도우에서 이 Compose를 띄운 기록은 없습니다(미확인). 4-0의 줄바꿈 주의를 먼저 보세요.

### 4-6. 환경 변수 이름 (값은 적지 않음)

**Compose `.env`(gitops/compose, 확인: docker-compose.yml에서 추출)**

- 공개 주소·포트: `PUBLIC_BASE_URL`, `WEB_PORT`, `WEB_BIND`, `WEB_TRUSTED_PROXIES`(앞단 nginx IP. 잘못 넣으면 web이 뜨지 않음), `INFRA_BIND`, `RABBITMQ_HOST_PORT`, `RABBITMQ_MGMT_HOST_PORT`, `MINIO_HOST_PORT`, `MINIO_CONSOLE_HOST_PORT`
- 이미지 태그: `TRACE_TAG`, `GATEWAY_TAG`, `AUTH_SERVER_TAG`, `RENTAL_SERVER_TAG`, `CAPTURE_SERVER_TAG`, `DIAGNOSTICS_SERVER_TAG`, `REPORT_SERVER_TAG`, `INSPECT_WORKER_TAG`, `CHAT_SERVER_TAG`, `WEB_TAG`
- DB·브로커·저장소 비밀: `POSTGRES_PASSWORD`, `DB_USERNAME`, `DB_PASSWORD`, `RABBITMQ_USERNAME`, `RABBITMQ_PASSWORD`, `REDIS_PASSWORD`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`
- 인증·서명: `JWT_PRIVATE_KEY`(RS256), `CHAIN_SIGNING_KEY`(Ed25519, 비면 report-server가 안 뜸), `BOOTH_CLIENT_ID`, `BOOTH_CLIENT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `DEMO_CUSTOMER_EMAIL`, `DEMO_CUSTOMER_PASSWORD`
- 소셜 로그인(비우면 그 버튼이 숨음): `GOOGLE_CLIENT_ID`·`GOOGLE_CLIENT_SECRET`, `GITHUB_CLIENT_ID`·`GITHUB_CLIENT_SECRET`, 선택 `KAKAO_*`, `NAVER_*`
- 메일: `SMTP_USERNAME`, `SMTP_PASSWORD` (호스트·포트는 `infra.env`의 `SMTP_HOST`·`SMTP_PORT`)
- 챗봇: `GEMINI_API_KEY`, `GEMINI_MODEL`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OLLAMA_NUM_THREAD`, `OLLAMA_CPUS`, `OLLAMA_MEM_LIMIT`, `CHAT_RATE_LIMIT_PER_MINUTE`, `CHAT_DAILY_LIMIT_PER_IP`, `CHAT_DAILY_LIMIT_TOTAL`
- inspect-worker: `TRACE_ALIGN`, `TRACE_DETECT_CONF`, `TRACE_DETECT_THREADS`, `TRACE_DEVICE_MODEL`, `INSPECT_WORKER_CPUS`, `MODEL_METRICS`
- 기타: `SPRING_PROFILES_ACTIVE`, `INFLUX_TOKEN`(남아 있지만 InfluxDB는 안 씀)
- capture-server 검수 끄기(되돌림용): `REVIEW_REQUIRED=false`(기록)
- 비밀 아닌 주소(`compose/infra.env`): `POSTGRES_HOST/PORT`, `RABBITMQ_HOST/PORT/VHOST`, `MINIO_ENDPOINT`, `REDIS_HOST/PORT/DATABASE/KEY_PREFIX`, `SMTP_HOST/PORT`, `TRACE_CLIENT_IP_HEADER`, `*_SERVER_URL`(서버별 내부 주소)
- 운영 알림: 서버의 `~/.config/trace-ops.env`에 `TRACE_ALERT_WEBHOOK_URL`

**부스(Jetson `~/.config/trace-booth.env`, 확인: booth README·코드)**: `TRACE_API_URL`, `TRACE_BOOTH_CLIENT_ID`, `TRACE_BOOTH_CLIENT_SECRET`, `TRACE_BOOTH_UI_TOKEN`, `TRACE_BOOTH_CAM1`, `TRACE_BOOTH_CAM2`, `TRACE_BOOTH_PRESETS`, `TRACE_BOOTH_ENGINE`, `TRACE_BOOTH_DETECTOR`, `TRACE_BOOTH_DETECT_LIGHTS`, `TRACE_BOOTH_PREDETECT`, `TRACE_BOOTH_INSPECTION`, `TRACE_BOOTH_SHOTLIST`, `TRACE_BOOTH_KEEP_OPEN`, `TRACE_BOOTH_PARALLEL_CAPTURE`, `TRACE_BOOTH_WARMUP_FRAMES`, `TRACE_BOOTH_SIDE_CAM`, `TRACE_BOOTH_SIDE_ROTATE`, `TRACE_BOOTH_SIDE_PRESETS`, `TRACE_BOOTH_SIDE_EXCLUSIVE`, `TRACE_BOOTH_UPLOAD_WORKERS`, `TRACE_BOOTH_DATA_DIR`, `MINIO_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `TRACE_RAW_BUCKET`

**에이전트**: `TRACE_API_URL`, `TRACE_CODE`, `TRACE_AGENT_REF`(받을 태그, 기본 macOS `v0.3.0`·Windows `v0.2.0`), `TRACE_AGENT_HOME`, `TRACE_AGENT_SRC`, `TRACE_AGENT_PYTHON_URL`, `TRACE_AGENT_NO_SMARTCTL`, `TRACE_MCP_HOME`

**ML**: `TRACE_MODELS_ROOT`, `TRACE_MODEL_DIR`, `TRACE_MODEL_REGISTRY`, `TRACE_DETECT_WEIGHTS`, `TRACE_*_BUCKET`(RAW·CAPTURES·DERIVED·DATASETS·LABELS·MODELS), `TRACE_COMPOSE_DIR`, `TRACE_BOOTH_ENGINE`, `TRACE_BOOTH_PYTHON`, `TRACE_ALERT_WEBHOOK_URL`, `TRACE_RETRAIN_NOTIFY_IDLE`, 검수 재학습용 `CAPTURE_MINIO_ENDPOINT`·`CAPTURE_MINIO_ACCESS_KEY`·`CAPTURE_MINIO_SECRET_KEY`, 테스트용 `TRACE_ML_TEST_DB`·`TRACE_ML_TEST_AMQP`·`TRACE_CONTRACTS_DIR`. 자세한 것은 `ml/specs/002-dataset-builder/quickstart.md`

**챗봇(chat-server 단독)**: `GEMINI_API_KEY`, `GEMINI_MODEL`, `GEMINI_BASE_URL`, `GEMINI_TIMEOUT_SECONDS`, `GEMINI_COOLDOWN_SECONDS`, `GEMINI_ERROR_COOLDOWN_SECONDS`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OLLAMA_NUM_THREAD`, `OLLAMA_TIMEOUT_SECONDS`, `TRACE_API_URL`, `TRACE_API_TIMEOUT_SECONDS`, `CHAT_TRUSTED_PROXIES`, `CHAT_RATE_LIMIT_PER_MINUTE`, `CHAT_DAILY_LIMIT_PER_IP`, `CHAT_DAILY_LIMIT_TOTAL`, `APP_COMMIT`

### 4-7. 이번 실행 결과 (2026-12-30, 리눅스 컨테이너, 각 레포 develop, Docker 없음)

| 레포 | 명령 | 결과 |
| --- | --- | --- |
| web | `npm ci && npm run typecheck && npm test` | 통과, 584개 |
| booth | `ruff check . && pytest -q` (Python 3.12) | 통과, 264개 통과·1개 건너뜀 |
| ml | 같음 | 통과, 244개 통과·4개 건너뜀 |
| chat-server | 같음 | 통과, 48개 |
| agent | 같음 | **1개 실패**, 104개 통과·2개 건너뜀. 실패: `tests/test_install.py::test_jsonschema가_없는_새_파이썬이면_lib에_받아_쓴다`. 이 컨테이너에는 실제 노트북 정보가 없어 진단 JSON이 스키마 검사에서 떨어진 것으로 보임(환경 탓 추정, 미확인). 11/24 기록에서는 106개 통과였고 CI 결과는 미확인 |
| gateway | `./mvnw -B verify` (JDK 21) | 통과, 504개 |
| auth_server | 같음 | 통과, 87개 중 11개 건너뜀(Testcontainers) |
| rental_server | 같음 | 통과, 116개 중 12개 건너뜀 |
| capture_server | 같음 | 통과, 162개 중 6개 건너뜀 |
| diagnostics_server | 같음 | 통과, 85개 중 7개 건너뜀 |
| report_server | 같음 | 통과, 40개 중 1개 건너뜀 |

건너뛴 것은 모두 Docker가 필요한 통합 테스트입니다. JaCoCo 40% 관문도 6개 모두 통과했습니다. 숫자는 11/24 기록(docs `review/tests.md`)과 같습니다(ml만 tune 테스트가 늘어 233 → 244).

---

## 5. 완료 / 하다 만 것 / 남은 일

### 5-1. 완료한 기능 (기록 + 코드 존재 확인)

요구사항은 50개(기능 44 + 비기능 6)이고, 11/20 재감사에서 **44개 ✅ · 5개 ◐ · 1개 ⏸**입니다(docs `design/requirements-status.md`). 기능 단위로는 27개(`speckit/backlog.md`)로 나눴습니다.

- 출고 부스 빠른 검사(QUICK 12장)·전체 검사(FULL 28장), Jetson TensorRT 탐지(대회 모델 v004, 12장 탐지 2.53초), 실패 업로드 30초 재시도, 카메라 열어 두기(단계당 약 5초 → 0.3~0.5초)
- 촬영 세트·사전 서명 업로드·해시 대조, 사람 검수(확정·기각·놓친 흠집 직접 추가), 등급 A~D, 수령·반납 세트는 출고와 같은 검사 방식만 허용
- 해시 체인 봉인(Ed25519)·공개 검증 페이지·검증 QR, 봉인 영수증 메일, 진행률 SSE
- 폰 수령 촬영(수령 QR 하나로 로그인 + 렌탈 연결), inspect-worker(학교 서버, ONNX CPU)
- 반납 비교(5 mm)·반납 정산서(`settlement-rules-v2`, 저장하지 않고 읽을 때 계산)
- 진단 에이전트 macOS·Windows, 한 줄 설치(`gakdo.site/agent.sh`·`agent.ps1`, 태그 고정), 페어링·업로드·다시 하기(봉인 전), 점검 플래그
- 회원가입·메일 인증·비밀번호 재설정·탈퇴, 소셜 로그인(Google·GitHub 운영, 카카오·네이버는 키만 넣으면 켜짐), 소셜 가입자 비밀번호 없는 탈퇴(로그인 10분 안)
- 공개 보유 노트북 목록 `/devices`(3D 흠집 위치), 3D 리포트 전후 비교
- 사이트 도우미 챗봇(Gemini → Ollama), 사용자용 로컬 MCP `trace-mcp`
- 운영: Compose 무중단 자동 배포(3분)·커밋 SHA 확인·자동 되돌리기, 야간 백업, 장애 알림, 30분 바깥 점검 워크플로
- ML: 데이터셋 빌더, 기기 면 판정 평가기 `trace-ml evaluate`, 검수 결과 재학습 `review export`, 자동 재학습 `retrain auto`, Optuna 튜닝 `trace-ml tune`(12/6, develop에만)
- 계약 1.1.0 릴리스(11/20), 깨지는 변경 검사 CI
- 11/20 ERD 정규화 1단계(안 쓰기·NULL 허용·NOT VALID 제약), 11/24~26 모든 레포 테스트에 한국어 주석

### 5-2. 하다 만 것 (확인)

| 항목 | 지금 상태 | 근거 |
| --- | --- | --- |
| **develop → main 릴리스 2건** | contracts `#53`(비밀번호 재설정 두 경로의 429를 계약에 적음, 11/20)과 ml `#44`(`trace-ml tune`, 12/6)가 develop에만 있고 main에는 없음. 나머지 13개 레포는 main = develop | 확인: `git rev-list main..origin/develop` |
| **ERD 정규화 2단계(칸·표 삭제)** | **안 함.** rental V7(`booth_code.rental_id` DROP), diagnostics V7(`inspection_flag.checkpoint_id`·`diagnostic_run.raw_object_key` DROP), report V6(`manual_seal_log`의 rental_id·checkpoint_type·grade·seq DROP + `report_view` 표 DROP) 모두 없음. 지금 마지막 마이그레이션: rental V6, diagnostics V6, report V5, capture V9, auth V5. 끝나면 docs `design/ddl.md`에서도 칸을 지우고 `scripts/erd/render_*.py`로 ERD 그림을 다시 만듦 | 확인: 각 레포 `db/migration` 목록. 계획은 docs `design/erd-normalization.md` |
| 닫히지 않은 오래된 PR | docs `#11`(보드 WE1 행), docs `#16`(대회용 아키텍처 그림) 열린 채. 이미 다른 PR로 반영됐을 가능성이 커 닫을지 확인 필요(미확인) | 확인: GitHub API |
| 남은 작업 브랜치 | booth·web에 `claude/release-main-1125` 브랜치가 남아 있음(11/25 릴리스용, 지워도 되는지 미확인) | 확인 |
| 작업 보드 | docs `team/board.md`는 11/11 이후 갱신이 멈춰 일부 행이 "진행·리뷰"로 남아 있음(WE2·WE3·WE4·ML2·G1 등). 실제로는 11/9~11/13에 대부분 끝남(`decisions.md`, `requirements-status.md` 기준) | 확인: 파일 내용 |
| 파일럿 등록 | API(rental_server #17)는 있고 웹 화면은 없음 | 기록 |
| 3D 핀 위치 | web `laptop3d`의 FRAME은 지금 부스 화각을 가정한 값이라 실제 부스 사진으로 보정해야 함 | 기록(decisions 11/8) |

### 5-3. 남은 일 (제안 우선순위, 사람이 다시 정해야 함)

대회·리뷰는 끝났고 그 뒤 목표는 정해진 기록이 없습니다. 아래 순서는 이 인수인계를 쓰며 제안하는 것입니다.

1. **GitHub 조직·계정 상태 확인.** 11/18 민서 계정 정지, 11/19 GAKDO 조직 flagged 기록이 있습니다. 12/30 이 세션에서는 15개 레포 모두 읽기(`git ls-remote`)와 PR 조회가 됐고 docs 레포는 public으로 보입니다. 조직 플래그가 풀렸는지, 다른 팀원 계정이 보이는지는 미확인.
2. **운영 서버 상태 확인.** 학교 서버에서 `bash ~/gitops/compose/ops/autodeploy.sh status`. 학교 서버 사용 기간이 끝났는지도 미확인. 계속 쓸 거면 `.env`·백업을 사람이 챙겨야 합니다.
3. **develop → main 릴리스**(contracts #53, ml #44). 각 레포 `CHANGELOG.md`를 쓰고 release PR. 계약은 버전·태그 규칙(spec 1.1.x)을 따릅니다.
4. **ERD 정규화 2단계.** develop 머지가 곧 운영 DB 마이그레이션이므로 사람 확인을 먼저 받습니다(7장 규칙).
5. **리뷰에서 인정한 약점 고치기**(docs `review/README.md` 3장 표): ① 트랜잭셔널 아웃박스 없음(DB 커밋 뒤 브로커 커밋 전에 죽으면 이벤트 유실) ② DB 계정 하나를 서버 5개가 공유(서버별 역할·MinIO 키·RabbitMQ 계정 분리 = NFR-03) ③ develop = 운영, 스테이징 없음 ④ 응답 본문을 OpenAPI로 검증하는 테스트 없음 ⑤ 리프레시 토큰 재사용 탐지 없음, 요청 제한이 Redis 장애 시 fail-open, web nginx 보안 헤더(CSP·HSTS) 없음 ⑥ 에이전트 설치 스크립트 소스에 체크섬·서명 없음.
6. **문서 정리.** 레포 13곳 `CONTRIBUTING.md`의 브랜치 표가 옛 설계("develop 배포 없음, main = 클러스터 배포")라 실제와 다름 → 고치기. 헌법(`speckit/constitution.md`)의 "이벤트 5종"(실제 7종), "비밀은 Rancher Secret"(실제 Compose `.env`), "배포는 GitOps·Argo CD"(실제 autodeploy) 문구도 늦음. 바꾸면 12개 레포의 `.specify/memory/constitution.md` 사본도 같이.
7. **측정이 남은 수용 기준**: NFR-01 촬영~저장 10회 실측, FR-INS-02 실사진 정합 오차.
8. **모델 데이터 넓히기**: 학습 데이터가 MacBook Air M2 한 기종·한 색, 찍힘·긁힘 위주. 평가가 사진 단위라 흠집 크기별 놓침은 잰 적 없음.
9. report_server 테스트 보강(11/20 커버리지 59.6%로 가장 낮음), web Vitest 커버리지 임계값 추가.

---

## 6. 주요 결정과 이유 (요약, 원문은 docs `decisions.md`)

| 날짜 | 결정 | 이유 |
| --- | --- | --- |
| 10/30~11/1 | 서버를 업무 서버 5개 + gateway로 나누고, 서버끼리는 REST 대신 RabbitMQ 이벤트(`trace.events`)로만 잇는다. DB는 PostgreSQL 하나를 서버별 스키마로, 서버 사이 FK 없음 | 바뀌는 속도가 다름(해시 체인은 고정, 사진·AI는 매일 바뀜), 신뢰 경계(report는 이벤트로 받은 값만 봉인), 장애 격리 |
| 11/1 | ID는 밖으로 `publicId`(NanoID 21자), 안은 bigint. UUID 쓰지 않음 | 순번 노출 방지, UUID보다 짧음 |
| 11/3 | **계약 1.0.0 고정**, 이후 더하는 변경만 | 세 명이 목으로 동시에 개발하려고 |
| 11/3 | **MVP 재조정**: 부스 12장 → Jetson 판정 → 관리자 화면을 먼저 끝까지, 나머지는 순서만 미룸 | 27개 기능을 동시에 하면 11/10에 아무 흐름도 안 돌 위험 |
| 11/3 | **쿠버네티스 클러스터 대신 학교 서버 Docker Compose 하나**, 공개 주소 gakdo.site(강사님 nginx) | 클러스터 준비가 늦고 학교 자원 권한을 못 받음. 매니페스트는 CI로만 계속 검증 |
| 11/3 이후 | **운영 = develop 이미지**(develop 머지 = 3분 안에 운영 배포), main은 릴리스 태그 기록용 | 하루에도 여러 번 실서버 확인이 필요. 커밋 SHA 확인·자동 되돌리기·`pause`로 보완 |
| 11/5 | 부스 판정 시간 목표 30초·한도 60초 | 합성 모델 실측이 30초를 넘을 수 있어서 |
| 11/7 | 기종은 MacBook Air M2(`MBA13-M2`) 하나로 마감 | 빌린 15대가 모두 같은 기종 |
| 11/7 | 모델은 mAP가 아니라 "이 면에 흠집이 있나"(기기 면 판정)로 고르고, 검증은 기기 단위(검증 3대·학습 12대)로 뗀다 | mAP가 부스 판정과 따로 놀았음. 사진이 섞이면 같은 흠집을 외운 걸 성능으로 착각 |
| 11/8 | **AI는 후보만 넓게(conf 0.25), 사람이 확정한 흠집만 등급·봉인에 씀** | 놓친 흠집은 되돌릴 수 없지만 오탐은 사람이 지울 수 있음 |
| 11/8~9 | 대회 모델 **v004**, 학교 서버와 Jetson은 언제나 같은 모델 버전 | 시점마다 모델이 다르면 "모델 때문에 흠집이 생긴 것처럼 보인다"는 분쟁 |
| 11/8 | 수령 QR 하나로 로그인 + 렌탈 연결(계정 연결용 QR 따로 안 만듦) | 시연에서 QR이 두 개면 헷갈림 |
| 11/8 | **InfluxDB 안 씀**(넣었다가 되돌림), 진단 추이는 PostgreSQL 조회 | 민서 재확인, 학교 InfluxDB는 내부망 전용 |
| 11/8 | 보안 점검에서 바로 고칠 것만 고치고 시연 흐름을 깨는 것(서비스별 DB 계정 분리 등)은 미룸 | 프리즈 직전 |
| 11/10 | 소셜 로그인 Google·GitHub 필수, 고객만, 이메일 필수 | 대회 시연 |
| 11/10 | 챗봇은 Gemini 무료 API 먼저, 실패·한도 시 Ollama. 읽기만(사용자 토큰으로 GET만), 일련번호는 뒤 4자리만 외부로 | 비용 0, 개인정보 |
| 11/10 | 반납 정산은 반납 시점 신규 흠집만, 저장하지 않고 규칙표로 계산, 규칙 버전 기록 | 누구나 같은 결과를 재현 |
| 11/12 | 비밀번호 없는 소셜 가입자는 로그인 10분 안이면 비밀번호 없이 탈퇴 | 탈퇴 요구사항을 소셜 가입자에게도 |
| 11/13 | 수령·반납은 출고와 같은 검사 방식만, 봉인 전이면 진단 다시 하기 | 비교할 면이 맞아야 함, 충전기 없이 찍힌 진단 고치기 |
| 11/13 | **코드 프리즈.** 이후 머지는 문서·README·SonarQube 정리·정규화·테스트 주석·튜닝(ml #44)만 | 대회 |
| 11/20 | DB 변경은 "추가 먼저, 삭제는 다음 배포"(정규화 1단계/2단계) | 자동 되돌리기는 코드만 되돌림 |

---

## 7. 시도했다가 실패하거나 되돌린 것, 알려진 문제

### 7-1. 시도했다가 접은 것 (기록)

- **쿠버네티스(Rancher·Argo CD·Cloudflare Tunnel)**: 11/3에 중단. `gitops/base`·`overlays`·`argocd`는 남아 있지만 운영에 안 씀. 앱 레포의 `deploy.yml`(main → gitops 태그 → Argo CD)도 실제로는 안 쓰는 경로.
- **InfluxDB·Grafana 파일럿 대시보드**: diagnostics_server #9로 넣었다가 #10으로 되돌림. 다시 넣지 않기로 함. 대신 관리자 '성능' 화면.
- **모델 실험**: AI Hub 사전학습만 쓴 모델은 깨끗한 면까지 전부 오탐. 100에포크 학습은 학습 기기를 외움. 백본 고정(`--freeze 10`)은 모든 자국을 scratch로 부름. 증강만 한 v002는 깨끗한 면 4개를 다 오탐 → "AI 후보 + 사람 검수"로 전환.
- **카메라 값**: 실시간 보기에는 조명별 프리셋이 적용되지 않고 사진에만 적용됨. 카메라 2대 + 옆면 카메라를 한 USB2에 물리면 대역폭이 모자라 끊김 → 전원 USB 허브 필요, `TRACE_BOOTH_SIDE_EXCLUSIVE=1`로 번갈아 염.
- **부스 속도**: 처음엔 촬영 단계마다 약 9초(카메라를 매번 열고 워밍업 10장) → 동시 촬영(#50), 워밍업 4장, 카메라 열어 두기(#61)로 줄임. 문제가 생기면 `TRACE_BOOTH_KEEP_OPEN=0`, `TRACE_BOOTH_PARALLEL_CAPTURE=0`으로 예전 방식.
- **학교 망**: Jetson에서 pypi.org가 막힘 → 에이전트 설치 스크립트는 카카오 미러로 다시 받음, Jetson은 `--system-site-packages` 가상환경.
- **CodeRabbit 자동 리뷰**: 11/20부터 "별 10개 미만 레포는 자동 리뷰 안 함"으로 꺼짐(수동 `@coderabbitai review`만).

### 7-2. 알려진 버그·주의점

| 내용 | 상태 |
| --- | --- |
| agent 테스트 1개가 이 리눅스 컨테이너에서 실패(4-7) | 원인 추정만, 미확인 |
| Jetson의 `~/start-booth.sh`는 v004 엔진 경로를 박아 둔 옛 스크립트. 운영은 `TRACE_BOOTH_ENGINE=~/trace-models/current/best.engine trace-booth serve`(ml `deploy-jetson.sh`가 `current` 링크를 바꿈) | 기록(11/13). 스크립트를 고쳤는지 미확인 |
| Jetson에 ssh 비대화형으로 부스를 띄우면 PATH에 `~/.local/bin`(v4l2-ctl)이 없어 촬영이 503 | 기록(11/6). 대화형 셸이나 PATH를 직접 넣어 실행 |
| 옆면 정합 사진 띠에 검은 대각선 자국이 보임(서버 쪽 정합) | 기록(11/13, A에게 전달). 고쳤는지 미확인 |
| 3D 리포트 흠집 핀 위치가 가정한 화각 기준(5-2) | 기록 |
| gateway 요청 제한은 Redis가 죽으면 막지 않고 통과(fail-open) | 기록(11/20 리뷰) |
| 이벤트 발행이 아웃박스가 아님(작은 유실 창). 되살리는 길: 관리자 수동 봉인·등급 다시 매기기·진단 다시 하기 | 기록 |
| 자동 배포가 되돌린 뒤 같은 서비스를 손으로 `docker compose up -d` 하면 실패한 새 이미지가 뜸 → 고친 이미지가 올라온 뒤에 손으로 다시 띄움 | 기록(gitops README) |
| 운영 `.env`의 `WEB_TRUSTED_PROXIES`는 docker 네트워크를 다시 만들면 게이트웨이 IP가 바뀌어 다시 확인해야 함 | 기록(11/10) |
| 에이전트를 고치면 새 태그(예: v0.3.1)를 만들고 web nginx의 302 대상도 같이 바꿔야 함(설치 스크립트가 태그로 고정) | 기록 |
| Windows 스마트 앱 컨트롤이 가상환경 exe를 막음 → `python -m`으로 실행 | 기록 |
| 레포에 `.gitattributes`가 없어 윈도우 CRLF 변환 위험(4-0) | 확인(파일 없음), 영향은 미확인 |
| 이 세션·민서 맥 VM 등 클라우드 쪽에서는 gakdo.site 바깥 접속이 막혀 ping 확인을 못 했음 | 기록(11/20), 12/30도 같음 |

---

## 8. 규칙 (각 레포 CLAUDE.md·헌법에서 옮김)

다음 AI도 아래를 그대로 따르세요. 원문은 각 레포 `CLAUDE.md`와 `.specify/memory/constitution.md`(원본 docs `speckit/constitution.md`)입니다.

### 8-1. 꼭 지킬 것

1. **계약(API·이벤트·진단 JSON·코드 값)을 바꿔야 하면 코드를 고치지 말고 멈추고 사람에게 알린다.** 계약 PR을 contracts에 먼저 머지하고 그 버전을 쓰는 PR을 낸다. 1.0.0 고정 뒤에는 깨지는 변경(필드 삭제·이름 변경·값 삭제) 금지, 더하는 변경만. (11/10부터 OAuth·MCP·챗봇·AI 기능은 민서가 계약 PR을 직접 만들어도 되게 완화했지만, 계약 머지 전 팀에 한 줄 알림.)
2. **비밀번호·토큰·키·학번을 코드·문서·커밋·채팅·로그에 넣지 않는다.** 설정은 환경 변수로 받는다. gitleaks와 `scripts/check-no-secrets.sh`를 통과해야 한다.
3. 코드 값(면·조명·카메라·클래스·등급·시점)은 `contracts/codes.yaml`만 참조하고 복사하지 않는다. DB에는 CHECK 제약으로 넣는다.
4. 서버는 자기 스키마만 읽고 쓴다. 서비스 간 FK 금지, 다른 서비스 ID는 값으로만.
5. 원본 사진은 덮어쓰거나 지우지 않고, 봉인된 시점 기록은 바꾸지 않는다. 읽지 못한 값은 0이 아니라 `null` + 사유.
6. **develop 머지 = 운영 배포**이므로, 운영 DB에 닿는 Flyway 마이그레이션은 머지 전에 사람 확인. 마이그레이션은 새 파일만 더하고(`V<번호>__<설명>.sql`), 칸 삭제는 다음 배포로.
7. 챗봇은 읽기만 한다(사용자 토큰으로 GET만, 무언가를 바꾸는 API 금지).
8. CI(테스트·비밀값 검사·이미지 빌드)가 초록이 아니면 머지하지 않는다. 사람 승인은 0명으로 운영했고, 필수 검사가 초록이면 본인이 머지.

### 8-2. 코드 컨벤션

- 커밋: `<종류>(<범위>): <내용>`, 종류는 feat·fix·refactor·test·docs·chore·ci. **문서·PR·주석은 한국어.**
- PR 하나 = 백로그 기능 하나(코드 400줄 넘으면 나눔). PR 본문에 백로그 ID·요구사항 ID(예: FR-RNT-05)·테스트 방법.
- 브랜치: `develop`에서 따서 `develop`으로 PR(docs는 `main`). Spec Kit은 `feature/<번호>-<이름>`.
- 이름: 레포 `_server`, 서비스·이미지 `-server`.
- 자바: 패키지 `com.gakdo.trace.<서비스>.<기능>` 아래 `api`·`application`·`domain`·`infra`. DTO는 `record`(`XxxRequest`·`XxxResponse`), 엔티티를 API로 내보내지 않음. 생성자 주입, `@Transactional`은 application에만. 도메인 예외는 `@RestControllerAdvice` 한 곳에서 Problem Details. 테스트 이름은 수용 기준 문장. Testcontainers는 `@Testcontainers(disabledWithoutDocker = true)`.
- 파이썬: `src/<패키지>/`, 테스트 `tests/`. 외부 명령·장치·네트워크는 함수 하나로 감싸 테스트에서 바꿔 끼움. ruff 통과, 타입 힌트 필수, 데이터는 dataclass. **booth는 Python 3.10 문법만**(3.11 이후 문법 금지).
- 웹: `src/features/<기능>/`, 공통 `src/shared/`, 컴포넌트 PascalCase, 훅 `useXxx`. TypeScript `strict`, `any` 금지. API 타입은 contracts에서 생성한 것만. 서버 상태는 TanStack Query. **토큰은 메모리에만(localStorage 금지).** 375px·1280px 둘 다 확인.
- YAML·JSON 2칸 들여쓰기, 키 camelCase(쿠버네티스 매니페스트는 쿠버네티스 규칙). JSON 시각은 ISO 8601 + 오프셋, REST 오류는 RFC 9457, 메시지마다 `schemaVersion`.
- 품질 관문: 자바 `./mvnw verify`(JaCoCo 40%), 웹 `npm run typecheck && npm test`, 파이썬 `ruff check . && pytest`(booth·agent·ml·chat-server CI는 커버리지 70%).

### 8-3. 개발 흐름 (Spec Kit)

새 기능은 레포마다 `/speckit-specify` → `/speckit-clarify` → `/speckit-plan`(각 레포 CLAUDE.md의 "계획에 줄 기술 설명"을 붙여 넣음) → `/speckit-tasks` → `/speckit-analyze` → `/speckit-implement` → `/speckit-converge`로 만들고, `specs/<번호>-<이름>/` 문서를 같은 PR에 넣었습니다. Spec Kit 명령은 Claude Code용이므로 다른 AI에서는 같은 순서(명세 → 질문으로 빈 곳 메우기 → 계획 → 작업 목록 → 일관성 점검 → 구현 → 남은 것 확인)를 손으로 따라 하면 됩니다. 11/6 이후 추가 기능 20건 남짓은 명세 없이 CHANGELOG·decisions·PR로만 남겼습니다.

### 8-4. 더 이상 따르지 않는 규칙

- **스탠드업(`/trace-standup start`·`end`)은 11/19에 민서가 중단시켰습니다.** 각 레포 CLAUDE.md에는 "세션을 시작하면 먼저 `/trace-standup start`"라는 문구가 아직 남아 있지만 따르지 않습니다. docs `team/standup`에 더 쓰지 않습니다.
- 헌법의 "배포는 GitOps(Argo CD)", "비밀은 Rancher Secret", "이벤트 5종" 문구와 레포별 `CONTRIBUTING.md`의 "main = 배포" 표는 옛 설계입니다(5-3의 6번).

### 8-5. 사람과 일하는 방식 (민서)

- 설명·답변·제목은 **한국어로**.
- 확신이 없으면 만들지 말고 먼저 묻는다.
- "어때?"처럼 의견을 물으면 의견만 답하고, 고치라고 할 때까지 파일을 바꾸지 않는다.
- 민서의 개발 환경은 **윈도우**입니다.
- 팀 결정은 docs `decisions.md`에 날짜와 함께 남긴다.

---

## 9. 더 읽을 곳 (모두 이 레포 안)

| 알고 싶은 것 | 파일 |
| --- | --- |
| 전체를 한 장으로(숫자·흐름·약점) | `review/README.md` |
| 레포별 테스트 명령·건너뛰는 테스트 켜는 법 | `review/tests.md` |
| 요구사항별 구현 위치·상태 | `design/requirements-status.md` |
| 테이블 정의·ERD | `design/ddl.md`, `design/erd-logical.svg`, `design/erd-physical.svg`, `design/erd-normalization.md` |
| REST API 요약 | `design/rest-api-v0.md` (원본은 contracts `openapi/`), 문서 https://gakdo.github.io/docs/api/mvp.html |
| 아키텍처·배포 | `architecture.md`, `cicd.md`, `review/architecture.md`, gitops `README.md` |
| 결정 기록 | `decisions.md` |
| 모델 실험 수치 | `contest/metrics/M3.md`, ml `README.md` "탐지 모델 실험 기록" |
| 부스 설치·카메라·조명 | booth `README.md`, booth `capture/README.md`, docs `booth/README.md` |
| 기능 목록과 의존 순서 | `speckit/backlog.md` |
