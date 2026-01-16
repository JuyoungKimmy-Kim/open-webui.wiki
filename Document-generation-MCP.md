# 문서 자동화 워크플로우

## 개요
기존 Word/PPT 템플릿 → 데이터 입력 → 초안 생성 → 양식화 → Export

---

## 현재 상태

### ✅ 이미 구현됨 (Open WebUI)

| 항목 | 위치 | 설명 |
|------|------|------|
| MCP 클라이언트 | `backend/open_webui/utils/mcp/client.py` | MCP 서버 연결/호출 가능 |
| Tool 서버 설정 | `backend/open_webui/routers/configs.py` | UI에서 MCP 서버 등록 |
| PDF 내보내기 | `backend/open_webui/utils/pdf_generator.py` | 채팅→PDF 변환 |
| python-pptx | `requirements.txt` | PPT 조작 라이브러리 (설치됨, 미사용) |
| python-docx | - | Word 조작 라이브러리 (추가 설치 필요) |
| Tools 시스템 | `backend/open_webui/routers/tools.py` | 커스텀 도구 등록/실행 |

### ❌ 새로 구현 필요

| 항목 | 작업 | 난이도 |
|------|------|--------|
| **MCP 서버** | 문서 생성용 MCP 서버 개발 | ⭐⭐⭐ |
| 템플릿 파서 | .docx/.pptx에서 placeholder 추출 | ⭐⭐ |
| 데이터 삽입 | placeholder → 실제 데이터 치환 | ⭐⭐ |
| 레이아웃 포맷터 | PPT 줄맞춤, 폰트 통일 등 | ⭐⭐⭐ |
| Export 핸들러 | 최종 파일 저장/다운로드 | ⭐ |

---

## 워크플로우

```
1. 템플릿 로드
   └─ 기존 .docx/.pptx 파일에서 placeholder 추출
      예: {{제목}}, {{날짜}}, {{내용}}

2. 데이터 입력 (채팅)
   └─ "월간보고서 작성해줘. 제목은 1월 실적..."

3. 초안 생성
   └─ LLM이 입력 데이터를 placeholder에 매핑
   └─ 템플릿에 데이터 삽입

4. 양식화 (반복 가능)
   ├─ 워딩 검토: 어색한 표현 수정
   ├─ 오타 검토: 맞춤법/띄어쓰기
   ├─ PPT 줄맞춤: 텍스트 박스 정렬
   └─ 폰트/스타일 통일

5. Export
   └─ PDF / Word / PPT 저장
```

---

## MCP 서버 Tools

| Tool | 기능 |
|------|------|
| `list_templates` | 템플릿 목록 |
| `get_placeholders` | placeholder 조회 |
| `fill_template` | 데이터 삽입 |
| `review_wording` | 워딩/오타 검토 |
| `format_layout` | 레이아웃 정리 |
| `export` | 최종 파일 생성 |

---

## 구현 기술

- **python-docx**: Word 문서 조작
- **python-pptx**: PowerPoint 조작
- **MCP SDK**: Open WebUI 연동
- **템플릿 경로**: 별도 지정 (환경변수)

---

## Open WebUI 연동

1. MCP 서버 실행
2. Open WebUI 설정 → Tool Servers → MCP 서버 추가
3. 채팅에서 Tool 사용 가능
