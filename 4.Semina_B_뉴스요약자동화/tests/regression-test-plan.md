# 회귀 검증 (Q59~60)

## 12월 11일 후속 결과

- 정보 부족 분기에서 INT-T03-R01이 통과했고, 복제본에서 기저장 기사만 입력 시 AI 0회와 Notion 조회 HTTP 400 차단을 확인했습니다.
- 운영본의 정상 예약 실행 및 저장은 확인했습니다. 실제 RSS 0건·일부 실패, 저장 재시도와 Gmail 수신은 별도 검증입니다.
- 아래 계획의 개별 재시험 ID는 동일한 별도 실행 기록을 확보한 경우에만 완료 판정합니다.

[최신 검증](../docs/final-verification.md) · [완료 기준](acceptance-criteria.md)

FS-T01·02 동일 TEST-NEWS-001 2/2 Pass 100; FS-T03 TEST-NEWS-008 부족 Pass; FS-T04 TEST-NEWS-004 정상 발췌 Pass 100. 총 4/4, 추가 반복 종료. 이전 9회 제안에서 4회로 축소. R02·R03 Fail 보존.

미실행 이관: API-T07-01-R01 빈 본문, API-T07-02-R01 안내 문구 (7-8); 부족 기사 Notion 저장 차단 (7-9); 오류/재시도 (7-10); 실제 RSS 품질/영어 정상 기사 및 전체 AC (7-12). 미실행 항목 Pass 처리 금지. 주간 표본 3건과 비용 확인.

## 재현 입력/실제 출력
`fixtures/TEST-NEWS-001.txt`, `fixtures/TEST-NEWS-004.txt`, `fixtures/TEST-NEWS-008.txt`는 비교 실험에 사용한 User Prompt. `results/`는 주요 실제 JSON 응답 전사본. Few-shot 예시 3개는 평가 입력이 아닌 별도 가상 예시. FS-T01/02는 출처 표현(‘밝혔다’ 또는 문맥상 동등한 명시), 제한사항, 원문과 수치 일치 및 Q34 필수 통과; FS-T03은 부족/빈 배열/사유; FS-T04는 정상/1~3문장/핵심 사실 및 Q34 필수 통과. FS-T03은 예외 판정으로 수치 평균 제외.
