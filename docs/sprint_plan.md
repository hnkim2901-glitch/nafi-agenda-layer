# 5일 스프린트 계획

## Day 1 - 데이터 수집·스키마
- [ ] 뉴스클리핑 최근 2~4주 확보
- [ ] NAFI 발간물 목록 CSV화
- [ ] 포럼 이력 CSV화
- [ ] 연구자 분야 매핑
- [ ] data/input/SCHEMA.md, data/reference/internal/SCHEMA.md

## Day 2 - 파이프라인 skeleton
- [ ] app.py Flask skeleton
- [ ] pipeline/llm.py Claude API 래퍼 (비용 가드)
- [ ] pipeline/parser.py 뉴스클리핑 파서
- [ ] SQLite 스키마
- [ ] 프롬프트 v1_baseline

## Day 3 - 의제화 레이어
- [ ] pipeline/scorer.py NAFI 관련성
- [ ] pipeline/agenda.py 의제 후보
- [ ] pipeline/action.py 후속 액션
- [ ] Markdown + Excel 출력

## Day 4 - 검증·튜닝
- [ ] 과거 2~4주 비교 검증
- [ ] 프롬프트 v2
- [ ] 평가표 5개 지표
- [ ] docs/failure_cases.md

## Day 5 - 패키징·보고
- [ ] 5일치 샘플 결과
- [ ] docs/executive_summary.md (국장 보고 1쪽)
- [ ] 구현 가능성 판단표
- [ ] docs/poc_retrospective.md
