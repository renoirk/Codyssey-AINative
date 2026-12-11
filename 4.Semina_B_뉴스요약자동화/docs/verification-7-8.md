# 7-8 종료 시점 검증 현황 및 남은 작업

> **2026-12-10 종료 시점 기록.** 12월 11일 이후에는 운영본 예약 실행과 Notion 저장을 확인했습니다. [현재 검증 상태](final-verification.md)를 우선 참고하세요.

2026-12-10 · 한국시간(KST) · 당시 검토 기록

[12월 11일 운영본·복제본 후속 결과](final-verification.md)

**7-8 핵심 통합 경로 3개는 수정 후 승인 기록이 있다. 전체 운영 완료 여부는 확인 필요다.** GitHub `main`에서 확인된 최신 반영은 7-7이며, 7-8 실행 결과는 인수인계 문서와 Make 화면 증빙에서 확인했다. 이후 운영 승인 관련 대화와 연결되는 최종 설정·실행 이력은 확보한 자료에 없어 운영 상태를 갱신하지 않았다. 이번 조사에서 Make 추가 실행·API 호출·설정 변경 및 GitHub 쓰기는 0회다.

## 1. 확정 기록

| 항목 | 유지할 상태 | 근거와 적용 범위 |
|---|---|---|
| INT-T03-R01 | **최종 PASS** | 12월 10일 18:49:26, 가상 정보 부족 기사. E 단독, F 미실행, E 필터 4/4, 로그 7/7로 기록. 16 credits, 1,823 tokens |
| ISS-019 | **Closed** | 사용자 확정. E4 연산자 `Equal to 0`에서 `Greater than 0`으로 수정 후 R01 성공. GitHub Issues 목록은 비어 있어 프로젝트 내부 이슈 기록으로 확인 |
| 증빙 | **8/8** | EVD-838~845에 해당. EVD-837은 별도 운영 변수 복원 증빙. 증빙 ZIP 72개 이미지의 색인 SHA-256도 모두 일치 |
| 체크리스트 | **15/15** | 현재 대화에서 확정한 기록. 15개 원문 항목별 확인은 추가 자료 필요. GitHub의 7-7 종료 11/11과 별개 |
| Scheduling | **OFF** | 확정 기록 및 7-8 비활성 화면 확인. 마지막 캡처의 예약 간격 표시와 목표 08:00 KST의 실제 적용 여부는 별도 확인 필요 |
| Make 잔여량 | **760 credits** | 마지막 확인 760/1,000. 실시간 잔여는 확인 필요. 7-7 당시의 874와 시점이 다름 |

### 7-8 실제 실행 이력

| 실행 | 결과 | 범위 | Credits |
|---|---|---|---:|
| INT-T01 | FAIL | A/D와 C/F가 함께 실행됨 | 확인 필요 |
| INT-T01-R01 | PASS | C/F Fallback 설정 수정 후 실제 RSS 기사 2문장으로 A→D | 16 |
| INT-T02 | PASS | 임시 필터로 선정 0건, B 경로 및 AI 0회. 실제 전체 중복이나 RSS 자체 0건은 별도 | 14 |
| INT-T03 | FAIL | 정상 정보 부족 응답이 E4 오류로 F에 도달 | 16 |
| INT-T03-R01 | PASS | E4 수정 후 E 단독, 미저장 및 알림 불필요 로그 | 16 |

인수인계 합계는 Make 5회, OpenAI API 4회, 7,752 tokens, 확인 비용 62 credits에 최초 실행 비용 미확인분을 더한 값이다. 874→760 감소 114 중 52 credits는 최초 실행을 포함한 미배정분이다. ISS-018 활성화와 비용의 인과관계는 확인 필요다.

## 2. GitHub 조회 결과와 Q1~Q64 대조

