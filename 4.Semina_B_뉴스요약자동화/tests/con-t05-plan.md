# CON-T05 — Notion POST 전체 속성 저장
상태: Pass (2026-12-08). 고정 데이터 테스트이며 AI 호출 없음.

## 절차
1. 기존 테스트 시나리오를 보존하고 비활성 신규 `TEST - Notion POST` 생성(또는 기존 시나리오 복제). Scheduling OFF.
2. Notion Make an API Call, 기존 Connection, URL `/v1/pages`, POST, Notion Version 2025-09-03, Content-Type application/json, Query String 비움. 버전 입력란이 있으면 중복 헤더 불필요.
3. [JSON 예시](con-t05-request.example.json)의 YOUR_DATA_SOURCE_ID를 실제 Data Source ID로 바꿔 Make Body에 넣는다. DB ID나 Page ID 사용 금지. 저장일시 쓰기 금지.
4. 동일 테스트 URL이 없는지 확인하고 Run once 1회. 실패/응답 유실 시 URL 먼저 확인, 무조건 재실행 금지.
5. 응답과 Notion 화면을 확인하고 증빙 저장 후 테스트 기사만 삭제. 기존 테스트 기사 정리 및 비공개/Scheduling OFF 확인.

## 검증 항목 (실제 결과는 test-results.md 참조)
| 항목 | 기대값 | 실제 |
|---|---|---|
| HTTP | 200 및 object page | 확인 완료 |
| 생성 건수/부모 | 1건, 지정 data source | 확인 완료 |
| 뉴스 제목 | TEST — CON-T05 API POST 전체 속성 저장 | 확인 완료 |
| AI 요약문 | JSON 예시 3문장, 줄바꿈 보존 | 확인 완료 |
| 원문 링크 | https://example.com/news/make-test-005 | 확인 완료 |
| 발행일시 | 2026-12-06 20:29 KST (UTC 11:29), 동일 시점 | 확인 완료 |
| 본문 유형 | RSS 발췌문 | 확인 완료 |
| 뉴스 출처 | AI타임스 | 확인 완료 |
| 원문 언어 | 한국어 | 확인 완료 |
| 뉴스 카테고리 | 생성형 AI 및 AI 업무자동화 | 확인 완료 |
| 저장일시 | Notion 자동 생성 | 확인 완료 |
| 요약 모델 | gpt-5.4-mini (고정 값) | 확인 완료 |
| 프롬프트 버전 | v1.0 | 확인 완료 |
| 크레딧 | 실제 실행 기록 | 확인 완료 |

모든 필수 저장 검증이 성공하면 CON-T05 Pass. 통합 테스트/동적 JSON 직렬화/실제 요약은 별도. 실패 시 오류 기록 후 원인별 검토. 참고: https://developers.notion.com/docs/upgrade-guide-2025-09-03

실제 시나리오는 PATCH와 POST 두 모듈로 실행되었다. POST 단일 모듈 비용 1 credit, 전체 2 credits. Parent 응답 세부 ID는 공개하지 않으며 View 표시 사용자 확인으로 저장 대상 기능 검증. 시간 포함 토글 직접 확인은 생략(실제 시간 표시 확인).
