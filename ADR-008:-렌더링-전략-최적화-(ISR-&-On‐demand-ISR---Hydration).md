<h1>💡 문서 개요</h1>
<ul>
<li><strong>문서 목적:</strong> Next.js App Router 환경에서 초기 렌더링 속도(LCP)를 개선하고, 서버 부하를 줄이면서도 최신 데이터를 유지하기 위한 렌더링 전략 변경 사항을 기록한다.</li>
<li><strong>작성 배경:</strong> 기존 <code>useEffect</code> 기반의 CSR 방식은 Waterfall 현상과 CLS(Cumulative Layout Shift)를 유발하였다. 또한, 단순 SSR은 트래픽 증가 시 DB 부하가 우려되어, 정적 캐싱과 동적 갱신이 결합된 하이브리드 아키텍처가 필요했다.</li>
<li><strong>문서 타입:</strong> 기획서 / <strong>기술 문서</strong> / 회고 / 설계 / 테스트 / 회의록 / 기타</li>
</ul>
<hr>
<h1>💫 핵심 요약</h1>
<p>메인 페이지 및 주요 리스트 페이지의 렌더링 방식을 <strong>ISR(Incremental Static Regeneration) + Hydration(TanStack Query)</strong> 패턴으로 전환했습니다.
데이터의 신선도를 보장하기 위해 수정/삭제 발생 시 Tag 기반 On-demand ISR(revalidateTag)을 적용하였으며, 이를 통해 성능(LCP 3.7s → 2.4s)과 데이터 일관성을 모두 확보했습니다.</p>
<hr>
<h1>⭐ 상세 내용</h1>
<h3><strong>1. 제목 (Title)</strong></h3>
<p>ADR 008: 렌더링 전략 최적화 (ISR &amp; On-demand ISR + Hydration)</p>
<h3><strong>2. 상태 (Status)</strong></h3>
<p>Accepted</p>
<h3><strong>3. 배경 (Context)</strong></h3>
<blockquote>
<p>이 결정을 하게 된 상황, 문제, 요구사항</p>
</blockquote>
<ul>
<li><strong>성능 이슈:</strong> 클라이언트에서 데이터를 fetch 하는 동안 발생하는 로딩 UI 깜빡임과 Waterfall 현상으로 인해 초기 로딩 체감 속도가 느림.</li>
<li><strong>DB 부하 우려:</strong> 단순 조회 페이지(프로젝트 목록, 스토리 등)에 접속할 때마다 DB 쿼리가 실행되는 구조는 비효율적임.</li>
<li><strong>기술적 충돌:</strong> ISR(정적 생성)을 적용하려 했으나, API 호출 함수(<code>customFetch</code>) 내부에서 사용자 인증 쿠키를 조회하는 로직 때문에 빌드 시점에 에러(Static to Dynamic error)가 발생함.</li>
</ul>
<h3><strong>4. 결정 (Decision)</strong></h3>
<blockquote>
<p>최종적으로 어떤 선택을 했는지</p>
</blockquote>
<ul>
<li><strong>Hydration 패턴 도입:</strong> 서버 컴포넌트에서 <code>prefetchQuery</code>로 데이터를 미리 가져와 <code>dehydrate</code>하고, 클라이언트에서 즉시 사용하는 구조로 변경함.</li>
<li><strong>Time-based ISR 적용:</strong> 변경 빈도가 낮은 페이지에는 시간 기반 캐싱을 적용함.</li>
<li><strong>On-demand ISR (Tag-based) 도입:</strong> 데이터 변경(생성/수정/삭제) 시 즉시 캐시를 무효화하기 위해 Next.js의 <code>revalidateTag</code>를 사용함.</li>
<li><strong>API 계층 분리:</strong> ISR 빌드 시 쿠키 접근을 막기 위해 <code>customFetch</code>에 <code>skipStore: true</code> 옵션을 추가하여, 공용 데이터 조회 시 인증 로직을 우회하도록 결정함.</li>
</ul>