- 저장소는 `renoirk/Codyssey-AINative`, 프로젝트 폴더는 `4.Semina_B_뉴스요약자동화/`다. 아래 GitHub 파일 경로는 이 폴더 기준이다. `main` HEAD `211d22b908d9edc58a61f23bd89e4ac8ee134293`에서 7-7 중복 제거와 최신 기사 선택 반영을 확인했다. 이전 이력에는 `392d5dd`(RSS 필터 v1.1), `6fe800d`(Few-shot 검증), `363fca6`(Notion POST 검증)이 있다. [7-7 커밋][commit] · [프로젝트 파일 트리][tree]
- `tests/test-results.md`, `tests/results/7-7-integration.json`, `tests/bug-log.md`, `tests/credit-usage.md`를 읽었다. `screenshots/05-deduplication/normal-history.png`, `EX04-history.png`는 GitHub blob과 7-7 ZIP 파일의 Git 해시가 일치했다. `screenshots/02-notion/CON-T05-api-post-status-200.png`도 원격에서 조회했다. [테스트 기록][tests] · [이슈 기록][bugs] · [7-7 증빙][screens]
- GitHub Issues 전체 목록은 빈 배열이었다. 소스에서 확인되는 이슈 상태는 `tests/bug-log.md`와 7-8 인수인계 기록을 기준으로 읽었다. HEAD의 `docs/stage-7-8-plan.md`는 착수 계획이고, 트리에서 7-8 최종 기록과 Make Blueprint 내보내기는 확인되지 않았다. [GitHub Issues][issues] · [7-8 착수 계획][plan]

| Q | 원격 설계 및 현황 대조 | 근거 경로 |
|---|---|---|
| Q1~7 | 과제·업무, AI·AX·DX, 한·영 입력과 한국어 요약, 본인·팀, 08:00 KST, 무료 자동화와 소액 API, 필수 우선. 08:00 실제 예약 이력 확인 필요 | `docs/system-design-v1.0.md`, `tests/acceptance-criteria.md` |
| Q8~14 | Make Free·경량 OpenAI·$5 선불과 자동충전 OFF·Notion Free·로그/Gmail·핵심 시나리오 1개·Markdown 기록. 도구 연결 이력 확인, 실제 Gmail 전달 및 현재 과금 설정 확인 필요 | `docs/system-design-v1.0.md`, `tests/test-results.md`, `tests/credit-usage.md` |
| Q15~24 | 두 RSS, 최근 48시간, 소스당 10건, 5개 카테고리, 제목·발췌 기반, 최신 미저장 1건, URL 중복 제외, 0건 AI 생략. RSS 및 선정 실측과 강제 0건 분기 증빙 있음. 실제 중복 전건·RSS 자체 빈 결과·시간/건수 경계는 별도 확인 | `docs/system-design-v1.0.md`, `docs/stage-7-7-plan.md`, `tests/results/7-7-integration.json`, 증빙 031~039 |
| Q25~34 | GPT-5.4 mini, 초기 Zero-shot에서 Q60 Few-shot 채택, 사실 기반 1~3문장·Strict Schema, 날짜/본문 유형, 표본·품질 90점, 복구 가능 오류 최대 2회. 요약 경로 실측 있음. 본래 평가표로 실제 기사 품질 및 오류 처리 확인 필요 | `docs/system-design-v1.0.md`, `prompts/production-instructions.txt`, `prompts/summary-schema-v1.0.json`, `tests/quality-evaluation.md` |
| Q35~44 | Notion 11속성·키워드 분류·URL 비교·4개 뷰·발행일 역순·비공개·기존 요약 재사용·자동 삭제 없음. Q41 기본 연결 우선에서 Q55 저장 방식 확정. 동적 11속성 저장과 최종 접근 권한 확인 필요 | `docs/system-design-v1.0.md`, `docs/notion-db-design-v1.1.md`, `tests/test-results.md` |
| Q45~54 | Created time, 부분 RSS 실패 시 계속, 재시도·순차 실행·최종 실패 알림, History, 80/90% 비용 경보, 키 재사용, 주 1회 3건 표본, AC-01~22. Q47 원문은 Retry-After 우선 고려. 후속 대화에서 30초·60초 기본값만 쓰기로 확정한 결정을 적용하고, 실제 핸들러 설정·실행은 확인 필요로 둔다 | `docs/system-design-v1.0.md`, `docs/decision-log.md`, `tests/acceptance-criteria.md`, 후속 운영 대화 기록 |
| Q55 | 단일 POST에 10속성 입력, Created time 자동. CON-T05 고정 데이터 HTTP 200 및 시간 보존 PASS. 실제 RSS→AI→Notion 동적 저장 확인 필요 | `docs/decision-log.md`, `tests/test-results.md`, `screenshots/02-notion/` |
| Q56~58 | Zero-shot 정확성·출처·충분성 개선. 동일 입력 반복 v1.2 1/3 PASS, 2/3 FAIL 이력 유지 | `docs/decision-log.md`, `tests/quality-evaluation.md`, `tests/results/API-T06-01-R0{2,3,4}.json` |
| Q59~60 | Few-shot 예시 3개, 단위 4/4 PASS, 초기 운영 채택. ISS-009~011은 단위 범위 Closed | `docs/decision-log.md`, `prompts/summary-prompt-fewshot-v1.0.md`, `tests/test-results.md` |
| Q61 | F06만 개선, 최초 REG-04 실패 및 R01 통과 기록 유지. ISS-012 Closed | `docs/decision-log.md`, `docs/filter-v1.1.regex.txt`, `tests/test-results.md`, `tests/bug-log.md` |
| Q62 | 핵심 예외 위주 검증, 7-7 조건부 종료. 정상 선정과 EX-04 모의 0건 실측, 7-7 종료 체크 11/11 | `docs/decision-log.md`, `docs/submission-checklist.md`, `tests/results/7-7-integration.json` |
| Q63 | D 6개, E 4개, F Fallback. E4 수정과 E 단독 확인. D5/D6 실제 수식·연산자 확인 필요 | 인수인계 §4, 증빙 021·023·054~056·059·064·069 |
| Q64 | 실제 핵심 경로 3개와 SIM 12개. 원안 46 credits·API 2회 계획, 수정 재시험 포함 실적은 위 표. Q63~64는 원격 HEAD에 최종 반영 확인 필요 | 인수인계 §3·5·6, 증빙 024~030·033~037·059~069 |

