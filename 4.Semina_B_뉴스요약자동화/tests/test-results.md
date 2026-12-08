# 실제 테스트 결과 — 2026-12-08 현재
근거: 사용자 실행 보고 및 대화에 제공된 Make Output/Notion 캡처. 외부 서비스 직접 재실행 없음.

| ID | 기대 | 실제 | 판정 |
|---|---|---|---|
| RSS-T01 | AI타임스 조회 | 1 bundle 보고, 제목/링크/설명/발행일/GUID/카테고리 | 연결 Pass, 본문/건수 Partial |
| RSS-T02 | TechCrunch 조회 | 1 bundle 보고, description/summary 동일, 짧은 설명 | 연결 Pass, 본문/건수 Partial |
| DB 생성 | 11속성 및 4 View | 사용자 12/12 완료 보고, 수동 테스트 삭제 | Pass(보고) |
| CON-T01 | Database 조회 | 처음 URL 오류, 다음 page ID 오류, 수정 후 database 반환 | Pass |
| CON-T02 | Data Source 및 속성 조회 | 11개 속성 반환, 이름 2개 수정 후 일치 확인 | Pass(조회/이름) |
| CON-T03 | 기본 모듈 저장 | 테스트 페이지 생성, 10속성 정상, 발행 시간 누락 | Partial |
| CON-T04 | PATCH 기존 페이지 발행일시 | start 2026-12-06T20:29:00.000+09:00 | 날짜/시간 Pass; HTTP 상태 및 다른 속성 유지 별도 미확인 |
| CON-T05 | POST 전체 속성 및 시간 | HTTP 200, 페이지 생성 및 11속성/시간 보존, View 표시 확인 | Pass |

## CON-T03 실제 값
| 속성 | 반환값 | 판정 |
|---|---|---|
| 뉴스 제목 | TEST — Make·Notion 연결 테스트 | Pass |
| AI 요약문 | 고정 테스트 3문장, 줄바꿈 유지 | Pass |
| 원문 링크 | https://example.com/news/make-test-001 | Pass |
| 발행일시 | 2026-12-06 (시간 없음) | Partial |
| 본문 유형 | RSS 발췌문 | Pass |
| 뉴스 출처 | AI타임스 | Pass |
| 원문 언어 | 한국어 | Pass |
| 뉴스 카테고리 | AI 업무자동화, 생성형 AI | Pass |
| 저장일시 | 2026-12-07 오전 1:46 | Pass |
| 요약 모델 | gpt-5.4-mini (고정 입력) | Pass |
| 프롬프트 버전 | v1.0 | Pass |

요약문: Make에서 Notion으로 데이터를 자동 등록하는 테스트입니다. / 데이터베이스 속성 매핑과 쓰기 권한을 검증합니다. / 실제 뉴스가 아닌 테스트용 데이터입니다. AI 생성 결과가 아니다.

## 날짜 실험
1. 직접 입력: BundleValidationError.
2. 2. Created Time 직접 매핑: 날짜 저장, 시간 누락.
3. formatDate() 적용 단계: 날짜 오류 재발(실제 함수 입력 전체 미확인).
4. parseDate() 적용 단계: 2026-12-07 오전 2:10 테스트 페이지 생성, start 날짜만 반환.
5. API PATCH: 날짜 및 시간, +09:00 오프셋 보존.

[날짜 오류 증빙](../screenshots/02-notion/BUG-002-invalid-date.png), [날짜만 반환](../screenshots/02-notion/BUG-003-time-missing.png), [PATCH 성공](../screenshots/02-notion/CON-T04-api-datetime-success.png), [중간 Notion 화면](../screenshots/02-notion/CON-T03-notion-save-result.png).

Notion 화면에 빈 행 1개 관찰됨. 생성 원인 미확정; 빈 행 및 TEST 기사 모두 삭제 사용자 확인. 실제 뉴스 요약과 통합 저장은 미실행.

CON-T05 실제 결과는 아래 참조. 계획: [con-t05-plan.md](con-t05-plan.md).

## CON-T05 최종 결과
- 실행: 2026-12-08 15:21:07 KST, HTTP 200, object page, 11 properties.
- 제목: TEST — CON-T05 API POST 전체 속성 저장.
- 요약문: Make에서 Notion으로 전체 속성을 저장하는 테스트입니다. / 발행일시와 복수 카테고리 저장을 검증합니다. / 실제 뉴스가 아닌 테스트용 데이터입니다. 실제 3줄 확인.
- 원문 링크: https://example.com/news/make-test-005 (전체 값 사용자 확인, 화면은 축약).
- 발행일시: 2026-12-06 오후 8:29 KST, 본문 유형: RSS 발췌문, 뉴스 출처: AI타임스, 원문 언어: 한국어.
- 카테고리: 생성형 AI, AI 업무자동화. 저장일시: 2026-12-08 오후 3:21 자동 생성. 요약 모델: gpt-5.4-mini, 프롬프트 버전: v1.0 (고정 입력; AI 호출 없음).
- 실제 시나리오 PATCH → POST: 2 operations / 2 credits / 7.31 KB (시나리오 Usage), 1초 미만. POST 자체 1 operation / 1 credit / 3.7 KB.
- 직접 페이지 및 View 표시 확인 (View는 사용자 보고), 신규 1건 사용자 확인. 시간 포함 토글 자체 미확인이나 실제 시간 표시 확인으로 기능 기준 충족.
- 최종 TEST 기사 및 빈 행 삭제, 비공개, 테스트 시나리오 3개 OFF 사용자 확인. POST Inactive 화면 증빙.
- 7-4 Pass. 실제 RSS/AI 동적 매핑, 중복 방지 및 전체 운영 검증은 미실행.

증빙: [HTTP 200](../screenshots/02-notion/CON-T05-api-post-status-200.png), [실행](../screenshots/02-notion/CON-T05-api-post-execution.png), [크레딧 및 구조](../screenshots/02-notion/CON-T05-scenario-structure.png), [Notion 저장](../screenshots/02-notion/CON-T05-api-post-notion-success.png). 식별정보 마스킹본.
