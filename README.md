<div align="center">

# MarginSync

**수기 엑셀·PC에 묶여 있던 리셀 매입·정산을, 어디서든 검색 한 번으로 자동 계산·매칭하는 웹 시스템**  
*Client-delivered web app that automates multi-currency purchase costing and purchase↔settlement matching for resellers*

![Next.js](https://img.shields.io/badge/Next.js-15-111827?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-2563EB?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-PostgreSQL-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-Schema-3E67B1?style=flat-square)
![Turborepo](https://img.shields.io/badge/Turborepo-pnpm-EF4444?style=flat-square&logo=turborepo&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare-Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white)

> ⚠️ **실제 클라이언트 납품 프로젝트의 포트폴리오 에디션입니다.** 클라이언트 정보, 계산 산식, 외부 연동 방식, 계약·시크릿은 제외하고 **아키텍처와 엔지니어링 의사결정**만 담았습니다.  
> ⚠️ *Portfolio edition of a real client project. Customer data, calculation formulas, external-integration details, and secrets are excluded — only architecture and engineering decisions remain.*

</div>

---

## 🎯 Problem / 문제인식

리셀 셀러에게 매입은 계산 싸움입니다. 일본·중국·유럽 매장에서 사 온 상품의 **실제 한화 원가**를 알려면 당일 환율, 통관·부가세, 관세사·택배 수수료, 카드·백화점 포인트, 판매자 등급별 플랫폼 수수료까지 얹어야 하는데, 이걸 **42컬럼짜리 엑셀 시트에 수기로** 관리하고 있었습니다. 게다가 그 엑셀은 **PC에서만** 열려서, 매장에서 물건을 앞에 두고 "지금 사면 남는가"를 즉석에서 판단할 수 없었습니다.

정산은 더 번거로웠습니다. 플랫폼이 판매·정산 내역을 불편하게 제공해, **매입 기록과 판매 기록을 손으로 대조**해 실제 마진을 계산하고 세금 신고에 썼습니다.

즉 매입 판단과 정산이 **수기 엑셀·PC에 묶여** 있었고, 계산이 복잡할수록 실수와 시간이 늘었습니다. 이 프로젝트는 그 업무를 **어디서든(모바일 포함) 검색 한 번으로 원가·마진이 자동 산출되고, 매입과 정산이 자동으로 매칭되는** 웹 시스템으로 옮긴 **실제 클라이언트 납품 사례**입니다.

*For a reseller, buying is a math problem. Knowing the true KRW cost of goods bought in Japan/China/Europe means layering same-day FX, customs & VAT, broker and courier fees, card/department-store points, and tier-based platform fees — all managed by hand in a 42-column spreadsheet that only opened on a PC, so there was no way to judge "is this worth buying?" on the spot in a store. Settlement was worse: the platform exposed sales/settlement records awkwardly, so purchases and sales were reconciled by hand to compute real margin for tax filing. This is a client-delivered system that moved that work to the web — one search auto-computes cost and margin from anywhere (mobile included), and purchases auto-match to settlements.*

---

## 💡 Approach / 접근·의사결정

핵심은 **판단이 필요한 순간(매장에서 매입할 때)에, 계산을 사람이 아니라 시스템이 하게** 만드는 것이었습니다.

- **웹 + 모바일 우선** — 엑셀/PC 종속을 끊고, 매장에서 폰으로 바로 원가·마진을 확인하도록 설계했습니다.
- **검색 한 번 = 원가·마진 자동 산출** — 상품을 검색하면 시세를 가져와, 다통화 매입가를 당일 환율과 통관·부가세·수수료까지 반영해 **정확한 한화 원가와 예상 마진**으로 환산합니다. (엑셀 수식으로는 한계였던 부분)
- **매입 ↔ 정산 자동 매칭** — 판매·정산 내역을 가져와 매입 기록과 연결하고, **세금 신고에 바로 쓸 수 있는 형태**로 내보냅니다.
- **계약 우선(contract-first) 모노레포** — `web`·`api`·`shared`를 분리하고, 계산·검증 정책을 `shared`에 두어 웹과 API가 같은 스키마·타입을 공유하도록 했습니다.

> 📌 이 문서는 **계산 산식·외부 연동 방식 같은 비즈니스 로직은 다루지 않습니다.** 클라이언트의 사업 가치이자 계약 대상이므로 제외하고, 시스템을 어떻게 설계했는지에 집중합니다.  
> *This document omits business logic (calculation formulas, integration mechanics) — it belongs to the client. The focus is on how the system was designed.*

---

## 🏗️ Architecture / 아키텍처

웹은 Vercel에, API/DB는 별도 VM(Docker Compose)에 두는 **분리 배포 구조**입니다. `shared` 패키지의 zod 스키마가 웹과 API의 **단일 진실 공급원**입니다.

```mermaid
graph TB
    subgraph Client["사용자 / User"]
        BROWSER["📱 웹 · 모바일 브라우저"]
    end

    subgraph Vercel["Vercel"]
        WEB["Next.js 15 (App Router)<br/>React 19 · TanStack Query<br/>react-hook-form + zod"]
    end

    subgraph Shared["packages/shared"]
        ZOD["zod 스키마 + 파생 타입<br/>계산 정책 (비공개)"]
    end

    CF["☁️ Cloudflare Edge<br/>(HTTPS / TLS 종단)"]

    subgraph VM["VM · Docker Compose<br/>(인바운드 포트 개방 없음)"]
        TUNNEL["cloudflared<br/>(Cloudflare Tunnel)"]
        API["NestJS 11<br/>module / controller / service"]
        DB[("PostgreSQL 16<br/>Prisma")]
    end

    EXT["🔌 외부 연동<br/>(시세 · 환율 · 정산 — 방식 비공개)"]

    BROWSER -->|HTTPS| WEB
    WEB -->|"REST (zod 검증)"| CF
    CF -->|"Tunnel (아웃바운드)"| TUNNEL
    TUNNEL --> API
    API <--> DB
    API -.->|서버측 호출| EXT

    WEB -. 같은 스키마 .- ZOD
    API -. 같은 스키마 .- ZOD

    PUSH["git push · main<br/>(monorepo)"]
    PUSH -->|"web/** 변경 → Vercel 자동 배포"| WEB
    PUSH -->|"api/** 변경"| GHA["GitHub Actions<br/>build → ghcr.io → SSH"]
    GHA -->|"docker compose up"| API
```

- **보안 경계** — 외부 연동·시크릿은 전부 **서버(API)측**에서 처리하고, 브라우저에는 노출하지 않습니다. 인증은 passport-jwt + bcrypt.
- **계층형 API** — NestJS module → controller → service 경계를 유지하고, 요청 검증은 `shared`의 zod 스키마(`nestjs-zod`)로 통일했습니다.
- **분리 배포 + 무포트 노출** — 웹(Vercel)과 API/DB(VM)를 분리하고, **Cloudflare Tunnel(cloudflared)**로 VM에서 아웃바운드 터널을 열어 API를 외부에 노출합니다. **인바운드 포트를 열지 않고** TLS는 Cloudflare 엣지가 종단합니다. 이미지 빌드→배포는 GitHub Actions가 담당합니다.

> 📐 더 자세한 런타임 구조는 [`docs/architecture.md`](docs/architecture.md) 참고.

---

## ✨ 핵심 자동화 / What It Automates

*(기능의 "무엇"만 — 계산식·연동 방식은 제외)*

- **다통화 매입 원가 자동 산출** — JPY/CNY/EUR 매입가를 당일 환율·통관·부가세·수수료를 반영해 한화 원가로 환산
- **판매가 자동 설정** — 플랫폼 보관판매 최저가를 기준으로 판매가를 제안(사용자 수정 가능)
- **매입 기록 관리** — 등록·조회·수정·상세, 오프라인/온라인 구매 방식별 입력
- **매입 ↔ 정산 자동 매칭** — 판매·정산 내역을 매입 기록과 연결해 실제 마진 산출
- **세금용 내보내기** — 정산 결과를 신고에 바로 쓸 수 있는 양식으로 export
- **모바일 우선 반응형** — 매장에서 폰으로 즉시 매입 판단

---

## 🔑 설계 결정 / Design Decisions

### 1. 계약 우선(contract-first) — 하나의 스키마를 웹·API가 공유

계산·검증 정책을 `packages/shared`에 두고, 웹과 API가 **같은 zod 스키마**로 검증하게 했습니다. 응답 형태가 어긋나는 타입 드리프트를 구조적으로 차단합니다. (산식 자체는 비공개, 아래는 패턴 예시)

```ts
// packages/shared — 웹과 API가 같은 스키마로 검증하는 single source of truth
export const Money = z.object({
  amount: z.number().int(),
  currency: z.enum(['KRW', 'JPY', 'CNY', 'EUR']),
});
export type Money = z.infer<typeof Money>;
// 실제 계산 정책과 도메인 스키마는 클라이언트 자산이라 비공개입니다.
```

### 2. 기술 선택 — 소규모 팀 운영에 맞춰 "과하지 않게"

작은 팀이 오래 유지보수할 수 있는 스택을 우선했습니다. 화려함보다 **자료·도구가 풍부하고 경계가 명확한** 쪽을 골랐고, 다음은 **의도적으로 피한** 선택과 이유입니다.

| 피한 선택 | 이유 |
|---|---|
| tRPC | NestJS와 결합이 어색하고, contract는 shared zod로 충분 |
| Drizzle | Prisma 대비 자료·마이그레이션 도구 성숙도 부족 |
| Bun | NestJS 데코레이터 관련 이슈 사례 |
| Nx | 3패키지 규모엔 과함 (Turborepo로 충분) |
| TypeORM | 마이그레이션 도구가 약함 |
| GraphQL | 소규모 운영에 오버스펙 |

### 3. 성능 하네스 — 왕복 수와 p95를 측정하며 최적화

자주 쓰는 화면(설정·계정·환율)은 **API 왕복 수와 p95 latency를 반복 측정**하고, 변경 전/후를 저장해 비교했습니다. 예: 설정 화면의 개별 요청 4개를 `settings/bootstrap` 단일 요청으로 묶어 진입 왕복을 줄였습니다. (마이크로 최적화가 아니라 API 경계 재설계)

---

## 📈 Result / 성과 · 한계

**성과**

- **실제 클라이언트에게 납품·운영**까지 마친 시스템입니다. 수기 엑셀·PC 종속 업무를 **웹/모바일 자동화**로 전환했습니다.
- 엑셀 수식으로는 한계였던 **다통화·통관·수수료가 얽힌 원가 계산**을 검색 한 번으로 자동화해, 매장에서 즉시 매입 판단이 가능해졌습니다.
- 매입 ↔ 정산을 자동 매칭해 **세금 신고까지 이어지는 흐름**을 만들었습니다.
- 프론트엔드(웹/모바일)부터 API·DB·배포(VM·Docker·Cloudflare Tunnel·CI)까지 **혼자 end-to-end로 설계·구현·배포**했습니다.

**한계 / 공개 범위**

- **포트폴리오 에디션**이라 소스 코드·계산 산식·외부 연동은 공개하지 않습니다. 설계와 의사결정만 문서로 남깁니다.
- 성능은 하네스로 측정했으나, 구체 수치는 클라이언트 운영 데이터라 공개하지 않습니다. 개선은 **구조(API 경계·요청 수) 중심**입니다.

---

## 🛠 기술 스택 / Stack

| 영역 | 스택 |
|---|---|
| Web | Next.js 15 (App Router) · React 19 · Tailwind · shadcn/ui · TanStack Query · react-hook-form + zod |
| API | NestJS 11 · Prisma · PostgreSQL 16 · nestjs-zod · passport-jwt · bcrypt · pino |
| Shared | zod 스키마 + 파생 타입 + 계산 정책(비공개) |
| Infra | Docker Compose · Cloudflare Tunnel(cloudflared) · GitHub Actions → ghcr.io → SSH · Vercel(web) |
| Tooling | pnpm · Turborepo · ESLint 9 flat config · Prettier · Husky |

---

## 🧾 공개 범위 / Public Scope

**포함 / Included**

- 아키텍처와 시스템 설계 / Architecture & system design
- 기술 선택과 엔지니어링 의사결정 / Technology choices & engineering decisions
- 성능 최적화 접근 방식 / Performance approach
- 익명화 스크린샷 / Anonymized screenshots *(예정)*

**제외 / Excluded**

- 클라이언트명·운영 데이터 / Client identity & operating data
- 계산 산식·도메인 스키마 / Calculation formulas & domain schemas
- 외부 연동 방식(시세·환율·정산) / External-integration mechanics
- 계약·견적·시크릿·소스 코드 / Contracts, quotes, secrets, source code

---

## 📚 문서 / Documentation

- [`docs/architecture.md`](docs/architecture.md) — 아키텍처 상세 / architecture breakdown
