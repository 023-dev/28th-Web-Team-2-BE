# looky-server

YAPP 28기 Web 2팀 **Looky**의 백엔드 서버입니다.
친구가 응답한 설문을 바탕으로 조하리의 창 4분면 분석과 캐릭터 이미지를 생성하고 조회합니다.

- 프로젝트 소개: [YAPP 28기 Looky & 장보고](https://www.yapp.co.kr/project/28th/looky-jangbogo)

## 기술 스택

- **Language & Framework**: Java 25, Spring Boot 4.1.0, Spring MVC, Spring Data JPA
- **Database**: MySQL, Flyway (로컬 환경은 H2 MySQL 모드)
- **External**: OpenAI API (`gpt-5.4-mini`, `gpt-image-2`), AWS S3 (Presigned URL 24시간 만료)
- **Docs**: springdoc-openapi (`2.8.9`), Swagger UI
- **Test**: JUnit 5, Spring Boot Test

## 모듈 구조

Gradle 멀티모듈 구조로 도메인 로직과 외부 연동을 분리합니다.

| 모듈 | 역할 |
| --- | --- |
| `looky-common` | 공통 계약과 유틸리티 |
| `looky-core` | 설문·질문·응답·결과·캐릭터팩 도메인 모델, 애플리케이션 서비스, 포트 인터페이스 |
| `looky-infrastructure` | JPA 영속성 어댑터, Flyway 마이그레이션(`V1`~`V11`), OpenAI 클라이언트, S3 저장소·Presigned URL 서명기, 결과 생성 스케줄러 |
| `looky-api` | REST 컨트롤러, 요청·응답 DTO, CORS·OpenAPI·정책 설정, 실행 진입점 |

의존 방향은 `looky-api → looky-core → looky-common`, `looky-infrastructure → looky-core → looky-common`입니다. `looky-api`는 `looky-infrastructure`를 `runtimeOnly`로 참조합니다.

## 주요 API

| Method | Path | 설명 |
| --- | --- | --- |
| `POST` | `/api/v1/surveys` | 설문 생성 |
| `POST` | `/api/v1/surveys/{surveyCode}/submissions` | 설문 응답 시작 |
| `POST` | `/api/v1/submissions/{submissionId}` | 설문 응답 제출 |
| `GET` | `/api/v1/surveys/{surveyCode}/status` | 설문 상태 및 결과 생성 단계 조회 |
| `GET` | `/api/v1/surveys/{surveyCode}/result` | 조하리의 창 4분면 결과 및 이미지 조회 |

## 결과 생성 흐름

- `ResultGenerationScheduler`가 기본 `60000ms` 간격으로 생성 대상 설문을 확인합니다(최대 `3`회 시도).
- 텍스트 분석(`gpt-5.4-mini`)과 결과 이미지(`gpt-image-2`)를 생성한 뒤 S3에 저장하고 Presigned URL로 제공합니다.
- 로컬·테스트 프로필에서는 실제 외부 호출 대신 테스트용 클라이언트와 저장소를 사용합니다.

## 로컬 실행 및 검증

### 테스트 실행

```bash
./gradlew check
```

### 로컬 서버 실행

`local` 프로필은 인메모리 H2(MySQL 호환 모드)와 Flyway 마이그레이션을 사용합니다.

```bash
SPRING_PROFILES_ACTIVE=local ./gradlew :looky-api:bootRun
```

- Swagger UI: `/swagger-ui/index.html`
- OpenAPI 명세: `/v3/api-docs`

## 운영 환경 변수

운영 컨테이너는 `SPRING_PROFILES_ACTIVE=prod`로 실행합니다. 전체 목록과 설명은 [`docs/deployment/production-env.md`](docs/deployment/production-env.md)를 확인합니다.

- 필수: `SPRING_PROFILES_ACTIVE=prod`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `OPENAI_API_KEY`, `LOOKY_RESULT_S3_BUCKET`, `AWS_REGION`
- 선택: `DB_DRIVER_CLASS_NAME` (기본값 `com.mysql.cj.jdbc.Driver`)

## 관련 문서

- [`docs/deployment/production-env.md`](docs/deployment/production-env.md): 운영 환경 변수
- [`docs/superpowers/`](docs/superpowers/): 기능별 설계 문서와 구현 계획
- [`docs/handoffs/`](docs/handoffs/): 작업 핸드오프 기록
