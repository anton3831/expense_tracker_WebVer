# Vietnam Travel Expense Tracker — 구현 계획

> PRD v2.0 기반 | Gemini API + SQLite | 2026-03-09

---

## Phase 1: 프로젝트 초기화 & 데이터 레이어

> 의존성: 없음 | 복잡도: Medium

### 1.1 Next.js 프로젝트 설정
- [ ] `package.json` 생성 (name: expense-tracker-web)
- [ ] Next.js 15 + TypeScript + Tailwind + App Router 설치
- [ ] `npm install @google/generative-ai better-sqlite3 drizzle-orm drizzle-kit date-fns zod lucide-react clsx`
- [ ] `npm install -D @types/better-sqlite3`
- [ ] `next.config.ts` — `serverExternalPackages: ['better-sqlite3']` 설정 (네이티브 모듈 필수)
- [ ] `.env.local.example` 생성 (`GEMINI_API_KEY=`)
- [ ] `.gitignore` — `.env.local`, `data/*.db`, `.next/` 포함

### 1.2 타입 & 상수
- [ ] `src/types/index.ts` — `Expense`, `ExchangeRate`, `Category` 타입
- [ ] `src/constants/index.ts` — `CATEGORIES`, `DEFAULT_EXCHANGE_RATE(0.057)`, `CATEGORY_ICONS`

### 1.3 SQLite & Drizzle ORM
- [ ] `src/db/schema.ts` — `expenses`, `exchange_rates` 테이블 스키마
- [ ] `src/lib/db.ts` — better-sqlite3 싱글톤 + Drizzle 초기화 + 테이블 자동 생성
- [ ] `drizzle.config.ts` — DB 파일 경로 (`./data/expenses.db`)
- [ ] `data/` 디렉토리 생성

### 1.4 유틸리티 라이브러리
- [ ] `src/lib/currency.ts` — `vndToKrw(amount, rate)`, `formatVnd`, `formatKrw`
- [ ] `src/lib/date.ts` — `getLocalDate()`, `getMonthDays(year, month)`, `groupByDate`

### 1.5 Expenses API Routes
- [ ] `src/app/api/expenses/route.ts` — GET (날짜/월 조회), POST (생성 + Zod 검증)
- [ ] `src/app/api/expenses/[id]/route.ts` — DELETE

### 1.6 ExchangeRateContext (기본 환율)
- [ ] `src/contexts/ExchangeRateContext.tsx` — 기본값 0.057, 전역 Provider
- [ ] `src/hooks/useExchangeRate.ts` — 기본 버전 (Phase 6에서 실시간 업그레이드)

### 1.7 핵심 훅
- [ ] `src/hooks/useExpenses.ts` — API Routes 경유 CRUD

### 1.8 공통 레이아웃
- [ ] `src/app/layout.tsx` — 루트 레이아웃 + ExchangeRateContext Provider
- [ ] `src/app/page.tsx` — `/calendar` 리다이렉트
- [ ] `src/components/layout/BottomNav.tsx`
- [ ] `src/components/layout/PageHeader.tsx`
- [ ] `src/components/ui/Button.tsx`
- [ ] `src/components/ui/Card.tsx`
- [ ] `src/components/ui/LoadingSpinner.tsx`
- [ ] `src/components/ui/Modal.tsx`

### Phase 1 완료 기준
- [ ] `npm run dev` 정상 기동
- [ ] `/` → `/calendar` 리다이렉트 동작
- [ ] SQLite CRUD API 동작 확인 (curl 또는 테스트)
- [ ] `serverExternalPackages` 빌드 에러 없음
- [ ] TypeScript 컴파일 에러 없음

---

## Phase 2: 달력 뷰

> 의존성: Phase 1 완료 | 복잡도: Medium | Phase 3/4와 병렬 가능

### 2.1 달력 훅
- [ ] `src/hooks/useCalendar.ts` — 월 이동, API 경유 DayTotal 계산

### 2.2 달력 컴포넌트
- [ ] `src/components/calendar/MonthNavigator.tsx`
- [ ] `src/components/calendar/CalendarDay.tsx` — VND 합계 표시 + 탭 이동
- [ ] `src/components/calendar/CalendarGrid.tsx` — 7열 그리드

### 2.3 달력 페이지
- [ ] `src/app/calendar/page.tsx`

### Phase 2 완료 기준
- [ ] `/calendar` 현재 월 달력 표시
- [ ] 이전/다음 월 이동
- [ ] 지출 있는 날짜 금액 표시
- [ ] 날짜 탭 → `/day/YYYY-MM-DD` 이동
- [ ] 375px 레이아웃 정상

---

## Phase 3: 일별 지출 목록

> 의존성: Phase 1 완료 | 복잡도: Medium | Phase 2/4와 병렬 가능

### 3.1 지출 목록 컴포넌트
- [ ] `src/components/layout/CurrencyDisplay.tsx` — ExchangeRateContext 활용
- [ ] `src/components/expense/ExpenseItem.tsx` — 카테고리 아이콘 + 금액 + 삭제
- [ ] `src/components/expense/ExpenseList.tsx` — 목록 + 합계 + 빈 상태

### 3.2 일별 페이지
- [ ] `src/app/day/[date]/page.tsx`

