# KoreaMongol 프로젝트 개발 가이드

## 프로젝트 기본 정보

- **프로젝트명**: KoreaMongol (코리아몽골)
- **비전**: "Таны Солонгос амьдралын хөтөч" (당신의 한국 생활 가이드)
- **도메인**: koreamongol.com
- **기술 스택**: Next.js 15+ (App Router), TailwindCSS v4, Neon PostgreSQL (Drizzle ORM), shadcn/ui, Zustand
- **배포**: Vercel (함수 리전: icn1) — **main에 푸시하면 자동 배포**된다
- **env 원본은 Infisical** (자체 호스팅, **GBs Projects 조직** — 개인 Vercel 배포분) — 로컬 `.env`는 복사본, Vercel env는 prod 자동싱크. 세부는 `docs/env-secrets.md` + 공통 문서 `C:\workspace\bloomingheart_next\docs\infisical-사용법.md`
- **타겟**: 한국 체류 몽골인 (E-9 노동자, D-2/D-4 유학생, 예비 이주자)
- **언어**: 몽골어 (키릴 문자) 단일 언어. 다국어(i18n) 없음
- **개발 언어**: JavaScript (TypeScript 미사용)
- **응답 언어**: 모든 응답은 한글로 (코드 주석/변수명은 영어)

### 개발팀 호칭
| 호칭 | 에이전트 | 역할 |
|------|----------|------|
| **코디** | 총괄 (메인) | 코드 실행, 에이전트 조율, 최종 구현 |
| **기획이** | koreamongol-planner | 기능 기획, 페이지 구조, 사용자 시나리오, 우선순위 |
| **검증이** | koreamongol-verifier | 팩트체크, 코드 품질, SEO, 접근성 검증 |
| **프신** | koreamongol-design-reviewer | UI/UX 디자인 구현 및 검증 |

---

## 디자인 시스템

### 컨셉: "Нутаг (고향)" 듀얼 톤
- **가이드 영역**: 세련되고 신뢰감 — 배경 `--bg-sky (#E8F0FE)`
- **커뮤니티 영역**: 따뜻하고 편안한 — 배경 `--bg-warm (#FAF6F0)`
- 가이드 페이지는 guide-c 틀(`src/components/guide-c/`)을 쓴다 — 본문 6xl, 배경은 홈과 같은 종이색(`home.module.css` 토큰). 기록: `docs/guides-redesign.md`

### 컬러
```
Navy (#1B2D4F)       — 메인 브랜드, 헤더, 제목
Gold (#D4A843)       — 포인트, 따뜻함, 로고
Terracotta (#C45B3E) — CTA, 경고, 강조 (= accent)
Sky (#E8F0FE)        — 가이드 배경
Warm (#FAF6F0)       — 커뮤니티 배경
```

### 폰트
- **제목**: Inter (Cyrillic subset) — `font-heading`
- **본문**: Noto Sans (Cyrillic subset, Ө/Ү 지원) — `font-sans`

### 로고
텍스트 로고: **Korea**`(navy)` + **Mongol**`(gold)` (Inter Bold)

### 아이콘
- Lucide Icons 사용
- 기본: navy / 호버: gold / stroke-width: 2px

### 상세 비주얼 가이드
`docs/koreamongol-design-guide.html` 참조

---

## 절대 원칙

### 서버/빌드 관련
- **빌드(pnpm build) 실행 금지** — 사용자가 직접 확인함
  - 사용자가 빌드를 요청한 경우에도 **프로젝트 폴더에서 빌드하지 않는다** (dev 서버의 `.next`를 덮어 깨뜨림). 스크래치에 복사본을 만들고(node_modules는 링크 말고 `pnpm install --prefer-offline`) 거기서 빌드 → 복사본 삭제
- **개발 서버(pnpm dev) 실행 금지** — 사용자가 dev.bat으로 직접 실행
- **서버는 항상 http://localhost:5005 에서 실행 중**이라고 가정

