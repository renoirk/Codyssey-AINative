# 시스템 설계 v1.4 — 7-5 완료

> 7-5 종료 시점 기록입니다. [현재 구성 및 검증 문서](README.md)를 참고하세요.

기준: [v1.1 전체 설계](system-design-v1.1.md) (Q1~Q55), [의사결정](decision-log.md). 이전 문서의 미검증 표기는 역사적 기록이며 최신 상태는 이 문서 우선.

| ID | 결정 | 상태 |
|---|---|---|
| Q56 | Zero-shot v1.1: 정확성·출처·제한사항 규칙 9~11 추가 | 확정 |
| Q57 | Zero-shot v1.2: 정보 충분성 규칙 12~16 추가 | 확정 |
| Q58 | 동일 입력 R03/R04 독립 실행; R02 실패 보존 | 완료: 1/3 Pass, 2/3 Fail |
| Q59 | Few-shot v1.0, 예시 3개, 필수 4회로 최소화, 실패 시 중단 | 완료: 4/4 Pass |
| Q60 | Few-shot v1.0 초기 운영 채택; ISS-009~011 단위 범위 Closed; 남은 회귀 통합 이관 | 2026-12-09 확정 |

## 운영 설정
- Make 기존 OpenAI Connection; 모델 gpt-5.4-mini, 검증 Snapshot gpt-5.4-mini-2026-03-17; 모델 별칭이 바뀌면 표본 재검토.
- Instructions: prompts/production-instructions.txt. JSON Schema v1.0, name news_summary_v1, Strict true. Max Output Tokens 500, Store false, 이전 응답/대화 ID 연결 안 함. Temperature/Top P 입력 공란; 반환 1/0.98. 외부 검색 및 이미지 도구 미사용 정책.
- success만 저장: 1~3개 비어 있지 않은 문장, 내부 줄바꿈 금지, failure_reason 빈 문자열. insufficient_content는 빈 배열 및 한국어 사유, 로그 후 종료. 실제 Make 필터 미구현.
- Q55 Notion POST /v1/pages 단일 저장, 10개 입력 + Created time 자동. ISO 8601 오프셋 유지. 프롬프트 버전 저장값은 Few-shot v1.0으로 변경 예정(속성명/Schema 유지). URL 사전 중복 검사 및 저장 재시도 때 요약 재사용.
- 주 1회 3건 표본 검토(Q53), 오류 재발 시 Reopened. 모델 정확성은 스키마만으로 보장되지 않음.
- 7-5 단위 테스트 완료, 운영 통합 미구현. 7-6 설계 후보는 stage-7-6-plan.md 참조.
