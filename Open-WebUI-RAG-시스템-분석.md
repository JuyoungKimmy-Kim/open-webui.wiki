## Document Loader

`backend/open_webui/retrieval/loaders/main.py`

| 엔진 | 설명 |
| --- | --- | 
| 기본 (빈 값) |PyPDFLoader, CSVLoader, Docx2txtLoader 등 내장 로더 |           
| tika | Apache Tika 서버 (고급 문서 처리) |
| docling | 마크다운 변환 지원 |
| mistral_ocr | OCR 처리 |
| mineru | PDF 레이아웃 보존 |
                                                                                                                                                  
지원 포맷: PDF, DOCX, XLSX, PPTX, CSV, HTML, MD, EPUB, XML, 소스코드 등                                                                                                                                 
                                                                                                                                                                                                          
  ---                                                                                                                                                                                                     
## Text Splitter

`backend/open_webui/routers/retrieval.py:1423-1478`                                                                                                                                           

```                                                                                                                                                                                                          
  기본값:
  CHUNK_SIZE = 1000           # 청크 크기 (문자)
  CHUNK_OVERLAP = 100         # 청크 겹침
  TEXT_SPLITTER = ""          # "" = character, "token" = 토큰 기반
  ENABLE_MARKDOWN_HEADER_TEXT_SPLITTER = true  # 헤더 기반 분할
```                                                                                                                                                                                                          
  분할 흐름:                                                                                                                                                                                              
  1. Markdown Header Split (선택) → 헤더(#, ##, ...)로 구조 유지                                                                                                                                          
  2. Recursive Character/Token Split → 최종 청킹                                                                                                                                                          
                                                                                                                                                                                                          
  ---                                                                                                                                                                                                     
## Embedding

`backend/open_webui/config.py:2796-2843, retrieval/utils.py:789-919`

```                                                                                                                                                                                                          
  기본값:                                                                                                                                                                                                 
  RAG_EMBEDDING_ENGINE = ""                    # 로컬 Sentence Transformers                                                                                                                               
  RAG_EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"                                                                                                                                          
  RAG_EMBEDDING_BATCH_SIZE = 1                                                                                                                                                                            
```                                                                                                                                                                                                          
  지원 엔진:
| 엔진 | 설정값|
|--- | --- |
|로컬 (Sentence Transformers) | "" |
| OpenAI | "openai" |
| Azure OpenAI | "azure_openai" |
| Ollama | "ollama" |                                                                                                                                                    
  ---                                                                                                                                                                                                     
## Vector DB

`backend/open_webui/retrieval/vector/dbs/`

```                                                                                                                                                                                                    
  기본값: VECTOR_DB = "chroma"                                                                                                                                                                            
                                                                                                                                                                                                          
  지원 DB (9종):                                                                                                                                                                                          
  - Chroma (기본) - 로컬, 경량                                                                                                                                                                            
  - Qdrant - 고성능, 멀티테넌시 지원                                                                                                                                                                      
  - Milvus - 대규모 확장                                                                                                                                                                                  
  - PgVector - PostgreSQL 기반                                                                                                                                                                            
  - Elasticsearch/OpenSearch - 하이브리드 검색                                                                                                                                                            
  - Pinecone, Weaviate, Oracle 23ai, S3Vector                                                                                                                                                             
```                                                                                                                                                                                                    
  ---                                                                                                                                                                                                     

## Retrieval 설정                                                                                                                                                                                       
```                                                                                                                                                                                                          
  RAG_TOP_K = 3                    # 검색 결과 수                                                                                                                                                         
  RAG_TOP_K_RERANKER = 3           # 리랭킹 후 결과 수                                                                                                                                                    
  RAG_RELEVANCE_THRESHOLD = 0.0    # 유사도 임계값 (0=비활성)                                                                                                                                             
                                                                                                                                                                                                          
  # Hybrid Search                                                                                                                                                                                         
  ENABLE_RAG_HYBRID_SEARCH = false                                                                                                                                                                        
  RAG_HYBRID_BM25_WEIGHT = 0.5     # BM25 가중치                                                                                                                                                          
                                                                                                                                                                                                          
  # Reranking                                                                                                                                                                                             
  RAG_RERANKING_ENGINE = ""                                                                                                                                                                               
  RAG_RERANKING_MODEL = ""         # 예: "cross-encoder/ms-marco-MiniLM-L-6-v2"                                                                                                                           
```                                                                                                                                                                                                     
  ---                                                                                                                                                                                                     

## 커스터마이징 가능 여부  
                                                                                                                                                                             
│ 항목  │ 방법 | 
| --- | ---|       
| Document Loader | 환경변수 CONTENT_EXTRACTION_ENGINE |
| Chunk Size/Overlap | 환경변수 또는 Admin UI |
| Embedding Model | 환경변수 또는 API /api/v1/retrieval/embedding/update |
|  Vector DB | 환경변수 VECTOR_DB |
| Top-K, Threshold | 환경변수 또는 Admin UI |
| Reranker | 환경변수 RAG_RERANKING_MODEL |
| Hybrid Search | 환경변수 ENABLE_RAG_HYBRID_SEARCH |
                                                                                                       
  ---                                                                                                                                                                                                     

## Open WebUI RAG vs 별도 시스템                                                                                                                                                           
                                                                                                                                                                                                          
  Open WebUI RAG 장점:                                                                                                                                                                                    
  - 환경변수로 대부분 설정 변경 가능                                                                                                                                                                      
  - 9종 벡터 DB, 다양한 임베딩 엔진 지원                                                                                                                                                                  
  - Admin UI에서 런타임 설정 변경                                                                                                                                                                         
  - 하이브리드 검색, 리랭킹 내장                                                                                                                                                                          
                                                                                                                                                                                                          
  별도 시스템이 필요한 경우:                                                                                                                                                                              
  - 커스텀 로더 (HWPX 등 특수 포맷)                                                                                                                                                                       
  - 복잡한 전처리 파이프라인 (테이블 추출, 이미지 분석 등)                                                                                                                                                
  - 멀티모달 RAG                                                                                                                                                                                          
  - 특수한 청킹 로직 (의미 기반 분할 등)                                                                                                                                                                  
                                                         