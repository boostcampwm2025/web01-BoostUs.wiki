## 1. Status (상태)

- 상태: ✅ Accepted
- 작성자: [JangDongHo](https://github.com/JangDongHo)

## 2. Context (배경)
boostus 커뮤니티에는 다양한 게시판이 존재한다.

초기에는 단순 목록 조회 API로 충분했으나 다음과 같은 요구사항이 추가되면서 구조적인 개선이 필요해졌다.

- 게시글 수 증가에 따른 성능 저하
- 무한 스크롤 기반 UX 지원
- 최신순 / 조회수순 / 좋아요순 정렬 제공
- 외부 글 수집 구조로 인해 글 생성 시점(`id`)과 발행 시점(`publishedAt`)이 불일치

기존에 고려했던 Offset 기반 페이지네이션은 다음과 같은 문제가 예상되었다.
- OFFSET 값이 커질수록 조회 성능이 급격히 저하
- 페이지 이동 중 데이터가 추가/삭제될 경우 중복 또는 누락 발생
- 무한 스크롤 UX와 궁합이 좋지 않음

따라서 보다 안정적이고 확장성 있는 페이지네이션 방식 도입이 필요했다.

## 3. Decision (결정)
게시글 목록 API의 페이지네이션 방식을 Cursor 기반 페이지네이션으로 사용한다.

정렬 조건별 커서 전략은 다음과 같이 구성한다.

### 3-1. 최신순 정렬
- 기준: `publishedAt DESC, id DESC`
- 커서 조건

```sql
WHERE 
  publishedAt < :cursorPublishedAt
  OR (publishedAt = :cursorPublishedAt AND id < :cursorId)
ORDER BY publishedAt DESC, id DESC
LIMIT 20;
```

### 3-2. 조회수/좋아요순 정렬
- 기준: `(viewCount | likeCount) DESC, publishedAt DESC, id DESC`
- 커서 조건

```sql
WHERE 
  viewCount < :cursorViewCount
  OR (
    viewCount = :cursorViewCount 
    AND publishedAt < :cursorPublishedAt
  )
  OR (
    viewCount = :cursorViewCount 
    AND publishedAt = :cursorPublishedAt
    AND id < :cursorId
  )
ORDER BY viewCount DESC, publishedAt DESC, id DESC
LIMIT 20;
```

### 3-3. 커서 구성 원칙
- 모든 정렬 기준은 유니크한 순서 보장을 위해 항상 `id`를 보조 키로 사용
- 외부 수집 구조 특성을 고려하여 최신순 기준은 `id`가 아닌 `publishedAt` 사용
- PK 인덱스 및 복합 인덱스를 활용해 O(log N) 탐색 보장

## 4. Rationale (근거)

### 4-1. 성능 측면
- Offset 방식은 `OFFSET 100000 LIMIT 20`과 같은 쿼리에서 실제로 앞의 100,000건을 모두 스캔해야 함
- Cursor 방식은 인덱스를 활용해 기준 위치를 바로 탐색
- 데이터 규모가 커져도 일정한 응답 속도 유지

### 4-2. 데이터 정합성
- Offset 방식: 페이지 이동 중 글 추가 시 중복/누락 발생
- Cursor 방식: “위치”가 아닌 “값” 기준이므로 데이터 변경에 안전

### 4-3. 서비스 특성 적합성
- 무한 스크롤 UX에 자연스럽게 대응
- 외부 블로그 수집 구조로 인한 비연속적 id 문제 해결
- 다양한 정렬 조건에서도 일관된 커서 모델 유지 가능

## 5. Consequences (결과)
### 긍정적 영향
- 대용량 환경에서도 안정적인 조회 성능 확보
- 실시간 데이터 변경에도 목록 정합성 유지
- 무한 스크롤 UX에 최적화
- 정렬 기준 확장에 유연한 구조 확보

### 고려해야 할 점
- Offset 방식 대비 쿼리 조건이 복잡해짐
- 클라이언트에서 커서 상태 관리 필요
- 정렬 기준별 복합 인덱스 설계 필요

## 6. 작성 일자
2026-02-02