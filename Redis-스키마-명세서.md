## Refresh Token
- **설명**
  - 사용자 인증 세션 유지를 위한 Refresh Token 저장소
  - Access Token 만료 시 재발급 검증 용도로 사용
  - 로그아웃 또는 재로그인 시 기존 토큰은 무효화됨
- **Key**
  - `refresh:{memberId}`
- **Value**
  - `refreshToken` (JWT 문자열)
- **TTL**
  - `JWT_REFRESH_EXPIRES_IN` (초 단위)
  - 설정 파일(`application.yml / .env`) 기준으로 관리
- **자료구조**
  - `String`
- **저장 예시**
```json
{
  "key": "refresh:123",
  "value": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## 이미지 업로드 메타데이터
- **설명**
  - 프로젝트 썸네일 이미지를 **임시 업로드(temp)** 한 뒤, 실제 프로젝트 생성/수정 시점에 **소유자 검증 및 확정(finalize)** 을 수행하기 위한 메타데이터 저장소
  - Object Storage에는 먼저 `temp` 경로로 업로드하고, Redis에는 업로드 소유자 및 object key 정보를 저장하여 **보안 검증**에 활용
  - 검증 성공 시:
    - Object Storage: `temp key → final key` 복사
    - Redis 메타데이터 삭제
- **Key**
  - `upload:thumbnail:{uploadId}`
  - 예: `upload:thumbnail:9c1b7a6e-8d5c-4b7e-9e31-0a3c4e5f6a12`
- **Value**
  - JSON 문자열 (썸네일 업로드 메타데이터)
    - `uploadId` : 임시 업로드 식별자 (UUID)
    - `memberId` : 업로드한 사용자 ID
    - `objectKey` : Object Storage의 temp 이미지 경로
- **TTL**
  - 1시간 (3600초)
  - 임시 업로드가 확정되지 않으면 자동 만료되어 정리됨
- **자료구조**
  - `String`
- **저장 예시**
```json
{
  "key": "upload:thumbnail:9c1b7a6e-8d5c-4b7e-9e31-0a3c4e5f6a12",
  "value": {
    "uploadId": "9c1b7a6e-8d5c-4b7e-9e31-0a3c4e5f6a12",
    "memberId": "42",
    "objectKey": "temp/projects/thumbnail/9c1b7a6e-8d5c-4b7e-9e31-0a3c4e5f6a12.png"
  },
  "ttl": 3600
}
```

## 리소스 조회 기록(Viewer Key)
- **설명**
  - 동일 사용자가 짧은 시간 내에 동일 리소스의 조회수를 중복 증가시키는 것을 방지하기 위한 조회 기록 저장소
  - Redis의 `SET NX + TTL` 패턴을 사용하여 **첫 조회 여부를 원자적으로 판단**
  - TTL 만료 후에는 동일 사용자의 재조회 시 조회수 증가 허용
- **Key**
  - `view:{resource}:{resourceId}:{viewerKey}`
  - 예: `view:project:12:0fc34201-a95a-4aac-915d-31f2bdc05486`
- **Value**
  - `"true"` (조회 여부 플래그, 의미만 가지며 실제 값은 중요하지 않음)
- **TTL**
  - 기본 30분 (1800초)
  - 서비스 정책에 따라 조정 가능
- **자료구조**
  - `String`
- **저장 예시**
```json
{
  "key": "view:project:12:0fc34201-a95a-4aac-915d-31f2bdc05486",
  "value": "true",
  "ttl": 1800
}
```