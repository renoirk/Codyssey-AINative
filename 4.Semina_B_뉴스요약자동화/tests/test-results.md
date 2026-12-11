# 실제 테스트 결과 — 2026-12-09, 7-5 완료

## 7-8 통합 및 12월 11일 후속 확인

| 실행 | 결과 | 확인한 동작 |
|---|---|---|
| INT-T01 | FAIL | 정상 A/D와 Fallback C/F가 함께 실행 |
| INT-T01-R01 | PASS | Fallback 설정 수정 후 정상 A→D, 16 credits |
| INT-T02 | PASS | 강제 선정 0건에서 B 경로, AI 0회, 14 credits |
| INT-T03 | FAIL | E4 연산자 오류로 정보 부족 응답이 F로 이동, 16 credits |
| INT-T03-R01 | PASS | E4 조건 개선 후 E 단독 분기, 16 credits, 1,823 tokens |
| 2026-12-11 예약 실행 | PASS | 운영본 Make Schedule Success 및 Notion 저장 행 확인 |
| 간소화 복제본 실행 | 범위 내 확인 | 페이지 경계 차단, 신규·기저장 혼합, 기저장만, HTTP 400 확인 |

[7-8 검증 상세](../docs/verification-7-8.md) · [예약 실행·복제본 테스트 상세](../docs/final-verification.md)

---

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


## 7-5 API 및 프롬프트 검증 (2026-12-08~09)
API-T01 잔액/자동충전/키/Org 사용자 확인; API-T02 연결 및 테스트 시나리오 OFF 사용자 확인. API-T03 정상 응답 “OpenAI API 연결 성공”; API-T04 JSON 문자열 정상; API-T05 Result Collection 및 Strict 구조 검증. Q34 품질과 형식 검증은 별도 판정.

| 테스트 | Input | Output | 판정/관찰 |
|---|---:|---:|---|
| API-T03 | 31 | 9 | Pass |
| API-T04 | 925 | 143 | Pass: 기본 호출/형식 |
| API-T05 | 979 | 149 | Pass: Strict 구조; 품질 88 Fail 기록 별도 |
| API-T06-01-R01 | 1104 | 157 | Pass 100 |
| API-T06-02 | 1152 | 166 | 잠정 Pass; 최종 점수 미확정 |
| API-T06-03 | 1091 | 194 | 잠정 Pass; 최종 점수 미확정 |
| API-T06-04 | 1033 | 102 | Pass 100 |
| API-T06-05 | 1145 | 192 | Pass 100 |
| API-T07-01 | 939 | 50 | Pass 부족 판단 |
| API-T07-02 | 970 | 59 | Pass 부족 판단 |
| API-T07-03 | 959 | 49 | Fail 정보 부족 오판 |
| API-T07-03-R01 | 1175 | 69 | Pass |
| API-T06-04-R01 | 1249 | 102 | Pass 100 |
| API-T06-01-R02 | 미확인 | 미확인 | Fail 92 |
| API-T06-01-R03 | 1320 | 150 | Fail 92 |
| API-T06-01-R04 | 1320 | 154 | Pass 100 |
| FS-T01 | 1917 | 151 | Pass 100 |
| FS-T02 | 1917 | 152 | Pass 100 |
| FS-T03 | 1772 | 65 | Pass 예외 |
| FS-T04 | 1846 | 105 | Pass 100 |

API-T06-01 최초 품질 평가 88점 Fail(별도 추가 호출로 합산하지 않음; API-T05 결과 평가 이력). T06-02·03은 과거 평가에서 잠정 합격, 최종 점수 미확정으로 기록되었음. 사용자는 Raw Result 전체 확인을 보고했으나 전체 원문/최종 수치 평가 기록 미확보이므로 임의 점수 기입하지 않음. T06-05는 과거 100점 Pass 기록을 복원. T07-01=939/50, T07-02=970/59는 이전 실측 비용 기록에서 매칭 확인. 사용자 추가 검증 확인에 따라 실행 사실 및 모델/설정 일치 기록. R02 Usage 미확인. API-T08 실제 잔액 $1.32, 자동충전 OFF, Make 48/1000 사용. 10/10 사용자 확인.

FS-T01 전문/Strict/Tool Usage 0 확인; FS-T02~04 모델·Strict·Usage 확인, 도구 상세 미확인. FS-T03 failure_reason의 ‘예고’ 표현은 원문 ‘발표됨’보다 다소 부정확하나 부족 판단 Pass. 정상 기사 3건 Q34 100점, 예외 1건 Pass 별도 평가. 최종 4/4 합격.


