# 🗺️ HWP 검색기 전체 로드맵 (v3.0 ~ v4.0)

## 📋 프로젝트 개요

### 비전
```
일반 직장인의 문서 업무 혁신
파일 내용 전문 검색 + AI 기반 자연어 질문답변
매일 1.5시간 절약
```

### 대상 사용자
```
- 직장인 (HWP 기반 업무)
- 파일 수: 약 2,000개 내외
- 환경: 일반 PC (i5, 16GB, GPU 없음)
- 고민: "어디에 뭐라고 썼더라?", "이 내용이 어느 파일이지?", "비슷한 내용 찾기 힘들어"
```

### 핵심 원칙
```
✓ 각 버전은 독립적으로 완결된 제품
✓ 이전 버전 100% 하위 호환
✓ 점진적 기능 추가
✓ 배포 가능한 완성도 유지
✓ 파일 내용 검색 중심 (파일명 검색 없음)
```

### 총 개발 기간
```
v3.0:   2주    (3-Tier 아키텍처 + 내용 검색)
v3.5:   3주    (FlexSearch 인덱스 + 초고속 검색)
v4.0:   4주    (RAG + AI 자연어 질문답변)
─────────────────────────────────────────
합계:   9주
```

---

## 🏗️ 3-Tier 아키텍처 (v3.0~v4.0 공통)

### 전체 구조

```
┌────────────────────────────────────────────────┐
│         Tier 1: 검색 레이어 (인메모리)         │
│         빠른 검색을 위한 인덱스                │
├────────────────────────────────────────────────┤
│  v3.0: 없음 (선형 탐색)                        │
│  v3.5: FlexSearch 인덱스 (키워드 검색)         │
│  v4.0: + hnswlib 인덱스 (벡터 검색)            │
└────────────────────────────────────────────────┘
                    ↕
┌────────────────────────────────────────────────┐
│         Tier 2: 캐시 레이어 (IndexedDB)        │
│         메타데이터만 저장 (빠른 접근)          │
├────────────────────────────────────────────────┤
│  - fileIndex: 파일 정보                        │
│  - chunkIndex: 청크 메타데이터                 │
│  - searchCache: 검색 결과 캐시                 │
│  → 용량: 5~10MB (메타데이터만)                │
└────────────────────────────────────────────────┘
                    ↕
┌────────────────────────────────────────────────┐
│       Tier 3: 영구 저장소 (파일시스템)         │
│       대용량 데이터의 실제 저장소              │
├────────────────────────────────────────────────┤
│  ~/.hwp-search/data/                           │
│  ├── texts/ (압축된 텍스트)                    │
│  ├── chunks/ (청킹 정보)                       │
│  └── embeddings/ (v4.0, 벡터 임베딩)           │
│  → 용량: 15MB ~ 100MB (압축 70%)               │
└────────────────────────────────────────────────┘
```

### 설계 철학

```
1. 검색 엔진과 저장소 분리
   → Tier 1은 검색만, Tier 3는 저장만

2. IndexedDB는 메타데이터만
   → 브라우저 제약 해결, 용량 최소화

3. 파일시스템으로 무한 확장
   → 50,000개 파일도 문제없음

4. RAG 최종 형태를 v3.0부터 고려
   → v4.0 전환이 쉬움
```

---

## 📦 v3.0: 3-Tier 기반 + 내용 검색 (2주)

### 🎯 핵심 가치
```
"파일명이 아닌 내용으로 찾는다"
→ 키워드 + 앞뒤 50자 미리보기
```

### 주요 기능

#### 1. 파일 내용 전문 검색
```
기능:
- HWP/HWPX 텍스트 파싱
- 키워드로 내용 검색 (AND/OR)
- 검색 결과: 키워드 ± 50자 미리보기

예시:
검색어: "계약 금액"

결과:
📄 A사_계약서_최종.hwp
...협의 하에 다음과 같이
『계약 금액』을 1억 5천만원으로
정하며, 납품 기한은...

위치: 2페이지, chunk_003
```

#### 2. 3-Tier 저장소 구축
```
Tier 1: 검색 레이어
→ v3.0에는 없음 (선형 탐색)
→ v3.5에서 추가

Tier 2: IndexedDB (메타데이터)
- fileIndex: 파일 정보
- chunkIndex: 청크 위치
- searchCache: 검색 캐시

Tier 3: 파일시스템 (실제 데이터)
- texts/*.txt.gz (압축 텍스트)
- chunks/*.chunks.json.gz (청킹 정보)
```

