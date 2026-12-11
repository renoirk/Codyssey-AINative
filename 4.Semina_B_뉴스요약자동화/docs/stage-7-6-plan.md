# 7-6 RSS 통합 및 필터링 — 계획 이력

> 7-6 구현 전 계획을 보존합니다. 이후 RSS 통합 및 Filter v1.1 정상 경로를 확인했습니다. [실행 결과](../tests/test-results.md) · [현재 구성](../워크플로우설명.md)

Q15~24, Q37 유지. 메인 AI-AX Daily News v1.0 Scheduling OFF. 추가 API/Notion 저장 호출 없이 진행.

## STEP 1: 첫 RSS 설정 검증
RSS > Retrieve RSS Feed Items. AI타임스 https://www.aitimes.com/rss/allArticle.xml, Date from = addHours(now; -48) (Make 함수 입력), Date to = now, Maximum number of returned items = 10. Run once 한 번, 실제 bundle 수, 제목·URL·발행일시·description/summary/content 필드, 길이/구체성, credits 확인. 스케줄 OFF. 0건은 정상 가능, 오류와 구분. 날짜 범위의 포함 및 날짜 파싱은 출력으로 검증.

## STEP 2 이후 설계 후보 (미구현)
RSS A → Array aggregator A → RSS B → Array aggregator B → 동일 필드 배열 정규화 및 merge → Iterator → 날짜/필수값/키워드/본문 유무 필터 → Array aggregator 후보. 각 aggregator는 Source Module 해당 RSS/Iterator, Group by 비움, Stop processing after an empty aggregation OFF. 두 번째 RSS가 첫 RSS 기사별 반복되지 않도록 첫 aggregator 선행; 빈 RSS/오류 시 계속 진행 보장은 별도 테스트 필요. 출처/언어 태그, 제목, URL, 원본 날짜, 본문, 본문 유형을 정규화. 실제 필드명 확인 후 매핑. Router를 쓴다면 재결합 자동 가정 금지. 필터로 모두 제외되면 빈 배열 로그 후 종료. 빈 소스와 부분 실패의 보존/복구 경로는 7-10과 함께 검증. 발췌문 길이만으로 제외하지 않음; 본문 없는 항목 제외, 의미 충분성은 Few-shot에서 최종 판단. 기사당 AI 호출 1회 정책 유지. 두 소스 모두 48h/10건; TechCrunch https://techcrunch.com/category/artificial-intelligence/feed/. 키워드 사전은 기존 v1.1 설계 5개 카테고리 기준(OR), 영어 대소문자 무시 및 짧은 단어 경계. 전체 후보 중 미저장 최신 1건은 7-7에서 선정.

검증 최소화: 7-6-T01 첫 소스 수집; T02 통합 정상/필터 결과; 0건/부분 장애는 통합 예외 검증에서 확인. 모두 계획이며 미실행.

공식 문서: https://apps.make.com/rss ; https://help.make.com/aggregator ; https://help.make.com/router


## 2026-12-09 당시 상태 — Q61 / 7-6 완료
사용자 최종 체크리스트 10/10 승인. 이전 상태는 역사적 기록. Q1~Q60 유지, Q61 B 확정: F06 키워드만 보완, Filter v1.1 초기 운영 적용. 7-6 정상 경로 PASS, ISS-012 Closed. REG-04 최초 Fail(중복 입력) 보존, R01 Pass, 유효 회귀 4/4 Pass. 17:28:56 T02-E Success, 20건 중 17건 통과, 3건 제외, 공통 5필드, 7 operations/7 credits, 1초, 153.8 KB. Bundle 19 제목/발췌문 일치 및 통과 확인; 이전 URL 전문 미확보. 16:53:50 변경은 단순 저장, Scheduling OFF 사용자 확인. 실제 Make 80/1000 사용, 920 잔여; 기록 48+27=75 대비 5 미분류, 원인 미확인. 7-6 OpenAI 호출 및 Notion 저장 없음. 7-7 중복/선택 미구현, 다음 단계. 0건/부분 RSS 장애/본문 충분성·동적 저장/전체 E2E 미검증. 전체 필터 정확도는 미측정. 팀원 토론 및 최종 제출 증빙 미확보.
실제 구조: RSS [1] → aggregator [2] → RSS [3] → aggregator [4] → Tools [5] merge(2.array; 4.array) → Iterator [6] → Filter v1.1 → aggregator [7]. 첫 집계 12필드, 둘째 5필드, 최종 공통 5필드. 출처/언어는 URL 기반 후속 매핑 예정. Date from은 함수 토큰 addHours(now; -48), Date to는 now 토큰; 텍스트 입력 오류 수정. Aggregator 마지막 출력 미사용 경고는 테스트용으로만 허용. 필터 F01 제목, F02 URL 비어 있지 않음, F03 48시간 초과(하한 제외), F04 현재 이하, F05 description 또는 summary 비어 있지 않음, F06 제목+본문 키워드, F07 허용 도메인, 전체 AND. Group by 비움. 정규식 파일 참조.