## 7-6 실제 검증 결과 (2026-12-09)
| ID | 결과 | Credits | 근거 |
|---|---|---:|---|
| 7-6-T01 | Pass | 1 | AI타임스 10 bundles, 날짜 사용자 확인 |
| 7-6-T02-A | Pass | 5 | 15:37:39, 20 items 병합, 101.8 KB |
| 7-6-T02-B | Pass | 7 | 16:04:34, 134.5 KB, 구조 인식 |
| 7-6-T02-C | 기능 Pass | 7 | 16:25:14, 16/20, 152.9 KB; ISS-012 발견 |
| 7-6-T02-D | Pass (유효 데이터) | 0 | REG-01~03 및 REG-04-R01 |
| REG-04 최초 | Fail | 0 | REG-03 기사 중복 입력; 원래 결과 보존 |
| REG-04-R01 | Pass | 0 | Nano Banana, image editing 일치 |
| 7-6-T02-E | Pass | 7 | 17:28:56, 17/20, 153.8 KB, 1초 |
| Bundle 19 최종 확인 | Pass | 0 | 동일 제목 및 발췌, 실제 필터 통과 |

T02-C 제외 11/14/18/19, T02-E 제외 11/14/18, 모두 F06에서 제외. 마지막 URL 조건은 선행 실패 때문에 미평가. T02-E 집계 17 items, 각 5 fields, 첫 항목 상세 확인, 19.6 KB, 1 credit. REG-01~03은 기존/개선 모두 제외; R01 기존 제외/개선 통과. 회귀는 브라우저 regex, Make 전체 필터와 구분. 두 실행 간 모든 URL 동일성은 미검증. 16:53:50 단순 저장 및 Scheduling OFF 사용자 확인. 최종 체크 10/10. 날짜 경계/0건/부분 장애 및 전체 통합 미검증.

증빙: screenshots/04-rss-integration/README.md.


## 7-7 실행 기록 (KST)
| 실행 | 시각 | Operations/Credits | 시간 | 전송량 | 결과 |
|---|---|---|---|---|---|
| T01 Notion 조회 | 12-09 18:04:21 | 8/8 | 1초 | 156.9 KB | HTTP 200, results 1(빈 URL/제목), has_more false, next_cursor empty |
| 기존 URL 추출 | 12-09 18:23:14 | 9/9 | 1초 | 156.9 KB | existing_urls 빈 배열 |
| 7-7-7 정상 통합 | 12-09 18:59:34 | 13/13 | 2초 | 217.5 KB | Success, Pass |
| EX-04 | 12-10 00:54:42 | 13/13 | 2초 | 198.1 KB | Success, Pass |
정상 통합: RSS 10+10 → 병합 20 → 유효 17 → unique_news 17 → 기존 URL 218090 제외 1 → 미저장 16 → selected_news 1 (218237, 2026-12-09 17:52:47 KST; 최종 화면 분 단위, 초는 이전 JSON). Notion [8] HTTP 200 및 has_more false, [9] 기존 URL 1개, [10] 17개 공통 5필드, [11] 이후 필터 Bundle 1 제외, 나머지 16 통과, [12] 16개, [13] 1개 5필드. 동일 URL 중복 입력 자체는 실제 재현하지 않음. 모든 필드 값 전수 비교 아님.
EX-04: 기존 2개 AND 조건에 임시 11.url = 기사 218090 조건 추가. 18개 후보 모두 제외; [12] 빈 Array, __IMTAGGLENGTH__ 0, 1 credit/40.0 B; [13] selected_news 빈 Array, 1 credit/23.0 B. 펼친 항목은 임시 조건에서 제외; 기사 218090이 이번 후보에 있었는지 미확인. 전체 저장 중복 상황을 직접 재현한 것은 아님. AI 및 자동 저장 모듈 미연결이므로 실제 호출 차단 기능은 아직 미검증. 복구 사용자 확인 10/10, 재실행 없음.
EX-01 동일 URL, EX-02 빈 URL 혼재, EX-03 빈 DB, EX-05 has_more 차단: 기존 논리 Pass 기록 유지, 원본 Python 실행 로그 미확보; Make 실제 검증 미완료. EX-06 전체 페이지네이션 미구현. 실제 오류 및 회귀 실패 기록은 기존 문서에 유지.
## 2026-12-10 최신 상태 — Q62 / 7-7 조건부 완료
기존 Q1~Q61, 실패 및 수정 이력 유지; 이전 상태는 당시 기록이다. Q62 B(핵심 예외 중심 최소 비용) 확정. 7-7-7 정상 통합 및 EX-04 실제 실행 Pass; 7-7-9 복구 10/10, 최종 승인 11/11 사용자 확인. Scheduling OFF, 임시 Condition 3 및 TEST-7-7-URL 삭제 사용자 확인; 복구 후 재실행 없음. 실제 Make 874/1000 잔여(126 사용). 7-7 추가 AI 호출·자동 저장 0. ISS-013~016 Open 승인. 페이지네이션 및 잔여 예외는 미완료로 명시하고 7-8 진입 승인. Q60 Few-shot v1.0 초기 운영 채택 유지(초기 Zero-shot v1.0으로 되돌리지 않음). 실제 동적 AI 요약/저장/예약/오류 알림/최종 E2E 미완료.
