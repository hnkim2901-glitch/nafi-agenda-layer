# CLAUDE.md

Claude Code가 이 프로젝트에서 자동 참조하는 컨텍스트.

## 프로젝트 정체성
- 이름: NAFI AI 의제화 레이어 PoC
- 작성자: 김하나 (국회미래연구원 사무국)
- 기간: 5영업일 스프린트
- 목적: 제안서의 AI 모닝 페이퍼를 의제화 레이어로 재설계

## 핵심 설계 원칙
1. 뉴스 요약이 아니라 의제화 (기존 9시 클리핑과 중복 회피)
2. AI는 초안, 사람은 검수
3. 증거 기반 의사결정 (docs/decisions.md)
4. 작게 시작하고 확장 가능하게

## 기술 스택
- Python 3.11+, Flask, SQLite
- Claude API (Sonnet 4.6 기본, Opus 4.7 검증)
- pandas, openpyxl, trafilatura

## 폴더 구조
- pipeline/ : parser, scorer, agenda, action, llm
- prompts/ : v1_baseline, v2_tuned
- data/ : input (gitignore), output (gitignore), reference
- docs/ : architecture, decisions, data_governance, sprint_plan, retrospectives

## 코딩 컨벤션
- 모든 모듈에 docstring 필수
- LLM 호출은 pipeline/llm.py 경유
- 일일 비용 상한 (MAX_DAILY_COST_KRW)
- 출력물에 프롬프트 버전·모델·타임스탬프 기록

## 데이터 거버넌스
- Git 금지: 뉴스 원문, 미공개 발간물, 내부 정보, API 키
- Git 허용: 코드, 프롬프트, 스키마, 공개 메타데이터

## 작업 방식
- 시작 전 docs/decisions.md에 "왜"를 기록
- 중요 시도 후 docs/day{N}_retrospective.md에 회고
- 커밋: "Day N: 무엇"
- 민감 데이터 커밋 여부 확인

## 김하나 맥락
- Flask+RAG 기반 보도자료 파이프라인 v4.1 운영 중
- AX 빌더이지만 자기 신뢰가 낮은 편
- 구조화된 근거와 구체적 다음 단계 선호
- 포트폴리오 자산화 지향

## Claude의 역할
- 일반론·칭찬 자제
- 대안 제시 + 근거
- 정확성 타협 금지
- 실제 구현 가능한 수준까지 내려오기
