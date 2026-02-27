  Phase 3: 도구 실행
  - web_search("AI 뉴스") → 결과 5개 반환 (URL A, B, C, D, E)
  - rag_search("AI 정책") → 결과 3개 반환 (문서 F, G, H)
  - 총 8개 소스가 store에 저장됨

  Phase 4 시작: _extract_numbered_sources
  - store에서 결과 전부 꺼내서 번호 매김:
    - [1] URL A, [2] URL B, [3] URL C, [4] URL D, [5] URL E, [6] 문서 F, [7] 문서 G, [8] 문서 H

  Phase 4 중간: LLM 프롬프트에 주입
  - "다음 소스를 참고해서 답변해. 인용할 때 [N] 형식으로 표시해":
    - [1] URL A, [2] URL B, ... [8] 문서 H

  Phase 4 중간: LLM 답변 생성
  - LLM: "최근 AI 규제가 강화되고 있으며[1], 국내 정책도 변화 중입니다[6]."
  - 8개 중 2개만 실제로 인용함

  Phase 4 완료 후: _emit_cited_sources
  - 답변에서 [1], [6]을 파싱
  - URL A와 문서 F만 citation event로 emit → UI에 이 2개만 출처로 표시