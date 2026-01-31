## 1. Status (상태)

- 상태: ✅ Accepted
- 작성자: [LimSR12](https://github.com/LimSR12)

## 2. Context (배경)

[ADR-004-1](https://github.com/boostcampwm2025/web01-BoostUs/wiki/ADR%E2%80%90004%E2%80%901:-CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EB%B6%84%EB%A6%AC-%EB%B0%8F-%ED%8A%B8%EB%A6%AC%EA%B1%B0-%EC%A0%95%EC%B1%85-%EA%B0%9C%EC%84%A0)에서 CI와 CD 파이프라인을 분리(dev → CI, main → CD)한 이후, 실제 운영 배포를 반복하면서 다음과 같은 문제가 드러났다.

- 서버에 있는 `docker-compose.prod.yml`이 저장소와 동기화되지 않아 **의도와 다른 배포가 수행되는 문제**
- CD 실행 시 전체 서비스를 `down/up` 하면서 **nginx 연결 끊김 및 서비스 불안정 발생**
- certbot 컨테이너가 항상 실행 대상에 포함되어 **불필요한 실패와 배포 오류 유발**

## 3. Problem (문제 정의)

### 3.1 `docker-compose.prod.yml` 동기화 문제

- 현상  
  - main 브랜치의 compose 파일과 서버의 compose 파일이 불일치
- 원인  
  - CD 워크플로우에서 compose 파일을 서버로 복사하지 않음
  - 서버에 남아 있던 오래된 compose 파일을 계속 사용

### 3.2 전체 스택 down/up으로 인한 서비스 불안정

- 현상  
  - nginx → frontend 연결 끊김 (502 / connection refused)
- 원인  
  - 각 CD에서 다음과 같은 방식으로 전체 스택을 재기동
    - `docker compose down && docker compose up`

### 3.3 certbot 컨테이너 실행 실패

- 현상  
  - `docker compose up` 시 certbot 컨테이너 즉시 실패
- 원인  
  - certbot이 항상 실행되는 서비스로 포함되어 있음
  - `entrypoint: ""` 설정으로 실행할 프로세스가 없는 상태

## 4. Decision (결정)

CD 배포 전략을 다음과 같이 개선한다.

1. `docker-compose.prod.yml`이 수정되었을 경우 동기화한다.**
2. **전체 스택 재기동을 제거하고, 서비스 단위 배포로 전환한다.**
3. **nginx, db, redis, certbot은 최초 서버 세팅 시에만 실행하고 CD에서는 재시작하지 않는다.**
4. certbot 컨테이너를 `docker-compose.cert.yml` 로 분리한다.

## 5. Rationale (근거)

### 5.1 `docker-compose.prod.yml` 동기화 방식

- `docker-compose.prod.yml`이 수정되어 `main` 브랜치에 push 된 경우 `compose-cd.yml` 을 통해 동기화된다.**

### 5.2 서비스 단위 배포 전략

- 전체 스택을 `down/up` 하지 않는다.
- 배포 대상 서비스만 교체한다.
   `docker compose up -d backend --no-deps`

- 유지되는 서비스
  - nginx
  - db
  - redis
  - certbot
  - docker network

이 전략을 통해 nginx upstream 연결이 유지되며,
CD 간 충돌과 서비스 단절을 방지할 수 있다.

## 6. Consequences (결과)

### 긍정적 영향

- 서버와 저장소 설정 불일치 문제 해결
- nginx 연결 끊김 문제 해소
- CD 간 충돌 없이 안정적인 배포 가능
- 배포 실패 원인을 명확히 분리 가능

### Trade-offs

- CD 스크립트 복잡도 증가
- 서비스 단위 배포에 대한 운영 이해 필요

## 7. Open Question / Review Point

- nginx, db, redis, certbot은 최초 서버 세팅 시에만 실행하도록 했는데,
  **이 설정들이 변경될 경우 어떻게 자동으로 배포할지에 대한 전략은 아직 정해지지 않았다.**
- 향후 다음 대안을 검토할 수 있다.
  - infra 전용 CD 파이프라인 분리
  - 설정 변경 감지 시에만 재기동하는 조건부 배포

## 8. 작성 일자

- 2026-01-31

