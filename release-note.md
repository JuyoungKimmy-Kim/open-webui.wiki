  ## [0.9] - 2026-03-12

  ### New Features
  - **SSO 그룹 기반 권한 관리**: SSO 로그인 시 사용자의 팀 정보를 기반으로 그룹이 자동 생성됩니다. 그룹별로 접근 권한을 분리하여 팀 단위의 체계적인 권한 관리가 가능합니다.
  - **Tool 기반 아키텍처 전환**: 기존 독립 Agent(Web Search, Confluence Search, Document Search)가 파이프라인 내부에서 동작하는 Tool로 전환되었습니다. Task Planner가 Tool을 직접 호출하는 구조로 단순화되어 안정성과
  확장성이 향상되었습니다.
  - **Jira Search Tool 추가**: JQL 기반의 Jira 이슈 검색 기능이 새로 추가되었습니다. 이슈 상세 조회, 연결된 이슈(Linked Issues) 탐색, 하위 작업(Sub-tasks) 조회, 변경 이력(Changelog) 확인을 지원하며, Epic Link 자동 감지 및
   페이지네이션을 통해 대규모 프로젝트에서도 효율적으로 이슈를 탐색할 수 있습니다.
  - **RAG 검색 성능 개선**: Contextual Retrieval을 도입하여 문맥 기반 검색 정확도를 높였으며, RRF(Reciprocal Rank Fusion), AutoCut, Lost-in-the-Middle(LitM) 기법을 적용하여 검색 결과의 품질을 개선했습니다.
  - **Confluence 검색 강화**: 검색 결과의 하위(Children) 페이지를 자동으로 탐색하여, 관련 문서를 더 폭넓게 수집할 수 있습니다.

  ### Modified
  - **Citation 표시 개선**: 검색 과정에서 참조된 전체 출처가 아닌, 실제 답변 생성에 활용된 출처만 Citation으로 표시되도록 변경하여 출처의 정확성과 신뢰성을 높였습니다.

  ### Notes
  - API Key 저장 방식이 기존 HashiCorp Vault에서 프로세스 메모리 기반 임시 저장으로 변경되었습니다. 향후 PIN 번호 인증 방식으로 전환될 예정입니다.
  - Task Planner 모드의 내부 파이프라인 구조가 리팩터링되어 Tool 연계 흐름이 개선되었습니다.
  - Document Search의 기본 RAG 모드에서 Citation이 표시되지 않던 버그가 수정되었습니다.