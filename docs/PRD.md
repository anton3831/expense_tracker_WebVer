# PRD: 베트남 여행 가계부 (Vietnam Travel Expense Tracker)

## 1. 개요

### 제품 비전

베트남 여행 중 현금 결제 후 영수증 사진을 찍으면 AI가 금액을 자동 인식하여 VND + KRW로 즉시 보여주는 모바일 웹 가계부.

### 핵심 문제

- 베트남 여행에서 VND 금액이 직관적으로 느껴지지 않아 과소비가 발생
- 영수증을 일일이 수기로 기록하는 것이 번거로워 가계부를 포기
- 환율 계산을 매번 수동으로 해야 하는 불편함

### 해결책

카메라 한 번으로 → OCR 자동 인식 → VND + KRW 동시 표시 → 달력으로 한눈에 파악

---

## 2. 타겟 사용자

- 베트남 여행 중인 한국인 (주로 20-40대)
- 현금 결제 비중이 높은 여행자
- 여행 예산을 직접 관리하는 개인 여행자

---

## 3. 핵심 기능 (MVP)

### F1. 달력 뷰 (기본 화면)
- 월별 달력 표시
- 각 날짜 셀에 해당일 총 지출 표시 (VND 또는 KRW 선택)
- 날짜 탭 → 해당 일별 지출 목록으로 이동
- 월 이동 (이전/다음 버튼)

### F2. 일별 지출 목록
- 선택한 날짜의 지출 목록
- 항목별: 카테고리 아이콘, 금액(VND + KRW), 메모
- 일별 합계 표시
- 항목 삭제 기능

### F3. 지출 입력 (수동)
- 금액 입력 (VND 기준)
- 카테고리 선택: 식비, 교통, 숙박, 쇼핑, 엔터테인먼트, 기타
- 메모 입력 (선택)
- 날짜 선택 (기본값: 오늘)
- 입력 즉시 KRW 환산 표시

### F4. 영수증 OCR
- 카메라로 영수증 촬영 (모바일: 후면 카메라 직접 열기)
- 이미지 자동 리사이즈 (1024px, ~300KB)
- Gemini Vision API로 금액 자동 추출 (TỔNG CỘNG / THÀNH TIỀN / TOTAL)
- OCR 결과 미리보기 + 사용자 확인/수정 후 저장 (자동 저장 없음)
- OCR 실패 시 수동 입력으로 폴백

### F5. 환율 설정
- 실시간 VND/KRW 환율 자동 조회 (open.er-api.com, 1시간 캐시)
- 마지막 조회 시각 표시
- 수동 환율 설정 (오프라인 대비)
- 모든 KRW 금액 실시간 반영

---

## 4. 데이터 모델

### TypeScript 인터페이스

```typescript
interface Expense {
  id: string;           // crypto.randomUUID()
  date: string;         // "YYYY-MM-DD" (기기 로컬 시간 기준)
  amountVnd: number;    // 진실의 원천 — 항상 VND로 저장
  category: 'food' | 'transport' | 'accommodation' | 'shopping' | 'entertainment' | 'other';
  note: string;
  ocrExtracted: boolean;
  createdAt: string;
  updatedAt: string;
}

interface ExchangeRate {
  vndToKrw: number;     // 1 VND = N KRW
  source: 'live' | 'manual';
  fetchedAt: string;
}
```

### SQLite 스키마 (Drizzle ORM)

```sql
CREATE TABLE expenses (
  id TEXT PRIMARY KEY,
  date TEXT NOT NULL,                    -- "YYYY-MM-DD"
  amount_vnd INTEGER NOT NULL,           -- VND 금액 (정수)
  category TEXT NOT NULL,
  note TEXT NOT NULL DEFAULT '',
  ocr_extracted INTEGER NOT NULL DEFAULT 0,  -- boolean (0/1)
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
CREATE INDEX idx_expenses_date ON expenses(date);

CREATE TABLE exchange_rates (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  vnd_to_krw REAL NOT NULL,
  source TEXT NOT NULL,                  -- 'live' | 'manual'
  fetched_at TEXT NOT NULL
);
```

**설계 원칙**:
- KRW는 절대 저장하지 않는다. 항상 `amountVnd × vndToKrw`로 실시간 계산.
- 모든 CRUD는 서버 사이드 API Routes 경유. 클라이언트에서 직접 DB 접근 불가.

---

## 5. 기술 스택

