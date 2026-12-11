# 7-7 중복 제거 및 최신 기사 선정 — 계획·실행 이력

> 7-7 계획 및 당시 구현 기록입니다. 12월 11일 복제본의 후보 URL 조회 개선과 실행 결과는 [최종 검증](final-verification.md)을 참고하세요.

Q21/Q23/Q24/Q38/Q43/Q48 유지. Scheduling OFF, AI 호출/Notion 쓰기 없음. [7] 후보 배열을 대상으로 정확한 URL 일치 검사. 후보가 0이면 Notion 조회 없이 종료 경로(로그) 필요. Notion 기존 연결/권한 재사용, 데이터 소스 조회 읽기만 수행. 저장된 URL 목록을 페이지네이션 포함해 완전히 확보; 조회 실패는 빈 목록으로 취급하지 않음. 빈 DB는 정상 빈 배열. 후보 배열의 동일 URL도 제거하고, 미저장 후보의 dateCreated 내림차순 정렬 후 첫 1건만 선정. 같은 시각은 URL 등 결정적 보조 기준을 제안(확정 전). 배열 자체를 보존하고 기사마다 전체 DB를 반복 조회하지 않음. Notion 조회 및 집계 모듈 실측 후 전체 16 credits 목표 재평가. 전체 DB 증가 시 페이지 비용 확인.
STEP 1: [7] 뒤에 Notion 읽기용 조회 모듈을 검토, 기존 data source 사용. 실제 모듈 화면과 반환 구조 확인 후 URL 매핑. 0건에서도 후보를 잃지 않게 설계. 아직 실행하지 않음.
테스트: 빈 DB, 최신 후보 이미 저장, 전부 중복, 후보 자체 중복, 후보 0건, 날짜 정렬, 페이지네이션/조회 실패. 우선 최소 정상 테스트 1회, 나머지 예외는 격리 또는 후속 E2E 검증. 실제 저장/AI 호출 금지.


## 2026-12-10 당시 상태 — Q62 / 7-7 조건부 완료
기존 Q1~Q61, 실패 및 수정 이력 유지; 이전 상태는 당시 기록이다. Q62 B(핵심 예외 중심 최소 비용) 확정. 7-7-7 정상 통합 및 EX-04 실제 실행 Pass; 7-7-9 복구 10/10, 최종 승인 11/11 사용자 확인. Scheduling OFF, 임시 Condition 3 및 TEST-7-7-URL 삭제 사용자 확인; 복구 후 재실행 없음. 실제 Make 874/1000 잔여(126 사용). 7-7 추가 AI 호출·자동 저장 0. ISS-013~016 Open 승인. 페이지네이션 및 잔여 예외는 미완료로 명시하고 7-8 진입 승인. Q60 Few-shot v1.0 초기 운영 채택 유지(초기 Zero-shot v1.0으로 되돌리지 않음). 실제 동적 AI 요약/저장/예약/오류 알림/최종 E2E 미완료.
## 7-7 실제 구성
[1] AI타임스 RSS → [2] 집계 → [3] TechCrunch RSS → [4] 집계 → [5] merged_news → [6] Iterator → Filter v1.1 → [7] 집계 → [8] Notion API Call → [9] existing_urls → [10] unique_news → [11] Iterator → Unsaved News Filter v1.0 → [12] 집계 → [13] selected_news.
[8] POST /v1/data_sources/<DATA_SOURCE_ID>/query, Notion Version 2025-09-03, Content-Type application/json, body {"page_size":100}, 기존 OAuth 연결. [9] 원문 링크 URL 추출/빈값 제거/고유화. [10] dateCreated 내림차순 및 URL 고유화. [11] 개별 기사; 필터는 8.body.has_more = false AND contains(9.existing_urls; 11.url) = false. [12] Iterator [11] / Custom / url,title,summary,description,dateCreated / Group by 빈값 / Stop processing after an empty aggregation 미체크. [13] 최신 1건 배열; 빈 입력은 빈 배열 실측. 7-7 수식 전문 중 화면으로 확인되지 않은 항목은 임의 복원하지 않음.
