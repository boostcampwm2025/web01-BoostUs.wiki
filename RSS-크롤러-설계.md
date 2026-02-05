# RSS 크롤러 설계

![Jan-19-2026 19-28-13](https://github.com/user-attachments/assets/97012d94-3d41-45c7-afac-a782d67b7f87)

boostus 서비스는 캠퍼들의 블로그 글을 한곳에서 모아 보여주는 기능을 제공한다.

이를 위해 외부 블로그(Tistory, Velog 등)의 RSS 피드를 주기적으로 수집하여 Story 도메인 데이터로 변환해야 한다.

---

## RSS(Really Simple Syndication) 란?

- 뉴스, 블로그 등 자주 업데이트되는 웹사이트의 최신 콘텐츠 요약 정보를 사용자가 별도 방문 없이도 자동으로 구독하고 받아볼 수 있게 해주는 기술
- [RSS 2.0 스펙](https://www.rssboard.org/rss-specification)에서 표준을 확인할 수 있음 (XML 형태)

---

## 블로그 RSS 지원 현황

| 블로그명 | RSS URL | 지원 여부 |
| --- | --- | --- |
| Tistory | [https://dongho-dev.tistory.com/rss](https://dongho-dev.tistory.com/rss) | ✅ (rss 2.0) |
| Velog | [https://v2.velog.io/rss/dongho18](https://v2.velog.io/rss/dongho18) | ✅ (rss 2.0) |
| Naver Blog | [https://blog.rss.naver.com/donghoo18.xml](https://blog.rss.naver.com/donghoo18.xml) | 😓 (rss 2.0) |
| Github Pages (jekyll) | [https://jangdongho.github.io/feed.xml](https://jangdongho.github.io/feed.xml) | ✅ (Atom) |

### Tistory

**items**

| 필드 | 설명 | 예시 |
| --- | --- | --- |
| `<title>` | 게시글 또는 항목의 제목 | `[Troubleshooting] Jenkins에서 docker-compose 명령 수행 시 Permission denied 에러` |
| `<link>` | 게시글/항목 URL | `https://dongho-dev.tistory.com/58` |
| `<description>` | 게시글/항목 상세 내용, HTML 가능 | `Jenkins 컨테이너에서 docker-compose 사용 시 Permission denied 발생` |
| `<category>` | 항목이 속한 카테고리, 여러 개 가능 | `docker-compose` |
| `<author>` | 작성자 | `dongho_dev` |
| `<guid>` | 항목 고유 ID, 영구 링크 여부 표시 가능 | `https://dongho-dev.tistory.com/58` |
| `<comments>` | 댓글 URL | `https://dongho-dev.tistory.com/58#entry58comment` |
| `<pubDate>` | 작성일/게시일 | `Fri, 12 Apr 2024 17:31:44 +0900` |

### Velog

**items**

| 필드 | 설명 | 예시 |
| --- | --- | --- |
| `<title>` | 게시글 또는 항목의 제목 | `[트러블슈팅] Supabase Max client connections reached` |
| `<link>` | 게시글/항목 URL | [https://velog.io/@dongho18/트러블슈팅-Supabase-Max-client-connections-reached](https://velog.io/@dongho18/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-Supabase-Max-client-connections-reached) |
| `<guid>` | 항목 고유 ID, 영구 링크 여부 가능 | `https://velog.io/@dongho18/트러블슈팅-Supabase-Max-client-connections-reached` |
| `<description>` | 게시글/항목 상세 내용, HTML 및 CDATA 가능 | `Supabase Max client connections reached 오류 발생 원인과 해결 방법, DB Connection Pool과 HikariCP 관련 설명 및 설정 방법` |
| `<pubDate>` | 게시일/작성일 | `Fri, 24 May 2024 15:19:20 GMT` |

### Github Pages (jekyll)

- 특이사항: rss 2.0 스펙이 아닌 atom 형태?로 준다

**entry**

| 필드 | 설명 | 예시 |
| --- | --- | --- |
| `<title>` | 게시글/항목 제목 | `[트러블슈팅] Supabase Max client connections reached` |
| `<link>` | 항목 URL, href 속성 사용 | [https://jangdongho.github.io/2024-05-24/…](https://jangdongho.github.io/2024-05-24/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-Supabase-Max-client-connections-reached) |
| `<id>` | 항목 고유 ID | `https://jangdongho.github.io/2024-05-24/%5B…%5D-Supabase-Max-client-connections-reached` |
| `<published>` | 최초 게시일 | `2024-05-24T00:00:00+00:00` |
| `<updated>` | 최근 수정일 | `2024-05-24T00:00:00+00:00` |
| `<content>` | 게시글 상세 내용, HTML/CDATa 가능 | `Max client connections reached 에러 발생 원인과 해결 방법, DB Connection Pool 및 HikariCP 관련 내용` |
| `<summary>` | 게시글 요약, HTML/CDATa 가능 | `일주일 간 Max client connections reached 에러 해결 방법 기록` |
| `<author>` | 작성자 정보 | 이름: `장동호`, 이메일: `donghoo158@gmail.com` |
| `<category>` | 항목 카테고리/태그 | `Server`, `DB` |

### Naver Blog

- 특이사항: `<description>` 에서 HTML 전체가 아닌 게시글 내용 요약만 보여준다.

**items**

| 필드 | 설명 | 예시 |
| --- | --- | --- |
| `<title>` | 게시글/항목 제목 | `[설명] 알아두면 좋은 콤보 단어들` |
| `<link>` | 게시글 URL | [https://blog.naver.com/donghoo18/221008170236?fromRss=true&trackingCode=rss](https://blog.naver.com/donghoo18/221008170236?fromRss=true&trackingCode=rss) |
| `<guid>` | 고유 ID | `https://blog.naver.com/donghoo18/221008170236` |
| `<description>` | 게시글 내용 요약 또는 HTML | `콤보 단어 정의와 강의 활용 방법, 이미지 포함` |
| `<pubDate>` | 게시일 | `Wed, 17 May 2017 21:29:29 +0900` |
| `<author>` | 작성자 | `donghoo18` |
| `<category>` | 카테고리 | `1대1 강의` |
| `<tag>` | 태그 | `끄투,끄투온라인,끄투긴단어도감,끄투코리아,…` |
| `<activity:verb>` | 액티비티 종류 | `http://activitystrea.ms/schema/1.0/post` |
| `<activity:object-type>` | 액티비티 객체 유형 | `http://activitystrea.ms/schema/1.0/blog-entry` |

---

### RSS 크롤러의 기본 알고리즘은?

1. **피드 수집**: RSS 피드 URL 집합이 입력으로 주어지면, 각 URL에 HTTP 요청(GET)을 보내 RSS XML 데이터를 가져온다.
2. **피드 파싱**: 받아온 XML 데이터를 구조화된 데이터로 변환한다.
3. **DB 저장**: 파싱한 데이터를 DB에 저장한다.

---

### RSS 크롤러를 어디에 둘까?

API 서버 내부에 크롤링 로직을 포함할 경우 다음 문제가 예상되었다.

- RSS 요청 지연이 API 응답 지연으로 전파될 위험
- 외부 XML 파싱 오류가 핵심 서버 안정성에 영향
- 크롤링 주기/전략 변경 시 BE 배포 필요

따라서 RSS 크롤러를 API 서버와 분리된 독립 서비스로 구현한다. 근거는 다음과 같다.

- 크롤링 지연이 API 서버 성능에 영향을 주지 않는다.
- 파싱 오류로 인한 API 서버 장애 전파를 막을 수 있다.
- 크롤러를 단독으로 확장하고 배포할 수 있다.
- 추후 큐 기반 처리, 분산 워커 구조로 확장이 이용하다.

---

### RSS 크롤러에서 데이터베이스 접근은 어떻게 할까?

RSS 크롤러에서 직접 데이터베이스에 접근할 경우 다음 문제가 예상되었다.

- BE 도메인 규칙과 검증 로직을 우회하게 된다.
- 스키마 변경 시 크롤러까지 함께 수정해야 하는 강한 결합이 발생한다.

따라서 크롤러는 데이터베이스에 직접 접근하지 않고, API 서버가 제공하는 REST API를 통해서만 데이터를 처리하도록 결정했다. 근거는 다음과 같다.

- BE의 도메인 로직과 정책을 일관되게 재사용할 수 있다.
- 데이터베이스 테이블 구조가 변경되더라도, API의 요청·응답 형식만 유지된다면 크롤러 로직을 수정하지 않아도 된다.

사용할 API는 다음과 같다.

- `GET /api/feeds` : 수집 대상 피드 목록 조회
- `POST /api/stories` : 파싱된 스토리 저장

---

### 중복 데이터는 어떻게 방지할까?

RSS 특성상 동일 글이 여러 번 수집될 수 있으므로 중복 데이터를

따라서 각 플랫폼에서 제공하는 고유 식별자인 guid를 기준으로 upsert 전략을 사용한다.

- 동일 guid가 존재하면 업데이트
- 존재하지 않으면 신규 생성

다만, guid 값이 플랫폼 간에 유일하다는 보장은 없다.

예를 들어 서로 다른 블로그에서 동일한 형식의 guid를 사용할 가능성이 있다.

이를 고려하여 중복 판단 기준을 다음과 같이 정의한다.

- `feedId + guid` 조합에 UNIQUE 제약 사용
- 동일 피드 내에서는 guid로 식별
- 서로 다른 피드의 동일 guid는 별도 글로 취급

---

### 지원 포맷 범위는 어디까지 할까?

플랫폼별로 제공 형식이 조금씩 다르다.

| **플랫폼** | **형식** | **비고** |
| --- | --- | --- |
| Tistory | RSS 2.0 | 표준 |
| Velog | RSS 2.0 | 표준 |
| Github Pages | Atom |  |
| Naver Blog | RSS 2.0 | contents 요약만 제공 |

MVP 단계에서는 RSS 2.0 표준을 제공하는 Tistory와 Velog만을 우선 지원한다. 근거는 다음과 같다.

- 두 플랫폼이 전체 사용자 비중의 대부분을 차지한다.
- Atom은 RSS 2.0과 구조가 달라 추가 변환 로직이 필요하다.
- Naver Blog는 글 내용을 모두 보여주지 않고 요약만 제공하여 Story 도메인으로 활용하기에 제약이 있다.
- 초기 단계에서는 플랫폼 확장보다 안정적인 수집 파이프라인 구축이 더 중요하다.

이후 확장 계획은 다음과 같다.

1. Github Pages(Atom) 파서 추가
2. 플랫폼별 파서 전략 패턴 적용

---

### 수집 파이프라인 구조

<img width="100%" alt="image 1" src="https://github.com/user-attachments/assets/6389a0a1-3105-42d2-a7df-f14a152572d3" />

크롤러의 역할은 네 개의 컴포넌트로 분리한다.

- `FeedDownloader`: RSS XML 다운로드
- `FeedParser`: RSS → Story 도메인 변환
- `FeedManager`: 전체 파이프라인 오케스트레이션
- `BeApiClient`: API 서버와 통신

<img width="100%" alt="image 2" src="https://github.com/user-attachments/assets/886817df-6582-4603-8de7-3e0a580b05cd" />

RSS 크롤러는 스케줄러(node-cron) 기반으로 동작하며, 동작 방식은 다음과 같다.

1. BE API로부터 수집 대상 피드 목록을 조회한다.
2. 각 피드의 URL에 HTTP GET 요청을 보내 RSS를 다운로드한다.
3. RSS 2.0 형식을 기준으로 XML을 파싱한다. 각 item을 Story 도메인 객체로 변환한다.
4. 변환된 Story 배열을 BE API로 전송한다. `feedId + guid` 기준 upsert 처리로 중복을 방지한다.
5. 수집 완료 후 해당 피드의 `lastFetchedAt`을 갱신한다.

---

### 남은 도전 과제

- **무례하지 않은 크롤러**
    - 과도한 요청을 보내지 않도록 동일 hostname은 전용 큐에서 순차 처리
    - 플랫폼별 요청 간격(rate limit) 제어
- **재시도 전략**
    - 일시적 네트워크 오류 대응
    - 부분 실패 시 전체 중단 방지
    - exponential backoff 적용
- **로깅 및 모니터링**
    - 피드별 성공/실패 이력 기록
    - 장애 원인 추적을 위한 로그 구조화
- **플랫폼 확장**
    - RSS 2.0 + Atom 통합 지원
    - 플랫폼별 파서 전략 패턴 도입