| 영역 | 기술 | 선택 이유 |
|------|------|----------|
| 프레임워크 | Next.js 15 + TypeScript + App Router | SSR, API Routes, 모바일 최적화 |
| 스타일 | Tailwind CSS | 모바일 퍼스트 빠른 개발 |
| AI OCR | Gemini 2.0 Flash Vision | 베트남어 영수증 인식, 비용 효율, 빠른 응답 |
| 환율 API | open.er-api.com | 무료, API Key 불필요 |
| 저장소 | SQLite + Drizzle ORM | 서버 사이드 영속 저장, 타입 안전 쿼리 |
| 의존성 | @google/generative-ai, better-sqlite3, drizzle-orm, drizzle-kit, date-fns, zod, lucide-react, clsx | |

---

## 6. 화면 구성 (페이지 라우팅)

```
/                    → /calendar 리다이렉트
/calendar            → 월별 달력 (기본 화면)
/day/[date]          → 일별 지출 목록
/add                 → 지출 입력 (OCR + 수동)
/settings            → 환율 설정
```

---

## 7. 파일 구조

```
src/
├── app/
│   ├── layout.tsx              # 루트 레이아웃, PWA 메타태그
│   ├── page.tsx                # → /calendar 리다이렉트
│   ├── calendar/page.tsx       # 월별 달력
│   ├── day/[date]/page.tsx     # 일별 지출 목록
│   ├── add/page.tsx            # 지출 입력 (OCR + 수동)
│   ├── settings/page.tsx       # 환율 설정
│   └── api/
│       ├── ocr/route.ts        # POST: 이미지 → Gemini Vision → 금액
│       ├── exchange-rate/route.ts  # GET: 실시간 환율 (1시간 캐시)
│       └── expenses/
│           ├── route.ts        # GET (날짜별/월별 조회), POST (생성)
│           └── [id]/route.ts   # DELETE (삭제)
├── components/
│   ├── calendar/
│   │   ├── CalendarGrid.tsx
│   │   ├── CalendarDay.tsx
│   │   └── MonthNavigator.tsx
│   ├── expense/
│   │   ├── ExpenseList.tsx
│   │   ├── ExpenseItem.tsx
│   │   └── ExpenseForm.tsx
│   ├── ocr/
│   │   ├── CameraCapture.tsx
│   │   └── OcrResultPreview.tsx
│   ├── layout/
│   │   ├── BottomNav.tsx
│   │   ├── PageHeader.tsx
│   │   └── CurrencyDisplay.tsx
│   └── ui/
│       ├── Button.tsx
│       ├── Card.tsx
│       ├── LoadingSpinner.tsx
│       └── Modal.tsx
├── hooks/
│   ├── useExpenses.ts          # CRUD — API Routes 경유
│   ├── useExchangeRate.ts      # 환율 fetch + SQLite 캐시 + 수동 설정
│   ├── useCalendar.ts          # 월 이동, DayTotal 계산
│   └── useOcr.ts               # OCR 상태 머신
├── lib/
│   ├── db.ts                   # SQLite 연결 (better-sqlite3 + Drizzle)
│   ├── currency.ts             # VND↔KRW 변환
│   ├── date.ts                 # 날짜 포맷/그룹핑
│   └── gemini.ts               # Google Generative AI SDK 래퍼
├── db/
│   └── schema.ts               # Drizzle ORM 스키마 정의
├── types/index.ts
└── constants/index.ts          # 기본 환율, 카테고리 목록

drizzle.config.ts               # Drizzle Kit 설정
data/expenses.db                # SQLite DB 파일 (gitignore)
```

---

## 8. API 명세

### POST /api/ocr

**요청**
```json
{ "imageBase64": "data:image/jpeg;base64,..." }
```

**응답 (성공)**
```json
{ "amountVnd": 150000, "confidence": "high" }
```

**응답 (실패)**
```json
{ "amountVnd": null, "confidence": "failed" }
```

**제약**
- Base64 이미지 최대 5MB (Zod 검증)
- Rate limit: 서버 시간당 20회 + 클라이언트 localStorage 이중 방어
- 실패 시 500 대신 `confidence: 'failed'` 반환 (HTTP 200)

---

### GET /api/exchange-rate

**응답**
```json
{ "vndToKrw": 0.057, "fetchedAt": "2026-03-09T05:00:00Z" }
```

**제약**
- Next.js fetch 서버 캐시 1시간 (`revalidate: 3600`)
- 외부 API: `open.er-api.com/v6/latest/VND`

---

### GET /api/expenses

**쿼리 파라미터**
- `?date=YYYY-MM-DD` — 특정 날짜 지출 목록
- `?year=YYYY&month=MM` — 월별 지출 목록 (달력용)

