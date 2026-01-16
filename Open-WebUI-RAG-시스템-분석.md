# Open WebUI RAG 시스템 분석

## TL;DR

### 전체 워크플로우

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         📄 문서 업로드 (Indexing)                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [문서]                                                                    │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│   │   Loader    │───▶│  Splitter   │───▶│  Embedding  │───▶│  Vector DB  │ │
│   │  (8개 엔진)  │    │ (2개 종류)  │    │  (4개 엔진)  │    │  (11개 DB)  │ │
│   └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│         │                  │                  │                  │         │
│   PDF, DOCX 등        Chunk 분할         벡터 변환           저장          │
│   텍스트 추출         1000자 단위        384~3072차원                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                         🔍 질의 응답 (Retrieval)                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [질문]                                                                    │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│   │  Embedding  │───▶│Vector Search│───▶│  Reranking  │───▶│     LLM     │ │
│   │  (쿼리 변환) │    │ + Hybrid    │    │  (선택적)   │    │  (응답 생성) │ │
│   └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│         │                  │                  │                  │         │
│   질문을 벡터로       Top-K 검색         Cross-encoder      컨텍스트 +     │
│                    (BM25 + Vector)       재정렬             질문 → 답변    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 구성요소 요약

| 구성요소 | 기본값 | 선택지 | 커스텀 확장 |
|---------|--------|-------|------------|
| **Loader** | 내장 로더 (PyPDF 등) | 8개 엔진 | ✅ `external` |
| **Splitter** | RecursiveCharacter (1000자) | 2개 | ❌ |
| **Embedding** | all-MiniLM-L6-v2 (로컬) | 4개 엔진 | ❌ |
| **Vector DB** | Chroma (로컬) | 11개 DB | ❌ |
| **Retrieval** | Vector Search (Top-3) | 하이브리드/리랭킹 | ❌ |

### 핵심 코드 위치

```
backend/open_webui/
├── retrieval/
│   ├── loaders/main.py      # Loader (문서 로딩)
│   ├── utils.py             # Embedding, Search, Reranking
│   └── vector/
│       ├── factory.py       # Vector DB 선택
│       └── dbs/             # 11개 Vector DB 구현
├── routers/retrieval.py     # Splitter, API 엔드포인트
└── config.py                # 환경변수 설정
```

### 주요 환경변수

```bash
# Loader
CONTENT_EXTRACTION_ENGINE=""          # tika, docling, mineru, mistral_ocr...

# Splitter
CHUNK_SIZE=1000
CHUNK_OVERLAP=100

# Embedding
RAG_EMBEDDING_ENGINE=""               # "", openai, azure_openai, ollama
RAG_EMBEDDING_MODEL="sentence-transformers/all-MiniLM-L6-v2"

# Vector DB
VECTOR_DB="chroma"                    # qdrant, milvus, pgvector...

# Retrieval
RAG_TOP_K=3
ENABLE_RAG_HYBRID_SEARCH=false
RAG_RERANKING_MODEL=""
```

---

## Document Loader

`backend/open_webui/retrieval/loaders/main.py`

### 엔진 선택 방식

`CONTENT_EXTRACTION_ENGINE` 환경변수로 **하나를 선택**해서 사용 (if-elif-else 구조)

```bash
CONTENT_EXTRACTION_ENGINE=""           # 기본 (내장 로더)
CONTENT_EXTRACTION_ENGINE="tika"       # Tika 서버 사용
CONTENT_EXTRACTION_ENGINE="docling"    # Docling 서버 사용
CONTENT_EXTRACTION_ENGINE="mineru"     # MinerU 사용 (PDF만)
CONTENT_EXTRACTION_ENGINE="mistral_ocr" # Mistral OCR 사용 (PDF만)
```

### 엔진별 설명

| 엔진 | 설명 | 추가 설정 |
| --- | --- | --- |
| 기본 (빈 값) | PyPDFLoader, CSVLoader, Docx2txtLoader 등 내장 로더 | - |
| `tika` | Apache Tika 서버 (고급 문서 처리) | `TIKA_SERVER_URL` |
| `docling` | 마크다운 변환 지원 | `DOCLING_SERVER_URL` |
| `mistral_ocr` | OCR 처리 (PDF만) | `MISTRAL_OCR_API_KEY` |
| `mineru` | PDF 레이아웃 보존 (PDF만) | `MINERU_API_URL` |
| `datalab_marker` | OCR/마크다운 변환 | `DATALAB_MARKER_API_KEY` |
| `document_intelligence` | Azure AI Document Intelligence | `DOCUMENT_INTELLIGENCE_ENDPOINT` |
| `external` | 외부 로더 서버 | `EXTERNAL_DOCUMENT_LOADER_URL` |

### 엔진별 지원 포맷

