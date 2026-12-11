# 시스템 설계 v1.6 — 7-7 조건부 완료 이력

> 7-7 종료 시점 기록입니다. [현재 구성 및 검증 문서](README.md)를 참고하세요.

기존 Q1~Q61, 실패 및 수정 이력 유지; 이전 상태는 당시 기록이다. Q62 B(핵심 예외 중심 최소 비용) 확정. 7-7-7 정상 통합 및 EX-04 실제 실행 Pass; 7-7-9 복구 10/10, 최종 승인 11/11 사용자 확인. Scheduling OFF, 임시 Condition 3 및 TEST-7-7-URL 삭제 사용자 확인; 복구 후 재실행 없음. 실제 Make 874/1000 잔여(126 사용). 7-7 추가 AI 호출·자동 저장 0. ISS-013~016 Open 승인. 페이지네이션 및 잔여 예외는 미완료로 명시하고 7-8 진입 승인. Q60 Few-shot v1.0 초기 운영 채택 유지(초기 Zero-shot v1.0으로 되돌리지 않음). 실제 동적 AI 요약/저장/예약/오류 알림/최종 E2E 미완료.
## 7-7 실제 구성
[1] AI타임스 RSS → [2] 집계 → [3] TechCrunch RSS → [4] 집계 → [5] merged_news → [6] Iterator → Filter v1.1 → [7] 집계 → [8] Notion API Call → [9] existing_urls → [10] unique_news → [11] Iterator → Unsaved News Filter v1.0 → [12] 집계 → [13] selected_news.
[8] POST /v1/data_sources/<DATA_SOURCE_ID>/query, Notion Version 2025-09-03, Content-Type application/json, body {"page_size":100}, 기존 OAuth 연결. [9] 원문 링크 URL 추출/빈값 제거/고유화. [10] dateCreated 내림차순 및 URL 고유화. [11] 개별 기사; 필터는 8.body.has_more = false AND contains(9.existing_urls; 11.url) = false. [12] Iterator [11] / Custom / url,title,summary,description,dateCreated / Group by 빈값 / Stop processing after an empty aggregation 미체크. [13] 최신 1건 배열; 빈 입력은 빈 배열 실측. 7-7 수식 전문 중 화면으로 확인되지 않은 항목은 임의 복원하지 않음.
## 7-7 후속 이슈 — 승인 2026-12-10
| ID | 항목 | 우선순위 | 상태 | 종료 조건 |
|---|---|---|---|---|
| ISS-013 | Notion 페이지네이션 | High | Open | 정식 운영 전 모든 페이지 조회 및 실패/has_more 차단 검증 |
| ISS-014 | 배열 예외 | Medium | Open | 7-12 실제 중복 입력, 빈 DB, 혼재 URL 등 검증 |
| ISS-015 | 0건 로그 및 AI 호출 차단 | High | Open | 7-8 정상 0건과 조회 불완전 구분, AI 0회 검증 |
| ISS-016 | 복구 후 정상 경로 회귀 | Medium | Open | 다음 통합 실행에서 임시 조건 없음 및 정상 선택 확인 |
# 7-8 AI 요약 통합 — 착수 계획 (미구현)
Q60 Few-shot v1.0, gpt-5.4-mini, 기존 strict schema 유지. 기존 prompts/production-instructions.txt 및 prompts/summary-schema-v1.0.json 사용. Scheduling OFF, 최소 실행, 7-9 쓰기 미연결.
1. [13] 뒤 Router 추가. 조회 정상(has_more=false) AND length(selected_news)=1 → AI 준비; 조회 정상 AND 길이=0 → NO_NEW_ARTICLE 로그; has_more=true 또는 비정상 배열 → 별도 오류/차단 로그. API 조회 자체 오류는 7-10 처리, 빈 DB로 간주하지 않음. 이후 모든 분기에 명시적인 조건 설정.
2. 로그용 Set variable (run_status), 정상 0건과 조회 미완료 구분. 실제 0건 분기 및 AI 0회 검증 전 ISS-015 Open.
3. 선정 기사 5필드 추출, URL 기반 출처/언어, 발췌문 표기, 정보 충분성 확인. 4. 기존 연결 및 Few-shot 운영 프롬프트, strict JSON schema 적용. 5. status/summary_lines/failure_reason 및 90점 기준 검증. 6. 정상·0건·정보부족 통합 테스트, 비용 확인. ISS-016 회귀 확인. 페이지네이션 정식 운영 전 해결. 실제 AI 호출 전 설정 검토.
