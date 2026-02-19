  jq 사용 (가장 간단):
  docker exec open-webui sh -c \
    "cat /app/backend/data/logs/approved_queries.jsonl | jq -r '[.timestamp, .user_name, .tool_name, .params.query] | @tsv'"
  출력 예:
  2026-02-19T08:30:00Z    홍길동    web_search    주가 전망
  2026-02-19T09:15:00Z    김철수    confluence_search    사내 보안 정책

  필터링:
  # 특정 유저만
  docker exec open-webui sh -c \
    "cat /app/backend/data/logs/approved_queries.jsonl | jq -r 'select(.user_name==\"홍길동\") | [.timestamp, .tool_name, .params.query] | @tsv'"

  # web_search만, 오늘 날짜만
  docker exec open-webui sh -c \
    "cat /app/backend/data/logs/approved_queries.jsonl | jq -r 'select(.tool_name==\"web_search\") | [.timestamp, .user_name, .params.query] | @tsv'"

  ---
  관리 방향

  데이터 규모와 어떻게 쓸지에 따라 달라집니다:

  ① 파일 그대로 (현재) — 소규모, 가끔 조회
  - 유지비용 0, 지금 바로 됨
  - 단점: 검색/집계 불편, 파일 커지면 느려짐
  - 로그 크기 관리는 주기적으로 docker exec 후 압축

  ② CSV로 내보내서 Excel/스프레드시트
  docker exec open-webui sh -c \
    "echo 'timestamp,user_name,tool_name,query' && \
     cat /app/backend/data/logs/approved_queries.jsonl | \
     jq -r '[.timestamp, .user_name, .tool_name, .params.query] | @csv'" \
    > queries_$(date +%Y%m).csv
  월별 리포트 용도로 적합

  ③ Open WebUI DB에 저장 — 중규모, 자주 조회
  - SQLite에 테이블 추가해서 저장
  - Admin 페이지나 API로 조회 가능
  - 코드 수정 필요 (DB 마이그레이션)

  ④ 외부 분석 툴 연동 — 대규모
  - Elasticsearch + Kibana (검색/시각화)
  - 단순히 S3/GCS에 업로드해서 보관

  ---
  지금 규모라면 ①→② 조합이 가장 현실적입니다. 파일로 쌓고, 월말에 CSV로 내보내서 스프레드시트로 분석하는 방식입니다. 나중에 데이터가 많아지거나 실시간 조회가 필요해지면 ③으로 마이그레이션하는 게 자연스러운
  순서입니다.

  ③번 (DB 저장) 원하시면 구현해드릴 수 있습니다.