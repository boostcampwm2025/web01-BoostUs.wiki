## 1. Status (상태)

- 상태: ✅ Accepted
- 작성자: [LimSR12](https://github.com/LimSR12)


## 2. Context (배경)
- BoostUs 백엔드는 `NestJS` + `TypeScript` 기반으로 개발되며, 프로젝트/게시글/사용자/참여자 등 관계형 데이터 모델이 많은 서비스이다.
- 프로젝트 초기 단계에서 다음과 같은 요구사항이 존재했다.
   - 팀원 대부분이 TypeScript에 익숙하지만, ORM 경험 수준은 다양하다.
   - 초기 개발 속도와 코드 가독성이 중요하다.
   - DB 스키마와 코드 간의 불일치로 인한 런타임 오류를 최대한 줄이고 싶다.
   - 단순 CRUD뿐 아니라, 트랜잭션 기반 비즈니스 로직이 필요하다.

따라서 백엔드 ORM 선택 시 다음 기준을 중요하게 고려했다.

- TypeScript 친화적인 API 및 타입 안정성
- 낮은 러닝 커브와 직관적인 사용성
- 팀 내 합의와 유지보수가 용이한 구조
- NestJS와의 궁합
- 프로젝트 초기·중기 단계에서의 생산성

이러한 맥락에서 여러 ORM 후보(Prisma, TypeORM, Sequelize)를 비교 검토하였다.

## 3. Decision (결정)

백엔드 ORM으로 Prisma를 사용하기로 결정한다.

Prisma는 프로젝트 초기 단계에서 요구되는 개발 생산성, 타입 안정성, 팀 협업 효율성 측면에서 가장 균형 잡힌 선택지라고 판단했다.
특히 **"빠르게 만들고, 타입으로 실수를 줄이는 것"** 이 현재 팀의 상황과 가장 잘 맞는 ORM이라고 결론지었다.

## 4. Rationale (근거)

Prisma를 선택한 이유는 다음과 같다.

1. **TypeScript를 지원한다.**
    - Prisma는 Typescript를 염두에 두고 만들어졌기 때문에, 타입 안정성이나 개발 경험이 좋다.
2. **러닝 커브가 낮다.**
    - 직관적인 스키마

      <img width="381" height="408" alt="image" src="https://github.com/user-attachments/assets/a8cffa29-1c2f-488d-975f-0b470317976e" />

    - 직관적인 쿼리 빌더

      <img width="386" height="279" alt="image 1" src="https://github.com/user-attachments/assets/5623f838-325e-4cf9-8e51-a3c00503ebea" />
        
3. **뛰어난 개발자 경험(DX)을 제공한다.**
    - [Prisma Studio](https://www.prisma.io/studio) - 브라우저에서 데이터베이스를 직접 보고·수정·추가·삭제할 수 있는 도구
4. **트랜잭션을 지원한다.**
    - TypeORM과 마찬가지로 트랜잭션을 지원한다.
    - 코드 예제
        
        ```tsx
        await prisma.$transaction(async (tx) => {
          const user = await tx.user.findUnique({ where: { id } });
        
          if (!user) {
            throw new Error("User not found");
          }
        
          await tx.order.create({
            data: { userId: user.id, price },
          });
        });
        ```
        

## 5. Alternatives (대안)

1. **Sequelize**
    - Promise 기반 ORM
    - **장점:**
        - 매우 넓은 데이터베이스 호환성
        - 가장 오래된 ORM 중 하나로, 커뮤니티 규모가 크고 레퍼런스가 풍부함.
    - **선택하지 않은 이유:**
        - 문법이 지나치게 장황하여 가독성이 떨어짐
        - 간단한 쿼리에도 코드가 길어짐.
        - TypeScript 지원이 미흡하여 타입 안정성을 확보하기 어려움.
2. **TypeORM**
    - **장점:**
        - Active Record 패턴과 Data Mapper 패턴을 모두 지원함.
        - 다양한 관계형 데이터베이스를 지원함.
        - 트랜잭션 처리 기능을 기본적으로 제공함.
    - **선택하지 않은 이유:**
        - 고급 기능을 사용할수록 설정과 사용 방식이 복잡해짐.
        - Sequelize 및 Prisma 대비 러닝 커브가 상대적으로 높음.
        - 프로젝트 초기 설정이 다소 복잡함.

## 5. Consequences (결과)

**긍정적 영향**

- 직관적인 스키마 정의와 쿼리 API 덕분에 CRUD 및 기본 비즈니스 로직을 빠르게 구현할 수 있다.
- Prisma Client가 자동으로 타입을 생성해주기 때문에, 컴파일 타임에 많은 오류를 사전에 발견할 수 있다.

**주의해야 할 점**

- Prisma는 상대적으로 신생 ORM이다. (2016년 출시)
    - TypeORM이나 Sequelize에 비해 역사가 짧기 때문에 누적된 자료가 적어 문제가 생겼을 때 참고할 자료가 없을 수 있다.
- ORM 벤치마킹 결과(PostgreSQL + AWS RDS 기준)에서는 대부분의 경우 TypeORM이 더 나은 성능을 보였다.
    - [ORM 벤치마킹](https://benchmarks.prisma.io/?active_query=&dbprovider=pg-rds&tab=orm)
    - [ORM 벤치마킹 분석 결과](https://www.prisma.io/blog/performance-benchmarks-comparing-query-latency-across-typescript-orms-and-databases)
- 런타임 입력 검증 도구로 `class-validator`를 쓸지, `zod`를 쓸지 고민해봐야 할 것 같다.

## 6. 작성일자
- 2025-01-31