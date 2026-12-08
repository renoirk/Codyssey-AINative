# 뉴스 요약 자동화 프로젝트 — 1~3단계 확정 기록

- 기록일: 2026-12-04
- 버전: v0.3
- 상태: Q1~Q24 요구사항 확정, 구현 및 연결 검증 전

## 1단계: 목표 및 범위

| ID | 확정사항 |
|---|---|
| Q1 | 과제 수행과 실제 업무 활용 모두 |
| Q2 | AI·AX·디지털 전환 전반 |
| Q3 | 한국어·영어 뉴스 수집 및 한국어 요약 |
| Q4 | 본인 및 프로젝트 조원 |
| Q5 | 매일 08:00, Asia/Seoul |
| Q6 | 무료 자동화 도구, 소액 유료 AI API 허용 |
| Q7 | 필수 기능 완료 후 보너스 구현 여부 결정 |

## 2단계: 도구 및 운영

| ID | 확정사항 |
|---|---|
| Q8 | Make Free |
| Q9 | OpenAI API 현행 경량 모델 |
| Q10 | $5 선불 충전, 자동 충전 해제 |
| Q11 | Notion Free |
| Q12 | Make 실행 로그 및 Gmail 오류 알림 |
| Q13 | 핵심 시나리오 1개로 시작, 필요시 분리 |
| Q14 | ChatGPT 대화 및 단계별 Markdown 기록 |

Make 및 Notion 무료 계정 보유. 계정 이메일과 비밀값은 기록에서 제외한다. API 결제 및 연결 상태는 미검증이다.

## 3단계: 수집 및 필터링

| ID | 확정사항 |
|---|---|
| Q15 | AI타임스 |
| Q16 | TechCrunch AI |
| Q17 | 최근 48시간 |
| Q18 | 소스당 최대 10건 |
| Q19 | 제안된 5개 카테고리 모두 |
| Q20 | 기사 제목 및 RSS 본문·설명문 |
| Q21 | 조건을 충족하는 미저장 기사 중 최신 기사 1건 |
| Q22 | 충분한 발췌문은 요약하되 발췌문 기반 표시 |
| Q23 | 원문 URL을 중복 방지 키로 사용 |
| Q24 | 신규 기사 0건이면 AI 호출 없이 종료하고 실행 로그 기록 |

### RSS 후보 주소 (실제 연결 미검증)

- AI타임스: https://www.aitimes.com/rss/allArticle.xml
- TechCrunch AI: https://techcrunch.com/category/artificial-intelligence/feed/

### 필터 키워드 초안

| 카테고리 | 한국어 | 영어 |
|---|---|---|
| 생성형 AI | 생성형 AI, 인공지능, 대규모 언어 모델 | Generative AI, LLM, Artificial Intelligence |
| AI 업무자동화 | AI 에이전트, 업무자동화, 워크플로우 | AI Agent, Automation, Workflow, Agentic AI |
| AX·디지털 전환 | AI 전환, AX, 디지털 전환 | AI Transformation, Digital Transformation, Enterprise AI |
| AI 서비스 및 도구 | 챗GPT, 클로드, 제미나이, 코파일럿 | ChatGPT, OpenAI, Claude, Gemini, Copilot |
| AI 교육 및 활용 | AI 교육, AI 리터러시, AI 활용 사례 | AI Education, AI Literacy, AI Adoption |

키워드 OR 조건, 영어 대소문자 무시, 짧은 키워드 경계 처리 및 발췌문 길이 기준(한국어 300자/영어 100단어)은 초기 구현 제안이며 실제 데이터 검증 후 조정한다.

## 미션 공통 제약

- 정상 실행 시 신규 기사 최대 1건, 기사당 AI 요약 호출 1회(재시도 제외).
- 재시도 최대 2회.
- 한국어 3줄 이내 요약 및 제목·요약문·원문 링크·발행일시 개별 저장.
- RSS 미제공 사이트 강제 크롤링 및 접근 제한 우회 금지.
- 비밀값 및 계정 이메일 제출 자료에서 마스킹.
- GitHub 제출: README.md, 워크플로우설명.md(또는 PDF), 워크플로우구조.png, 노션DB저장결과.png, 코랩세션리포트.md, 선택적으로 내보내기 파일.
- 코랩 세션 사전 작성: 2장 및 3-1 표. 나머지는 실제 토론 후 작성.

## 미검증 및 다음 단계

RSS 연결 및 전문 제공 여부, Make 복수 피드 통합, 크레딧 사용량, API 모델 선택 가능 여부는 실제 구현에서 확인한다. 4단계 AI 요약 설계는 별도 승인 후 확정한다. 이 문서는 실제 구현 또는 테스트 성공을 의미하지 않는다.