#### 3. 폴더 마운트 시스템
```
- 폴더 드래그 앤 드롭
- 자동 HWP 파싱 (백그라운드)
- 시작 시 자동 로드
- 파일 변경 감지 (chokidar)
```

### 기술 스택
```
Frontend:  React (CDN), Tailwind CSS
Backend:   Electron Main-Renderer 분리
파싱:      hwp.js, JSZip, CFB, pako
압축:      pako.gzip (70% 절감)
DB:        IndexedDB (Dexie.js)
검색:      선형 탐색 (v3.5에서 개선)
```

### DB 스키마

```javascript
// Tier 2: IndexedDB

// fileIndex
{
  fileHash: string,        // PK (SHA-256)
  filePath: string,
  fileName: string,
  folder: string,
  mountId: string,
  
  contentLength: number,
  wordCount: number,
  chunkCount: number,
  
  textPath: string,        // Tier 3 경로
  chunksPath: string,
  
  parseStatus: 'success' | 'failed',
  parseVersion: '3.0'
}

// chunkIndex
{
  chunkId: string,         // PK
  fileHash: string,
  position: [start, end],
  preview: string,         // 100자
  length: number
}

// searchCache
{
  cacheKey: string,
  keywords: string[],
  searchMode: 'AND' | 'OR',
  results: [...],
  timestamp: number
}
```

```bash
# Tier 3: 파일시스템

~/.hwp-search/data/
├── texts/
│   └── abc123.txt.gz      # 압축된 전체 텍스트
└── chunks/
    └── abc123.chunks.json.gz  # 청킹 정보
```

### 완성 기준
```
기능:
✓ HWP/HWPX 파싱 (95%+ 성공률)
✓ 2,000개 파일 파싱 (10분)
✓ 키워드 검색 (AND/OR)
✓ 미리보기 (키워드 ±50자)
✓ 폴더 마운트 (3개 동시)
✓ 파일 변경 감지 (1초)

성능:
✓ 파일 1개 파싱: 50~200ms
✓ 2,000개 검색: 2~3초
✓ 캐시 히트: 0.1초
✓ 앱 시작: 3초

저장소:
✓ IndexedDB: 5MB 이하
✓ 파일시스템: 15MB (2,000개)
✓ 압축률: 70%
```

### 검색 흐름 (v3.0)

```javascript
// 선형 탐색 방식
async function search(keywords, mode) {
  const results = [];
  
  // 1. 모든 파일 해시 가져오기
  const files = await db.fileIndex.toArray();
  
  // 2. 각 파일 순회
  for (const file of files) {
    // 3. 텍스트 로드 (압축 해제)
    const text = await loadText(file.fileHash);
    
    // 4. 키워드 검색
    const matches = findKeywords(text, keywords, mode);
    
    if (matches.length > 0) {
      results.push({
        file,
        matches  // 키워드 + 앞뒤 50자
      });
    }
  }
  
  return results;
}

// 소요 시간: 2~3초 (2,000개 파일)
```

### 산출물
```
- hwp-search-v3.0.exe (Windows 설치 파일)
- 3-Tier 아키텍처 문서
- 파싱 성공률 보고서
- 사용자 가이드
```

---

## 📦 v3.5: FlexSearch 인덱스 + 초고속 검색 (3주)

### 🎯 핵심 가치
```
"검색 속도 40배 향상"
→ 2~3초 → 0.07초
```

### 주요 기능

#### 1. FlexSearch 인덱스 (Tier 1 추가)
```
역할:
- 키워드 → 청크 ID 매핑
- 메모리 기반 초고속 검색
- 앱 시작 시 자동 빌드

특징:
- 빌드 시간: 1~2분 (초기 1회)
- 검색 시간: 0.05초
- 메모리 사용: 20MB (2,000개 파일)
```

#### 2. 인덱스 지속성
```
// 인덱스 직렬화
~/.hwp-search/data/indexes/
└── flexsearch.idx

// 앱 시작 시
1. 파일 있으면 로드 (0.5초)
2. 파일 없으면 빌드 (1~2분)
3. 파일 변경 감지 시 업데이트
```

