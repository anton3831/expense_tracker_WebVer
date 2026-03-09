# ROADMAP: 베트남 여행 가계부 (Vietnam Travel Expense Tracker)

> PRD v2.0 (2026-03-09) 기반 구현 로드맵 — Gemini API + SQLite
> 전체 7개 Phase, 순차 실행 기본 + 병렬 가능 구간 명시

---

## 전체 진행 현황

| Phase | 이름 | 복잡도 | 상태 |
|-------|------|--------|------|
| 1 | 프로젝트 초기화 & 데이터 레이어 | Medium | Not Started |
| 2 | 달력 뷰 | Medium | Not Started |
| 3 | 일별 지출 목록 | Medium | Not Started |
| 4 | 수동 지출 입력 | Medium | Not Started |
| 5 | OCR 연동 (Gemini) | High | Not Started |
| 6 | 실시간 환율 + 설정 | Medium | Not Started |
| 7 | PWA + 마무리 | Low | Not Started |

### 의존성 다이어그램

```
Phase 1 (기반 + SQLite + ExchangeRateContext)
  ├── Phase 2 (달력) ───┐
  ├── Phase 3 (일별 목록) ─┤ 병렬 가능
  ├── Phase 4 (수동 입력) ─┘
  ├── Phase 5 (OCR) ── Phase 4 완료 필요
  └── Phase 6 (환율) ── Phase 1 완료 후 언제든
Phase 7 (PWA) ── 모든 Phase 완료 후
```

**병렬 실행 가능 구간**:
- Phase 2 + Phase 3 + Phase 4: 모두 Phase 1 완료 후 독립적으로 개발 가능
- Phase 3 + Phase 6: 일별 목록과 환율 설정은 병렬 가능

---

## Phase 1: 프로젝트 초기화 & 데이터 레이어

**목표**: Next.js 프로젝트 설정, SQLite + Drizzle ORM 기반 데이터 레이어 구축, ExchangeRateContext, expenses CRUD API Routes, 공통 레이아웃 완성

**복잡도**: Medium (localStorage 대비 SQLite 설정 추가)

**의존성**: 없음 (최초 Phase)

### 세부 작업

#### 1.1 프로젝트 초기화
- [ ] Next.js 15 + TypeScript + App Router 프로젝트 생성
- [ ] Tailwind CSS 설정
- [ ] 의존성 설치: `@google/generative-ai`, `better-sqlite3`, `drizzle-orm`, `drizzle-kit`, `date-fns`, `zod`, `lucide-react`, `clsx`
- [ ] `@types/better-sqlite3` 설치
- [ ] ESLint / Prettier 설정
- [ ] `.env.local` 템플릿 생성 (`GEMINI_API_KEY` 포함)
- [ ] `.gitignore` 설정 (`.env.local`, `data/*.db` 포함)
- [ ] `next.config.ts` — `serverExternalPackages: ['better-sqlite3']` 설정 (네이티브 모듈 빌드 이슈 방지)

**산출물**: `package.json`, `tsconfig.json`, `tailwind.config.ts`, `next.config.ts`, `.env.local.example`

#### 1.2 타입 & 상수 정의
- [ ] `src/types/index.ts` — `Expense`, `ExchangeRate`, `Category` 타입
- [ ] `src/constants/index.ts` — 카테고리 목록, 기본 환율(`0.057`), 카테고리 아이콘 매핑

**산출물**: `src/types/index.ts`, `src/constants/index.ts`

#### 1.3 SQLite & Drizzle ORM 설정
- [ ] `src/db/schema.ts` — `expenses`, `exchange_rates` 테이블 Drizzle 스키마 정의
- [ ] `src/lib/db.ts` — better-sqlite3 싱글톤 연결 + Drizzle ORM 초기화
- [ ] `drizzle.config.ts` — DB 파일 경로 (`./data/expenses.db`), 스키마 경로 설정
- [ ] `data/` 디렉토리 생성 + `.gitignore`에 `data/*.db` 추가
- [ ] DB 초기화 스크립트: 앱 시작 시 테이블 자동 생성

**산출물**: `src/db/schema.ts`, `src/lib/db.ts`, `drizzle.config.ts`