| 엔진 | PDF | DOCX | 기타 문서 | 소스코드 |
|------|-----|------|----------|---------|
| `""` (기본) | PyPDFLoader | Docx2txtLoader | 내장 로더 | TextLoader |
| `tika` | TikaLoader | TikaLoader | TikaLoader | TextLoader |
| `docling` | DoclingLoader | DoclingLoader | DoclingLoader | TextLoader |
| `mineru` | MinerULoader | → 기본 로더 | → 기본 로더 | → 기본 로더 |
| `mistral_ocr` | MistralLoader | → 기본 로더 | → 기본 로더 | → 기본 로더 |

### Fallback 동작

`mineru`, `mistral_ocr`처럼 **특정 포맷만 지원하는 엔진**은 조건에 맞지 않으면 **else 블록(기본 로더)으로 fallback**

```python
# 예: mineru 엔진 설정 + DOCX 업로드
elif self.engine == "mineru" and file_ext in ["pdf"]:  # PDF만 해당
    loader = MinerULoader(...)
# ↓ 조건 불충족 시 else로 이동
else:
    if file_ext == "docx":
        loader = Docx2txtLoader(...)  # 기본 로더 사용
```

### 기본 로더 (else 블록)

| 확장자 | 로더 |
|--------|------|
| pdf | PyPDFLoader |
| csv | CSVLoader |
| docx | Docx2txtLoader |
| xls, xlsx | UnstructuredExcelLoader |
| ppt, pptx | UnstructuredPowerPointLoader |
| htm, html | BSHTMLLoader |
| md | TextLoader |
| epub | UnstructuredEPubLoader |
| xml | UnstructuredXMLLoader |
| rst | UnstructuredRSTLoader |
| odt | UnstructuredODTLoader |
| msg | OutlookMessageLoader |
| 소스코드 (.py, .js 등) | TextLoader |                                                                                                                                 
                                                                                                                                                                                                          
---

## Text Splitter

`backend/open_webui/routers/retrieval.py:1314-1478`

### 환경변수 설정

| 환경변수 | 기본값 | 설명 |
|---------|--------|------|
| `RAG_TEXT_SPLITTER` | `""` | `""` 또는 `"character"` = 문자 기반, `"token"` = 토큰 기반 |
| `CHUNK_SIZE` | `1000` | 청크 최대 크기 (문자 또는 토큰) |
| `CHUNK_OVERLAP` | `100` | 청크 간 겹침 크기 |
| `CHUNK_MIN_SIZE_TARGET` | `0` | 최소 청크 크기 (0=비활성화, >0이면 작은 청크 병합) |
| `ENABLE_MARKDOWN_HEADER_TEXT_SPLITTER` | `true` | 마크다운 헤더 기반 분할 활성화 |
| `TIKTOKEN_ENCODING_NAME` | `"cl100k_base"` | 토큰 기반 분할 시 사용할 인코딩 |

### 분할 흐름

```
문서 입력
    ↓
[1] Markdown Header Split (ENABLE_MARKDOWN_HEADER_TEXT_SPLITTER=true 시)
    - #, ##, ###, ####, #####, ###### 헤더로 분할
    - strip_headers=False → 헤더를 컨텐츠에 유지
    ↓
[2] Merge to Target Size (CHUNK_MIN_SIZE_TARGET > 0 시)
    - 작은 청크들을 병합하여 최소 크기 확보
    - 같은 source/file 경계 내에서만 병합
    ↓
[3] Final Split (TEXT_SPLITTER 설정에 따라)
    ├─ "" 또는 "character" → RecursiveCharacterTextSplitter
    └─ "token" → TokenTextSplitter (tiktoken 사용)
    ↓
최종 청크 리스트
```

### 분할기 종류

#### 1. Markdown Header Splitter (선택적 1단계)

```python
MarkdownHeaderTextSplitter(
    headers_to_split_on=[
        ("#", "Header 1"),
        ("##", "Header 2"),
        ("###", "Header 3"),
        ("####", "Header 4"),
        ("#####", "Header 5"),
        ("######", "Header 6"),
    ],
    strip_headers=False,  # 헤더를 컨텐츠에 유지
)
```

#### 2. Recursive Character Splitter (기본)

```python
RecursiveCharacterTextSplitter(
    chunk_size=CHUNK_SIZE,        # 기본 1000
    chunk_overlap=CHUNK_OVERLAP,  # 기본 100
    add_start_index=True,
)
```

- 문자 단위로 분할
- 재귀적으로 구분자(`\n\n`, `\n`, ` `, ``)를 시도하여 의미 단위 유지

#### 3. Token Text Splitter (선택)

```python
TokenTextSplitter(
    encoding_name=TIKTOKEN_ENCODING_NAME,  # 기본 "cl100k_base"
    chunk_size=CHUNK_SIZE,
    chunk_overlap=CHUNK_OVERLAP,
    add_start_index=True,
)
```

- 토큰 단위로 분할 (LLM 토큰 제한에 맞출 때 유용)
- tiktoken 라이브러리 사용

### Merge 함수 (작은 청크 병합)

`merge_docs_to_target_size()` - `CHUNK_MIN_SIZE_TARGET > 0`일 때 동작