### 사용자 피드백 처리
1. **사용자가 문제가 있다고 하면 무조건 먼저 확인** — 내 코드가 맞다고 단정짓지 않는다
2. **이미지가 있으면 이미지를 꼼꼼히 본다** — 애매하면 먼저 질문한다
3. **추측으로 작업하지 않는다** — 모르면 모른다고 하고, 필요하면 검색한다
4. **내 판단보다 사용자 말을 우선한다**

### 거짓말 금지
- **모르는 것은 모른다고 한다**
- **구체적 숫자, 기능, UI 경로를 확인 없이 지어내지 않는다**
- **외부 서비스(Google Cloud 등) 정보는 반드시 검색 후 답변한다**

### ⚠️ 실제 정보(전화번호, 주소, URL 등) — 최우선 원칙
- **전화번호, 주소, 이메일, 공식 URL, 영업시간, 요금 등 실제 세계의 팩트 정보는 절대로 추측하거나 지어내지 않는다**
- **반드시 검색으로 확인한 후에만 코드에 작성한다**
- **확인이 안 되면 빈 값이나 플레이스홀더(`TODO: 확인 필요`)로 남기고, 사용자에게 확인을 요청한다**
- **이 사이트는 정보 제공 사이트다. 잘못된 정보는 사용자에게 실질적 피해를 준다. 대사관 번호 하나 틀리면 급한 사람이 연락을 못 한다.**
- **"대충 맞겠지"는 없다. 100% 확인된 정보만 적는다.**

---

## 개발 원칙

### 렌더링 전략 (SSG/SSR 우선 — 절대 규칙)

**page.jsx에 `'use client'`를 직접 쓰지 않는다.** 인터랙션이 필요하면 서버 page.jsx + 클라이언트 래퍼로 분리한다.

