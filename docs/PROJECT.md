# blog — 프로젝트 개요

## 1. 목표

velog 같은 블로그 서비스를 만들어 **실제 배포까지** 해본다.

- 목적은 서비스의 성공이 아니라 **학습**이다. 처음부터 배포까지 끝까지 가보는 경험을 얻는 것이 목표다.
- 오랜만에 직접 코드를 쓰는 것이므로 **기초부터 다시 익힌다**는 전제로 진행한다.
- 역할 분담
  - **프론트엔드**: Claude가 작성한다.
  - **백엔드, 그리고 프론트와 백엔드를 연결하는 부분**(API 설계, CORS, 인증 헤더, 에러 처리 등): 직접 작성하며 학습한다.

## 2. 범위

### 1차 범위 (MVP)
- 회원가입 / 로그인 (JWT)
- 마크다운 글 작성, 수정, 삭제
- 글 목록, 글 상세
- 태그
- 댓글
- 이미지 업로드
- 좋아요, 메인 페이지에서 좋아요 수 기준 정렬

### 범위 밖 (나중에)
- 팔로우, 시리즈, 검색, 알림, 소셜 로그인

## 3. 이름

| 항목 | 값 |
|---|---|
| 서비스 / 저장소 이름 | `blog` |
| groupId | `io.github.ljuziumks` |
| 루트 패키지 | `io.github.ljuziumks.blog` |

## 4. 기술 스택

| 영역 | 선택 | 상태 |
|---|---|---|
| 언어 | Kotlin | 확정 |
| 백엔드 프레임워크 | Spring Boot 4.x + Spring WebFlux, **코루틴(suspend 함수) 중심** | 확정 |
| JDK | 21 (LTS), Eclipse Temurin 배포판 (SDKMAN으로 설치) | 확정 |
| 빌드 | Gradle (Kotlin DSL) | 확정 |
| DB | MongoDB | 확정 |
| 테스트 | JUnit 5, WebTestClient, Testcontainers(통합 테스트), MockK(단위 테스트) | 확정 |
| 프론트엔드 | React + Vite + TypeScript (SPA), Node.js LTS (nvm으로 설치) | 확정 |
| 컨테이너 | Docker, 로컬 개발환경은 Docker Compose | 확정 |
| CI/CD | GitHub Actions | 확정 |
| 클라우드 | AWS 또는 NCP | 배포 단계에서 결정 |
| 오케스트레이션 | 1차 배포는 Docker Compose. 쿠버네티스는 이후 별도 학습 단계에서 검토 | 보류 |

## 5. 스택을 이렇게 고른 이유

### Kotlin + WebFlux + 코루틴
- 실무에서 써본 스택이라 감을 되찾기 좋다.
- Mono/Flux 체인 대신 `suspend` 함수를 쓰면, 논블로킹으로 동작하면서도 코드를 위에서 아래로 읽히는 순차 코드처럼 쓸 수 있다. 리액티브의 동작 원리는 유지하면서 읽기 어려운 연산자 체인은 줄일 수 있다.
- 그래도 내부는 여전히 Reactor로 돌아간다. Security, WebFilter 같은 곳에서는 Mono/Flux와 코루틴 사이를 변환하는 일이 생긴다. 이 경계를 다루는 법도 학습 대상이다.

### MongoDB
- 자격증(DBA, Data Modeler) 준비와 바로 연결된다.
- 글, 태그, 댓글, 좋아요는 "임베드할지, 참조할지", "카운터를 비정규화할지, 집계로 계산할지" 같은 MongoDB 모델링 질문을 직접 겪어보기 좋은 도메인이다.
- Spring Data MongoDB Reactive가 코루틴용 리포지토리(`CoroutineCrudRepository`)를 지원한다.

### React + Vite + TypeScript (SPA)
- 프론트엔드와 백엔드가 완전히 분리된다. 브라우저가 API를 직접 호출하므로 CORS, JWT 전달, 401/403 처리 같은 **연결 지점이 그대로 드러난다**. 이 부분이 이번 프로젝트의 핵심 학습 대상이다.
- 빌드 결과물이 정적 파일이라 nginx 하나로 서빙할 수 있어 배포가 단순하다.
- Next.js(SSR)는 Next 서버가 백엔드를 대신 호출하면서 경계가 흐려지고, 배포 대상도 하나 늘어나기 때문에 선택하지 않았다.
- 대가: SEO가 약하다. 학습 목적에서는 문제가 되지 않는다.

### 모노레포 + 단일 모듈 + 기능별 패키지
- 혼자 하는 프로젝트이므로 Compose와 CI 설정을 한 저장소에서 관리하는 편이 단순하다.
- 멀티모듈은 의존 방향을 강제한다는 장점이 있지만, 초반부터 학습의 초점이 Gradle로 옮겨간다. 필요해지면 나중에 별도 단계로 나눈다.
- 기능별 패키지(`post/`, `user/` ...)를 쓰면 한 기능에 관련된 코드가 한 곳에 모인다.

### Spring Boot 4.x + JDK 21
- 앞으로 오래 쓸 기준선이다. Kotlin 2.x 지원이 가장 좋다.
- 대가: 검색되는 자료 중에는 3.x 기준이 많다. 설정이 다르게 동작하면 버전 차이부터 의심한다.

### Testcontainers
- 테스트가 실제 MongoDB에서 돌아가므로 인덱스, 집계, 트랜잭션이 운영 환경과 똑같이 동작한다.
- 대가: 테스트를 실행하는 곳에 Docker가 필요하다. 첫 실행이 느리다.

## 6. 디렉터리 구조 (예정)

```
blog/
├── backend/                  # Spring Boot (단일 Gradle 모듈)
│   └── src/main/kotlin/io/github/ljuziumks/blog/
│       ├── common/           # 공통 설정, 에러 처리
│       ├── user/
│       ├── auth/
│       ├── post/
│       ├── comment/
│       ├── like/
│       └── image/
├── frontend/                 # React + Vite + TypeScript
├── docs/
├── docker-compose.yml
└── .github/workflows/
```

## 7. 해당 단계에서 결정할 사항

| 항목 | 결정 시점 |
|---|---|
| 글 목록 페이지네이션 방식 (offset vs 커서) | 글 목록 단계 |
| 토큰 저장 위치, Refresh Token 사용 여부 | 프론트 인증 연결 단계 |
| 댓글 모델링 (임베드 vs 별도 컬렉션) | 댓글 단계 |
| 좋아요 수 집계 방식 (비정규화 카운터 vs 집계) | 좋아요 단계 |
| 이미지 저장 위치 (로컬 볼륨 / MinIO / 오브젝트 스토리지) | 이미지 업로드 단계 |
| 클라우드 (AWS vs NCP) | 배포 단계 |