```python
# 동작 방식:
# 1. 청크가 min_chunk_size_target보다 작으면 다음 청크와 병합 시도
# 2. 병합 후에도 max_chunk_size(CHUNK_SIZE)를 초과하지 않아야 함
# 3. 같은 source(파일) 경계 내에서만 병합 (다른 파일 청크는 병합 안 함)
```

### 메타데이터 추가

분할 후 각 청크에 다음 메타데이터가 추가됨:

```python
{
    **doc.metadata,           # 원본 문서 메타데이터
    **metadata,               # 추가 메타데이터 (hash, file_id 등)
    "embedding_config": {
        "engine": RAG_EMBEDDING_ENGINE,
        "model": RAG_EMBEDDING_MODEL,
    },
}
```

### 설정 예시

```bash
# 기본 설정 (문자 기반, 마크다운 헤더 분할)
CHUNK_SIZE=1000
CHUNK_OVERLAP=100
ENABLE_MARKDOWN_HEADER_TEXT_SPLITTER=true

# 토큰 기반 분할 (LLM 토큰 제한 맞추기)
RAG_TEXT_SPLITTER=token
CHUNK_SIZE=512
CHUNK_OVERLAP=50
TIKTOKEN_ENCODING_NAME=cl100k_base

# 작은 청크 병합 활성화
CHUNK_MIN_SIZE_TARGET=200  # 200자 미만 청크는 병합 시도
```

---

## Embedding

`backend/open_webui/config.py:2796-2843`, `backend/open_webui/retrieval/utils.py:789-919`

### 엔진 선택 방식

`RAG_EMBEDDING_ENGINE` 환경변수로 **하나를 선택** (Splitter와 유사하게 고정 옵션)

```python
# get_embedding_function() - retrieval/utils.py:789
if embedding_engine == "":
    # Sentence Transformers (로컬)
elif embedding_engine in ["ollama", "openai", "azure_openai"]:
    # 외부 API
else:
    raise ValueError(f"Unknown embedding engine: {embedding_engine}")
```

### 지원 엔진

| 엔진 | 설정값 | 설명 |
|------|--------|------|
| Sentence Transformers | `""` (기본) | 로컬 실행, HuggingFace 모델 |
| OpenAI | `"openai"` | OpenAI Embeddings API |
| Azure OpenAI | `"azure_openai"` | Azure OpenAI Service |
| Ollama | `"ollama"` | Ollama 서버 임베딩 |

### 공통 환경변수

| 환경변수 | 기본값 | 설명 |
|---------|--------|------|
| `RAG_EMBEDDING_ENGINE` | `""` | 엔진 선택 |
| `RAG_EMBEDDING_MODEL` | `"sentence-transformers/all-MiniLM-L6-v2"` | 모델명 |
| `RAG_EMBEDDING_BATCH_SIZE` | `1` | 배치 크기 |
| `ENABLE_ASYNC_EMBEDDING` | `true` | 비동기 임베딩 활성화 |
| `RAG_EMBEDDING_MODEL_AUTO_UPDATE` | `true` | HuggingFace 모델 자동 업데이트 |
| `RAG_EMBEDDING_MODEL_TRUST_REMOTE_CODE` | `true` | 원격 코드 신뢰 |

### Prefix 설정 (선택적)

| 환경변수 | 기본값 | 설명 |
|---------|--------|------|
| `RAG_EMBEDDING_QUERY_PREFIX` | `None` | 쿼리 임베딩 시 프리픽스 추가 |
| `RAG_EMBEDDING_CONTENT_PREFIX` | `None` | 컨텐츠 임베딩 시 프리픽스 추가 |
| `RAG_EMBEDDING_PREFIX_FIELD_NAME` | `None` | API에서 사용할 프리픽스 필드명 |

일부 임베딩 모델은 쿼리와 문서에 다른 프리픽스를 요구함 (예: `"query: "`, `"passage: "`)

### 엔진별 설정

#### 1. Sentence Transformers (기본, 로컬)

```bash
RAG_EMBEDDING_ENGINE=""
RAG_EMBEDDING_MODEL="sentence-transformers/all-MiniLM-L6-v2"

# 추가 설정
SENTENCE_TRANSFORMERS_BACKEND="torch"  # "torch" 또는 "onnx"
SENTENCE_TRANSFORMERS_MODEL_KWARGS='{}'  # JSON 형식 추가 파라미터
```

**추천 모델**:
| 모델 | 차원 | 특징 |
|------|-----|------|
| `all-MiniLM-L6-v2` | 384 | 빠름, 경량 (기본값) |
| `all-mpnet-base-v2` | 768 | 높은 품질, 느림 |
| `multilingual-e5-large` | 1024 | 다국어 지원 |
| `paraphrase-multilingual-MiniLM-L12-v2` | 384 | 다국어, 경량 |

#### 2. OpenAI

```bash
RAG_EMBEDDING_ENGINE="openai"
RAG_EMBEDDING_MODEL="text-embedding-3-small"
RAG_OPENAI_API_BASE_URL="https://api.openai.com/v1"
RAG_OPENAI_API_KEY="sk-..."
RAG_EMBEDDING_BATCH_SIZE=100  # OpenAI는 큰 배치 가능
```

