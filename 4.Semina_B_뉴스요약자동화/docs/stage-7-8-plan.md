# 7-8 AI 요약 통합 — 착수 계획 이력

> 7-8 착수 시점 계획입니다. 이후 INT-T03-R01이 통과했고 ISS-019를 종료했습니다. [7-8 종료 기록](verification-7-8.md) · [현재 워크플로우](../워크플로우설명.md)

Q60 Few-shot v1.0, gpt-5.4-mini, 기존 strict schema 유지. 기존 prompts/production-instructions.txt 및 prompts/summary-schema-v1.0.json 사용. Scheduling OFF, 최소 실행, 7-9 쓰기 미연결.
1. [13] 뒤 Router 추가. 조회 정상(has_more=false) AND length(selected_news)=1 → AI 준비; 조회 정상 AND 길이=0 → NO_NEW_ARTICLE 로그; has_more=true 또는 비정상 배열 → 별도 오류/차단 로그. API 조회 자체 오류는 7-10 처리, 빈 DB로 간주하지 않음. 이후 모든 분기에 명시적인 조건 설정.
2. 로그용 Set variable (run_status), 정상 0건과 조회 미완료 구분. 실제 0건 분기 및 AI 0회 검증 전 ISS-015 Open.
3. 선정 기사 5필드 추출, URL 기반 출처/언어, 발췌문 표기, 정보 충분성 확인. 4. 기존 연결 및 Few-shot 운영 프롬프트, strict JSON schema 적용. 5. status/summary_lines/failure_reason 및 90점 기준 검증. 6. 정상·0건·정보부족 통합 테스트, 비용 확인. ISS-016 회귀 확인. 페이지네이션 정식 운영 전 해결. 실제 AI 호출 전 설정 검토.