[Q1~54 원문][design] · [결정 기록][decisions] · [AC-01~22][ac]

## 3. 원래 Q64 기준 SIM-T01~12

경로 D는 정상 요약, E는 정상 정보 부족, F는 결과 검증 실패의 Fallback이다. 아래 기대 경로는 Q64 원래 사례에 따른다. GitHub의 Schema로 로컬 검증을 수행했고, Make 라우팅은 문서와 기존 증빙으로 판정했다. Schema는 배열 최대 3개와 필수 키를 검사하며 빈 배열, 빈 문자열, 공백, 내부 줄바꿈을 가진 문자열도 허용한다. API 반환 동작이나 Make 필터의 함수 동작은 별도 근거가 필요하다.

근거 경로 약칭

- **S** — GitHub `prompts/summary-schema-v1.0.json`. [Schema][schema]
- **H** — `AI-AX-Daily-News-WORK-HANDOVER-v1.0.md` §4·6.
- **E** — `ai-ax-news-automation-7-8-work-evidence.zip` 내부 경로. 번호에 대응하는 정확한 WebP 파일명은 같은 ZIP의 `evidence-index.csv`에서 확인할 수 있다.

| ID | 사례 / 기대 | 논리 검증 및 기존 관찰 | 근거 파일 경로 | 추가 증빙 / 실제 테스트 |
|---|---|---|---|---|
| SIM-T01 | 정상 1문장 → D | Schema 적합. D 조건 정의상 가능, 현재 D5/D6에 따른 1개 배열 평가 확인 필요 | S, H §4·6 | D5/D6 수식과 연산자. 별도 Make/API 실행 불필요 |
| SIM-T02 | 정상 2문장 → D | Schema 적합. INT-T01-R01의 실제 Make 결과와 D 로그로 교차 확인 | S, E `evidence/03-INT-T01-R01/` 024·025·027 | 동일 사례 재실행 불필요 |
| SIM-T03 | 정상 3문장 → D | Schema 상한에서 적합. D 정의상 가능, 세 번째 항목까지 D5/D6 적용 확인 필요 | S, H §4·6 | D5/D6 수식과 연산자. 정상 E2E에 포함 가능, 별도 실행 불필요 |
| SIM-T04 | success + 빈 배열 → F | Schema 적합. D의 배열 길이 1 이상에서 탈락, E의 상태와 불일치. Router에 Bundle 도달 시 논리 판정 가능 | S, H §4, E `evidence/02-INT-T01-failure-and-fix/` 023 | 같은 Fallback 설정 재사용, 별도 실행 불필요 |
| SIM-T05 | 정상 항목과 빈 문자열 혼재 → F | Schema 적합. 빈 항목을 개별 검사하는 D5 구현 확인 필요 | S, H §4·6 | D5 수식 및 기존 inspector. 평가가 불명확할 때만 fixture |
| SIM-T06 | 공백만인 항목 → F | Schema 적합. trim 후 빈 항목 처리 및 항목별 검사 확인 필요 | S, H §4·6 | D5 수식 및 기존 inspector. 평가가 불명확할 때만 fixture |
| SIM-T07 | 문장 내부 줄바꿈 → F | Schema 적합. D6에 실제 줄바꿈이 매핑되는 방식 확인 필요 | S, H §4·6 | D6 수식 및 기존 inspector. 평가가 불명확할 때만 SIM-T05~07과 함께 fixture |
| SIM-T08 | success + 실패 사유 → F | Schema 적합. 비어 있지 않은 사유는 D에서 탈락, 상태는 E와 불일치. Bundle 도달 시 F | S, H §4, E `evidence/02-INT-T01-failure-and-fix/` 023 | D 사유 필터 현행 설정이 필요하면 읽기 확인. 별도 실행 불필요 |
| SIM-T09 | 정상 정보 부족 → E | Schema 적합. INT-T03-R01에서 실제 E 단독, 4/4, 로그 확인 | S, E `evidence/07-INT-T03-R01/` 059·061·064·069 | 동일 사례 재실행 불필요 |
| SIM-T10 | 정보 부족 사유 누락 → F 기대 | 빈 값·공백은 E4 탈락, D 상태 불일치로 Bundle이 전달되면 F. JSON 키 자체 누락은 Schema에서 부적합 | S, H §4, E `evidence/06-INT-T03-failure-and-ISS-019/` 056 | 로컬 구분 완료. Bundle 없이 반환되는 경우는 공통 오류 처리 검증에 포함 |
| SIM-T11 | API incomplete → F, Bundle 전달 가정 | API Status와 JSON 내부 status는 서로 다른 필드다. incomplete Bundle이면 D/E의 completed 조건 탈락. 모듈 오류로 Bundle이 없으면 핸들러 동작 확인 필요 | H §4·6, E `evidence/07-INT-T03-R01/` 069, S | 기존 incomplete/모듈 오류 History 우선. 없으면 승인 후 예외 테스트에 포함 |
| SIM-T12 | 배열 4개 → Schema 차단 | maxItems=3 로컬 검증에서 부적합 확인. 실제 제공자 응답과 Make 전달 방식은 확인 필요 | S, H §4·6 | Schema 차단 입증용 유료 호출 불필요. 모듈 예외의 로그·알림은 SIM-T11과 공통 검증 |

