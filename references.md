# 참고자료 — 온톨로지 기반 AI 에이전트 개발

## 핵심 논문

1. **ReAct: Synergizing Reasoning and Acting in Language Models** (Yao et al., 2022)
   - https://arxiv.org/abs/2210.03629
   - LLM이 추론(reasoning)과 행동(acting)을 번갈아 수행하는 패턴. 에이전트 도구 호출의 이론적 기초.

2. **Toolformer: Language Models Can Teach Themselves to Use Tools** (Schick et al., 2023)
   - https://arxiv.org/abs/2302.04761
   - LLM이 외부 API를 자기지도학습으로 사용법을 익히는 방법. Tool Use 패러다임의 원류.

3. **Enhancing LLMs with Knowledge Graphs for Fact-aware Language Modeling** (Yang et al., 2023)
   - https://arxiv.org/abs/2306.11489
   - 지식 그래프와 LLM 결합. 온톨로지 기반 사실 추론 강화.

4. **The Rise and Potential of Large Language Model Based Agents: A Survey** (Xi et al., 2023)
   - https://arxiv.org/abs/2309.07864
   - LLM 기반 에이전트 종합 서베이. HITL, 멀티에이전트, 도구 사용 전반 커버.

5. **AriGraph: Learning Knowledge Graph World Models with Episodic Memory for LLM Agents** (2024)
   - https://arxiv.org/abs/2407.04363
   - 에이전트가 그래프 기반 메모리를 구축하며 환경을 탐색하는 방법.

6. **AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation** (Wu et al., 2023)
   - https://arxiv.org/abs/2308.08155
   - 멀티에이전트 대화 프레임워크. 협력/역할 분담 패턴.

7. **Visibility into AI Agents** (Chan et al., 2024)
   - https://arxiv.org/abs/2401.13138
   - AI 에이전트의 투명성과 감사(audit) 체계. HITL 관점.

## 공식 문서

8. **Claude Tool Use (Anthropic)**
   - https://docs.anthropic.com/en/docs/build-with-claude/tool-use
   - Claude API에서 도구 정의, 호출, 결과 처리하는 공식 가이드.

9. **Hono — Web Framework**
   - https://hono.dev
   - Web Standards 기반 초경량 백엔드 프레임워크. Cloudflare/Node.js/Bun 등 런타임 지원.

10. **Neon — Serverless Postgres**
    - https://neon.tech/docs (→ https://neon.com/docs/introduction)
    - 서버리스 PostgreSQL. 브랜칭, 오토스케일링, 즉시 복원 지원.

## 학습 로드맵

### 입문 (1주)
- Hono 공식 시작 가이드 → Node.js 환경 REST API 만들기
- Neon 가입 → PostgreSQL 테이블 설계 실습
- Claude Tool Use 튜토리얼 따라하기

### 중급 (2~3주)
- ReAct 논문 읽기 → 추론-행동 인터리빙 직접 구현
- 온톨로지 4요소(객체 타입/링크/액션/감사 로그) 스키마 설계
- HITL 승인 흐름 구현

### 심화 (4주+)
- 멀티 에이전트 협력 시스템 구축
- 도메인 전이 (제조업 → 보험/금융) 실습
- Knowledge Graph + LLM 통합 아키텍처

---
*모든 링크는 2026-04-21 기준 web_fetch로 유효성 확인됨.*