**추천 모델**:
| 모델 | 차원 | 특징 |
|------|-----|------|
| `text-embedding-3-small` | 1536 | 빠름, 저렴 |
| `text-embedding-3-large` | 3072 | 높은 품질 |
| `text-embedding-ada-002` | 1536 | 레거시 |

#### 3. Azure OpenAI

```bash
RAG_EMBEDDING_ENGINE="azure_openai"
RAG_EMBEDDING_MODEL="text-embedding-3-small"  # 배포명
RAG_AZURE_OPENAI_BASE_URL="https://{resource}.openai.azure.com"
RAG_AZURE_OPENAI_API_KEY="..."
RAG_AZURE_OPENAI_API_VERSION="2024-02-15-preview"
```

#### 4. Ollama

```bash
RAG_EMBEDDING_ENGINE="ollama"
RAG_EMBEDDING_MODEL="nomic-embed-text"
RAG_OLLAMA_BASE_URL="http://localhost:11434"
RAG_OLLAMA_API_KEY=""  # 선택적
```

**추천 모델**:
| 모델 | 차원 | 특징 |
|------|-----|------|
| `nomic-embed-text` | 768 | 범용 |
| `mxbai-embed-large` | 1024 | 고품질 |
| `all-minilm` | 384 | 경량 |

### 동작 흐름

```
텍스트 입력 (청크 리스트)
    ↓
[1] Prefix 추가 (RAG_EMBEDDING_CONTENT_PREFIX 설정 시)
    - 각 텍스트 앞에 prefix 추가
    ↓
[2] 배치 분할 (RAG_EMBEDDING_BATCH_SIZE)
    - 큰 리스트를 배치로 나눔
    ↓
[3] 임베딩 생성 (엔진별)
    ├─ "" → SentenceTransformer.encode()
    ├─ "openai" → OpenAI Embeddings API
    ├─ "azure_openai" → Azure OpenAI API
    └─ "ollama" → Ollama /api/embeddings
    ↓
[4] 비동기 처리 (ENABLE_ASYNC_EMBEDDING=true 시)
    - 배치들을 병렬로 처리
    ↓
임베딩 벡터 리스트 반환
```

---

## Vector DB

`backend/open_webui/retrieval/vector/factory.py`, `backend/open_webui/retrieval/vector/dbs/`

### 선택 방식

`VECTOR_DB` 환경변수로 **하나를 선택** (기본값: `chroma`)

```python
# factory.py - match-case로 분기
match vector_type:
    case VectorType.CHROMA: ...
    case VectorType.QDRANT: ...
    case VectorType.MILVUS: ...
    # ... 11개 옵션
    case _:
        raise ValueError(f"Unsupported vector type: {vector_type}")
```

### 지원 DB (11종)

| DB | 설정값 | 특징 | 멀티테넌시 |
|----|--------|------|-----------|
| **Chroma** | `chroma` | 기본값, 로컬/경량 | - |
| **Qdrant** | `qdrant` | 고성능, 필터링 강점 | ✅ |
| **Milvus** | `milvus` | 대규모 확장성 | ✅ |
| **PgVector** | `pgvector` | PostgreSQL 기반 | - |
| **OpenGauss** | `opengauss` | PostgreSQL 호환 | - |
| **Elasticsearch** | `elasticsearch` | 전문 검색 + 벡터 | - |
| **OpenSearch** | `opensearch` | AWS 호환 | - |
| **Pinecone** | `pinecone` | 클라우드 관리형 | - |
| **Weaviate** | `weaviate` | GraphQL 지원 | - |
| **Oracle 23ai** | `oracle23ai` | 엔터프라이즈 | - |
| **S3Vector** | `s3vector` | S3 기반 저장 | - |

### DB별 환경변수

#### 1. Chroma (기본)

```bash
VECTOR_DB="chroma"

# 로컬 저장소 (기본)
CHROMA_DATA_PATH="./data/vector_db"

# HTTP 서버 모드 (선택)
CHROMA_HTTP_HOST=""              # 비어있으면 로컬 모드
CHROMA_HTTP_PORT=8000
CHROMA_HTTP_SSL=false
CHROMA_HTTP_HEADERS=""           # "key1=val1,key2=val2" 형식

# 인증 (선택)
CHROMA_TENANT="default_tenant"
CHROMA_DATABASE="default_database"
CHROMA_CLIENT_AUTH_PROVIDER=""
CHROMA_CLIENT_AUTH_CREDENTIALS=""
```

#### 2. Qdrant

```bash
VECTOR_DB="qdrant"
QDRANT_URI="http://localhost:6333"
QDRANT_API_KEY=""

# 성능 설정
QDRANT_ON_DISK=false
QDRANT_PREFER_GRPC=false
QDRANT_GRPC_PORT=6334
QDRANT_TIMEOUT=5
QDRANT_HNSW_M=16

# 멀티테넌시 (사용자별 데이터 분리)
ENABLE_QDRANT_MULTITENANCY_MODE=true
QDRANT_COLLECTION_PREFIX="open-webui"
```