이전 대화의 **PASS 10·조건부 1·부분 1**은 정상 선정, 0건, `has_more=true`, 복수 선정, 본문 누락, 1문장, 3문장, 빈 배열, 4문장, 정상 정보 부족, 사유 없음/공백, API incomplete 순으로 재구성한 별도 검토 집계다. 원래 SIM ID별 실행 결과로 이전하지 않았다.

## 4. 남은 작업 체크리스트

### 자료 확인으로 마칠 수 있는 항목

- [ ] 최종 시나리오와 대상 버전 식별. 읽기 전용 Blueprint 또는 Router [23] D5/D6 전체 수식과 연산자, Fallback, 예외 핸들러 설정 화면 확보. 1·2·3문장, 빈 항목, 공백, 내부 줄바꿈을 수식과 비교한다.
- [ ] 7-8 최종 체크리스트 15개 원문, ISS-020 승인/처리 기록, 후속 운영 승인 이후 History 및 현재 예약·순차 실행 설정 확인. 7-8 완료 당시 Scheduling OFF와 이후 운영 상태의 시점을 구분한다.
- [ ] ISS-013 페이지네이션, ISS-014 배열 예외, ISS-016 복원 이후 다음 E2E, ISS-018 의도치 않은 활성화 및 비용 원인, ISS-020 입력 차단 로그·알림의 최신 진행 자료 확인. ISS-015는 강제 0건/AI 차단 범위 Closed 기록을 유지한다.
- [ ] 실제 기사 품질을 `tests/quality-evaluation.md` 기준으로 평가. R01의 임시 배점은 확정 평가표 점수로 승계하지 않는다. 운영비, 80/90% 경보 적용, 주 1회 표본 3건, 제출용 보기 권한·민감정보·코랩 리포트는 AC-18~22 기준으로 확인한다.
- [ ] GitHub 반영 시점 확인. 원격에는 7-7 증빙까지 확인됐으므로 7-8 최종 결과·실패/수정 이력·증빙 인덱스·Q63~64를 후속 반영 대상으로 기록한다. 공개용 자료는 계정·내부 ID 등 마스킹 후 검토한다.