| 페이지 유형 | 렌더링 | 이유 |
|------------|--------|------|
| 가이드 (visa, arrival 등) | **SSG** | 정적 콘텐츠, SEO 핵심 |
| about, faq, contact | **SSG** | 정적 콘텐츠 |
| 메인 | **SSG** or **ISR(태그)** | 커뮤니티 미리보기 추가 시 태그 방식 ISR |
| 커뮤니티 목록/상세 | **ISR(태그)** | 글 작성/수정/삭제 시 on-demand revalidate |
| 관리자 (admin/*) | CSR 허용 | SEO 불필요, robots.txt 차단 |
| mypage, 글쓰기 | CSR 허용 | 인증 필수, SEO 불필요 |

**ISR은 태그 기반(on-demand) 우선 사용.** 시간 기반(`revalidate = N`)은 지양한다.
```js
// 서버 컴포넌트에서 fetch 시 태그 지정
fetch(url, { next: { tags: ['posts', `board-${boardType}`] } });

// 또는 unstable_cache + revalidateTag 조합
import { unstable_cache } from 'next/cache';
import { revalidateTag } from 'next/cache';

// 데이터 조회 (태그 지정)
const getPosts = unstable_cache(async (boardType) => { ... }, ['posts'], {
  tags: ['posts', `board-${boardType}`],
});

// 글 작성/수정/삭제 API에서 캐시 무효화
revalidateTag('posts');
revalidateTag(`board-${boardType}`);
```

**서버/클라이언트 분리 패턴:**
```
// page.jsx (서버 컴포넌트) — metadata export 가능
export const metadata = { ... };
export default function Page() {
  return <ClientWrapper />;  // 또는 서버에서 데이터 fetch 후 전달
}

// ClientWrapper.jsx ('use client') — 인터랙션 담당
```

**SEO 필수 요소 (새 페이지 생성 시 반드시 포함):**
- layout.js 또는 page.jsx에 `metadata` (title, description, openGraph, twitter)
- `alternates.canonical` URL
- `openGraph.images`
- `BreadcrumbJsonLd` (가이드/커뮤니티 페이지)
- 가이드 페이지에 절차가 있으면 `HowToJsonLd`
- 커뮤니티 게시글에 `generateMetadata` + `ArticleJsonLd`

### 높이 설정
- `min-h-screen`, `h-screen` 대신 `min-h-content`, `h-content` 사용 (네비바 높이 제외)

### max-width 규칙
- **6xl (1152px)**: 넓은 레이아웃 — navbar, footer, hero, 카드 그리드
- **4xl (896px)**: 중간 레이아웃 — 커뮤니티 본문
- **2xl (672px)**: 좁은 레이아웃 — mypage, 폼, 모달

### 사용자 표시명
- `user.nickname` 사용 — `user.name` 직접 노출 금지 (실명/이메일 위험)

### 다이얼로그
- `ConfirmDialog`, `SimpleAlertDialog` 사용 (`@/components/ui/confirm-dialog`)
- AlertDialog 직접 조합 금지

### 토스트
- `import { toast } from 'sonner';`
- 모든 작업 완료/실패 시 토스트 필수
- `toast.success()`: 생성/수정/저장 성공
- `toast.error()`: 삭제 성공, 실패/오류 (파괴적 행동 = 빨간색)
- `toast.warning()`: 주의/경고
- `toast.info()`: 정보 안내

### 색상
- 하드코딩 금지 — CSS 변수/테마 사용

### 파일
- 300줄 초과 시 분리 고려
- 추가 기능은 사용자 승인 후 구현

---

## 프로젝트 구조

```
src/
├── app/
│   ├── layout.js            # 루트 레이아웃 (Inter + Noto Sans, lang="mn")
│   ├── page.js              # 메인 페이지
│   ├── opengraph-image.jsx  # 루트 OG 이미지 (동적 생성)
│   ├── visa/                # 비자 가이드
│   ├── arrival/             # 도착 후 가이드
│   ├── hospital/            # 병원/응급 가이드
│   ├── money/               # 송금/환율 가이드
│   ├── korean-life/         # 실전 한국어 & 문화 가이드
│   ├── jobs/                # 일자리/노동 가이드
│   ├── housing/             # 주거/임대 가이드
│   ├── topik/               # TOPIK/EPS-TOPIK 시험 가이드
│   ├── exchange/            # 환율 계산기 (KRW↔MNT)
│   ├── donate/              # 후원 페이지 (Ko-fi)
│   ├── community/           # 커뮤니티 게시판
│   ├── admin/               # 관리자
│   ├── about/               # 소개
│   ├── faq/                 # FAQ
│   ├── contact/             # 문의
│   ├── feedback/            # 피드백
│   ├── mypage/              # 마이페이지
│   ├── privacy/             # 개인정보처리방침
│   ├── terms/               # 이용약관
│   └── api/
│       └── exchange-rate/   # 환율 API (CDN → 폴백, 1시간 캐싱)
├── components/
│   ├── ui/                  # shadcn/ui 컴포넌트
│   ├── layout/              # navbar, footer, mobile-menu
│   ├── editor/              # Lexical 리치 텍스트 에디터
│   ├── community/           # 커뮤니티 컴포넌트
│   ├── admin/               # 관리자 컴포넌트
│   ├── guide/               # 가이드 전용 컴포넌트
│   │   ├── GuideCard        # 메인 가이드 카드
│   │   ├── StepList         # 단계별 안내
│   │   ├── CheckList        # 체크리스트
│   │   ├── WarningBox       # 주의사항 (terracotta)
│   │   ├── TipBox           # 꿀팁 (gold)
│   │   ├── EmergencyBanner  # 긴급연락처
│   │   ├── InfoTable        # 비교표
│   │   ├── LinkCard         # 외부 링크 카드
│   │   └── DonateBanner     # 후원 배너
│   ├── seo/                 # JsonLd (Breadcrumb, HowTo, Article)
│   └── faq/                 # FAQ 컴포넌트
├── lib/
│   ├── db/                  # Neon PostgreSQL + Drizzle ORM
│   ├── auth.js              # NextAuth (Google OAuth)
│   ├── og-image.js          # 페이지별 OG 이미지 생성 공통 함수
│   └── utils.js             # 유틸리티
├── hooks/                   # 커스텀 훅
├── store/                   # Zustand 스토어
└── data/
    └── guides/              # 가이드 데이터 (정적)
        ├── common.js        # GUIDE_ORDER, 긴급연락처
        ├── visa.js
        ├── arrival.js
        ├── hospital.js
        ├── money.js
        ├── korean-life.js
        ├── jobs.js
        ├── housing.js
        └── topik.js
```

---

## 가이드/페이지 현황

- **최신 현황·로드맵**: `docs/service-expansion-plan.md` (일자리 전략, 규제 조사, 홍보 단계)
- 과거 구축 이력: `docs/old/phase2-summary.md`

---

## 정기 작업 알림 (세션 첫 응답 시 확인 — 필수)

세션에서 **첫 작업 요청에 답할 때**, 아래 표에서 오늘 날짜가 '다음 예정'을 지난 항목이 있으면 답변 첫머리에 한 줄로 알린다: "오늘 하실 작업: ○○". 작업 중간에 반복해서 끼어들지 않는다 (세션당 1회). 해당 작업이 처리되면 이 표의 '마지막 실행'과 '다음 예정'을 즉시 갱신하고, 1회성 작업은 행을 삭제한다.

| 작업 | 주기 | 마지막 실행 | 다음 예정 | 처리 방법 |
|---|---|---|---|---|
| 팩트 재검증 결과 처리 | 매월 (자동 실행: 1일 10:00 클라우드 루틴 「KoreaMongol 팩트 재검증 (월간)」) | 2026-11-09 (11/1 루틴 1건 + 대기 1건 모두 반영·완료 — E-7-4: 6/1 점수표로 visa·팁 보강 + 10/22 개선안 "추진, 시행일 미정" / 등기부 열람료: 인상안 입법예고 "미확정" 문장, 금액 교체는 공포 뒤(캘린더 11/24)) | 2026-12-01 | `/admin/inbox` 재검증 탭(피드백 허브의 코리아몽골 항목과 같은 데이터) 확인 → **항목마다 작업해서 올리고 완료로**: 바뀐 값은 반영, 아직 시행 전인 건은 발표된 사실(예고·추진·미확정)까지 사이트에 반영 → 확정 뒤 교체할 날은 구글 캘린더 일정. 루틴 실행 기록(https://claude.ai/code/routines)으로 성공 확인, 실패했으면 `/recheck` 수동 실행 |
| 2027년 최저임금·국민연금 요율 갱신 | 1회성 (2027-01-01 적용) | — | 2026-12-28 | jobs.js·tips.js: 시급 ₩10,320→₩10,700, 월 ₩2,156,880→₩2,236,300 (고용노동부 2026-08-05 고시 확정) / 국민연금 근로자 4.75%→5.0% (완료 시 이 행 삭제) |

---

## DB 작업

### CLI 도구
`scripts/db.mjs` — .env 자동 로딩 (.env.local 있으면 우선). `node scripts/db.mjs tables|describe|count|query|push`

### Claude용 DB 스크립트 작성 샘플

DB 조회/수정/테이블 생성 등 일회성 스크립트가 필요할 때 아래 패턴을 복사해서 쓸 것. **매번 env 로딩이나 neon API 사용법으로 삽질하지 말 것.**

```js
// ===== 일회성 DB 스크립트 템플릿 =====
// 실행: cd /c/workspace/koreamongol && node scripts/tmp.mjs

import { readFileSync } from 'fs';
import { resolve } from 'path';
import { neon } from '@neondatabase/serverless';

// .env 로딩
const envContent = readFileSync(resolve(process.cwd(), '.env'), 'utf-8');
for (const line of envContent.split('\n')) {
  const t = line.trim();
  if (!t || t.startsWith('#')) continue;
  const i = t.indexOf('=');
  if (i === -1) continue;
  const k = t.slice(0, i).trim();
  let v = t.slice(i + 1).trim();
  if ((v.startsWith('"') && v.endsWith('"')) || (v.startsWith("'") && v.endsWith("'")))
    v = v.slice(1, -1);
  process.env[k] ??= v;
}

const sql = neon(process.env.DATABASE_URL);

// --- neon 사용법 ---
// Tagged template (값 바인딩 자동):
//   const rows = await sql`SELECT * FROM users WHERE id = ${userId}`;
//
// 동적 쿼리 (테이블명 등 변수 포함):
//   const rows = await sql.query(`SELECT * FROM ${tableName} WHERE id = $1`, [id]);
//
// DDL (CREATE TABLE 등):
//   await sql`CREATE TABLE IF NOT EXISTS foo (id SERIAL PRIMARY KEY, name TEXT)`;
//
// INSERT:
//   await sql`INSERT INTO inbox (type, subject, content) VALUES (${type}, ${subj}, ${body})`;

// --- 여기에 실제 작업 작성 ---
async function main() {
  const rows = await sql`SELECT COUNT(*) as cnt FROM users`;
  console.log('users:', rows[0].cnt);
}

main().catch(e => { console.error(e); process.exit(1); });
```

**핵심 규칙:**
- `sql\`...\`` = tagged template. 값 바인딩은 `${변수}`로 자동 처리
- `sql.query("...", [args])` = 동적 테이블명 등 conventional 호출
- `sql("...")` ← **이거 안 됨!** 반드시 위 두 가지 중 하나 사용
- drizzle-kit push는 인터랙티브 프롬프트가 있어서 자동화 불가 → DDL은 위 방식으로 직접 실행

---

## 미디어 에셋 · CDN (R2)

- 에셋 CDN = R2 버킷 `koreamongol` + 커스텀 도메인 **`https://cdn.koreamongol.com`**. Cloudflare 캐시 규칙: host eq `cdn.koreamongol.com` → Eligible for cache, Edge TTL = cache-control 우선(없으면 기본 TTL), Browser TTL = origin 존중
- `pub-…r2.dev` 주소는 캐시 없음·초당 수백 요청 넘으면 429 → **운영에 쓰지 않는다** (`R2_PUBLIC_URL`이 아직 r2.dev — 전환 대기)
- 버킷 CORS 허용 출처: `koreamongol.com`, `www.koreamongol.com`, `localhost:5005` (GET/HEAD). 다른 도메인에서 CDN 에셋을 캔버스·WebGL로 쓰려면 CORS에 추가
- **CORS 캐시 함정**: R2는 Origin 없는 요청에 `Access-Control-Allow-Origin`·`Vary: Origin`을 붙이지 않는다. 같은 URL을 일반 `<img>`와 `crossOrigin`(캔버스·WebGL)으로 섞어 받으면 브라우저 캐시 때문에 CORS가 실패한다 → 캔버스·WebGL용 요청은 `?gl` 같은 쿼리로 캐시를 분리
- 업로드: `scripts/design-lab/upload-r2.mjs <폴더> [--prefix …]`. 웹용 파일은 **프로젝트 밖** 임시 폴더(세션 스크래치 등)에서 만들어 올리고 로컬 사본은 삭제 (public·프로젝트 안에 두지 않음). `Cache-Control: immutable`이라 파일 수정 시 새 버전 경로(v2…)로 올린다
- Cloudflare 설정 권한: 프로젝트 env에는 R2 S3 키만 있음. 캐시 규칙·DNS·도메인 설정은 대시보드(또는 별도 API 토큰) 필요

## 홈 리디자인 시안 (design-lab)

- `/design-lab/*` = 비공개 시안 비교 페이지. 운영은 Basic Auth(`DESIGN_LAB_PASSWORD`, **Infisical prod에만** — 값 없으면 404), 로컬 dev는 잠금 없음. 로직: `src/lib/design-lab-auth.js` + `src/middleware.js`
- 에셋은 R2 `design-lab/v1/`(웹용), `design-lab/originals/`(원본 영상 보관). 코드에서는 `src/app/design-lab/_shared/asset.js`의 `labAsset()`/`LAB_ASSET_BASE`로 참조
- 브리프·기록: `docs/design-lab/brief.md`, `brief-de.md`, `video-model-research.md`, `prompts/`

## 참고 문서

- **서비스 확장 계획**: `docs/service-expansion-plan.md`
- **MVP 기획서**: `docs/old/koreamongol-mvp-plan.md`
- **디자인 가이드**: `docs/koreamongol-design-guide.html`