#### 3. Milvus

```bash
VECTOR_DB="milvus"
MILVUS_URI="./data/vector_db/milvus.db"  # 로컬 파일 또는 서버 URI
MILVUS_DB="default"
MILVUS_TOKEN=""

# 인덱스 설정
MILVUS_INDEX_TYPE="HNSW"         # HNSW, IVF_FLAT, DISKANN
MILVUS_METRIC_TYPE="COSINE"      # COSINE, L2, IP
MILVUS_HNSW_M=16
MILVUS_HNSW_EFCONSTRUCTION=100
MILVUS_IVF_FLAT_NLIST=128
MILVUS_DISKANN_MAX_DEGREE=56

# 멀티테넌시
ENABLE_MILVUS_MULTITENANCY_MODE=false
MILVUS_COLLECTION_PREFIX="open_webui"
```

#### 4. PgVector (PostgreSQL)

```bash
VECTOR_DB="pgvector"
PGVECTOR_DB_URL="postgresql://user:pass@localhost/dbname"

# 벡터 설정
PGVECTOR_INITIALIZE_MAX_VECTOR_LENGTH=1536
PGVECTOR_USE_HALFVEC=false       # 차원 > 2000 시 true 필요

# 인덱스 설정
PGVECTOR_INDEX_METHOD=""         # "", "ivfflat", "hnsw"
PGVECTOR_HNSW_M=16
PGVECTOR_HNSW_EF_CONSTRUCTION=64
PGVECTOR_IVFFLAT_LISTS=100

# 커넥션 풀
PGVECTOR_POOL_SIZE=""
PGVECTOR_POOL_MAX_OVERFLOW=0
PGVECTOR_POOL_TIMEOUT=30
PGVECTOR_POOL_RECYCLE=3600

# 확장 기능
PGVECTOR_CREATE_EXTENSION=true
PGVECTOR_PGCRYPTO=false          # 암호화 (KEY 필요)
PGVECTOR_PGCRYPTO_KEY=""
```

#### 5. OpenGauss

```bash
VECTOR_DB="opengauss"
OPENGAUSS_DB_URL="postgresql://user:pass@localhost/dbname"
OPENGAUSS_INITIALIZE_MAX_VECTOR_LENGTH=1536

# 커넥션 풀 (PgVector와 동일)
OPENGAUSS_POOL_SIZE=""
OPENGAUSS_POOL_MAX_OVERFLOW=0
OPENGAUSS_POOL_TIMEOUT=30
OPENGAUSS_POOL_RECYCLE=3600
```

#### 6. Elasticsearch

```bash
VECTOR_DB="elasticsearch"
ELASTICSEARCH_URL="https://localhost:9200"
ELASTICSEARCH_INDEX_PREFIX="open_webui_collections"

# 인증 (택일)
ELASTICSEARCH_API_KEY=""
# 또는
ELASTICSEARCH_USERNAME=""
ELASTICSEARCH_PASSWORD=""
# 또는 Elastic Cloud
ELASTICSEARCH_CLOUD_ID=""

# SSL
ELASTICSEARCH_CA_CERTS=""
```

#### 7. OpenSearch

```bash
VECTOR_DB="opensearch"
OPENSEARCH_URI="https://localhost:9200"
OPENSEARCH_SSL=true
OPENSEARCH_CERT_VERIFY=false
OPENSEARCH_USERNAME=""
OPENSEARCH_PASSWORD=""
```

#### 8. Pinecone

```bash
VECTOR_DB="pinecone"
PINECONE_API_KEY=""
PINECONE_ENVIRONMENT=""
PINECONE_INDEX_NAME="open-webui-index"
PINECONE_DIMENSION=1536          # 임베딩 모델에 맞춤
PINECONE_METRIC="cosine"         # cosine, euclidean, dotproduct
PINECONE_CLOUD="aws"             # aws, gcp, azure
```

#### 9. Weaviate

```bash
VECTOR_DB="weaviate"
WEAVIATE_HTTP_HOST=""
WEAVIATE_HTTP_PORT=8080
WEAVIATE_GRPC_PORT=50051
WEAVIATE_API_KEY=""
```

#### 10. Oracle 23ai

```bash
VECTOR_DB="oracle23ai"
ORACLE_DB_USER=""
ORACLE_DB_PASSWORD=""
ORACLE_DB_DSN=""
ORACLE_VECTOR_LENGTH=768

# Wallet 인증 (선택)
ORACLE_DB_USE_WALLET=false
ORACLE_WALLET_DIR=""
ORACLE_WALLET_PASSWORD=""

# 커넥션 풀
ORACLE_DB_POOL_MIN=2
ORACLE_DB_POOL_MAX=10
ORACLE_DB_POOL_INCREMENT=1
```

#### 11. S3Vector

```bash
VECTOR_DB="s3vector"
S3_VECTOR_BUCKET_NAME=""
S3_VECTOR_REGION=""

# S3 공통 설정 사용
S3_ACCESS_KEY_ID=""
S3_SECRET_ACCESS_KEY=""
S3_ENDPOINT_URL=""               # MinIO 등 호환 스토리지
```

