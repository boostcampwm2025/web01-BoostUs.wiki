## 1. Status (상태)

- 상태: ✅ Accepted  
- 작성자: 장동호  

---

## 2. Context (배경)

BoostUs 서비스는 캠퍼들의 블로그 글을 한곳에서 모아 보여주는 기능을 제공한다.  
이를 위해 외부 블로그(Tistory, Velog, Github Pages, Naver Blog 등)의 RSS 피드를 주기적으로 수집하여 스토리 데이터로 변환해야 한다.

초기 요구사항은 다음과 같다.

- 다양한 RSS 형식(RSS 2.0, Atom)을 안정적으로 파싱해야 한다.
- 동일 글이 중복 저장되지 않아야 한다.
- BE 서버의 트래픽/장애와 분리된 구조가 필요하다.
- 추후 크롤링 로직 확장(재시도, 모니터링, 병렬 처리)을 고려해야 한다.

BE 서버 내부에 크롤링 로직을 포함할 경우 다음 문제가 예상되었다.

- RSS 요청 지연이 API 응답 지연으로 전파될 위험  
- 외부 XML 파싱 오류가 핵심 서버 안정성에 영향  
- 크롤링 주기/전략 변경 시 BE 배포 필요

따라서 RSS 수집 기능을 독립 서비스로 분리하는 방안을 검토했다.

---

## 3. Decision (결정)

다음과 같이 결정한다.

1. **RSS 크롤러를 BE와 분리된 독립 서비스로 구현한다.**
   - 기술 스택: Node.js + TypeScript  
   - 실행 방식: node-cron 기반 스케줄링

2. 데이터 접근 방식은  
   → **BE REST API를 통한 통신 방식**을 사용한다.
   - `GET /api/feeds` : 수집 대상 피드 조회  
   - `POST /api/stories` : 수집된 스토리 저장

3. 중복 방지는  
   → RSS의 **guid 기반 upsert** 방식으로 처리한다.

4. 지원 포맷은  
   → **RSS 2.0 + Atom 모두 지원**한다.

5. 수집 파이프라인은 아래 단계로 구성한다.

```
피드 조회 → 다운로드 → 파싱 → 스토리 저장 → 피드 상태 업데이트
```

### 전체 구조

- FeedDownloader: RSS XML 다운로드  
- FeedParser: RSS/Atom → Story 도메인 변환  
- FeedManager: 전체 파이프라인 오케스트레이션  
- BeApiClient: BE 서버와 통신

---

## 4. Rationale (근거)

### 1) 독립 서비스로 분리한 이유

- 크롤링 지연이 API 서버 성능에 영향 주지 않음  
- 장애 격리: 파싱 오류가 BE 크래시로 이어지지 않음  
- 크롤러 단독 확장/배포 가능  
- 추후 큐 기반 처리, 분산 워커 구조로 확장 용이

### 2) REST API 통신 선택 이유

직접 DB 접근 대신 API 방식을 선택했다.

**장점**

- BE 도메인 규칙을 그대로 재사용  
- 인증/인가 로직 일관성 유지  
- 스키마 변경 시 결합도 감소  
- 감사 로그/검증 로직 활용 가능

### 3) guid 기반 upsert

- RSS 표준의 고유 식별자 활용  
- URL 변경에도 동일 글 추적 가능  
- 멱등성 보장

```ts
upsertStory({
  guid: dto.guid,
  memberId: feed.memberId,
  feedsId: dto.feedsId,
  ...
});
```

### 4) RSS + Atom 동시 지원

- Github Pages(Jekyll)는 Atom 기반  
- 사용자 블로그 다양성 확보  
- 플랫폼 확장성 고려

---

## 5. Alternatives (대안)

### A안: BE 내부 모듈로 구현

**장점**
- 구조 단순  
- 네트워크 비용 없음

**단점**
- 서버 부하 전파  
- 장애 격리 불가  
- 배포 주기 결합

→ 기각

---

### B안: 직접 DB 접근

**장점**
- 성능 우수  
- 구현 단순

**단점**
- 도메인 규칙 우회  
- 스키마 결합 심함  
- 인증 로직 우회

→ 기각

---

### C안: Github Actions Cron

**장점**
- 인프라 불필요

**단점**
- 실행 제어 어려움  
- 모니터링 한계  
- 재시도 로직 제한

→ 기각

---

## 6. Consequences (결과)

### 긍정적 영향

- BE 안정성 향상  
- 크롤러 독립 배포 가능  
- 다양한 블로그 확장 용이  
- 재시도/병렬 처리 확장 기반 확보

### 부정적 영향

- 서비스 간 네트워크 비용 증가  
- 운영 포인트 1개 추가  
- API 의존성 발생

---

## 7. 작성 일자

- 2025-02-05

## 부록: 지원 RSS 분석 요약

### 지원 플랫폼

| 플랫폼 | 형식 | 비고 |
|---|---|---|
| Tistory | RSS 2.0 | 표준 |
| Velog | RSS 2.0 | 표준 |
| Github Pages | Atom | 별도 파서 |
| Naver Blog | RSS 2.0 | 요약만 제공 |

### 시퀀스 흐름

```mermaid
sequenceDiagram
Scheduler->>FeedManager: collectAllFeeds()
FeedManager->>BE: GET /api/feeds
BE-->>FeedManager: Feed[]
FeedManager->>Downloader: download()
Downloader-->>FeedManager: XML
FeedManager->>Parser: parse()
Parser-->>FeedManager: Story[]
FeedManager->>BE: POST /api/stories
```