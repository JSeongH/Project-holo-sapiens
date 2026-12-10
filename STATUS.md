# 진행 상태

## 프로필
- 프로젝트: HoloSapiens (홀로그램 AI 컴패니언)
- my-skills 버전: v0.6
- 규모: L (마일스톤 M0~M5, 여러 달)
- 완료 기준: M4 홀로그램 시연. M5는 그 뒤의 확장 (원본: intents/00-holosapiens.md §7)
- 인원: 개인
- 외부 영향: 있음 → modules/external-actions.md 적용 (배포, 메시지 전송, 스마트홈 제어가 생기는 단계부터)
- 비밀정보: 있음 → modules/secrets.md 적용 (LLM·검색 API 키)
- 레포: 공개 (D-014, 2026-12-10 GitHub 공개 전환. 원격에는 아직 README와 .gitignore만 있음)
- 질문 정책: 자주 확인 (D-006)
- 명세 원본: 없음 → `intents/`로 직접 작성 (D-003). 참고 자료: `docs/vision.md`

## 문서 지도
PROJECT_RULES.md §4의 '파일 지도'를 본다.

## 현재 위치
'현재 위치'는 덮어쓴다. 지난 경과를 여기에 쌓지 않는다(연혁은 git log).
- 갱신: 2026-12-10
- 현재 단계: 00 intent 작성
- 다음 행동: intents/M0-backend-basics.md 인터뷰를 시작한다(PROJECT_RULES §3 절차, D-030). 꼭 물을 것: M0 연습용 서비스가 M1 두뇌 서버의 바탕이 되는지(그렇다면 공개 배포와 '본체는 집 안에서만'이 부딪침), M0과 M2의 비동기·스트리밍 학습이 겹치는 것(P-001 배정). 사용자가 승인한 초안을 커밋하면 끝난다. 그다음 M1 인터뷰에서 00이 넘긴 '기억 보기·지우기', 'API 비용 기록(P-002)', '깊게 배울 기술 배정(P-001)'을 다룬다.
- 차단 요인: 없음
- 재개 시 읽을 것: 없음 (이 '다음 행동'만 따른다). 인터뷰를 시작할 때 PROJECT_RULES.md §3

## 단계 현황
02 설계가 끝나면 03 이후 단계를 설계서(output/DESIGN.md)의 단계로 채운다.

| 단계 | 이름 | 상태 | 산출물 | 완료 커밋 | 메모 |
|---|---|---|---|---|---|
| 준비 | 프로젝트 준비 | 완료 | STATUS, CLAUDE, PROJECT_RULES, docs/DECISIONS, LEARNINGS, intents/_TEMPLATE | 8765bfc | |
| 00 | intent 작성 (프로젝트 전용, D-004) | 진행중 | intents/*.md | | PROJECT_RULES §3. 승인: 00 |
| 01 | 명세 분석 | 미완료 | output/requirements.md | | 입력: intents/, 가볍게 (D-025) |
| 02 | 전체 설계 | 미완료 | output/DESIGN.md | | M0~M5 전체, 상세도 등급 (D-024·D-030). 실제 데이터 폴더 이름을 정하면 .gitignore와 읽기 차단 규칙에 추가 (D-029) |

## 미해결 질문
| ID | 질문 | 막히는 것 |
|---|---|---|
| Q-002 | VRM 모델 같은 큰 파일을 git에 어떻게 둘지 (그대로, Git LFS(큰 파일을 따로 저장하는 git 확장), 레포 밖) | M3 시작 때 정함. 첫 모델 파일을 커밋하기 전 |
| Q-003 | API 업체 대시보드에서 월 사용 한도를 걸지 (예산 월 5만 원, intents/00 §5) | 첫 API 키를 만들 때 정함 |
| Q-004 | 퀴즈 문제지·정답지를 둘 위치 (레포 안 공개 폴더 또는 레포 밖) | 첫 퀴즈를 낼 때 정함 |

## 결정
결정은 `docs/DECISIONS.md`에 적는다.