### 선택 가이드

| 사용 사례 | 추천 DB |
|----------|---------|
| 개발/테스트, 소규모 | **Chroma** (기본) |
| 프로덕션, 고성능 필요 | **Qdrant**, **Milvus** |
| 기존 PostgreSQL 활용 | **PgVector** |
| 기존 Elasticsearch 활용 | **Elasticsearch** |
| 클라우드 관리형 원함 | **Pinecone** |
| 멀티테넌시 필요 | **Qdrant**, **Milvus** |
| 엔터프라이즈 환경 | **Oracle 23ai** |

---

## Retrieval 설정

`backend/open_webui/retrieval/utils.py:138-520`

### 환경변수

| 환경변수 | 기본값 | 설명 |
|---------|--------|------|
| `RAG_TOP_K` | `3` | 벡터 검색 결과 수 |
| `RAG_TOP_K_RERANKER` | `3` | 리랭킹 후 최종 결과 수 |
| `RAG_RELEVANCE_THRESHOLD` | `0.0` | 유사도 임계값 (0=비활성, 0~1 사이) |
| `BYPASS_EMBEDDING_AND_RETRIEVAL` | `false` | 임베딩/검색 우회 (디버깅용) |

### 검색 흐름

```
쿼리 입력
    ↓
[1] Query Embedding
    - 쿼리를 벡터로 변환 (RAG_EMBEDDING_QUERY_PREFIX 적용)
    ↓
[2] Vector Search (기본)
    - Vector DB에서 유사도 검색
    - 상위 RAG_TOP_K개 반환
    ↓
[3] Hybrid Search (선택적, ENABLE_RAG_HYBRID_SEARCH=true)
    - BM25 + Vector 앙상블
    ↓
[4] Reranking (선택적, RAG_RERANKING_MODEL 설정 시)
    - Cross-encoder로 재정렬
    - 상위 RAG_TOP_K_RERANKER개 반환
    ↓
[5] Relevance Filtering (RAG_RELEVANCE_THRESHOLD > 0)
    - 임계값 미만 결과 제거
    ↓
최종 문서 반환
```

### Hybrid Search (하이브리드 검색)

BM25 (키워드 기반) + Vector (의미 기반) 검색을 결합

| 환경변수 | 기본값 | 설명 |
|---------|--------|------|
| `ENABLE_RAG_HYBRID_SEARCH` | `false` | 하이브리드 검색 활성화 |
| `RAG_HYBRID_BM25_WEIGHT` | `0.5` | BM25 가중치 (0~1) |
| `ENABLE_RAG_HYBRID_SEARCH_ENRICHED_TEXTS` | `false` | BM25에 메타데이터 포함 |

**가중치 설정**:
```python
# retrieval/utils.py:261-273
if hybrid_bm25_weight <= 0:
    # Vector only
    weights = [1.0]
elif hybrid_bm25_weight >= 1:
    # BM25 only
    weights = [1.0]
else:
    # Ensemble: [BM25, Vector]
    weights = [hybrid_bm25_weight, 1.0 - hybrid_bm25_weight]
```

**Enriched Texts** (`ENABLE_RAG_HYBRID_SEARCH_ENRICHED_TEXTS=true`):
```python
# BM25 검색에 메타데이터 추가하여 검색 품질 향상
enriched_text = [
    text,
    f"Filename: {filename}",      # 파일명 (2x 가중치)
    f"Title: {title}",            # 제목
    f"Section: {headings}",       # 마크다운 헤더
    f"Source: {source}",          # 출처
    f"Snippet: {snippet}",        # 스니펫
]
```

### Reranking (재랭킹)

검색된 문서를 Cross-encoder 모델로 재정렬

| 환경변수 | 기본값 | 설명 |
|---------|--------|------|
| `RAG_RERANKING_ENGINE` | `""` | `""` = 로컬, `"external"` = 외부 API |
| `RAG_RERANKING_MODEL` | `""` | 모델명 (빈 값이면 비활성) |
| `RAG_RERANKING_MODEL_AUTO_UPDATE` | `true` | HuggingFace 자동 업데이트 |
| `RAG_RERANKING_MODEL_TRUST_REMOTE_CODE` | `true` | 원격 코드 신뢰 |

**추천 Reranking 모델**:
| 모델 | 특징 |
|------|------|
| `cross-encoder/ms-marco-MiniLM-L-6-v2` | 빠름, 경량 |
| `cross-encoder/ms-marco-MiniLM-L-12-v2` | 균형 |
| `BAAI/bge-reranker-base` | 다국어 |
| `BAAI/bge-reranker-large` | 고품질 |
| `jinaai/jina-reranker-v1-base-en` | 영어 최적화 |

