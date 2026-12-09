# 7-6 RSS 통합 및 필터링 — 구현 전 계획
Q15~24, Q37 유지. 메인 AI-AX Daily News v1.0 Scheduling OFF. 추가 API/Notion 저장 호출 없이 진행.

## STEP 1: 첫 RSS 설정 검증
RSS > Retrieve RSS Feed Items. AI타임스 https://www.aitimes.com/rss/allArticle.xml, Date from = addHours(now; -48) (Make 함수 입력), Date to = now, Maximum number of returned items = 10. Run once 한 번, 실제 bundle 수, 제목·URL·발행일시·description/summary/content 필드, 길이/구체성, credits 확인. 스케줄 OFF. 0건은 정상 가능, 오류와 구분. 날짜 범위의 포함 및 날짜 파싱은 출력으로 검증.

## STEP 2 이후 설계 후보 (미구현)
RSS A → Array aggregator A → RSS B → Array aggregator B → 동일 필드 배열 정규화 및 merge → Iterator → 날짜/필수값/키워드/본문 유무 필터 → Array aggregator 후보. 각 aggregator는 Source Module 해당 RSS/Iterator, Group by 비움, Stop processing after an empty aggregation OFF. 두 번째 RSS가 첫 RSS 기사별 반복되지 않도록 첫 aggregator 선행; 빈 RSS/오류 시 계속 진행 보장은 별도 테스트 필요. 출처/언어 태그, 제목, URL, 원본 날짜, 본문, 본문 유형을 정규화. 실제 필드명 확인 후 매핑. Router를 쓴다면 재결합 자동 가정 금지. 필터로 모두 제외되면 빈 배열 로그 후 종료. 빈 소스와 부분 실패의 보존/복구 경로는 7-10과 함께 검증. 발췌문 길이만으로 제외하지 않음; 본문 없는 항목 제외, 의미 충분성은 Few-shot에서 최종 판단. 기사당 AI 호출 1회 정책 유지. 두 소스 모두 48h/10건; TechCrunch https://techcrunch.com/category/artificial-intelligence/feed/. 키워드 사전은 기존 v1.1 설계 5개 카테고리 기준(OR), 영어 대소문자 무시 및 짧은 단어 경계. 전체 후보 중 미저장 최신 1건은 7-7에서 선정.

검증 최소화: 7-6-T01 첫 소스 수집; T02 통합 정상/필터 결과; 0건/부분 장애는 통합 예외 검증에서 확인. 모두 계획이며 미실행.

공식 문서: https://apps.make.com/rss ; https://help.make.com/aggregator ; https://help.make.com/router
