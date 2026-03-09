# Vietnam Travel Expense Tracker — 기능 명세

> PRD v2.0 기반 | 2026-03-09 (Gemini API + SQLite)

---

## Feature 1: 달력 뷰 (Calendar View)

### 요구사항
1. 앱 진입 시 `/calendar` 페이지가 기본 화면으로 표시
2. 현재 월의 달력 그리드 (7열 × 최대 6행) 표시
3. 각 날짜 셀에 해당 일의 총 지출 금액 표시 (VND 기준)
4. 이전/다음 월 이동 버튼
5. 오늘 날짜 시각적 하이라이트
6. 날짜 셀 탭 → `/day/YYYY-MM-DD` 이동

### 데이터 접근
```
GET /api/expenses?year=YYYY&month=MM
→ 해당 월 전체 지출 목록 (달력 DayTotal 계산용)
```

### 데이터 모델
```typescript
// 달력에서 사용하는 계산 값 (저장 안 함)
type DayTotal = {
  date: string;       // "YYYY-MM-DD"
  totalVnd: number;   // 해당일 총 VND 합계
  count: number;      // 지출 항목 수
}
```

### 비즈니스 로직
- 월별 날짜 배열: `date-fns`의 `eachDayOfInterval` 활용
- 빈 셀: 월 시작 요일 이전은 빈 셀로 채움 (일요일 기준)
- 지출 없는 날짜: 금액 미표시

---

## Feature 2: 일별 지출 목록 (Daily Expense List)

### 요구사항
1. `/day/[date]` 페이지에서 해당 날짜 지출 목록 표시
2. 각 항목: 카테고리 아이콘 + VND 금액 + KRW 환산 + 메모
3. 상단에 일별 합계 (VND + KRW) 표시
4. 항목 삭제 기능 (확인 모달 포함)
5. 지출 없는 날짜: 빈 상태 UI + "지출 추가" CTA
6. "지출 추가" 버튼 → `/add?date=YYYY-MM-DD`

### API 명세
```
GET /api/expenses?date=YYYY-MM-DD
→ { expenses: Expense[] }

DELETE /api/expenses/[id]
→ { success: true }
```

### 데이터 모델
```typescript
interface Expense {
  id: string;
  date: string;         // "YYYY-MM-DD"
  amountVnd: number;
  category: Category;
  note: string;
  ocrExtracted: boolean;
  createdAt: string;
  updatedAt: string;
}

type Category =
  | 'food'
  | 'transport'
  | 'accommodation'
  | 'shopping'
  | 'entertainment'
  | 'other';
```

### 비즈니스 로직
- KRW 계산: `amountVnd × exchangeRate.vndToKrw` (저장 안 함)
- 삭제: 소프트 삭제 없음, SQLite에서 즉시 제거
- 정렬: `createdAt` 오름차순

---

## Feature 3: 수동 지출 입력 (Manual Expense Input)

### 요구사항
1. VND 금액 입력 (숫자 키패드, 천 단위 콤마 자동 표시)
2. 입력 즉시 KRW 환산 미리보기
3. 카테고리 선택 (6개 아이콘 버튼 그리드, 기본값 없음)
4. 메모 입력 (선택사항, 최대 100자)
5. 날짜 선택 (기본값: 오늘 또는 `?date=` 쿼리 파라미터)
6. 저장 후 `/day/[date]` 이동

### API 명세
```
POST /api/expenses
Body: { date, amountVnd, category, note, ocrExtracted: false }
→ { id, createdAt }
```

### 입력 검증 (Zod)
```typescript
const expenseSchema = z.object({
  amountVnd: z.number().int().positive(),
  category: z.enum(['food', 'transport', 'accommodation', 'shopping', 'entertainment', 'other']),
  note: z.string().max(100).optional().default(''),
  date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/),
});
```

### 비즈니스 로직
- 저장 시 `id: crypto.randomUUID()`, `createdAt/updatedAt: new Date().toISOString()`
- `ocrExtracted: false` (수동 입력)
- 날짜는 항상 기기 로컬 시간 기준

---

## Feature 4: 영수증 OCR (Receipt OCR)

### 요구사항
1. `/add` 페이지에서 OCR / 수동 입력 탭 전환
2. OCR 탭: 카메라 촬영 또는 갤러리 이미지 선택
3. 이미지 자동 리사이즈: 1024px, ~300KB
4. Gemini Vision API로 금액 자동 추출
5. 결과 미리보기: 금액(VND+KRW) 표시 + 수정 가능
6. 사용자 확인 후 저장 (자동 저장 없음)
7. OCR 실패 시 수동 입력 폼으로 전환

### API 명세