#### 1.4 유틸리티 라이브러리
- [ ] `src/lib/currency.ts` — `vndToKrw(amount, rate)`, `formatVnd(amount)`, `formatKrw(amount)`
- [ ] `src/lib/date.ts` — `getLocalDate()`, `getMonthDays(year, month)`, `groupByDate(expenses)`

**산출물**: `src/lib/currency.ts`, `src/lib/date.ts`

#### 1.5 Expenses CRUD API Routes
- [ ] `src/app/api/expenses/route.ts`
  - GET: `?date=YYYY-MM-DD` 또는 `?year=YYYY&month=MM` 조회
  - POST: 새 지출 생성 (Zod 검증 포함)
- [ ] `src/app/api/expenses/[id]/route.ts`
  - DELETE: ID로 지출 삭제

**산출물**: `src/app/api/expenses/` 디렉토리

#### 1.6 ExchangeRateContext (기본 환율)
- [ ] `src/contexts/ExchangeRateContext.tsx` — 기본 환율(`0.057`)로 초기화, 앱 전역 단일 출처 제공
- [ ] `src/hooks/useExchangeRate.ts` — 기본 버전 (상수 반환, Phase 6에서 실시간 업그레이드)

**산출물**: `src/contexts/ExchangeRateContext.tsx`, `src/hooks/useExchangeRate.ts`

#### 1.7 커스텀 훅 — useExpenses
- [ ] `src/hooks/useExpenses.ts` — API Routes 경유 CRUD
  - `addExpense(expense)`: POST /api/expenses
  - `deleteExpense(id)`: DELETE /api/expenses/[id]
  - `getExpensesByDate(date)`: GET /api/expenses?date=
  - `getMonthlyExpenses(year, month)`: GET /api/expenses?year=&month=

**산출물**: `src/hooks/useExpenses.ts`

#### 1.8 공통 레이아웃 & UI 컴포넌트
- [ ] `src/app/layout.tsx` — 루트 레이아웃 + ExchangeRateContext Provider 래핑
- [ ] `src/app/page.tsx` — `/` → `/calendar` 리다이렉트
- [ ] `src/components/layout/BottomNav.tsx`
- [ ] `src/components/layout/PageHeader.tsx`
- [ ] `src/components/ui/Button.tsx`
- [ ] `src/components/ui/Card.tsx`
- [ ] `src/components/ui/LoadingSpinner.tsx`
- [ ] `src/components/ui/Modal.tsx`

**산출물**: 위 파일 목록 전체

### 완료 기준 (DoD)
- [ ] `npm run dev` 정상 기동
- [ ] `/` → `/calendar` 리다이렉트 동작
- [ ] BottomNav 하단 고정 렌더링
- [ ] SQLite DB에 테스트 expenses CRUD 정상 동작 (API 호출로 확인)
- [ ] ExchangeRateContext에서 기본 환율(0.057) 정상 반환
- [ ] TypeScript 컴파일 에러 없음
- [ ] `next.config.ts` serverExternalPackages 설정 확인

---

## Phase 2: 달력 뷰

**목표**: 월별 달력 그리드를 표시하고, 각 날짜 셀에 일별 총 지출 금액을 렌더링

**복잡도**: Medium

**의존성**: Phase 1 완료 필수

### 세부 작업

#### 2.1 달력 커스텀 훅
- [ ] `src/hooks/useCalendar.ts` — 월 이동 상태 관리, 날짜 배열 생성, API 경유 일별 합계 계산

#### 2.2 달력 컴포넌트
- [ ] `src/components/calendar/MonthNavigator.tsx` — 이전/다음 월 이동, 현재 월 표시
- [ ] `src/components/calendar/CalendarDay.tsx` — 날짜 셀 (날짜 + VND 합계, 탭 시 /day/[date])
- [ ] `src/components/calendar/CalendarGrid.tsx` — 7열 그리드, 요일 헤더

#### 2.3 달력 페이지
- [ ] `src/app/calendar/page.tsx` — MonthNavigator + CalendarGrid + 월 합계

### 완료 기준 (DoD)
- [ ] `/calendar` 현재 월 달력 정상 표시
- [ ] 이전/다음 월 이동 동작
- [ ] 지출 있는 날짜 금액 표시 (SQLite API 조회)
- [ ] 날짜 탭 → `/day/YYYY-MM-DD` 이동
- [ ] 375px 모바일 레이아웃 정상
- [ ] 오늘 날짜 시각적 구분

