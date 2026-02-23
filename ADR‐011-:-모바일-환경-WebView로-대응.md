# 💡 문서 개요
- **문서 목적:** BoostUs 모바일 전략을 PWA에서 WebView(Capacitor)로 전환한 결정, 구현 방식, 트러블슈팅, 운영 기준을 기록한다.
- **작성 배경:** PWA를 먼저 검토/구현했으나 실제 사용 흐름에서 진입 접근성, OAuth 안정성, 네이티브 확장성 요구를 충족하기 어려웠다. WebView 전환 과정에서 OAuth 리다이렉트 정지, Safari 이탈, 플러그인 미구현, Safe Area UI 이슈가 발생해 아키텍처와 기본 플로우를 재정의했다.
- **문서 타입:** 기획서 / **기술 문서(ADR)** / 회고 / 설계

---

# 💫 핵심 요약
BoostUs 모바일 런타임을 **PWA 우선**에서 WebView 우선(Capacitor iOS 컨테이너)으로 전환했다.  
OAuth는 스킴 기반 경로를 구현했지만, 로컬/시뮬레이터 안정성 기준으로 현재 기본값은 **WebView 내 웹 콜백 방식**으로 운영한다.  
결과적으로 앱 진입 UX를 개선하고, 로그인 완료율과 디버깅 재현성을 확보했으며, 향후 네이티브 기능 확장을 위한 기반(브릿지/스킴)을 유지했다.

---

# ⭐ 상세 내용

### 1. 제목 (Title)
**ADR 00X: PWA → WebView 전환 및 모바일 OAuth 안정화**

### 2. 상태 (Status)
**Waited**

### 3. 배경 (Context)
- **진입 UX 한계:** PWA는 브라우저 실행 후 검색/주소 입력 단계를 거쳐야 해 앱 아이콘 진입 대비 마찰이 컸다.
- **확장성 요구:** 추후 카메라, 페이스체크, 인증, 딥링크 등 네이티브 기능 연동 가능성이 높았다.
- **플랫폼 제약:** iOS 환경에서 PWA의 동작/권한/세션 처리 편차가 존재했다.
- **인증 안정성 문제:** OAuth 진행 중 Safari 이탈 또는 “You are being redirected…” 중간 페이지 정지 이슈가 발생했다.
- **UI 품질 이슈:** 노치 기기에서 헤더가 Safe Area를 침범해 클릭/가독성 문제가 있었다.
- **환경 정합성 문제:** Docker Compose, `.env`, FE/BE 실행 경로 불일치로 원인 파악이 지연됐다.

### 4. 결정 (Decision)
- **모바일 런타임 전환:** PWA 중심 접근에서 Capacitor 기반 WebView 앱 컨테이너 전략으로 전환한다.
- **OAuth 기본 전략:** 스킴 강제(`mobile=1`)를 기본값으로 두지 않고, WebView 내 웹 OAuth 콜백(`http://localhost:3000/.../callback`)을 기본 경로로 채택한다.
- **확장 전략 유지:** 스킴 기반 OAuth 분기와 `appUrlOpen` 수신 구조는 코드에 유지해, 운영 조건 성숙 시 재활성화 가능하도록 한다.
- **안정성 가드:** 네이티브 플러그인 호출은 `isPluginAvailable` 기반 fallback을 둬 런타임 블로킹을 방지한다.
- **UI 정책:** 헤더는 `env(safe-area-inset-top)` 기반 오프셋으로 관리한다.

#### OAuth 플로우 운영 기준
| 구분 | 로그인 시작 | 콜백 처리 | 기본 여부 | 비고 |
| -- | -- | -- | --- | -- |
| Web OAuth (현재) | `/api/auth/login?redirect=...` | `http://localhost:3000/api/auth/github/callback` → FE 리다이렉트 | **기본** | 시뮬레이터/로컬에서 가장 안정적 |
| Scheme OAuth (구현됨) | `/api/auth/login?mobile=1&redirect=...` | `com.boostus.app://auth/callback?...` + `appUrlOpen` | 선택 | 중간 리다이렉트 정지 이슈로 기본 비활성 |

### 5. 근거 (Rationale)
- **접근성:** 앱 아이콘 탭 진입이 PWA 브라우저 진입보다 빠르고 명확하다.
- **확장성:** WebView + Bridge 구조가 네이티브 기능 연동에 유리하다.
- **운영 생산성:** 화면/콘텐츠는 웹 배포로 빠르게 개선하고, 네이티브는 최소 기능만 담당할 수 있다.
- **안정성 우선:** 실제 트러블슈팅 결과, 현재 환경에서는 Web OAuth 기본 경로가 실패율이 낮고 재현성이 높았다.
- **리스크 관리:** 스킴 경로를 제거하지 않고 보존해 향후 운영 조건 개선 시 재활용 가능하다.

### 6. 대안 (Alternatives)
- **Pure PWA 유지**
- 장점: 웹 중심 운영, 배포 단순.
- 미채택 이유: 진입 UX 마찰, iOS 제약, 네이티브 확장성 한계.

- **Scheme OAuth 강제**
- 장점: 앱 복귀 UX 명확.
- 미채택 이유: 특정 환경에서 OAuth 중간 페이지 정지/복귀 실패 재현.

- **Pure Native 재구축**
- 장점: 네이티브 제어력 극대화.
- 미채택 이유: 현재 팀/일정 대비 개발비용 과다, 기존 웹 자산 재사용성 저하.

### 7. 결과 (Consequences)
- **긍정적 영향:** iOS WebView에서 앱 실행 + 로그인 완료 흐름을 확보했다.
- **긍정적 영향:** Safari 이탈, 리다이렉트 정지, 플러그인 미구현 에러를 단계적으로 해결했다.
- **긍정적 영향:** Safe Area 보정으로 모바일 헤더 가림 문제를 해소했다.
- **고려사항:** 네이티브/웹/백엔드 설정 정합성 관리 비용이 증가했다.
- **고려사항:** 스킴 OAuth를 기본으로 재전환하려면 운영 도메인/세션/브라우저 정책 검증이 추가로 필요하다.
- **정량 지표:** 이번 전환은 기능 안정화 중심으로 진행했으며, 성능/완료율 정량 지표는 후속 수집 예정이다.

### 8. 참고 자료
- [Capacitor iOS Getting Started](https://capacitorjs.com/docs/ios)
- [Capacitor Deep Links](https://capacitorjs.com/docs/guides/deep-links)
- [Capacitor App API](https://capacitorjs.com/docs/apis/app)
- [Next.js App Router Docs](https://nextjs.org/docs/app)

---

## 9. 작성일자
- **2026-02-22**

---

원하면 이걸 바로 PR/노션 스타일로 더 압축한 “1페이지 버전”도 만들어줄게.