### 기술 스택
```
v3.0 스택 +
검색: FlexSearch (Tier 1)
```

### 새로운 검색 흐름 (v3.5)

```javascript
// FlexSearch 인덱스 사용
async function search(keywords, mode) {
  // 1. FlexSearch로 청크 ID 검색 (초고속!)
  const chunkIds = await flexSearch.search(keywords, mode);
  // → 0.05초
  
  // 2. IndexedDB에서 메타데이터 조회
  const chunks = await db.chunkIndex
    .where('chunkId')
    .anyOf(chunkIds)
    .toArray();
  // → 0.02초
  
  // 3. 필요 시 전체 텍스트 로드
  if (needFullText) {
    const text = await loadText(chunk.fileHash);
    const fullChunk = text.slice(...chunk.position);
  }
  // → 0.05초 (캐시 있으면 0.01초)
  
  return formatResults(chunks);
}

// 총 소요 시간: 0.07초 (v3.0 대비 40배 빠름!)
```

### 3-Tier 구조 (v3.5)

```
┌────────────────────────────────────────────────┐
│  Tier 1: FlexSearch 인덱스 (추가!)             │
│  - 키워드 → 청크 ID 매핑                       │
│  - 메모리: 20MB                                │
│  - 검색: 0.05초                                │
└────────────────────────────────────────────────┘
                    ↕
┌────────────────────────────────────────────────┐
│  Tier 2: IndexedDB (v3.0과 동일)               │
│  - chunkIndex에서 메타데이터 조회              │
└────────────────────────────────────────────────┘
                    ↕
┌────────────────────────────────────────────────┐
│  Tier 3: 파일시스템 (v3.0과 동일)              │
│  + indexes/flexsearch.idx (인덱스 직렬화)      │
└────────────────────────────────────────────────┘
```

### 완성 기준
```
성능:
✓ 인덱스 빌드: 1~2분 (초기)
✓ 인덱스 로드: 0.5초 (재시작)
✓ 검색 속도: 0.07초
✓ v3.0 대비: 40배 향상

품질:
✓ 검색 정확도: 99%+
✓ v3.0 기능 100% 호환
```

### 산출물
```
- hwp-search-v3.5.exe
- v3.0 → v3.5 성능 비교 보고서
- FlexSearch 벤치마크 데이터
```

---

## 📦 v4.0: RAG + AI 자연어 질문답변 (4주)

### 🎯 핵심 가치
```
"키워드가 아닌 질문으로"
→ "A사 계약 금액이 얼마야?"
→ "최근 3개월 프로젝트 현황 요약해줘"
```

### 주요 기능

#### 1. RAG 파이프라인
```
[자연어 질문]
    ↓
질문 분석 (키워드 추출)
    ↓
┌─────────┴─────────┐
│                   │
키워드 검색      벡터 검색
(FlexSearch)    (hnswlib)
    │               │
    └───────┬───────┘
            ↓
    Hybrid 결과 병합
            ↓
    Top-5 청크 선택
            ↓
    프롬프트 생성
            ↓
     Ollama 호출
            ↓
   스트리밍 답변
```

#### 2. 벡터 검색 시스템 (Tier 1 확장)
```
임베딩 모델: all-MiniLM-L6-v2 (384차원)
벡터 DB: hnswlib-node (인메모리)
용량: 40,000 청크 × 384 × 4byte = 60MB
검색 속도: 0.1초
```

#### 3. Hybrid Search
```
FlexSearch: 정확한 키워드 매칭
hnswlib: 의미적 유사도 검색
병합: 스코어 기반 정렬
효과: 정확도 30% 향상
```

### 기술 스택
```
v3.5 스택 +
임베딩:     @xenova/transformers (all-MiniLM-L6-v2)
벡터 DB:    hnswlib-node
LLM:        Ollama (Llama3-8B-Instruct)
스트리밍:   Server-Sent Events
```

### 3-Tier 구조 (v4.0)