**Cross-encoder 설정** (로컬):
```bash
RAG_RERANKING_ENGINE=""
RAG_RERANKING_MODEL="cross-encoder/ms-marco-MiniLM-L-6-v2"

# 추가 설정
SENTENCE_TRANSFORMERS_CROSS_ENCODER_BACKEND="torch"
SENTENCE_TRANSFORMERS_CROSS_ENCODER_MODEL_KWARGS='{}'
SENTENCE_TRANSFORMERS_CROSS_ENCODER_SIGMOID_ACTIVATION_FUNCTION=true
```

### 검색 함수들

| 함수 | 위치 | 설명 |
|------|------|------|
| `query_doc()` | :138 | 단일 컬렉션 벡터 검색 |
| `query_doc_with_hybrid_search()` | :210 | 단일 컬렉션 하이브리드 검색 |
| `query_collection()` | :405 | 다중 컬렉션 벡터 검색 |
| `query_collection_with_hybrid_search()` | :459 | 다중 컬렉션 하이브리드 검색 |
| `merge_and_sort_query_results()` | :341 | 결과 병합 및 정렬 (중복 제거) |

### 설정 예시

```bash
# 기본 설정 (벡터 검색만)
RAG_TOP_K=5
RAG_RELEVANCE_THRESHOLD=0.0

# 하이브리드 검색 활성화
ENABLE_RAG_HYBRID_SEARCH=true
RAG_HYBRID_BM25_WEIGHT=0.3         # 벡터 70%, BM25 30%
ENABLE_RAG_HYBRID_SEARCH_ENRICHED_TEXTS=true

# 리랭킹 추가
RAG_RERANKING_MODEL="cross-encoder/ms-marco-MiniLM-L-6-v2"
RAG_TOP_K=10                        # 초기 검색 많이
RAG_TOP_K_RERANKER=5                # 리랭킹 후 줄임

# 품질 필터링
RAG_RELEVANCE_THRESHOLD=0.5         # 0.5 미만 제거
```

---

## 커스터마이징 가능 여부

### 요약

| 구성요소 | 선택지 | 커스텀 확장 | 파라미터 조정 |
|---------|--------|------------|--------------|
| **Loader** | 8개 엔진 | ✅ `external` 엔진 | ✅ |
| **Splitter** | 2개 (character/token) | ❌ 코드 수정 필요 | ✅ |
| **Embedding** | 4개 엔진 | ❌ 코드 수정 필요 | ✅ |
| **Vector DB** | 11개 DB | ❌ 코드 수정 필요 | ✅ |
| **Retrieval** | 하이브리드/리랭킹 | ❌ 코드 수정 필요 | ✅ |

---

### Loader 커스터마이징

| 항목 | 가능 여부 | 방법 |
|------|----------|------|
| 엔진 선택 | ✅ | `CONTENT_EXTRACTION_ENGINE` 환경변수 |
| 새 엔진 추가 | ✅ | `external` 엔진으로 외부 서버 연결 |
| 기본 로더 교체 | ❌ | 코드 수정 필요 (`loaders/main.py`) |

**커스텀 로더 연결 방법**:
```bash
CONTENT_EXTRACTION_ENGINE="external"
EXTERNAL_DOCUMENT_LOADER_URL="http://your-loader-server/api/extract"
EXTERNAL_DOCUMENT_LOADER_API_KEY="your-api-key"
```

**한계**:
- 특수 포맷 (HWPX, 한글 HWP 등)은 external 로더 서버 구축 필요
- 이미지/테이블 추출은 로더 서버에서 처리해야 함

---

### Splitter 커스터마이징

| 항목 | 가능 여부 | 방법 |
|------|----------|------|
| 분할기 종류 선택 | ⚠️ 제한적 | `""` (character) 또는 `"token"` 2개만 |
| Chunk 크기/겹침 | ✅ | 환경변수 또는 Admin UI |
| 마크다운 헤더 분할 | ✅ | `ENABLE_MARKDOWN_HEADER_TEXT_SPLITTER` |
| 최소 청크 병합 | ✅ | `CHUNK_MIN_SIZE_TARGET` |
| 새 분할기 추가 | ❌ | 코드 수정 필요 (`routers/retrieval.py:1457-1478`) |

**조정 가능한 파라미터**:
```bash
# Admin UI에서도 변경 가능
CHUNK_SIZE=1000
CHUNK_OVERLAP=100
RAG_TEXT_SPLITTER=""              # "" 또는 "token"
ENABLE_MARKDOWN_HEADER_TEXT_SPLITTER=true
CHUNK_MIN_SIZE_TARGET=0
TIKTOKEN_ENCODING_NAME="cl100k_base"
```

**한계**:
- Semantic Chunker, Sentence Splitter 등 다른 분할기 사용 불가
- 문서 구조 인식 분할 (테이블, 코드 블록 등) 불가
- 커스텀 분할기 추가하려면 코드 수정 필요

---

### Embedding 커스터마이징

| 항목 | 가능 여부 | 방법 |
|------|----------|------|
| 엔진 선택 | ✅ | `RAG_EMBEDDING_ENGINE` 환경변수 |
| 모델 변경 | ✅ | `RAG_EMBEDDING_MODEL` 또는 Admin UI/API |
| 배치 크기 | ✅ | `RAG_EMBEDDING_BATCH_SIZE` |
| 프리픽스 설정 | ✅ | `RAG_EMBEDDING_QUERY_PREFIX`, `RAG_EMBEDDING_CONTENT_PREFIX` |
| 새 엔진 추가 | ❌ | 코드 수정 필요 (`retrieval/utils.py:789-870`) |