---

## Phase 3: 일별 지출 목록

**목표**: 선택한 날짜의 지출 항목을 목록으로 표시하고 삭제 기능 제공

**복잡도**: Medium

**의존성**: Phase 1 완료 필수. Phase 2/4와 **병렬 개발 가능**

### 세부 작업

#### 3.1 지출 목록 컴포넌트
- [ ] `src/components/layout/CurrencyDisplay.tsx` — "₫ 150,000 / ₩ 8,550" (ExchangeRateContext 활용)
- [ ] `src/components/expense/ExpenseItem.tsx` — 카테고리 아이콘 + 금액 + 메모 + 삭제 버튼
- [ ] `src/components/expense/ExpenseList.tsx` — 목록 래퍼 + 일별 합계 + 빈 상태 처리

#### 3.2 일별 지출 페이지
- [ ] `src/app/day/[date]/page.tsx` — 날짜 파싱 + ExpenseList + "지출 추가" 버튼

### 완료 기준 (DoD)
- [ ] `/day/2026-03-09` 지출 목록 표시 (GET /api/expenses?date= 조회)
- [ ] VND + KRW 동시 표시 (ExchangeRateContext 환율 적용)
- [ ] 삭제 확인 모달 후 항목 제거 (DELETE /api/expenses/[id])
- [ ] 빈 상태 UI 표시
- [ ] "지출 추가" 버튼 → `/add` 이동

---

## Phase 4: 수동 지출 입력

**목표**: 사용자가 VND 금액, 카테고리, 메모를 입력하여 SQLite에 저장

**복잡도**: Medium

**의존성**: Phase 1 완료 필수. Phase 2/3과 **병렬 개발 가능**

### 세부 작업

#### 4.1 지출 입력 폼
- [ ] `src/components/expense/ExpenseForm.tsx`
  - VND 금액 입력 (천 단위 구분)
  - 입력 즉시 KRW 환산 미리보기 (ExchangeRateContext 활용)
  - 카테고리 6개 아이콘 버튼 그리드
  - 메모 입력 (선택, max 100)
  - 날짜 선택 (기본값: 오늘)
  - Zod 검증 (금액 > 0, 카테고리 필수)

#### 4.2 지출 입력 페이지
- [ ] `src/app/add/page.tsx` — ExpenseForm + POST /api/expenses + 저장 후 리다이렉트

### 완료 기준 (DoD)
- [ ] `/add` 지출 입력 폼 표시
- [ ] VND 입력 시 KRW 실시간 표시
- [ ] 저장 시 SQLite에 정상 저장 확인
- [ ] 저장 후 `/day/[date]` 이동
- [ ] `/add?date=2026-03-09` 날짜 프리셋 동작
- [ ] 검증 에러 표시

---

## Phase 5: OCR 연동 (Gemini)

**목표**: 카메라로 영수증 촬영 후 Gemini Vision API로 금액 추출, 사용자 확인 후 SQLite 저장

**복잡도**: High

**의존성**: Phase 4 완료 필수. `.env.local`에 `GEMINI_API_KEY` 필수

### 세부 작업

#### 5.1 Gemini Vision API 래퍼
- [ ] `src/lib/gemini.ts` — `@google/generative-ai` SDK 래퍼
  - Gemini 2.0 Flash 모델 사용
  - base64 이미지 → Vision API 호출
  - 응답 파싱: `{ amountVnd: number | null, confidence: string }`
  - `GEMINI_API_KEY` 미설정 시 즉시 throw

**산출물**: `src/lib/gemini.ts`

#### 5.2 OCR API 라우트
- [ ] `src/app/api/ocr/route.ts`
  - POST 핸들러: base64 이미지 수신
  - Zod 검증: 이미지 5MB 이하 (base64 기준)
  - Rate limit: 메모리 기반 시간당 20회 (Map 사용)
  - 에러 시 `{ amountVnd: null, confidence: 'failed' }` 반환 (HTTP 200)

**산출물**: `src/app/api/ocr/route.ts`

