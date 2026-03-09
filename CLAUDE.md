# Vietnam Travel Expense Tracker

## 개요

베트남 여행 중 영수증 사진 → AI OCR → VND + KRW 자동 표시 모바일 웹 가계부.

- **OCR**: Claude 3.5 Haiku Vision (베트남 영수증 금액 추출)
- **환율**: open.er-api.com 실시간 VND/KRW (1시간 캐시)
- **저장**: localStorage (DB 없음, 여행용 앱)

## 기술 스택

- Next.js 15 + TypeScript + App Router
- Tailwind CSS (모바일 퍼스트, 375px 기준)
- @google/generative-ai (Gemini 2.0 Flash Vision)
- better-sqlite3 + drizzle-orm + drizzle-kit
- date-fns, zod, lucide-react, clsx

## 빌드 & 실행

```bash
npm install && npm run dev      # 개발 서버 (localhost:3000)
npm run build && npm run lint   # 빌드 + 린트
```

## 환경 변수

```bash
GEMINI_API_KEY=AIza...         # 서버 사이드 전용, 클라이언트 노출 금지
```

## 디렉토리 구조

```
src/
├── app/         # 페이지: /calendar /day/[date] /add /settings + API Routes
├── components/  # calendar/ expense/ ocr/ layout/ ui/
├── hooks/       # useExpenses useExchangeRate useCalendar useOcr
├── lib/         # db.ts currency.ts date.ts gemini.ts
├── db/          # schema.ts (Drizzle ORM)
├── types/       # Expense, ExchangeRate
└── constants/   # 기본 환율, 카테고리 목록
```

## 참고 문서

- `docs/PRD.md` — 제품 요구사항
- `docs/ROADMAP.md` — 구현 로드맵 (7 Phases)
- `spec.md` — 기능 명세 (API, 데이터 모델)
- `prompt_plan.md` — Phase별 체크리스트
- `.claude/rules/project-conventions.md` — 설계 원칙 + 코딩 컨벤션