```
┌────────────────────────────────────────────────┐
│  Tier 1: Hybrid 검색 레이어 (확장!)            │
│  ┌──────────────────┬──────────────────────┐  │
│  │ FlexSearch       │ hnswlib              │  │
│  │ (키워드)         │ (벡터)               │  │
│  │ 0.05초           │ 0.1초                │  │
│  └──────────────────┴──────────────────────┘  │
│  메모리: 20MB + 60MB = 80MB                    │
└────────────────────────────────────────────────┘
                    ↕
┌────────────────────────────────────────────────┐
│  Tier 2: IndexedDB (확장)                      │
│  + embeddingIndex: 임베딩 메타데이터           │
└────────────────────────────────────────────────┘
                    ↕
┌────────────────────────────────────────────────┐
│  Tier 3: 파일시스템 (확장)                     │
│  + embeddings/*.embed.bin (벡터 바이너리)      │
│  + indexes/hnswlib.index (벡터 인덱스)         │
└────────────────────────────────────────────────┘
```

### DB 스키마 추가

```javascript
// Tier 2: IndexedDB 추가

// embeddingIndex
{
  chunkId: string,         // PK
  fileHash: string,
  embeddingOffset: number, // 바이너리 파일 오프셋
  embeddingModel: 'all-MiniLM-L6-v2',
  createdAt: number
}

// conversations
{
  id: number,
  query: string,
  answer: string,
  sources: string[],       // 참고 파일들
  searchMethod: 'hybrid',
  relevanceScores: {...},
  responseTime: number,
  timestamp: number
}
```

```bash
# Tier 3: 파일시스템 추가

~/.hwp-search/data/
├── embeddings/
│   └── abc123.embed.bin   # Float32Array (20청크 × 384 × 4byte = 30KB)
└── indexes/
    ├── flexsearch.idx
    └── hnswlib.index      # 벡터 인덱스
```

### RAG 검색 흐름 (v4.0)

```javascript
async function ragSearch(question) {
  // 1. 질문 임베딩 생성
  const queryEmbedding = await embed(question);  // 0.02초
  
  // 2. 병렬 검색
  const [keywordResults, vectorResults] = await Promise.all([
    flexSearch.search(extractKeywords(question)),  // 0.05초
    hnswlib.search(queryEmbedding, k=20)          // 0.1초
  ]);
  
  // 3. Hybrid 병합
  const merged = mergeResults(keywordResults, vectorResults);
  // 스코어: 키워드(0.7) + 벡터(0.3)
  
  // 4. Top-5 청크 로드
  const topChunks = merged.slice(0, 5);
  const context = await Promise.all(
    topChunks.map(chunk => loadChunkText(chunk))
  );  // 0.05초
  
  // 5. RAG 프롬프트 생성
  const prompt = `
    다음 문서들을 참고하여 질문에 답하세요:
    
    ${context.join('\n\n---\n\n')}
    
    질문: ${question}
  `;
  
  // 6. Ollama 호출 (스트리밍)
  const answer = await ollama.generate({
    model: 'llama3-8b-instruct',
    prompt,
    stream: true
  });  // 10~20초
  
  return {
    answer,
    sources: topChunks.map(c => c.filePath),
    searchTime: 0.17  // 검색만
  };
}

// 총 시간: 0.17초 (검색) + 10~20초 (생성)
```

### UI 예시

```
┌─────────────────────────────────────────────────┐
│ 🤖 질문하기                                     │
│ ┌───────────────────────────────────────────┐ │
│ │ A사 계약 금액이 얼마야?        [💬 질문]  │ │
│ └───────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│ 💬 AI 답변                                      │
│ ─────────────────────────────────────────────  │
│ A사와의 계약 금액은 1억 5천만원입니다.         │
│ 계약서에 따르면 납품 기한은 2024년 12월 31일   │
│ 이며, 3회 분할 납부로 진행됩니다.              │
│                                                 │
│ 📎 참고 문서:                                  │
│ • A사_계약서_최종.hwp (관련도: 95%)            │
│ • A사_견적서.hwp (관련도: 82%)                 │
│                                                 │
│ 🔍 검색 시간: 0.17초 | 답변 생성: 12.3초       │
│                                                 │
│ [답변 복사] [문서 열기] [다시 질문]            │
└─────────────────────────────────────────────────┘
```