#### 5.3 카메라 캡처 컴포넌트
- [ ] `src/components/ocr/CameraCapture.tsx`
  - `<input type="file" accept="image/*" capture="environment">` (모바일 후면 카메라)
  - Canvas 1024px 리사이즈 + JPEG 0.8 (~300KB)
  - 리사이즈 중 로딩 스피너

**산출물**: `src/components/ocr/CameraCapture.tsx`

#### 5.4 OCR 결과 미리보기
- [ ] `src/components/ocr/OcrResultPreview.tsx`
  - 추출 금액 표시 (VND + KRW)
  - 금액 수정 입력 필드
  - 확인 / 다시 촬영 / 수동 입력 버튼
  - 실패 메시지 ("금액을 인식하지 못했습니다. 직접 입력해주세요")

**산출물**: `src/components/ocr/OcrResultPreview.tsx`

#### 5.5 OCR 상태 훅
- [ ] `src/hooks/useOcr.ts` — useReducer 기반 상태 머신
  - 상태: `idle → capturing → resizing → processing → preview → confirmed`
  - 에러 핸들링: `fallback` 상태로 수동 입력 전환
  - **클라이언트 Rate Limit**: localStorage로 1시간 내 호출 횟수 추적 (20회 초과 시 요청 차단)

**산출물**: `src/hooks/useOcr.ts`

#### 5.6 /add 페이지 OCR 통합
- [ ] `src/app/add/page.tsx` 수정 — OCR 탭 / 수동 탭 전환 UI

### 완료 기준 (DoD)
- [ ] OCR / 수동 탭 전환 동작
- [ ] 카메라 촬영 → Gemini OCR → 금액 미리보기 표시
- [ ] 이미지 300KB 이하 리사이즈 확인
- [ ] OCR 실패 시 수동 입력 전환
- [ ] 클라이언트 + 서버 이중 Rate Limit 동작 확인
- [ ] `GEMINI_API_KEY` 클라이언트 노출 없음 확인

---

## Phase 6: 실시간 환율 + 설정

**목표**: 실시간 환율 조회, SQLite 캐시, 수동 설정, ExchangeRateContext 실시간 연동

**복잡도**: Medium

**의존성**: Phase 1 완료 필수. Phase 4 이후 권장

### 세부 작업

#### 6.1 환율 API 라우트
- [ ] `src/app/api/exchange-rate/route.ts`
  - GET: `open.er-api.com/v6/latest/VND` 호출
  - `fetch(..., { next: { revalidate: 3600 } })`
  - 결과를 SQLite `exchange_rates` 테이블에도 저장 (오프라인 캐시)
  - 외부 API 실패 시 SQLite 최신 레코드 반환

**산출물**: `src/app/api/exchange-rate/route.ts`

#### 6.2 환율 훅 + Context 업그레이드
- [ ] `src/hooks/useExchangeRate.ts` 수정 (Phase 1 기본 버전 → 실시간)
  - `/api/exchange-rate` fetch
  - SQLite 캐시 폴백 (오프라인 시)
  - 수동 설정 기능 (`setManualRate`)
- [ ] `src/contexts/ExchangeRateContext.tsx` 수정 — 실시간 환율로 업데이트

#### 6.3 설정 페이지
- [ ] `src/app/settings/page.tsx`
  - 현재 환율 + 소스 (live/manual) 표시
  - 마지막 조회 시각
  - "새로고침" 버튼
  - 수동 환율 입력 + 저장 (SQLite 기록)

#### 6.4 전역 환율 연동 확인
- [ ] CalendarDay, ExpenseItem, CurrencyDisplay에서 ExchangeRateContext 환율 적용 검증

### 완료 기준 (DoD)
- [ ] `/settings` 환율 정보 표시
- [ ] 새로고침 버튼 → 최신 환율 조회 + SQLite 저장
- [ ] 수동 환율 변경 → 앱 전체 KRW 즉시 반영 (Context)
- [ ] 오프라인 시 SQLite 캐시 환율 사용
- [ ] API 1시간 캐시 적용 확인

---

## Phase 7: PWA + 마무리

**목표**: PWA 설정, 빈 상태 UI, 모바일 최종 테스트, 전체 품질 마무리

**복잡도**: Low

**의존성**: Phase 1~6 모두 완료 필수

