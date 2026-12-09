# AI·AX Daily News

> 진행 중 — 2026-12-09 기준 (7-5 완료). 최종 제출본 또는 운영 완료본이 아니다.

## 1. 프로젝트 개요 및 목표
Codyssey 뉴스 요약 자동화 팀 미션. 국내외 AI·AX·디지털 전환 관련 뉴스를 수집해 한국어 1~3문장으로 요약하고 Notion에 저장하는 노코드 워크플로우를 구축한다. 대상은 본인과 조원이다.

## 2. 사용 도구 및 운영 계획
Make Free, RSS, OpenAI API, Notion Free, Gmail 오류 알림. 매일 08:00 Asia/Seoul, 신규 기사 최대 1건, 정상 기사당 요약 호출 1회(복구 가능 오류 재시도 최대 2회 제외). 모델: `gpt-5.4-mini` 호출 검증 완료. 현재 잔액 $1.32, 자동충전 OFF 확인.

## 3. 워크플로우 구조 (설계)
```mermaid
flowchart TD
 A[매일 08:00] --> B[두 RSS 수집 및 후보 통합]
 B --> C[48시간·키워드·본문·필수값 검사]
 C --> D[Notion URL 조회 및 중복 검사]
 D --> E{미저장 후보 존재?}
 E -->|아니오| F[로그 후 종료]
 E -->|예| G[최신 1건 선택 및 AI 요약]
 G --> H[JSON 및 문장 수 검사]
 H --> I[Notion 저장]
 I --> J[실행 로그]
```
실제 운영 시나리오 화면이 아닌 설계 개념도다. 일부 RSS 실패 및 최종 오류 알림은 별도 구현 예정.

## 4. 필터 기준과 오류 처리 정책 (설계)
- AI타임스 및 TechCrunch AI, 최근 48시간, 소스당 최대 10건. 제목 및 RSS 설명에서 생성형 AI, AI 업무자동화, AX·디지털 전환, AI 서비스 및 도구, AI 교육 및 활용 키워드 검사.
- 충분한 발췌문은 표시 후 사용; 길이 기준은 미확정. 원본 URL 정확 일치로 중복 제외, 최신 미저장 1건. 신규 0건은 AI 호출 없이 종료하여 비용 절약.
- 한 RSS 실패 시 다른 소스로 계속하고 Gmail 알림. 일시 오류만 최대 2회 재시도(30/60초, Retry-After 고려), 인증/잔액 오류는 즉시 종료. 저장 실패 시 URL 재확인 후 기존 요약 재사용. 중복 저장과 불필요한 AI 비용 방지 목적.
- URL 전체 목록 페이지네이션, 순차 실행, 최종 실패 알림은 미구현.

## 5. 주요 기능과 현재 상태
| 기능 | 상태 |
|---|---|
| RSS 개별 연결 | 성공 보고, 본문 충분성/통합 미검증 |
| Notion DB 11속성/4뷰 | 생성 완료 보고 |
| 기본 Notion 저장 | 10속성 정상, 발행 시간 누락 |
| Notion API PATCH 날짜 수정 | 시간 보존 성공 |
| Notion API POST 전체 저장 | CON-T05 Pass (고정 데이터), Q55 B 채택 |
| OpenAI 연결/요약/품질 | 7-5 완료, Few-shot v1.0 채택 |
| 필터/중복/스케줄/오류 알림/통합 | 미실행 |

## 6. 실행 방법
개별 연결/품질 검증 완료, 통합 구현 단계 진입. 운영 자동화는 실행하지 않는다. Notion 테스트 시나리오 3개 및 OpenAI 테스트 Scheduling OFF 사용자 확인 완료. 상세 설정은 [워크플로우 설명](워크플로우설명.md) 참조.

## 7. 작업 과정 요약
1. Q1~Q54 요구사항 및 설계 확정.
2. Make 초기 사용량 확인, RSS 두 소스 개별 조회.
3. Notion DB 및 View 생성, Database/Data Source ID 구분 오류 해결.
4. 기본 저장 모듈에서 속성명 일치 및 11개 속성 반환 확인.
5. 날짜 직접 입력/formatDate 실패, 직접 매핑/parseDate는 날짜만 저장.
6. API PATCH로 기존 테스트 페이지의 발행일시를 수정해 시간 보존 확인.
7. Q55 B 확정; CON-T05 POST 전체 저장 검증 성공 및 환경 정리 완료.
8. 7-5 OpenAI 모델 호출 및 Strict JSON 검증, Q56~58 Zero-shot 개선/반복, Q59 Few-shot 최소 비교(4/4 Pass), Q60 채택 및 환경 정리 완료. 다음: 7-6 RSS 통합 및 필터링.

## 8. 테스트와 오류
[테스트 결과](tests/test-results.md) · [오류 기록](tests/bug-log.md) · [완료 기준](tests/acceptance-criteria.md) · [비용](tests/credit-usage.md)