**POST /api/ocr**
```
Request:
  Content-Type: application/json
  Body: { imageBase64: string }  // "data:image/jpeg;base64,..."

Response (성공):
  { amountVnd: 150000, confidence: "high" | "medium" | "low" }

Response (실패):
  { amountVnd: null, confidence: "failed" }

제약:
  - imageBase64 최대 5MB (Zod 검증)
  - Rate limit: 서버 시간당 20회 (메모리) + 클라이언트 localStorage 이중 방어
  - HTTP 200만 반환 (실패도 200, confidence로 구분)
```

### Gemini Vision 프롬프트
```
베트남 영수증에서 최종 결제 금액만 추출하세요.
찾을 키워드: TỔNG CỘNG, THÀNH TIỀN, TOTAL, TỔNG TIỀN
숫자만 반환하세요 (통화 기호 제외).
불확실한 경우 null을 반환하세요.
```

### OCR 상태 머신
```
idle → capturing → resizing → processing → preview → confirmed
                                    ↓ (실패)
                                  fallback (수동 입력)
```

### 비즈니스 로직
- Canvas 리사이즈: `maxWidth/maxHeight: 1024`, JPEG quality 0.8
- `ocrExtracted: true` 로 저장 (수동 수정해도 true 유지)
- 클라이언트 Rate Limit: `useOcr.ts`에서 localStorage로 1시간 내 호출 횟수 추적

---

## Feature 5: 환율 설정 (Exchange Rate Settings)

### 요구사항
1. `/settings` 페이지에서 현재 환율 표시
2. 실시간 환율 자동 조회 (1시간 캐시)
3. 마지막 조회 시각 표시
4. "환율 새로고침" 버튼
5. 수동 환율 입력 + 저장
6. 수동 → 실시간 전환 버튼

### API 명세

**GET /api/exchange-rate**
```
Response:
  { vndToKrw: 0.057, fetchedAt: "2026-03-09T05:00:00Z" }

캐시: Next.js fetch revalidate: 3600 (1시간)
외부 API: open.er-api.com/v6/latest/VND
```

### 데이터 모델
```typescript
interface ExchangeRate {
  vndToKrw: number;           // 1 VND = N KRW
  source: 'live' | 'manual';
  fetchedAt: string;          // ISO 8601
}
```

### 비즈니스 로직
- 기본값: `vndToKrw: 0.057` (constants/index.ts 하드코딩 폴백)
- SQLite `exchange_rates` 테이블: 조회 이력 저장 + 오프라인 캐시
- 수동 입력 범위: 0.01 ~ 1.00 (Zod 검증)
- KRW 금액은 환율 변경 즉시 전체 반영 (저장된 값 없으므로)
- `ExchangeRateContext`로 앱 전역 단일 출처 관리

---

## Feature 6: PWA (Progressive Web App)

### 요구사항
1. 모바일 브라우저에서 "홈 화면에 추가" 지원
2. 앱 아이콘 (192x192, 512x512)
3. 스플래시 화면 테마 색상 적용
4. `display: "standalone"` (브라우저 UI 없이 실행)

### 설정 파일
```json
// public/manifest.json
{
  "name": "베트남 가계부",
  "short_name": "VN 가계부",
  "display": "standalone",
  "start_url": "/calendar",
  "theme_color": "#10b981",
  "background_color": "#ffffff",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

---

## 공통: 데이터 접근 패턴

모든 CRUD는 서버 사이드 API Routes 경유. 클라이언트에서 직접 SQLite 접근 불가.

```
클라이언트 (React hooks)
    → fetch API Routes (/api/expenses, /api/ocr, /api/exchange-rate)
        → Server (Next.js API Route)
            → SQLite DB (better-sqlite3 + Drizzle ORM)
```

## 공통 UI 컴포넌트 명세

### BottomNav
- 탭 3개: 달력(🗓), 추가(➕), 설정(⚙️)
- 현재 페이지 하이라이트
- 고정 위치 (position: fixed, bottom: 0)
- 안전 영역 고려 (padding-bottom: env(safe-area-inset-bottom))

### CurrencyDisplay
```typescript
interface CurrencyDisplayProps {
  amountVnd: number;
  exchangeRate: number;  // vndToKrw (ExchangeRateContext에서 주입)
  size?: 'sm' | 'md' | 'lg';
}
// 출력: "₫ 150,000 / ₩ 8,550"
```

### 카테고리 목록
| key | 한국어 | 아이콘 (lucide-react) |
|-----|--------|----------------------|
| food | 식비 | UtensilsCrossed |
| transport | 교통 | Car |
| accommodation | 숙박 | Hotel |
| shopping | 쇼핑 | ShoppingBag |
| entertainment | 엔터 | Ticket |
| other | 기타 | MoreHorizontal |
