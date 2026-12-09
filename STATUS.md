# 진행 상태

## 프로필
- 프로젝트: HoloSapiens (홀로그램 AI 컴패니언)
- my-skills 버전: v0.6
- 규모: L (마일스톤 M0~M5, 여러 달)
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
- 현재 단계: 준비
- 다음 행동: 프로젝트를 ~/projects/로 옮긴다(D-022). 새 위치의 첫 세션에서는 (1) `/memory`로 전역 설정과 CLAUDE.local.md의 LOOP 불러오기가 되는지 확인하고, (2) README·라이선스(Q-001)를 정해 바로 첫 push를 한 뒤(D-026), (3) intents/00-holosapiens.md 인터뷰를 시작한다.
- 차단 요인: 없음
- 재개 시 읽을 것: 없음 (이 '다음 행동'만 따른다). 인터뷰를 시작할 때 PROJECT_RULES.md §3

## 단계 현황
02 설계가 끝나면 03 이후 단계를 설계서(output/DESIGN.md)의 단계로 채운다.

| 단계 | 이름 | 상태 | 산출물 | 완료 커밋 | 메모 |
|---|---|---|---|---|---|
| 준비 | 프로젝트 준비 | 진행중 | STATUS, CLAUDE, PROJECT_RULES, docs/DECISIONS, LEARNINGS, intents/_TEMPLATE | | |
| 00 | intent 작성 (프로젝트 전용, D-004) | 미완료 | intents/*.md | | PROJECT_RULES §3 |
| 01 | 명세 분석 | 미완료 | output/requirements.md | | 입력: intents/, 가볍게 (D-025) |
| 02 | 전체 설계 | 미완료 | output/DESIGN.md | | M1~M5 전체, 상세도 등급 (D-024) |

## 미해결 질문
| ID | 질문 | 막히는 것 |
|---|---|---|
| Q-001 | 공개 레포의 라이선스(코드, 캐릭터 모델·이미지)를 무엇으로 할까? | 첫 push 전 |

## 결정
결정은 `docs/DECISIONS.md`에 적는다.