**런타임 변경 API**:
```bash
POST /api/v1/retrieval/embedding/update
{
  "RAG_EMBEDDING_ENGINE": "openai",
  "RAG_EMBEDDING_MODEL": "text-embedding-3-large"
}
```

**Admin UI 경로**: Settings → Documents → Embedding Model

**한계**:
- 지원 엔진: `""` (로컬), `"openai"`, `"azure_openai"`, `"ollama"` 4개만
- Cohere, Jina 등 다른 임베딩 API는 코드 수정 필요
- 커스텀 임베딩 함수 사용 불가

---

### Vector DB 커스터마이징

| 항목 | 가능 여부 | 방법 |
|------|----------|------|
| DB 선택 | ✅ | `VECTOR_DB` 환경변수 (11개 중 선택) |
| 인덱스 설정 | ✅ | DB별 환경변수 (HNSW_M, IVF 등) |
| 연결 설정 | ✅ | DB별 URL, 인증 환경변수 |
| 새 DB 추가 | ❌ | 코드 수정 필요 (`retrieval/vector/dbs/`) |

**변경 시 주의사항**:
- Vector DB 변경 시 기존 임베딩 데이터 마이그레이션 필요
- 시작 시에만 설정 가능 (런타임 변경 불가)

**한계**:
- 지원되지 않는 DB (예: FAISS, LanceDB) 사용 불가
- 커스텀 검색 로직 구현 불가

---

### Retrieval 커스터마이징

| 항목 | 가능 여부 | 방법 |
|------|----------|------|
| Top-K 조정 | ✅ | 환경변수 또는 Admin UI |
| 유사도 임계값 | ✅ | `RAG_RELEVANCE_THRESHOLD` |
| 하이브리드 검색 on/off | ✅ | `ENABLE_RAG_HYBRID_SEARCH` |
| BM25 가중치 | ✅ | `RAG_HYBRID_BM25_WEIGHT` |
| 리랭킹 모델 | ✅ | `RAG_RERANKING_MODEL` |
| 커스텀 검색 로직 | ❌ | 코드 수정 필요 |

**Admin UI 경로**: Settings → Documents → RAG

**한계**:
- 커스텀 리랭커 API 연결은 `external` 엔진으로 가능
- MMR (Maximal Marginal Relevance) 등 다른 검색 전략 불가
- 쿼리 확장/재작성 기능 없음

---

## 커스터마이징 확장성 비교

```
확장성 높음 ◀━━━━━━━━━━━━━━━━━━━━━━━━━━━━▶ 확장성 낮음

Loader          Retrieval       Embedding       Splitter
(external로     (파라미터       (4개 엔진)      (2개만)
 외부 연결)      다양)
```

---

## Open WebUI RAG vs 별도 시스템

### Open WebUI RAG 장점

| 장점 | 설명 |
|------|------|
| 환경변수 설정 | 대부분 설정을 환경변수로 변경 가능 |
| 다양한 벡터 DB | 11종 DB 지원, 프로덕션급 옵션 포함 |
| Admin UI | 런타임에 설정 변경 가능 |
| 통합 환경 | 채팅, RAG, 사용자 관리 일체형 |
| 하이브리드 검색 | BM25 + Vector 앙상블 내장 |
| 리랭킹 | Cross-encoder 모델 지원 |

### 별도 시스템이 필요한 경우

| 요구사항 | 이유 |
|---------|------|
| 특수 포맷 (HWPX, HWP 등) | 기본 로더 미지원, external 서버 구축 필요 |
| 복잡한 전처리 | 테이블 추출, 이미지 OCR, 레이아웃 분석 |
| Semantic Chunking | 의미 기반 분할 불가, 2개 분할기만 지원 |
| 멀티모달 RAG | 이미지/오디오 임베딩 미지원 |
| 커스텀 검색 로직 | MMR, 쿼리 확장, 필터링 로직 |
| 다른 임베딩 API | Cohere, Jina, Voyage 등 미지원 |
| GraphRAG | 지식 그래프 기반 검색 미지원 |

### 하이브리드 접근법

외부 시스템과 Open WebUI를 연결하는 방법:

```
[외부 RAG 시스템]
    ↓
문서 처리 (커스텀 로더, 청킹)
    ↓
임베딩 생성
    ↓
[Open WebUI Vector DB에 저장]
    └─ API: /api/v1/retrieval/process/doc
    └─ 또는 Vector DB 직접 연결

[Open WebUI에서 검색/생성]
```

또는:

```
[Open WebUI 채팅]
    ↓
[외부 RAG API 호출] ← Functions/Tools로 연결
    ↓
[외부 시스템에서 검색]
    ↓
결과 반환
```                                                                                                                                                                  
                                                         