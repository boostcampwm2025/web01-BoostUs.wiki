## 1. Status (상태)

- 상태: ✅ Accepted
- 작성자: [LimSR12](https://github.com/LimSR12)

## 2. Context (배경)

BoostUs 프로젝트는 초기 개발 단계에서 `docker-compose` 기반 환경을 사용하고 있다.  
기존 구성은 개발 편의성에는 적합했으나, 배포 환경으로 사용하기에는 다음과 같은 문제가 있었다.

- backend / frontend 컨테이너가 매 실행 시마다
  - `npm install`
  - `pnpm install`
  을 수행한다.
- 컨테이너 재시작 또는 배포 시마다 의존성 설치가 반복된다.
- 배포 시간이 길어지고, 네트워크·패키지 문제로 실패 가능성이 존재한다.
- 개발 환경과 배포 환경의 경계가 명확하지 않다.

이에 따라 **개발용과 배포용 환경을 명확히 분리**하고,  
배포 환경에서는 **사전에 빌드된 Docker 이미지**를 사용하는 구조가 필요했다.

## 3. Decision (결정)

- 개발 환경과 배포 환경을 분리한다.
  - 개발용: `docker-compose.dev.yml`
  - 배포용: `docker-compose.prod.yml`
- 배포 환경에서는 Dockerfile로 빌드된 이미지를 실행한다.
- CI 단계에서 Docker 이미지를 빌드하고 GHCR에 push한다.
- CD 단계에서 서버에서 이미지를 pull한 뒤 `docker compose up`으로 실행한다.
- GitHub Actions 기반 CI/CD 파이프라인을 구성한다.

## 4. Rationale (근거)

### 4.1 개발 / 배포 환경 분리

- 개발 환경
  - 빠른 코드 수정과 핫 리로드가 중요하다.
  - 의존성 설치가 상대적으로 자주 발생해도 무방하다.
- 배포 환경
  - 실행 속도와 안정성이 가장 중요하다.
  - 컨테이너 실행 시 의존성 설치가 발생하지 않아야 한다.

따라서 다음과 같이 분리한다.

- `docker-compose.dev.yml`
  - 기존 개발용 구성 유지
- `docker-compose.prod.yml`
  - Dockerfile로 빌드된 이미지만 실행
  - install 단계 없음

### 4.2 CI 파이프라인 설계 (이미지 빌드 & Push)

CI는 Docker 이미지를 생성하는 책임만 가진다.

**트리거**

- `pull_request` (dev, main 브랜치)

**실행 항목**

- Backend Docker 이미지 빌드
- Frontend Docker 이미지 빌드
- GitHub Container Registry(GHCR)에 이미지 push

이를 통해 다음을 보장한다.

- 모든 배포 이미지는 동일한 빌드 과정을 거친다.
- 서버 환경과 무관하게 재현 가능한 이미지가 생성된다.

### 4.3 CD 파이프라인 설계 (배포)

CD는 서버에서 이미지를 실행하는 책임만 가진다.

**배포 흐름**

1. NCP 서버에 SSH 접속
2. GHCR 로그인
3. Docker 이미지 pull
  ```
  docker pull "$FE_IMAGE"
  docker pull "$BE_IMAGE"
  ```

4. 배포용 compose 실행
  ```
  docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
  ```


이 구조를 통해 다음을 달성한다.

- 배포 시 빌드 작업 제거
- 배포 시간 단축
- 실패 지점 최소화

### 4.4 docker-compose.prod.yml 설계 포인트

배포용 compose는 다음을 기준으로 설계한다.

- `reverse-proxy`
  - nginx 사용
  - 외부 트래픽 진입점
- `backend`
  - 내부 포트만 오픈 (3000)
  - 외부 직접 접근 차단
- `frontend`
  - SSR: Node 서버 실행
  - 정적 페이지: nginx로 serve 가능
- `db (MySQL)`
  - 초기 단계에서는 서버 내부 docker-compose로 함께 실행
  - 추후 RDS 등 외부 DB로 분리 가능성 열어둔다

### 4.5 환경 변수 관리 전략

**서버 (.env.prod)**

- 애플리케이션 비밀 정보
  - JWT Secret
  - DB 비밀번호
  - OAuth Client Secret 등

**GitHub Actions Secrets**

- 배포 및 접근 관련 정보
  - `NCP_HOST`
  - `NCP_SSH_KEY`
  - `NCP_USER`
  - `GHCR_TOKEN`

이렇게 분리함으로써 다음을 보장한다.

- 앱 비밀키가 CI 로그에 노출되지 않는다.
- 서버 환경에 따라 유연한 설정이 가능하다.

### 4.6 Dockerfile 도입 결정

- Frontend / Backend 각각에 Dockerfile을 추가한다.
- CI 단계에서 Dockerfile을 기반으로 이미지를 빌드한다.
- GHCR을 이미지 저장소로 사용한다.
- CD 단계에서는 이미지를 pull하여 실행만 수행한다.

이 방식은 다음 장점을 가진다.

- 배포 환경의 예측 가능성 증가
- 동일 이미지 재사용 가능
- 롤백 시 이미지 태그 기준으로 대응 가능

## 5. Consequences (결과)

### 긍정적 영향

- 의존성 설치 실패로 인한 배포 오류가 제거된다.
- 개발 환경과 운영 환경의 책임이 명확해진다.
- CI와 CD 역할이 분리되어 파이프라인 이해가 쉬워진다.
- 서버 자원 사용이 예측 가능해진다.

### 주의할 점

- Docker 이미지 용량 관리가 필요하다.
- GHCR 인증 토큰 관리에 주의해야 한다.
- 서버 장애 시 이미지 캐시 전략을 고려해야 한다.

## 6. 작성 일자

- 2026-01-31
