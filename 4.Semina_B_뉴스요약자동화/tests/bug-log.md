# 오류 및 이슈 기록
| ID | 문제 | 수정/조치 | 현재 상태 |
|---|---|---|---|
| BUG-001 | Invalid request URL / page ID를 Database ID로 사용 | 실제 inline DB ID 확보 후 조회 | 해결; 두 차례 재실행 |
| BUG-002 | BundleValidationError: Invalid date in parameter 'start' | 사용자 Created Time 매핑 성공, formatDate 단계 재발, parseDate 단계 저장 성공 | 날짜 유효성 해결(테스트) |
| BUG-003 | 기본 저장 모듈 시간 누락 | 직접 매핑/parseDate 시간 누락, API PATCH로 ISO 8601 전달 | API 대안 해결; 기본 모듈 내부 원인 미확정; 운영 통합 미실행 |
| ISS-004 | 타임존 미확인 | 날짜 설정 화면 Asia/Seoul 확인 | 해당 입력란 확인; 예약 설정 미검증 |
| ISS-006 | 발행 일시/요약모델 명칭 불일치 | 발행일시/요약 모델로 수정 | 반환값에서 확인 |
| ISS-007 | Notion 빈 데이터 행 | 필요 없는 행인지 확인 후 삭제 안내 | 삭제 완료 사용자 확인 |
| RSS 본문 | 짧은 발췌문 반환 | 추가 표본 및 충분성 검증 | 미해결 |

AI 안내의 한계: 최초 DB ID와 페이지 ID 구분 및 날짜 입력 형식 안내 불충분. formatDate 제안은 실패했고 parseDate는 시간 보존을 해결하지 못했다. 사용자가 직접 Created Time 매핑으로 초기 오류를 해결했다. 추가 기능이나 팀원 토론 결과는 생성하지 않는다.

2026-12-08: Q55 B 승인. BUG-003은 PATCH 대안 검증 성공 상태 유지. POST 전체 저장 검증 성공이며 기본 모듈 내부 원인은 여전히 미확정.

2026-12-08: BUG-003 POST 방식에서도 해결. ISS-008 API 성공 후 View 미표시: 직접 링크 및 View 표시 확인 후 종료(사용자 보고). 초기 미표시 원인 미규명. 7-4 환경 정리 완료.


## 7-5 이슈 최종 상태 (Q60)
| ID | 발생/개선 | 종료 근거 | 상태 |
|---|---|---|---|
| ISS-009 | 기업 발표 출처 누락: v1.0, v1.2 R02·R03 Fail; R04 Pass | FS-T01·02 출처 표현 유지 | Closed (단위) |
| ISS-010 | 중요 제한사항보다 향후 계획 우선: v1.0 | v1.1 개선, v1.2 및 FS-T01·02 유지 | Closed (단위) |
| ISS-011 | 구체 정보 없는 영문 발췌를 success 처리: API-T07-03 v1.1 | v1.2 R01, FS-T03 부족 판단, FS-T04 정상 발췌 보호 | Closed (단위) |
재발 시 Reopened. 원인 확정 아님; 모델 지시 준수 불일치 관찰. 기존 실패 기록 삭제 금지.


## ISS-012 — Closed (2026-12-09)
Medium, False Negative, F06 v1.0에서 Nano Banana 이미지 편집 기사 제외. 원인: 해당 제품/기술 키워드 부족. Q61 B 승인 후 v1.1 적용. REG-01~03 Pass, REG-04 최초 Fail(동일 GPU 기사 중복 입력), REG-04-R01 Pass(정확한 기사). T02-E 실제 17/20 통과, Bundle 19 제목/발췌 일치 및 필터 통과 확인. 종료 범위는 해당 결함 및 정상 경로. 전체 정확도와 예외 경로 미검증. 이전 URL 전문은 미확보. 재발 시 Reopened. 신규 시스템 버그로 REG-04 입력 실수를 등록하지 않음.