### 세부 작업

#### 7.1 PWA 설정
- [ ] `public/manifest.json` 생성
- [ ] PWA 아이콘 `public/icon-192.png`, `public/icon-512.png`
- [ ] `src/app/layout.tsx` — PWA 메타태그 추가

#### 7.2 빈 상태 UI 완성
- [ ] 달력: 지출 없는 월 안내 메시지 + 추가 CTA
- [ ] 일별 목록: 빈 날짜 일러스트/메시지

#### 7.3 모바일 폴리싱
- [ ] 375px / 390px / 414px 반응형 확인
- [ ] 터치 영역 최소 44px 확인
- [ ] iOS Safe Area 패딩 (`env(safe-area-inset-bottom)`)
- [ ] 키보드 팝업 시 레이아웃 확인

#### 7.4 최종 검증
- [ ] `npm run build` 성공 (0 errors)
- [ ] TypeScript strict 에러 없음
- [ ] 콘솔 에러/경고 없음
- [ ] PRD Section 13 검증 항목 6개 전체 통과

### 완료 기준 (DoD)
- [ ] "홈 화면에 추가" 동작
- [ ] 모든 빈 상태 UI 표시
- [ ] 빌드 성공
- [ ] 실기기 E2E 수동 테스트 통과

---

## 핵심 위험 요소 & 완화 전략

| # | 위험 요소 | 영향도 | 발생 가능성 | 완화 전략 |
|---|----------|--------|------------|----------|
| R1 | Gemini 베트남어 영수증 인식 실패 | High | Medium | 수동 편집 폴백 필수 유지; 자동 저장 없음 정책; 실제 영수증 샘플로 프롬프트 튜닝 |
| R2 | 이미지 용량으로 인한 API 지연 | Medium | Medium | Canvas 1024px 리사이즈로 ~300KB 강제; 처리 중 로딩 UX |
| R3 | SQLite 파일 비영속 (Vercel 서버리스) | High | High | 로컬/VPS 배포 전제로 설계; 서버리스 필요 시 Turso(LibSQL) 마이그레이션 경로 문서화 |
| R4 | better-sqlite3 네이티브 빌드 이슈 | Medium | Medium | `next.config.ts`에 `serverExternalPackages: ['better-sqlite3']` 설정; Phase 1 DoD에 검증 포함 |
| R5 | 오프라인 환율 조회 실패 | Medium | High | SQLite `exchange_rates` 테이블 캐시 우선 사용 → 수동 설정 폴백 |
| R6 | 시간대 혼란 (UTC+7 vs UTC+9) | Medium | Medium | `new Date().toLocaleDateString('sv-SE')` 기기 로컬 시간 기준 |
| R7 | Gemini API 비용 누적 | Medium | Low | Gemini 2.0 Flash 사용; 서버 메모리 Rate Limit + 클라이언트 localStorage 이중 방어 |
| R8 | GEMINI_API_KEY 클라이언트 노출 | Critical | Low | 서버 사이드 API Route 전용; 미설정 시 즉시 throw; Phase 5 DoD에 보안 검증 포함 |

---

## 기술 결정 사항 (ADR 요약)

| 결정 | 선택 | 근거 |
|------|------|------|
| 상태 관리 | React Context + API Routes + SQLite | 서버 영속 저장, 기기 간 잠재적 확장성 |
| KRW 저장 | 저장하지 않음, 실시간 계산 | 환율 변경 시 일괄 반영, 데이터 정합성 |
| 이미지 저장 | 저장하지 않음 | DB 용량 보존 |
| OCR 모델 | Gemini 2.0 Flash Vision | 비용 효율, 빠른 응답, 베트남어 인식 |
| 환율 소스 | open.er-api.com | 무료, API Key 불필요 |
| ORM | Drizzle ORM + better-sqlite3 | 타입 안전, 경량, Next.js 호환 |
| 환율 전역 관리 | ExchangeRateContext | 단일 출처, 환율 변경 즉시 전파 |
| OCR Rate Limit | 서버 메모리 + 클라이언트 localStorage | Serverless 취약점 이중 방어 |

---

*생성일: 2026-03-09*
*PRD 버전: v2.0 (Gemini API + SQLite)*