### 기존 실행 증빙이 없을 때만 필요한 실제 테스트

| 우선순위 | 최소 실행 범위 | 합격 증빙 |
|---|---|---|
| 1 | 최종 설정의 실제 정상 E2E 1회. 복원 회귀와 7-9 동적 저장을 합쳐 확인 | 두 RSS 출력·48시간·소스당 최대 10건·선정 1건·AI 1회·품질 평가·Notion 11속성 및 시간 보존. 기존 동등한 최종 실행을 확보하면 재실행 생략 |
| 2 | 동일 원문 URL 재유입 및 조회 불완전 차단. 데이터 조건을 통제해 기존 URL이 다음 페이지에 있는 사례와 조회 실패를 구분 | 정상 전체 페이지에서는 중복 저장과 불필요한 AI 호출 0회. 페이지 조회가 불완전하면 AI·저장 차단 및 별도 로그. EX-04/INT-T02는 강제 0건 범위에서 재사용 |
| 3 | 오류 처리와 실제 Gmail 전달. 안전한 모의 입력으로 최종 실패와 정상 정보 부족을 구분하고, 기존 History가 커버한 케이스는 생략 | SIM-T11/12 공통 모듈 오류 핸들러, 복구 가능 오류 30/60초·최대 2회, 영구 오류 즉시 종료, 일부 RSS 실패 시 나머지 유지, 저장 재시도 URL 재확인 및 AI 재호출 0회, 승인된 수신자의 실제 알림 확인. 서로 다른 분기에는 각 분기의 History 필요 |
| 4 | 예약 검증은 운영 승인 및 설정 확인 후 첫 실제 예약 이력으로 확인 | 08:00 KST 기동과 중복 실행 방지. 이미 동일 설정의 예약 이력이 있으면 재사용 |

D5/D6 화면과 수식만으로 SIM-T05~07의 판정이 안 될 때, 세 사례는 합의된 입력 fixture를 이용한 한 묶음의 Router 검증으로 처리한다. 본 조사에서는 실행을 요청하거나 예약하지 않았다.

### 한 번에 요청할 미확인 자료

기존 자료만으로 남은 항목을 닫으려면 **최신 Blueprint 또는 필터·오류 핸들러 화면**, **7-8 최종 15개 체크리스트 및 ISS-020 결정 기록**, **후속 운영 검증 Make History와 Notion·Gmail·예약 증빙**이 필요하다. 별도 브랜치나 커밋에 이미 반영했다면 해당 링크로 대체할 수 있다.

[commit]: https://github.com/renoirk/Codyssey-AINative/commit/211d22b908d9edc58a61f23bd89e4ac8ee134293
[tree]: https://github.com/renoirk/Codyssey-AINative/tree/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94
[issues]: https://github.com/renoirk/Codyssey-AINative/issues?q=is%3Aissue
[tests]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/tests/test-results.md
[bugs]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/tests/bug-log.md
[screens]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/screenshots/05-deduplication/README.md
[plan]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/docs/stage-7-8-plan.md
[design]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/docs/system-design-v1.0.md
[decisions]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/docs/decision-log.md
[ac]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/tests/acceptance-criteria.md
[schema]: https://github.com/renoirk/Codyssey-AINative/blob/211d22b908d9edc58a61f23bd89e4ac8ee134293/4.Semina_B_%EB%89%B4%EC%8A%A4%EC%9A%94%EC%95%BD%EC%9E%90%EB%8F%99%ED%99%94/prompts/summary-schema-v1.0.json
