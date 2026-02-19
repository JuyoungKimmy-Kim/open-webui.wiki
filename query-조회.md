``` 
 # 컨테이너 안으로 접속
  docker exec -it open-webui sh

  접속 후 안에서:
  # 보기 좋게 출력
  cat /app/backend/data/logs/approved_queries.jsonl | jq -r '[.timestamp, .user_name, .tool_name, .params.query] | @tsv'

  # 실시간
  tail -f /app/backend/data/logs/approved_queries.jsonl | jq .

  # 나가기
  exit

  또는 jq 없이 Python으로:
  docker exec open-webui python3 -c "
  import json
  for line in open('/app/backend/data/logs/approved_queries.jsonl'):
      e = json.loads(line)
      print(e['timestamp'], e['user_name'], e['tool_name'], e['params'].get('query',''))
  "
```