# Architecture / 아키텍처 상세

> 이 문서는 시스템의 **구조와 경계**를 설명합니다. 계산 산식·외부 연동 방식·클라이언트 데이터는 포함하지 않습니다.  
> *This document describes structure and boundaries only — no formulas, integration mechanics, or client data.*

[← README](../README.md)

---

## 1. 배포 모델 / Deployment Model

웹과 API를 **분리 배포**합니다.

```
Browser (web · mobile)
   │  HTTPS
   ▼
Vercel ── Next.js 15 (App Router)         ← web/
   │  REST (zod 검증)
   ▼
Cloudflare Edge (HTTPS / TLS 종단)
   │  Tunnel (아웃바운드 · 인바운드 포트 개방 없음)
   ▼
VM (Docker Compose)
   ├─ cloudflared  Cloudflare Tunnel 커넥터
   ├─ NestJS 11    API (module/controller/service)   ← api/
   └─ PostgreSQL 16 (Prisma)
```

- **web** — Vercel에 배포. 정적 자산·SSR은 Vercel 엣지가 처리.
- **api / db** — 단일 VM에서 Docker Compose(`api` / `postgres` / `cloudflared`)로 운영. **Cloudflare Tunnel**이 VM에서 아웃바운드 커넥션을 열어 API를 노출하므로, VM에 **인바운드 포트를 열 필요가 없고** TLS는 Cloudflare 엣지가 종단합니다.
- **배포 파이프라인 (경로 분기)** — `main`에 push하면 변경된 경로에 따라 **두 갈래로 배포**됩니다.
  - `web/**` 변경 → **Vercel**이 자동 배포.
  - `api/**` 변경 → **GitHub Actions**가 이미지를 빌드해 `ghcr.io`에 푸시하고 SSH로 VM에서 `docker compose`를 갱신.

---

## 2. 모노레포 / Monorepo

pnpm workspace + Turborepo. 세 패키지로 관심사를 분리합니다.

```
web/        Next.js 15 · React 19 · Tailwind · TanStack Query · react-hook-form
api/        NestJS 11 · Prisma · PostgreSQL · nestjs-zod · passport-jwt · pino
shared/     zod 스키마 + 파생 타입 + 계산 정책(비공개) — dist 패키지로 빌드
infra/      docker-compose · cloudflared(tunnel) 설정 · scripts
```

- `shared`는 빌드 산출물(`main: ./dist/index.js`)로 export되어 web/api가 동일 버전을 소비합니다.
- Turborepo 태스크는 `shared → api / web` 순서로 build/typecheck가 흐르도록 의존성을 잡았습니다.

---

## 3. 계약 우선 / Contract-First

`shared`의 zod 스키마가 **웹과 API의 단일 진실 공급원**입니다.

- 웹: `react-hook-form` + zod resolver로 폼 검증, 응답 타입은 shared 타입 재사용.
- API: `nestjs-zod`로 요청 DTO 검증.
- 두 레이어가 같은 스키마를 참조하므로, 응답 형태가 어긋나는 **타입 드리프트가 구조적으로 차단**됩니다.

> 계산 정책도 `shared`에 격리되어 단위 테스트로 검증하지만, **산식 자체는 공개하지 않습니다**(클라이언트 자산).

---

## 4. API 계층 / API Layering

NestJS의 module → controller → service 경계를 유지합니다.

- **module** — 도메인 단위(매입·정산·환율·스토어·설정·인증 등)로 분리.
- **controller** — HTTP 경계. 요청 검증은 shared zod 스키마로 통일.
- **service** — 비즈니스 규칙. 외부 연동과 계산 정책 호출은 여기서만.
- **prisma** — 데이터 접근 계층.

외부 연동(시세·환율·정산)은 **전부 서버측 service에서** 처리하고 브라우저에 노출하지 않습니다. *(연동 방식은 비공개)*

---

## 5. 인증 / Auth

- passport-jwt + bcrypt.
- 조직(org) 단위 공유 계정 모델 — 같은 팀이 동일 권한으로 데이터를 공유.

---

## 6. 성능 하네스 / Performance Harness

자주 진입하는 화면(설정·계정·환율)의 **API 왕복 수와 p95 latency**를 반복 측정하고, 변경 전/후 결과를 저장해 비교합니다.

- 측정 대상 예: 설정 화면의 개별 요청 4개 vs `settings/bootstrap` 단일 요청.
- 최적화는 마이크로 튜닝이 아니라 **API 경계·요청 수의 구조적 재설계** 중심.
- 측정 스크립트는 라운드 수·시나리오·출력 경로를 환경변수로 받아 before/after 리포트를 생성.

*(구체 수치는 클라이언트 운영 데이터라 공개하지 않습니다.)*

---

## 7. 품질 게이트 / Quality Gates

- ESLint 9 flat config + Prettier + lint-staged + Husky (커밋 훅).
- TypeScript strict.
- `shared` 계산 정책 단위 테스트.
- Turborepo로 `typecheck` / `build`를 패키지 순서대로 검증.