## 9. 결과 및 제출 링크
- 최종 워크플로우구조.png: 미생성 (전체 구현 후 실제 캡처).
- 최종 노션DB저장결과.png: 미생성 (실제 뉴스 요약 후 캡처).
- Notion 보기 링크: 미등록 (권한 및 접근 검증 후 추가).
- Blueprint: 미내보내기, 선택 제출.
- [코랩세션리포트](코랩세션리포트.md): 사전 과제 초안, 실제 팀 토론 미실시.

## 10. 보안 및 한계
API 키/토큰/개인 이메일은 공개하지 않는다. Notion 링크는 제출 전 보기 권한을 확인한다. 발췌문 허용이 평가상 전문 요구에 부합하는지 확인 필요. API 모델 호출·단위 요약 품질 및 토큰 기반 비용 확인 완료. 실제 전체 동작 및 운영 크레딧 미검증. 이 저장소는 문서 패키지이며 실행 가능한 완성 자동화가 아니다.

## 11. 문서 구조
- [설계 문서](docs/README.md), [구현 계획](docs/implementation-plan.md), [의사결정](docs/decision-log.md)
- [운영 프롬프트 Few-shot v1.0](prompts/summary-prompt-fewshot-v1.0.md), [운영 Instructions 텍스트](prompts/production-instructions.txt), [초기 프롬프트 원본](prompts/summary-prompt-v1.0.md), [JSON Schema](prompts/summary-schema-v1.0.json)
- tests/: 검증 기록, screenshots/: 중간 증빙, blueprints/: 선택 산출물.
- [변경 기록](CHANGELOG.md), [제출 체크리스트](docs/submission-checklist.md)

## 2026-12-08 설계 변경

[시스템 설계 v1.1](docs/system-design-v1.1.md) · [CON-T05 계획](tests/con-t05-plan.md). Q55 B안 확정, 실제 POST 검증 Pass. 기존 Q1~Q54 및 프롬프트 유지. 최종 제출용 산출물은 아직 미생성.

## 7-4 최종 검증 (2026-12-08)
CON-T05 HTTP 200, 11개 속성 및 발행 시간 보존, View 표시 확인. 테스트 데이터 및 빈 행 삭제, 비공개 및 3개 테스트 시나리오 OFF 사용자 확인. 전체 테스트 PATCH+POST 2 credits, POST 자체 1 credit. 누적 27은 사용자 보고. 실제 RSS/AI 동적 저장 및 통합 테스트는 미구현.


## 2026-12-09 최신 상태 — Q60 / 7-5 완료
이전 상태 표기는 당시 이력이다. 7-5 OpenAI 연결, 모델 호출, Strict JSON, Few-shot 4/4 Pass; 초기 운영 프롬프트 Few-shot v1.0 채택. ISS-009~011 단위 테스트 종료. API 잔액 $1.32, 자동충전 OFF, Make 48/1000 사용(952 잔여). 테스트 시나리오 OFF 및 Zero-shot 원본 보존 사용자 확인. 실제 전체 자동화는 미구현. 7-6 RSS 통합/필터, 7-7 중복/선택, 7-8 요약 통합, 7-9 저장 통합, 7-10 오류/알림, 7-11 예약, 7-12 E2E 대기. 빈 본문/원문 참조 안내 회귀는 통합 테스트로 이관. 최종 Notion 공유 링크·실제 최종 시나리오/저장 스크린샷·Blueprint·팀 토론 결과 미확보. 최신 설계: docs/system-design-v1.4.md; 7-6 계획: docs/stage-7-6-plan.md.


## 2026-12-09 최신 상태 — Q61 / 7-6 완료
사용자 최종 체크리스트 10/10 승인. 이전 상태는 역사적 기록. Q1~Q60 유지, Q61 B 확정: F06 키워드만 보완, Filter v1.1 초기 운영 적용. 7-6 정상 경로 PASS, ISS-012 Closed. REG-04 최초 Fail(중복 입력) 보존, R01 Pass, 유효 회귀 4/4 Pass. 17:28:56 T02-E Success, 20건 중 17건 통과, 3건 제외, 공통 5필드, 7 operations/7 credits, 1초, 153.8 KB. Bundle 19 제목/발췌문 일치 및 통과 확인; 이전 URL 전문 미확보. 16:53:50 변경은 단순 저장, Scheduling OFF 사용자 확인. 실제 Make 80/1000 사용, 920 잔여; 기록 48+27=75 대비 5 미분류, 원인 미확인. 7-6 OpenAI 호출 및 Notion 저장 없음. 7-7 중복/선택 미구현, 다음 단계. 0건/부분 RSS 장애/본문 충분성·동적 저장/전체 E2E 미검증. 전체 필터 정확도는 미측정. 팀원 토론 및 최종 제출 증빙 미확보.