### 완성 기준
```
기능:
✓ 자연어 질문 이해
✓ Hybrid Search (키워드 + 벡터)
✓ RAG 파이프라인 동작
✓ 스트리밍 답변
✓ 출처 표시

성능:
✓ 임베딩: 청크당 10ms
✓ 벡터 검색: 0.1초
✓ Hybrid 검색: 0.17초
✓ RAG 전체: 10~20초 (CPU)

품질:
✓ 답변 정확도: 80%+
✓ 출처 관련도: 85%+
✓ v3.5 기능 100% 호환
```

### 산출물
```
- hwp-search-v4.0.exe
- Ollama 설치 가이드
- RAG 평가 보고서 (정확도, 관련도)
- 임베딩 모델 포함 (80MB)
```

---

## 📊 버전별 비교표

### 기능 비교

| 기능 | v3.0 | v3.5 | v4.0 |
|------|------|------|------|
| 파일 내용 검색 | ✅ | ✅ | ✅ |
| 키워드 미리보기 | ✅ | ✅ | ✅ |
| 검색 속도 | 2~3초 | 0.07초 | 0.17초 |
| FlexSearch | ❌ | ✅ | ✅ |
| 벡터 검색 | ❌ | ❌ | ✅ |
| AI 질문답변 | ❌ | ❌ | ✅ |

### 성능 비교

| 항목 | v3.0 | v3.5 | v4.0 |
|------|------|------|------|
| **검색 시간** | 2~3초 | 0.07초 | 0.17초 |
| **앱 시작** | 3초 | 3.5초 | 5초 |
| **메모리 사용** | 300MB | 320MB | 380MB |
| **IndexedDB** | 5MB | 5MB | 8MB |
| **파일시스템** | 15MB | 18MB | 95MB |

### 저장소 용량 (2,000개 파일 기준)

```
v3.0:
- IndexedDB: 5MB (메타데이터)
- texts: 6MB (압축 텍스트)
- chunks: 9MB (청킹 정보)
─────────────────────────
총: 20MB

v3.5:
- v3.0 +
- indexes: 3MB (FlexSearch)
─────────────────────────
총: 23MB

v4.0:
- v3.5 +
- embeddings: 60MB (벡터)
- indexes: 12MB (hnswlib)
─────────────────────────
총: 95MB
```

---

## 🎯 기대 효과

### 시간 절약

```
v3.0: 파일 찾기 시간 90% 감소
      30분 → 3분 (내용으로 검색)

v3.5: 검색 시간 97% 감소
      2~3초 → 0.07초

v4.0: 자료 정리 시간 80% 감소
      1시간 → 10분 (AI가 요약)

총: 매일 약 1.5시간 절약
    한 달 30시간
    1년 360시간 (45 근무일)
```

### 직장인 A씨 사례

```
Before:
- 파일 찾기: 30분/일 (파일명 헷갈림)
- 자료 정리: 1시간/일 (여러 파일 열어보기)
- 긴급 요청: 40분 (내용 기억 안 남)
- 평균 퇴근: 19:30

After (v4.0):
- 파일 찾기: 2분/일 (내용으로 바로 검색)
- 자료 정리: 10분/일 (AI가 요약)
- 긴급 요청: 5분 (질문하면 바로 답변)
- 평균 퇴근: 18:15

변화:
✓ 매일 1.5시간 절약
✓ 정시 퇴근 4회/주
✓ 스트레스 감소
✓ 업무 만족도 향상
```

---

## 🛠️ 전체 기술 스택

### Frontend
```
React 18 (CDN)
Tailwind CSS (CDN)
IndexedDB (Dexie.js)
```

### Backend
```
Electron 28+
Node.js 20+
```

### 파싱 & 압축
```
hwp.js - HWP 파싱
JSZip - HWPX 압축 해제
CFB - HWP 복합문서
pako - gzip 압축/해제 (70% 절감)
```

### 검색 (버전별)
```
v3.0: 선형 탐색
v3.5: FlexSearch (키워드 인덱스)
v4.0: hnswlib (벡터 인덱스)
```

### AI & LLM (v4.0)
```
Ollama - 로컬 LLM 서버
Llama3-8B-Instruct - 메인 모델
@xenova/transformers - 임베딩
all-MiniLM-L6-v2 - 임베딩 모델
```

### 유틸리티
```
chokidar - 파일 감시
crypto - 해시 계산 (SHA-256)
```

---

## 📁 최종 프로젝트 구조

