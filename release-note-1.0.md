```
● ADDED

  - Skills: 시스템 프롬프트·모델·도구를 하나로 묶은 챗 템플릿. 생성/편집/복제/삭제/내보내기/가져오기, 팀·그룹 접근 제어, AI 추천 프롬프트, 크로스탭 실시간 동기화 지원
  - 개인별 스킬 즐겨찾기 및 드래그 앤 드롭 정렬
  - Panels: 스킬을 자동 실행하는 스케줄 대시보드. 요일/시간/타임존 기반 스케줄링, 실행 상태 표시(idle/running/success/error), 관리자 차단 시간대 설정, 템플릿 제공
  - MCP(Model Context Protocol) 서버 연결로 외부 도구 자동 탐색·등록. OAuth 2.1 및 Bearer Token 인증 지원
  - OpenAPI 스펙 기반 외부 REST API 도구 서버 연동
  - Python 기반 사용자 정의 도구 작성·등록 (Valves/UserValves/Credentials 관리)
  - Email 분석 도구: POP3/POP3S 메일함 연동. 목록 조회·본문 상세·키워드 검색, HTML→텍스트 변환, SSL, 사용자별 자격 증명 관리
  - Auto Approval(HITL): 도구 실행 전 사용자 승인 요청. 승인/수정/거부 응답, Plan 단위 승인, WebSocket 실시간 처리, 5분 타임아웃, 서버별·전역 설정 가능

  FIXED

  - 스킬/파이프라인 ID 사용 시 후속 질문 생성에서 발생하던 "Model not found" 404 오류 수정. TASK_MODEL_EXTERNAL → TASK_MODEL 폴백 적용
  - Citation 파일 ID 처리 시 비파일 식별자(_anon_17, email:// 등)를 잘못 인식하던 문제 수정

  CHANGED

  - 도구 실행 파이프라인에 승인 프로세스 단계 추가
  - 도구 서버 설정에 requires_approval 플래그 및 MCP 타입·OAuth 인증 옵션 추가

  NOTE

  - 스킬 즐겨찾기는 localStorage 기반 (브라우저별 저장, 서버 동기화 없음)
  - Auto Approval 기본 타임아웃: 300초
  - Panels 기본 타임존: Asia/Seoul
  - Email 도구 기본 검색 기간: fetch 7일 / search 30일
```

```
  Release Notes v1.0

  New Features

  Skills & Panels

  - Skills: 사전 구성된 챗 페르소나/템플릿 기능 추가. 시스템 프롬프트, 모델, 도구를 하나의 스킬로 묶어 빠르게 적용 가능
    - 스킬 생성/편집/복제/삭제/내보내기/가져오기 지원
    - 팀/그룹 기반 접근 제어 (Public / Private / Team)
    - AI 기반 추천 프롬프트 생성 (getSkillSuggestPrompts)
    - 크로스탭 실시간 동기화 (BroadcastChannel API)
  - 개인별 즐겨찾기: 스킬을 즐겨찾기에 추가하여 "My Skills" 섹션에서 빠르게 접근 가능. 드래그 앤 드롭으로 순서 변경 지원
  - Panels: 스킬을 스케줄링하여 자동 실행하는 대시보드 패널 기능 추가
    - 요일/시간 기반 스케줄링 (타임존 지원)
    - 실행 상태 표시 (idle / running / success / error)
    - 관리자 차단 시간대 설정 가능
    - 패널 템플릿 제공으로 빠른 설정

  Tool 확장: MCP 지원 및 사용자 정의 도구

  - MCP (Model Context Protocol) 지원: MCP 서버에 연결하여 외부 도구를 사용할 수 있는 기능 추가
    - MCP 도구 자동 탐색 및 등록
    - OAuth 2.1 / Bearer Token 인증 지원
  - OpenAPI Tool Server 연동: OpenAPI 스펙 기반 외부 REST API를 도구로 등록 가능
  - 사용자 정의 도구: Python 기반 커스텀 도구 작성 및 등록 지원
    - Valves (관리자 설정) / UserValves (사용자별 설정) 지원
    - 자격 증명(Credentials) 관리 기능

  Email 분석 도구

  - POP3/POP3S 메일함 연동을 통한 이메일 분석 도구 추가
    - fetch_emails: 최근 이메일 목록 조회 (우선순위, 미리보기 포함)
    - get_email_detail: 이메일 본문 및 첨부파일 상세 조회
    - search_emails: 키워드/발신자 기반 이메일 검색
    - HTML → 텍스트 자동 변환, SSL 지원, 사용자별 자격 증명 관리

  Auto Approval (HITL)

  - 도구 실행 전 사용자 승인을 요청하는 Human-in-the-Loop 기능 추가
    - 승인(Approve) / 수정 요청(Modify) / 거부(Reject) 3가지 응답 지원
    - Plan 단위 승인 기능 (다단계 실행 계획 사전 확인)
    - WebSocket 기반 실시간 승인 요청/응답
    - 5분 타임아웃 자동 처리
    - 도구 서버별 / 전역 승인 설정 가능

  Bug Fixes

  Model not found 문제 해결

  - 스킬/파이프라인 ID를 모델로 사용 중인 채팅에서 후속 질문(follow-up) 생성 시 발생하던 "Model not found" 404 오류 수정
  - 모델이 레지스트리에 없을 경우 TASK_MODEL_EXTERNAL → TASK_MODEL 순서로 폴백하도록 개선
```