페이지 구분 | 적용 전략 | 갱신 주기 (Time) | On-demand Trigger (Tag) | 비고
-- | -- | -- | -- | --
메인 페이지 (/) | ISR | 3600초 (1시간) | projects, stories | 프로젝트/스토리 변경 시 갱신
프로젝트 목록 (/project) | ISR | 3600초 (1시간) | projects | 등록/수정/삭제 시 revalidateTag 호출
프로젝트 상세 (/project/[id]) | ISR | 3600초 (1시간) | projects | 목록과 상세가 동일 태그 공유
스토리 목록 (/stories) | ISR | 3600초 (1시간) | stories | RSS 특성상 주기적 갱신 위주
스토리 상세 (/stories/[id]) | SSG + ISR | 3600초 (1시간) | - | generateStaticParams로 최신 20개 빌드 타임 생성
질문 목록 (/questions) | ISR | 300초 (5분) | questions | 변경 빈도가 높아 짧은 주기 설정
질문 상세 (/questions/[id]) | SSG + ISR | 300초 (5분) | questions | generateStaticParams로 최신 10개 빌드 타임 생성
마이 페이지 (/mypage) | Dynamic (SSR) | 0초 (즉시) | - | 사용자별 개인화 데이터이므로 캐싱 제외


<h3><strong>5. 근거 (Rationale)</strong></h3>
<blockquote>
<p>왜 이 선택이 최선인지, 어떤 장단점이 있었는지</p>
</blockquote>
<ul>
<li><strong>성능 최적화:</strong> 정적 HTML을 우선 제공하여 TTFB(Time To First Byte)를 최소화하고, 클라이언트 하이드레이션으로 상호작용 속도를 높임.</li>
<li><strong>캐시 관리 효율성:</strong> 기존 Path 기반 Revalidation(<code>revalidatePath</code>)은 동적 라우트 ID 관리가 복잡하고 보안 이슈가 있었으나, Tag 기반(<code>revalidateTag</code>)은 데이터 종류(Group)만 알면 되므로 관리가 용이하고 확장성이 뛰어남.</li>
<li><strong>서버 부하 감소:</strong> 단순 조회 쿼리를 정적 캐싱으로 대체하여 이론상 DB 조회 횟수를 획기적으로 절감함.</li>
</ul>
<h3><strong>6. 대안(Alternatives)</strong></h3>
<blockquote>
<p>고려했지만 선택하지 않은 다른 옵션들, 그걸 선택하지 않은 이유</p>
</blockquote>
<ul>
<li><strong>Pure SSR (Dynamic Rendering):</strong>
<ul>
<li>장점: 항상 최신 데이터 보장.</li>
<li>단점: 매 요청마다 서버 렌더링 부하 발생, 느린 응답 속도.</li>
</ul>
</li>
<li><strong>Pure CSR (Client-Side Rendering):</strong>
<ul>
<li>장점: 서버 부하 적음.</li>
<li>단점: SEO 불리, 초기 로딩 시 레이아웃 시프트(CLS) 발생.</li>
</ul>
</li>
<li><strong>Path-based Revalidation:</strong>
<ul>
<li>장점: 직관적임 (<code>/project/1</code>).</li>
<li>단점: 동적 경로 예측이 어렵고, 연관된 모든 페이지 경로를 하드코딩해야 하여 유지보수가 어려움 (Tag 기반으로 선회한 결정적 이유).</li>
</ul>
</li>
</ul>
<h3><strong>7. 결과(Consequences)</strong></h3>
<blockquote>
<p>이 결정이 가져올 영향, 장기적 고려사항</p>
</blockquote>
<ul>
<li><strong>긍정적 영향:</strong> 메인 페이지 LCP 성능 35% 이상 개선, UX 향상(목록 새로고침 시에도 즉시 반영).</li>
<li><strong>고려사항:</strong> <code>generateStaticParams</code> 사용 시 백엔드 API 서버가 빌드 타임에 켜져 있어야 하므로 CI/CD 파이프라인 구성 시 의존성 확인이 필요함.</li>
</ul>
<h3><strong>8. 참고 자료</strong></h3>
<ul>
<li><a href="https://nextjs.org/docs/app/api-reference/functions/generate-static-params">https://nextjs.org/docs/app/api-reference/functions/generate-static-params</a></li>
<li><a href="https://nextjs.org/docs/app/guides/incremental-static-regeneration">https://nextjs.org/docs/app/guides/incremental-static-regeneration</a></li>
</ul>
<!-- notionvc: df3d270b-1f05-465a-a371-5e63860b0449 -->