```
hwp-search/
├── package.json
├── .gitignore
├── README.md
│
├── main/                          # Main 프로세스
│   ├── index.js                   # 진입점
│   ├── preload.js                 # IPC Bridge
│   │
│   └── services/
│       ├── StorageService.js      # v3.0: 파일시스템 관리
│       ├── ParsingService.js      # v3.0: HWP 파싱
│       ├── SearchService.js       # v3.0: 선형 탐색
│       ├── MountService.js        # v3.0: 마운트 관리
│       ├── WatchService.js        # v3.0: 파일 감시
│       ├── IndexService.js        # v3.5: FlexSearch
│       ├── EmbeddingService.js    # v4.0: 임베딩
│       └── RAGService.js          # v4.0: RAG 파이프라인
│
├── renderer/                      # Renderer 프로세스
│   ├── index.html                 # 메인 UI
│   ├── styles/
│   │   └── app.css               # v2.0 스타일 차용
│   └── assets/
│       └── icons/
│
├── models/                        # AI 모델 (v4.0+)
│   └── all-MiniLM-L6-v2/         # 임베딩 모델
│
└── scripts/
    └── build.js                   # Electron Builder
```

---

## 🚀 개발 시작 가이드

### 1단계: 환경 설정
```bash
# Node.js 20+ 설치 확인
node --version

# 프로젝트 초기화
mkdir hwp-search
cd hwp-search
npm init -y

# v3.0 필수 패키지
npm install electron react react-dom
npm install dexie chokidar pako jszip
npm install --save-dev electron-builder
```

### 2단계: v3.0 구현
```
새 채팅방: "HWP 검색기 v3.0 구현"
참조 문서: v3_0_task_revised.md
기간: 2주
```

### 3단계: v3.5 구현
```
새 채팅방: "HWP 검색기 v3.5 구현"
v3.0 완성 후 시작
기간: 3주
```

### 4단계: v4.0 구현
```
새 채팅방: "HWP 검색기 v4.0 구현"
v3.5 완성 후 시작
기간: 4주
```

---

## 📝 각 버전별 체크리스트

### v3.0 완성 체크리스트
```
□ 3-Tier 아키텍처 구축
□ HWP/HWPX 파싱 (95%+)
□ 파일시스템 저장 (압축)
□ 내용 검색 (선형 탐색)
□ 키워드 미리보기 (±50자)
□ 폴더 마운트 시스템
□ 파일 변경 감지
□ 배포 패키지 (.exe)
```

### v3.5 완성 체크리스트
```
□ FlexSearch 인덱스 구축
□ 인덱스 직렬화/로드
□ 검색 속도 0.07초
□ v3.0 대비 40배 향상
□ v3.0 기능 100% 호환
□ 성능 벤치마크
```

### v4.0 완성 체크리스트
```
□ 임베딩 시스템 구축
□ 벡터 인덱스 (hnswlib)
□ Hybrid Search
□ RAG 파이프라인
□ Ollama 연동
□ 스트리밍 답변
□ 출처 표시
□ v3.5 기능 100% 호환
```

---

## 💡 성공 팁

### 1. 작게 시작하기
```
✓ v3.0부터 차근차근
✗ 처음부터 v4.0 구현 시도
```

### 2. 3-Tier 원칙 지키기
```
✓ Tier 1: 검색만
✓ Tier 2: 메타데이터만
✓ Tier 3: 데이터만
✗ 섞어서 사용하지 않기
```

### 3. 테스트 주도
```
✓ 각 버전 완성 후 실사용 테스트
✗ 모든 버전 완성 후 테스트
```

### 4. 문서화
```
✓ 코드 주석
✓ README 업데이트
✓ 사용자 가이드
```

---

## 🎯 최종 목표

```
2,000개 HWP 파일을 관리하는 직장인이
파일 내용으로 즉시 검색하고
AI의 도움으로 질문에 답을 얻어
매일 1.5시간을 절약하고
정시 퇴근하는 삶
```

**이 로드맵으로 실현 가능합니다!** 🚀

---

## 📞 문의 & 지원

각 버전별 구현 시작 시:
- 해당 버전의 _task.md 참조
- 새 채팅방에서 킥오프
- 단계별로 차근차근 진행

**행운을 빕니다!** 💪