### Phase 3 완료 기준
- [ ] `/day/2026-03-09` 지출 목록 표시 (SQLite API)
- [ ] VND + KRW 동시 표시 (Context 환율)
- [ ] 삭제 확인 모달 후 항목 제거
- [ ] 빈 상태 UI 표시

---

## Phase 4: 수동 지출 입력

> 의존성: Phase 1 완료 | 복잡도: Medium | Phase 2/3와 병렬 가능

### 4.1 지출 입력 폼
- [ ] `src/components/expense/ExpenseForm.tsx`
  - [ ] VND 금액 입력 + 천 단위 포맷
  - [ ] KRW 실시간 미리보기 (ExchangeRateContext)
  - [ ] 카테고리 6개 아이콘 버튼
  - [ ] 메모 입력 (max 100)
  - [ ] 날짜 선택
  - [ ] Zod 검증

### 4.2 지출 입력 페이지
- [ ] `src/app/add/page.tsx` — POST /api/expenses + 저장 후 리다이렉트

### Phase 4 완료 기준
- [ ] `/add` 폼 표시 + KRW 실시간 표시
- [ ] 저장 → SQLite 확인 → 리다이렉트
- [ ] `?date=` 프리셋 동작
- [ ] 검증 에러 표시

---

## Phase 5: OCR 연동 (Gemini)

> 의존성: Phase 4 완료 | 복잡도: High | GEMINI_API_KEY 필수

### 5.1 Gemini Vision 래퍼
- [ ] `src/lib/gemini.ts` — Gemini 2.0 Flash, base64 이미지 → amountVnd 추출

### 5.2 OCR API 라우트
- [ ] `src/app/api/ocr/route.ts`
  - [ ] POST 핸들러 + Zod 검증 (5MB)
  - [ ] 서버 메모리 Rate Limit (시간당 20회)
  - [ ] 실패 시 `{ amountVnd: null, confidence: 'failed' }` (HTTP 200)

### 5.3 카메라 컴포넌트
- [ ] `src/components/ocr/CameraCapture.tsx` — capture="environment" + 1024px 리사이즈

### 5.4 OCR 결과 미리보기
- [ ] `src/components/ocr/OcrResultPreview.tsx` — 금액 확인/수정 + 실패 메시지

### 5.5 OCR 훅
- [ ] `src/hooks/useOcr.ts` — useReducer 상태 머신 + 클라이언트 Rate Limit (localStorage)

### 5.6 /add 페이지 OCR 통합
- [ ] `src/app/add/page.tsx` 수정 — OCR 탭 / 수동 탭 전환

### Phase 5 완료 기준
- [ ] OCR / 수동 탭 전환
- [ ] 카메라 → Gemini 금액 추출 → 미리보기
- [ ] 이미지 ~300KB 확인
- [ ] OCR 실패 시 수동 입력 전환
- [ ] 서버+클라이언트 이중 Rate Limit 동작
- [ ] GEMINI_API_KEY 클라이언트 미노출 확인

---

## Phase 6: 실시간 환율 + 설정

> 의존성: Phase 1 완료 | 복잡도: Medium | Phase 3과 병렬 가능

### 6.1 환율 API 라우트
- [ ] `src/app/api/exchange-rate/route.ts`
  - [ ] open.er-api.com 호출 + revalidate: 3600
  - [ ] SQLite `exchange_rates` 저장 (오프라인 캐시)
  - [ ] 외부 API 실패 시 SQLite 최신 레코드 반환

### 6.2 환율 훅 + Context 업그레이드
- [ ] `src/hooks/useExchangeRate.ts` — 실시간 fetch + SQLite 폴백 + 수동 설정
- [ ] `src/contexts/ExchangeRateContext.tsx` — 실시간 환율로 업데이트

### 6.3 설정 페이지
- [ ] `src/app/settings/page.tsx` — 환율 표시 + 소스 + 새로고침 + 수동 입력

### 6.4 전역 환율 연동 확인
- [ ] 환율 변경 → 달력/일별목록/입력폼 KRW 즉시 반영 검증

### Phase 6 완료 기준
- [ ] `/settings` 환율 표시 + 새로고침 동작
- [ ] 수동 환율 변경 → 전체 KRW 즉시 반영
- [ ] 오프라인 시 SQLite 캐시 사용

---

## Phase 7: PWA + 마무리

> 의존성: Phase 1~6 전체 완료 | 복잡도: Low

### 7.1 PWA
- [ ] `public/manifest.json`
- [ ] `public/icon-192.png`, `public/icon-512.png`
- [ ] `src/app/layout.tsx` PWA 메타태그

### 7.2 빈 상태 UI
- [ ] 달력: 빈 월 안내 + CTA
- [ ] 일별: 빈 날짜 메시지 + "추가" 버튼

### 7.3 모바일 폴리싱
- [ ] 375px / 390px / 414px 반응형
- [ ] 터치 영역 44px 이상
- [ ] iOS Safe Area 패딩

### 7.4 최종 검증
- [ ] `npm run build` 성공 (0 errors)
- [ ] TypeScript strict 에러 없음
- [ ] PRD Section 13 DoD 6개 전체 통과

---

## 병렬 실행 가이드

```
Phase 1 완료
    ↓
Phase 2 ─────────────────┐
Phase 3 ─────────────────┤ 동시 진행 가능
Phase 4 ─────────────────┘
    ↓           ↓
Phase 5      Phase 6 (Phase 3과 병렬 가능)
(Phase 4 필요)
    ↓
Phase 7
```
