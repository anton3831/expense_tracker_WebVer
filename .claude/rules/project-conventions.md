# 프로젝트 컨벤션 — Vietnam Travel Expense Tracker

## 핵심 설계 원칙

1. **KRW 비저장**: KRW는 `amountVnd × vndToKrw`로 실시간 계산, 저장 안 함
2. **이미지 비저장**: 영수증 이미지는 localStorage에 저장 안 함 (메타데이터만)
3. **OCR 자동 저장 없음**: 항상 사용자 확인(OcrResultPreview) 후 저장
4. **로컬 날짜 기준**: `new Date().toLocaleDateString('sv-SE')` — 기기 로컬 시간 사용
5. **API Key 서버 전용**: ANTHROPIC_API_KEY는 /api/ocr 라우트에서만 접근

## 코딩 컨벤션

- **불변성**: 객체 mutation 금지, spread operator로 새 객체 생성
- **타입**: 모든 함수 파라미터/반환값에 TypeScript 타입 명시
- **입력 검증**: zod 스키마로 API 경계 검증 (특히 /api/ocr)
- **에러 처리**: try-catch 필수, OCR 실패는 500 미사용 (`confidence: 'failed'` 반환)
- **파일 크기**: 컴포넌트 400줄 이하, 함수 50줄 이하

## 환율 처리

- `ExchangeRateContext`로 앱 전역 단일 출처 관리 (Phase 1부터 적용)
- 기본값: `vndToKrw: 0.057` (constants/index.ts)
- 오프라인 폴백: localStorage 캐시 → 기본값 순서

## OCR Rate Limit (이중 방어)

- 서버: 메모리 기반 시간당 20회 (Serverless 환경에서 인스턴스 간 미공유 한계 있음)
- 클라이언트: `useOcr.ts`에서 localStorage로 1시간 내 호출 횟수 추적 → 20회 초과 시 요청 자체 차단

## SQLite 배포 주의사항

- 로컬/VPS 환경: 파일 기반 SQLite (`./data/expenses.db`) 사용
- Vercel 서버리스: SQLite 파일 비영속 → Turso(LibSQL)로 마이그레이션 필요
- `next.config.ts`에 반드시 `serverExternalPackages: ['better-sqlite3']` 설정

## Gemini API 사용 규칙

- 모델: `gemini-2.0-flash` (비용 효율 + 빠른 응답)
- `GEMINI_API_KEY`는 `/api/ocr` 서버 라우트에서만 사용
- 미설정 시 즉시 throw (클라이언트에 키 노출 절대 금지)