**응답**
```json
{ "expenses": [{ "id": "...", "date": "2026-03-09", "amountVnd": 150000, ... }] }
```

---

### POST /api/expenses

**요청**
```json
{ "date": "2026-03-09", "amountVnd": 150000, "category": "food", "note": "쌀국수", "ocrExtracted": false }
```

**응답**
```json
{ "id": "uuid", "createdAt": "..." }
```

---

### DELETE /api/expenses/[id]

**응답**
```json
{ "success": true }
```

---

## 9. OCR 플로우

```
1. 카메라 촬영 또는 이미지 선택 (capture="environment")
2. Canvas로 1024px 리사이즈 → base64 (~300KB)
3. POST /api/ocr 호출
4. Gemini Vision: "TỔNG CỘNG / THÀNH TIỀN / TOTAL 금액 추출"
5. OcrResultPreview: "₫ 150,000 / ₩ 8,550 — 확인 또는 수정"
6. 사용자가 확인 버튼 → POST /api/expenses 저장
   (자동 저장 없음, 항상 사용자 확인 필요)
```

---

## 10. 구현 단계 (Phases)

| Phase | 내용 | 산출물 |
|-------|------|--------|
| 1 | 프로젝트 초기화 & 데이터 레이어 | types, db/schema, useExpenses, BottomNav, expenses API |
| 2 | 달력 뷰 | CalendarGrid, CalendarDay, MonthNavigator |
| 3 | 일별 지출 목록 | ExpenseList, ExpenseItem, /day/[date] |
| 4 | 수동 지출 입력 | ExpenseForm, CurrencyDisplay, /add |
| 5 | OCR 연동 | /api/ocr (Gemini), CameraCapture, OcrResultPreview, useOcr |
| 6 | 실시간 환율 + 설정 | /api/exchange-rate, /settings |
| 7 | PWA + 마무리 | manifest.json, 빈 상태 UI, 모바일 테스트 |

---

## 11. 위험 요소 및 완화 방안

| 위험 | 완화 방안 |
|------|----------|
| Gemini 베트남어 영수증 인식 실패 | 수동 편집 폴백 필수 유지; 실제 영수증 샘플로 프롬프트 튜닝; 자동 저장 없음 정책 |
| 이미지 용량 초과 | Canvas로 1024px 리사이즈 후 전송 (~300KB 목표) |
| SQLite 파일 비영속 (Vercel 서버리스) | 로컬/VPS 배포 전제; 서버리스 필요 시 Turso(LibSQL)로 마이그레이션 경로 문서화 |
| better-sqlite3 네이티브 모듈 빌드 이슈 | `next.config.ts`에 `serverExternalPackages: ['better-sqlite3']` 설정 필수 |
| 오프라인 환율 조회 실패 | SQLite 캐시 우선 사용 → 수동 설정 폴백 |
| 시간대 혼란 (UTC+7 vs UTC+9) | `new Date().toLocaleDateString('sv-SE')` 로컬 날짜 사용 |
| OCR API 비용 누적 | Gemini 2.0 Flash 사용; 서버+클라이언트 이중 Rate Limit으로 시간당 20회 제한 |
| GEMINI_API_KEY 클라이언트 노출 | 서버 사이드 API Route 전용; 환경변수 미설정 시 즉시 throw |

---

## 12. 비기능 요구사항

- **모바일 퍼스트**: 모든 UI는 375px 기준으로 설계
- **PWA**: `manifest.json` + 메타태그로 홈 화면 추가 가능
- **오프라인 대응**: SQLite 캐시 환율 + 수동 설정으로 데이터 입력은 항상 가능
- **보안**: GEMINI_API_KEY는 서버 사이드에서만 사용, 클라이언트 노출 금지
- **성능**: OCR 이미지 1024px 리사이즈로 API 응답 시간 최소화
- **배포**: 로컬/VPS 환경 기본. Vercel 서버리스 배포 시 Turso(LibSQL) 전환 고려

---

## 13. 검증 기준 (Definition of Done)

- [ ] 달력에서 날짜 탭 → 해당 날짜 지출 목록 확인
- [ ] 영수증 사진 업로드 → Gemini OCR 금액 자동 추출 확인
- [ ] 추출된 금액 VND + KRW 동시 표시 확인
- [ ] 설정에서 환율 수동 변경 → 모든 KRW 금액 실시간 반영 확인
- [ ] 모바일 브라우저에서 카메라 직접 열기 확인
- [ ] SQLite DB에 데이터 영속 저장 및 재시작 후 유지 확인

---

*작성일: 2026-03-09*
*버전: v2.0 (Gemini API + SQLite 전환)*
