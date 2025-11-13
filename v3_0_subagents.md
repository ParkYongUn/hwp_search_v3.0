# 🤖 HWP 검색기 v3.0 - 서브에이전트 상세 리스트

---

## 📋 전체 개요

```
총 기간: 2주 (14일)
총 서브에이전트: 17개
작업 방식: 순차 진행 (1 → 2 → 3 ...)
완료 기준: 각 서브에이전트별 체크리스트 100%
```

---

## 🗓️ Week 1: 기반 구축 (Day 1~7)

### 📅 Day 1: 프로젝트 초기 설정

#### 서브에이전트 #1: 프로젝트 구조 생성
```
⏱️ 예상 시간: 1시간

🎯 목표:
- package.json 생성
- 폴더 구조 생성
- 기본 설정 파일

📝 작업 내용:
1. package.json
   {
     "name": "hwp-search",
     "version": "3.0.0",
     "main": "main/index.js",
     "scripts": {
       "start": "electron .",
       "dev": "nodemon --exec electron .",
       "build": "electron-builder"
     },
     "dependencies": {
       "electron": "^28.0.0",
       "dexie": "^3.2.0",
       "chokidar": "^3.5.3",
       "pako": "^2.1.0",
       "jszip": "^3.10.1"
     },
     "devDependencies": {
       "electron-builder": "^24.0.0",
       "nodemon": "^3.0.0"
     }
   }

2. 폴더 구조
   hwp-search/
   ├── main/
   │   └── services/
   ├── renderer/
   │   ├── styles/
   │   └── assets/
   └── scripts/

3. .gitignore
   node_modules/
   dist/
   *.log
   .DS_Store

✅ 완료 기준:
□ package.json 생성
□ npm install 성공
□ 폴더 구조 완성
□ .gitignore 작성
```

#### 서브에이전트 #2: Electron Main 기본 구조
```
⏱️ 예상 시간: 2시간

🎯 목표:
- BrowserWindow 생성
- 보안 설정 적용
- DevTools 자동 열기

📝 작업 내용:
// main/index.js
const { app, BrowserWindow } = require('electron');
const path = require('path');

let mainWindow;

app.whenReady().then(() => {
  mainWindow = new BrowserWindow({
    width: 1400,
    height: 900,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      nodeIntegration: false,      // 보안!
      contextIsolation: true        // 보안!
    }
  });

  mainWindow.loadFile('renderer/index.html');
  
  // 개발 환경에서만
  if (process.env.NODE_ENV !== 'production') {
    mainWindow.webContents.openDevTools();
  }
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});

✅ 완료 기준:
□ BrowserWindow 생성
□ 보안 설정 적용
□ 앱 실행 성공 (빈 창)
□ DevTools 열림
```

#### 서브에이전트 #3: Preload.js 기본 구조
```
⏱️ 예상 시간: 1시간

🎯 목표:
- contextBridge 설정
- IPC API 인터페이스 정의

📝 작업 내용:
// main/preload.js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('electronAPI', {
  // 마운트 관련 (Day 3~4에서 구현)
  mount: {
    getAll: () => ipcRenderer.invoke('mount:get-all'),
    add: (data) => ipcRenderer.invoke('mount:add', data),
    remove: (id) => ipcRenderer.invoke('mount:remove', id),
    scan: (id) => ipcRenderer.invoke('mount:scan', id)
  },
  
  // 검색 관련 (Day 5~7에서 구현)
  search: {
    content: (data) => ipcRenderer.invoke('search:content', data),
    getCache: (data) => ipcRenderer.invoke('search:get-cache', data)
  },
  
  // 파일 관련
  file: {
    loadText: (hash) => ipcRenderer.invoke('file:load-text', hash),
    loadChunk: (data) => ipcRenderer.invoke('file:load-chunk', data),
    open: (path) => ipcRenderer.invoke('file:open', path)
  },
  
  // 이벤트 리스너
  on: (channel, callback) => {
    ipcRenderer.on(channel, (event, ...args) => callback(...args));
  }
});

✅ 완료 기준:
□ contextBridge 설정
□ IPC API 인터페이스 정의
□ window.electronAPI 접근 가능
```

---

### 📅 Day 2: 저장소 서비스 구현

#### 서브에이전트 #4: StorageService 완전 구현
```
⏱️ 예상 시간: 4시간

🎯 목표:
- 파일시스템 저장소 관리
- 압축/해제 기능
- 해시 계산

📝 작업 내용:
// main/services/StorageService.js
const fs = require('fs').promises;
const path = require('path');
const crypto = require('crypto');
const pako = require('pako');
const { app } = require('electron');

class StorageService {
  constructor() {
    const userDataPath = app.getPath('userData');
    this.dataDir = path.join(userDataPath, 'data');
    this.textsDir = path.join(this.dataDir, 'texts');
    this.chunksDir = path.join(this.dataDir, 'chunks');
  }

  async init() {
    await fs.mkdir(this.textsDir, { recursive: true });
    await fs.mkdir(this.chunksDir, { recursive: true });
  }

  async calculateHash(filePath) {
    const buffer = await fs.readFile(filePath);
    return crypto.createHash('sha256').update(buffer).digest('hex');
  }

  async saveText(fileHash, text) {
    const compressed = pako.gzip(text);
    const filePath = path.join(this.textsDir, `${fileHash}.txt.gz`);
    await fs.writeFile(filePath, compressed);
    return filePath;
  }

  async loadText(fileHash) {
    const filePath = path.join(this.textsDir, `${fileHash}.txt.gz`);
    if (!await this.exists(filePath)) return null;
    
    const compressed = await fs.readFile(filePath);
    const text = pako.ungzip(compressed, { to: 'string' });
    return text;
  }

  async saveChunks(fileHash, chunkData) {
    const json = JSON.stringify(chunkData);
    const compressed = pako.gzip(json);
    const filePath = path.join(this.chunksDir, `${fileHash}.chunks.json.gz`);
    await fs.writeFile(filePath, compressed);
    return filePath;
  }

  async loadChunks(fileHash) {
    const filePath = path.join(this.chunksDir, `${fileHash}.chunks.json.gz`);
    if (!await this.exists(filePath)) return null;
    
    const compressed = await fs.readFile(filePath);
    const json = pako.ungzip(compressed, { to: 'string' });
    return JSON.parse(json);
  }

  async exists(filePath) {
    try {
      await fs.access(filePath);
      return true;
    } catch {
      return false;
    }
  }

  async deleteFile(fileHash) {
    const textPath = path.join(this.textsDir, `${fileHash}.txt.gz`);
    const chunksPath = path.join(this.chunksDir, `${fileHash}.chunks.json.gz`);
    
    await Promise.all([
      this.exists(textPath) ? fs.unlink(textPath) : null,
      this.exists(chunksPath) ? fs.unlink(chunksPath) : null
    ]);
  }

  // 용량 정보
  async getStorageInfo() {
    const textFiles = await fs.readdir(this.textsDir);
    const chunkFiles = await fs.readdir(this.chunksDir);
    
    let totalSize = 0;
    
    for (const file of textFiles) {
      const stats = await fs.stat(path.join(this.textsDir, file));
      totalSize += stats.size;
    }
    
    for (const file of chunkFiles) {
      const stats = await fs.stat(path.join(this.chunksDir, file));
      totalSize += stats.size;
    }
    
    return {
      fileCount: textFiles.length,
      totalSize,
      textsSize: totalSize * 0.4,  // 대략 40%
      chunksSize: totalSize * 0.6   // 대략 60%
    };
  }
}

module.exports = StorageService;

✅ 완료 기준:
□ 디렉토리 자동 생성
□ 텍스트 압축/해제 동작
□ 청크 정보 저장/로드 동작
□ 파일 해시 계산 정확
□ 파일 삭제 동작
□ 용량 정보 조회 가능
```

#### 서브에이전트 #5: StorageService 테스트
```
⏱️ 예상 시간: 1시간

🎯 목표:
- StorageService 단위 테스트
- 압축률 확인

📝 작업 내용:
// main/index.js에 임시 테스트 코드 추가
app.whenReady().then(async () => {
  const StorageService = require('./services/StorageService');
  const storage = new StorageService();
  
  await storage.init();
  console.log('✓ 디렉토리 생성 성공');
  
  // 테스트 텍스트
  const testText = '가'.repeat(10000);  // 10,000자
  const testHash = 'test123';
  
  // 저장
  await storage.saveText(testHash, testText);
  console.log('✓ 텍스트 저장 성공');
  
  // 로드
  const loaded = await storage.loadText(testHash);
  console.log('✓ 텍스트 로드 성공');
  console.log(`압축률: ${(1 - (await storage.getStorageInfo()).totalSize / (testText.length * 2)) * 100}%`);
  
  // 검증
  if (loaded === testText) {
    console.log('✅ 압축/해제 정확!');
  } else {
    console.error('❌ 데이터 불일치!');
  }
  
  // 정리
  await storage.deleteFile(testHash);
  console.log('✓ 파일 삭제 성공');
  
  // 이후 BrowserWindow 생성...
});

✅ 완료 기준:
□ 디렉토리 생성 확인
□ 압축률 70% 이상
□ 압축/해제 데이터 일치
□ 삭제 동작 확인
```

---

### 📅 Day 3-4: 파싱 시스템 구현

#### 서브에이전트 #6: ParsingService 구조 + HWPX 파싱
```
⏱️ 예상 시간: 4시간

🎯 목표:
- ParsingService 클래스 구조
- HWPX 파싱 구현

📝 작업 내용:
// main/services/ParsingService.js
const fs = require('fs').promises;
const path = require('path');
const JSZip = require('jszip');
const { DOMParser } = require('@xmldom/xmldom');

class ParsingService {
  constructor(storageService) {
    this.storage = storageService;
    this.chunkSize = 500;
  }

  async parseFile(filePath) {
    const ext = path.extname(filePath).toLowerCase();
    
    if (ext === '.hwpx') {
      return await this.parseHWPX(filePath);
    } else if (ext === '.hwp') {
      return await this.parseHWP(filePath);
    } else {
      throw new Error('지원하지 않는 파일 형식');
    }
  }

  async parseHWPX(filePath) {
    const fileData = await fs.readFile(filePath);
    const zip = await JSZip.loadAsync(fileData);
    
    const textParts = [];
    
    for (const fileName in zip.files) {
      if (!fileName.endsWith('.xml') || zip.files[fileName].dir) {
        continue;
      }
      
      const content = await zip.files[fileName].async('text');
      const parser = new DOMParser();
      const xmlDoc = parser.parseFromString(content, 'text/xml');
      const text = xmlDoc.documentElement?.textContent || '';
      
      if (text.trim()) {
        textParts.push(text.trim());
      }
    }
    
    return textParts.join('\n\n');
  }

  // parseHWP는 다음 서브에이전트에서...
}

module.exports = ParsingService;

✅ 완료 기준:
□ ParsingService 클래스 생성
□ HWPX 파일 파싱 성공
□ 텍스트 추출 정확
□ 에러 처리 구현
```

#### 서브에이전트 #7: HWP 파싱 구현
```
⏱️ 예상 시간: 5시간

🎯 목표:
- HWP 파일 파싱 (CFB + pako)
- Tag ID 67 텍스트 추출

📝 작업 내용:
// ParsingService.js에 추가
const CFB = require('cfb');
const pako = require('pako');

async parseHWP(filePath) {
  const fileData = await fs.readFile(filePath);
  const arrayBuffer = fileData.buffer.slice(
    fileData.byteOffset,
    fileData.byteOffset + fileData.byteLength
  );
  
  const cfb = CFB.read(arrayBuffer, { type: 'array' });
  const textParts = [];
  
  let sectionIndex = 0;
  while (true) {
    const sectionName = `BodyText/Section${sectionIndex}`;
    const section = cfb.FileIndex.find(f => f.name === sectionName);
    if (!section) break;
    
    try {
      const content = section.content;
      const decompressed = pako.inflate(content);
      
      let offset = 0;
      while (offset < decompressed.length) {
        if (offset + 4 > decompressed.length) break;
        
        // 헤더 읽기
        const header = decompressed[offset] | 
                      (decompressed[offset + 1] << 8) |
                      (decompressed[offset + 2] << 16) | 
                      (decompressed[offset + 3] << 24);
        
        const tagId = (header >> 0) & 0x3FF;
        let size = (header >> 20) & 0xFFF;
        offset += 4;
        
        // 크기가 0xFFF면 다음 4바이트에 실제 크기
        if (size === 0xFFF) {
          if (offset + 4 > decompressed.length) break;
          size = decompressed[offset] | 
                (decompressed[offset + 1] << 8) |
                (decompressed[offset + 2] << 16) | 
                (decompressed[offset + 3] << 24);
          offset += 4;
        }
        
        // Tag ID 67 = 텍스트
        if (tagId === 67 && size > 0 && offset + size <= decompressed.length) {
          const textData = decompressed.slice(offset, offset + size);
          const decoder = new TextDecoder('utf-16le');
          let text = decoder.decode(textData);
          text = text.replace(/\x00/g, '');
          
          if (text.trim()) {
            textParts.push(text.trim());
          }
        }
        
        offset += size;
      }
    } catch (e) {
      console.error(`섹션 ${sectionIndex} 파싱 오류:`, e);
    }
    
    sectionIndex++;
  }
  
  return textParts.join('\n\n');
}

✅ 완료 기준:
□ HWP 파일 파싱 성공
□ 텍스트 추출 정확
□ 섹션 여러 개 처리
□ 에러 처리 구현
□ v2.0 파싱 방식과 동일
```

#### 서브에이전트 #8: 청킹 + 전체 프로세스
```
⏱️ 예상 시간: 3시간

🎯 목표:
- 500자 단위 청킹
- 파싱 → 저장 전체 프로세스

📝 작업 내용:
// ParsingService.js에 추가

createChunks(text, fileHash, filePath) {
  const chunks = [];
  const totalLength = text.length;
  let chunkNumber = 0;
  
  for (let i = 0; i < totalLength; i += this.chunkSize) {
    const start = i;
    const end = Math.min(i + this.chunkSize, totalLength);
    const chunkText = text.slice(start, end);
    const preview = chunkText.slice(0, 100);
    
    chunks.push({
      id: `chunk_${String(chunkNumber).padStart(3, '0')}`,
      start,
      end,
      preview
    });
    
    chunkNumber++;
  }
  
  return {
    fileHash,
    filePath,
    totalLength,
    chunkSize: this.chunkSize,
    chunks,
    createdAt: Date.now()
  };
}

async processFile(filePath, fileHash) {
  // 1. 파싱
  const text = await this.parseFile(filePath);
  
  if (!text || text.trim().length === 0) {
    throw new Error('텍스트 추출 실패');
  }
  
  // 2. 텍스트 저장
  const textPath = await this.storage.saveText(fileHash, text);
  
  // 3. 청킹
  const chunkData = this.createChunks(text, fileHash, filePath);
  
  // 4. 청크 정보 저장
  const chunksPath = await this.storage.saveChunks(fileHash, chunkData);
  
  return {
    textPath,
    chunksPath,
    contentLength: text.length,
    wordCount: this.countWords(text),
    chunkCount: chunkData.chunks.length
  };
}

countWords(text) {
  return text.split(/\s+/).filter(w => w.length > 0).length;
}

✅ 완료 기준:
□ 500자 청킹 동작
□ preview 100자 정확
□ processFile 전체 동작
□ 단어 수 카운트 정확
```

---

### 📅 Day 5-6: 검색 시스템 구현

#### 서브에이전트 #9: SearchService 기본 구조
```
⏱️ 예상 시간: 3시간

🎯 목표:
- SearchService 클래스 구조
- 선형 탐색 기본 로직

📝 작업 내용:
// main/services/SearchService.js
class SearchService {
  constructor(storageService) {
    this.storage = storageService;
  }

  async search(keywords, searchMode, fileHashes) {
    const results = [];
    
    for (const fileHash of fileHashes) {
      const result = await this.searchInFile(fileHash, keywords, searchMode);
      if (result) {
        results.push(result);
      }
    }
    
    return results;
  }

  async searchInFile(fileHash, keywords, searchMode) {
    // 1. 텍스트 로드
    const text = await this.storage.loadText(fileHash);
    if (!text) return null;
    
    // 2. 청크 정보 로드
    const chunkData = await this.storage.loadChunks(fileHash);
    if (!chunkData) return null;
    
    // 3. 검색
    const matches = [];
    
    for (const chunk of chunkData.chunks) {
      const chunkText = text.slice(chunk.start, chunk.end);
      const chunkMatches = this.findKeywordsInChunk(
        chunkText,
        keywords,
        searchMode,
        chunk
      );
      
      if (chunkMatches.length > 0) {
        matches.push(...chunkMatches);
      }
    }
    
    // 4. AND 모드 검증
    if (searchMode === 'AND') {
      const foundKeywords = new Set(matches.map(m => m.keyword));
      if (foundKeywords.size < keywords.length) {
        return null;
      }
    }
    
    // 5. 결과 반환
    if (matches.length > 0) {
      return {
        fileHash,
        filePath: chunkData.filePath,
        fileName: require('path').basename(chunkData.filePath),
        matches,
        matchCount: matches.length
      };
    }
    
    return null;
  }
  
  findKeywordsInChunk(chunkText, keywords, searchMode, chunk) {
    // 다음 서브에이전트에서...
  }
}

module.exports = SearchService;

✅ 완료 기준:
□ SearchService 클래스 생성
□ search 메서드 구조
□ searchInFile 기본 로직
□ AND/OR 모드 구분
```

#### 서브에이전트 #10: 키워드 매칭 + 미리보기
```
⏱️ 예상 시간: 4시간

🎯 목표:
- 키워드 찾기
- 앞뒤 50자 미리보기

📝 작업 내용:
// SearchService.js에 추가

findKeywordsInChunk(chunkText, keywords, searchMode, chunk) {
  const matches = [];
  const lowerText = chunkText.toLowerCase();
  
  for (const keyword of keywords) {
    const lowerKeyword = keyword.toLowerCase();
    let pos = 0;
    
    while ((pos = lowerText.indexOf(lowerKeyword, pos)) !== -1) {
      // 키워드 앞뒤 50자 추출
      const previewStart = Math.max(0, pos - 50);
      const previewEnd = Math.min(chunkText.length, pos + keyword.length + 50);
      const previewText = chunkText.slice(previewStart, previewEnd);
      
      matches.push({
        chunkId: chunk.id,
        keyword,
        position: chunk.start + pos,
        preview: this.formatPreview(previewText, keyword, pos - previewStart)
      });
      
      pos += keyword.length;
    }
  }
  
  return matches;
}

formatPreview(text, keyword, keywordPos) {
  const before = text.slice(0, keywordPos);
  const keywordText = text.slice(keywordPos, keywordPos + keyword.length);
  const after = text.slice(keywordPos + keyword.length);
  
  return {
    before: before.slice(-50),
    keyword: keywordText,
    after: after.slice(0, 50)
  };
}

✅ 완료 기준:
□ 키워드 찾기 정확
□ 대소문자 무시
□ 앞 50자 정확
□ 뒤 50자 정확
□ 여러 키워드 처리
```

#### 서브에이전트 #11: 검색 캐시 시스템
```
⏱️ 예상 시간: 2시간

🎯 목표:
- 검색 결과 캐싱
- 캐시 히트/미스 처리

📝 작업 내용:
// SearchService.js에 추가

async searchWithCache(keywords, searchMode, fileHashes, db) {
  // 1. 캐시 키 생성
  const cacheKey = this.generateCacheKey(keywords, searchMode, fileHashes);
  
  // 2. 캐시 확인
  const cached = await db.searchCache.get(cacheKey);
  
  if (cached && !this.isCacheExpired(cached)) {
    console.log('캐시 히트!');
    return {
      results: cached.results,
      fromCache: true,
      searchTime: 0
    };
  }
  
  // 3. 실제 검색
  const startTime = Date.now();
  const results = await this.search(keywords, searchMode, fileHashes);
  const searchTime = Date.now() - startTime;
  
  // 4. 캐시 저장
  await db.searchCache.put({
    cacheKey,
    keywords,
    searchMode,
    results,
    resultCount: results.length,
    searchedFiles: fileHashes.length,
    timestamp: Date.now(),
    expiresAt: Date.now() + (24 * 60 * 60 * 1000)  // 24시간
  });
  
  return {
    results,
    fromCache: false,
    searchTime
  };
}

generateCacheKey(keywords, searchMode, fileHashes) {
  const keyString = JSON.stringify({
    keywords: keywords.sort(),
    mode: searchMode,
    files: fileHashes.sort()
  });
  
  let hash = 0;
  for (let i = 0; i < keyString.length; i++) {
    hash = ((hash << 5) - hash) + keyString.charCodeAt(i);
    hash = hash & hash;
  }
  
  return `cache_${hash}`;
}

isCacheExpired(cached) {
  return Date.now() > cached.expiresAt;
}

✅ 완료 기준:
□ 캐시 키 생성 정확
□ 캐시 저장 동작
□ 캐시 조회 동작
□ 만료 시간 체크
```

---

### 📅 Day 7: IndexedDB 구현

#### 서브에이전트 #12: IndexedDB 스키마 + 래퍼
```
⏱️ 예상 시간: 4시간

🎯 목표:
- Dexie.js 설정
- 스키마 정의
- 래퍼 메서드

📝 작업 내용:
// renderer/db.js
import Dexie from 'https://unpkg.com/dexie@3.2.0/dist/dexie.mjs';

class HwpSearchDB extends Dexie {
  constructor() {
    super('HwpSearchDB');
    
    this.version(3).stores({
      // 파일 메타데이터
      fileIndex: 'fileHash, filePath, mountId, folder, parseStatus',
      
      // 청크 메타데이터
      chunkIndex: 'chunkId, fileHash, *keywords',
      
      // 마운트 설정
      mountSettings: 'id, enabled, autoLoad',
      
      // 검색 캐시
      searchCache: 'cacheKey, timestamp',
      
      // v2.0 유지
      userActions: '++id, filePath, *keywords',
      fileMemos: 'filePath'
    });
  }

  // 파일 관련
  async addFile(fileData) {
    return await this.fileIndex.put(fileData);
  }

  async getFile(fileHash) {
    return await this.fileIndex.get(fileHash);
  }

  async getAllFiles() {
    return await this.fileIndex.toArray();
  }

  async deleteFile(fileHash) {
    await this.fileIndex.delete(fileHash);
    await this.chunkIndex.where('fileHash').equals(fileHash).delete();
  }

  // 청크 관련
  async addChunks(chunks) {
    return await this.chunkIndex.bulkPut(chunks);
  }

  async getChunks(fileHash) {
    return await this.chunkIndex.where('fileHash').equals(fileHash).toArray();
  }

  // 마운트 관련
  async addMount(mount) {
    return await this.mountSettings.put(mount);
  }

  async getMounts() {
    return await this.mountSettings.toArray();
  }

  async deleteMount(id) {
    return await this.mountSettings.delete(id);
  }

  // 검색 캐시
  async getCache(cacheKey) {
    return await this.searchCache.get(cacheKey);
  }

  async putCache(cacheData) {
    return await this.searchCache.put(cacheData);
  }

  async cleanOldCache() {
    const now = Date.now();
    await this.searchCache.where('expiresAt').below(now).delete();
  }
}

const db = new HwpSearchDB();
export default db;

✅ 완료 기준:
□ Dexie.js 설정
□ 스키마 정의 완료
□ 래퍼 메서드 동작
□ 인덱스 생성 확인
```

---

## 🗓️ Week 2: 통합 + UI (Day 8~14)

### 📅 Day 8-9: 마운트 + 파일 감시

#### 서브에이전트 #13: MountService + IPC
```
⏱️ 예상 시간: 4시간

🎯 목표:
- 마운트 추가/제거
- IPC 핸들러 등록

📝 작업 내용:
// main/services/MountService.js
const fs = require('fs').promises;
const path = require('path');
const { app } = require('electron');

class MountService {
  constructor() {
    this.configPath = path.join(app.getPath('userData'), 'mounts.json');
  }

  async loadMounts() {
    try {
      const data = await fs.readFile(this.configPath, 'utf-8');
      return JSON.parse(data);
    } catch {
      return { mounts: [] };
    }
  }

  async saveMounts(mounts) {
    await fs.writeFile(this.configPath, JSON.stringify(mounts, null, 2));
  }

  async add(mountData) {
    const mounts = await this.loadMounts();
    
    const newMount = {
      id: `mount_${Date.now()}`,
      ...mountData,
      addedAt: Date.now(),
      lastScanned: null,
      fileCount: 0,
      parsedCount: 0
    };
    
    mounts.mounts.push(newMount);
    await this.saveMounts(mounts);
    
    return newMount;
  }

  async remove(id) {
    const mounts = await this.loadMounts();
    mounts.mounts = mounts.mounts.filter(m => m.id !== id);
    await this.saveMounts(mounts);
  }

  async getAll() {
    const mounts = await this.loadMounts();
    return mounts.mounts;
  }

  async update(id, data) {
    const mounts = await this.loadMounts();
    const mount = mounts.mounts.find(m => m.id === id);
    if (mount) {
      Object.assign(mount, data);
      await this.saveMounts(mounts);
    }
  }
}

// main/index.js에 IPC 핸들러 추가
const { ipcMain } = require('electron');

ipcMain.handle('mount:get-all', async () => {
  return await mountService.getAll();
});

ipcMain.handle('mount:add', async (event, data) => {
  const mount = await mountService.add(data);
  // 파싱 시작
  fileService.scanAndParse(mount.id, mount.path);
  return { success: true, mount };
});

✅ 완료 기준:
□ mounts.json 저장
□ add/remove 동작
□ IPC 핸들러 등록
□ Renderer에서 호출 가능
```

#### 서브에이전트 #14: WatchService (파일 감시)
```
⏱️ 예상 시간: 4시간

🎯 목표:
- chokidar로 파일 감시
- 변경 감지 → 재파싱

📝 작업 내용:
// main/services/WatchService.js
const chokidar = require('chokidar');

class WatchService {
  constructor(parsingService, storageService) {
    this.parsing = parsingService;
    this.storage = storageService;
    this.watchers = new Map();
  }

  watch(mountId, folderPath) {
    const watcher = chokidar.watch(folderPath, {
      ignored: /(^|[\/\\])\../,
      persistent: true,
      ignoreInitial: true,
      awaitWriteFinish: {
        stabilityThreshold: 1000,
        pollInterval: 100
      }
    });

    watcher
      .on('add', (path) => this.handleFileAdded(path, mountId))
      .on('change', (path) => this.handleFileChanged(path, mountId))
      .on('unlink', (path) => this.handleFileDeleted(path, mountId));

    this.watchers.set(mountId, watcher);
  }

  async handleFileAdded(filePath, mountId) {
    const ext = require('path').extname(filePath).toLowerCase();
    if (ext !== '.hwp' && ext !== '.hwpx') return;

    console.log(`새 파일 감지: ${filePath}`);
    const fileHash = await this.storage.calculateHash(filePath);
    
    try {
      await this.parsing.processFile(filePath, fileHash);
      // Renderer에 알림
      mainWindow.webContents.send('file:changed', {
        filePath,
        changeType: 'added',
        fileHash
      });
    } catch (error) {
      console.error('파싱 실패:', error);
    }
  }

  async handleFileChanged(filePath, mountId) {
    console.log(`파일 변경 감지: ${filePath}`);
    await this.handleFileAdded(filePath, mountId);
  }

  async handleFileDeleted(filePath, mountId) {
    console.log(`파일 삭제 감지: ${filePath}`);
    // Renderer에 알림
    mainWindow.webContents.send('file:changed', {
      filePath,
      changeType: 'deleted'
    });
  }

  unwatch(mountId) {
    const watcher = this.watchers.get(mountId);
    if (watcher) {
      watcher.close();
      this.watchers.delete(mountId);
    }
  }
}

✅ 완료 기준:
□ chokidar 감시 시작
□ 파일 추가 감지
□ 파일 변경 감지
□ 파일 삭제 감지
□ 자동 재파싱 동작
```

---

### 📅 Day 10-11: Renderer UI 구현

#### 서브에이전트 #15: React 기본 구조 + 검색 UI
```
⏱️ 예상 시간: 6시간

🎯 목표:
- React 컴포넌트 구조
- 검색창 + AND/OR
- v2.0 CSS 적용

📝 작업 내용:
// renderer/index.html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>HWP 검색기 v3.0</title>
  <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* v2.0 CSS 차용 */
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
    * { font-family: 'Inter', sans-serif; }
    body { background: #0a0a0a; color: #e4e4e7; }
    .glow-border { box-shadow: 0 0 20px rgba(59, 130, 246, 0.1); }
    .glow-border:hover { box-shadow: 0 0 30px rgba(59, 130, 246, 0.2); }
    .text-glow { text-shadow: 0 0 20px rgba(59, 130, 246, 0.3); }
  </style>
</head>
<body>
  <div id="root"></div>
  <script type="text/babel" src="db.js"></script>
  <script type="text/babel">
    const { useState, useEffect } = React;

    function App() {
      const [keywords, setKeywords] = useState('');
      const [searchMode, setSearchMode] = useState('AND');
      const [results, setResults] = useState([]);
      const [searching, setSearching] = useState(false);

      const handleSearch = async () => {
        setSearching(true);
        
        const keywordList = keywords.split(' ').filter(k => k.trim());
        const files = await db.fileIndex.toArray();
        const fileHashes = files.map(f => f.fileHash);
        
        const response = await window.electronAPI.search.content({
          keywords: keywordList,
          searchMode,
          fileHashes
        });
        
        setResults(response.results);
        setSearching(false);
      };

      return (
        <div className="min-h-screen p-8">
          <div className="max-w-6xl mx-auto">
            {/* 검색창 */}
            <div className="bg-zinc-900 p-6 rounded-xl glow-border mb-6">
              <h1 className="text-3xl font-bold text-glow mb-4">
                🔍 HWP 검색기 v3.0
              </h1>
              
              <div className="flex gap-4 mb-4">
                <input
                  type="text"
                  value={keywords}
                  onChange={(e) => setKeywords(e.target.value)}
                  onKeyPress={(e) => e.key === 'Enter' && handleSearch()}
                  placeholder="검색어 입력 (공백으로 구분)"
                  className="flex-1 bg-zinc-800 px-4 py-3 rounded-lg"
                />
                <button
                  onClick={handleSearch}
                  disabled={searching}
                  className="px-6 py-3 bg-blue-600 rounded-lg hover:bg-blue-700"
                >
                  {searching ? '검색 중...' : '검색'}
                </button>
              </div>

              <div className="flex gap-4">
                <button
                  onClick={() => setSearchMode('AND')}
                  className={`px-4 py-2 rounded ${
                    searchMode === 'AND' ? 'bg-blue-600' : 'bg-zinc-800'
                  }`}
                >
                  AND (모두 포함)
                </button>
                <button
                  onClick={() => setSearchMode('OR')}
                  className={`px-4 py-2 rounded ${
                    searchMode === 'OR' ? 'bg-blue-600' : 'bg-zinc-800'
                  }`}
                >
                  OR (하나라도 포함)
                </button>
              </div>
            </div>

            {/* 검색 결과 */}
            <div className="space-y-4">
              {results.map((result, idx) => (
                <ResultCard key={idx} result={result} />
              ))}
            </div>
          </div>
        </div>
      );
    }

    function ResultCard({ result }) {
      return (
        <div className="bg-zinc-900 p-6 rounded-xl glow-border">
          <h3 className="text-xl font-bold mb-2">
            📄 {result.fileName}
          </h3>
          <p className="text-sm text-zinc-400 mb-4">
            📍 {result.filePath}
          </p>
          
          <div className="space-y-3">
            {result.matches.slice(0, 3).map((match, idx) => (
              <div key={idx} className="bg-zinc-800 p-4 rounded-lg">
                <div className="text-sm mb-2">
                  {match.preview.before}
                  <span className="bg-yellow-500 text-black px-1">
                    {match.preview.keyword}
                  </span>
                  {match.preview.after}
                </div>
                <div className="text-xs text-zinc-500">
                  📍 위치: {match.chunkId}
                </div>
              </div>
            ))}
          </div>
        </div>
      );
    }

    ReactDOM.render(<App />, document.getElementById('root'));
  </script>
</body>
</html>

✅ 완료 기준:
□ React 렌더링 성공
□ 검색창 동작
□ AND/OR 토글
□ 검색 결과 표시
□ 키워드 하이라이트
□ v2.0 스타일 적용
```

#### 서브에이전트 #16: 마운트 관리 UI
```
⏱️ 예상 시간: 4시간

🎯 목표:
- 드래그앤드랍
- 마운트 목록 표시
- 파싱 진행률

📝 작업 내용:
// App 컴포넌트에 추가

const [mounts, setMounts] = useState([]);
const [isDragging, setIsDragging] = useState(false);

useEffect(() => {
  loadMounts();
  
  // 파싱 진행률 이벤트
  window.electronAPI.on('parse:progress', (data) => {
    console.log(`파싱 진행: ${data.current}/${data.total}`);
  });
}, []);

const loadMounts = async () => {
  const mountList = await window.electronAPI.mount.getAll();
  setMounts(mountList);
};

const handleDrop = async (e) => {
  e.preventDefault();
  setIsDragging(false);
  
  const items = Array.from(e.dataTransfer.items);
  
  for (const item of items) {
    const entry = item.webkitGetAsEntry();
    
    if (entry && entry.isDirectory) {
      await window.electronAPI.mount.add({
        path: entry.fullPath,
        name: entry.name,
        recursive: true,
        autoLoad: true,
        autoParse: true
      });
    }
  }
  
  await loadMounts();
};

// JSX에 추가
<div
  onDrop={handleDrop}
  onDragOver={(e) => e.preventDefault()}
  onDragEnter={() => setIsDragging(true)}
  onDragLeave={() => setIsDragging(false)}
  className={`border-2 border-dashed rounded-xl p-8 text-center ${
    isDragging ? 'border-blue-500 bg-blue-500/10' : 'border-zinc-700'
  }`}
>
  <p className="text-xl">
    📁 폴더를 드래그하여 추가하세요
  </p>
</div>

<div className="mt-6 space-y-4">
  {mounts.map(mount => (
    <div key={mount.id} className="bg-zinc-900 p-4 rounded-xl">
      <h4 className="font-bold">📂 {mount.name}</h4>
      <p className="text-sm text-zinc-400">{mount.path}</p>
      <p className="text-sm">
        파일: {mount.fileCount}개 | 파싱: {mount.parsedCount}개
      </p>
    </div>
  ))}
</div>

✅ 완료 기준:
□ 드래그앤드랍 동작
□ 마운트 추가 성공
□ 마운트 목록 표시
□ 파싱 진행률 실시간 업데이트
```

---

### 📅 Day 12-13: 통합 테스트

#### 서브에이전트 #17: 전체 시나리오 테스트
```
⏱️ 예상 시간: 8시간

🎯 목표:
- 전체 워크플로우 테스트
- 성능 측정
- 버그 수정

📝 테스트 시나리오:

1. 파싱 테스트
   □ 100개 HWP 파일 드래그
   □ 파싱 성공률 95% 이상
   □ 압축률 70% 확인
   □ 청킹 정확도 확인

2. 검색 테스트
   □ 단일 키워드 검색
   □ 여러 키워드 AND 검색
   □ 여러 키워드 OR 검색
   □ 미리보기 정확도 확인
   □ 캐시 히트 확인

3. 파일 감시 테스트
   □ 파일 추가 감지
   □ 파일 수정 감지
   □ 파일 삭제 감지
   □ 자동 재파싱 동작

4. 성능 테스트
   □ 2,000개 파일 파싱 (10분 이내)
   □ 검색 시간 (2~3초)
   □ 메모리 사용량 (300MB 이하)
   □ 앱 시작 시간 (3초)

5. UI/UX 테스트
   □ 드래그앤드랍 동작
   □ 진행률 표시
   □ 에러 메시지 표시
   □ 반응 속도

✅ 완료 기준:
□ 모든 시나리오 통과
□ 성능 지표 달성
□ 치명적 버그 없음
□ 사용자 경험 양호
```

---

### 📅 Day 14: 배포 준비

#### 서브에이전트 #18: 빌드 + 배포 패키징
```
⏱️ 예상 시간: 4시간

🎯 목표:
- Electron Builder 설정
- .exe 파일 생성
- 설치 테스트

📝 작업 내용:
// package.json에 추가
{
  "build": {
    "appId": "com.hwpsearch.app",
    "productName": "HWP 검색기",
    "win": {
      "target": "nsis",
      "icon": "assets/icon.ico"
    },
    "nsis": {
      "oneClick": false,
      "allowToChangeInstallationDirectory": true
    }
  }
}

// 빌드 실행
npm run build

// 테스트
1. 설치 파일 실행
2. 설치 경로 확인
3. 앱 시작 확인
4. 기본 기능 동작 확인

✅ 완료 기준:
□ .exe 파일 생성 성공
□ 설치 프로세스 정상
□ 설치 후 앱 실행 성공
□ 모든 기능 정상 동작
```

---

## ✅ 전체 체크리스트

### Week 1 (Day 1~7)
```
□ 프로젝트 구조 생성
□ Electron Main 기본
□ Preload.js 설정
□ StorageService 완성
□ ParsingService 완성 (HWPX + HWP)
□ SearchService 완성 (선형 탐색)
□ IndexedDB 스키마 완성
```

### Week 2 (Day 8~14)
```
□ MountService 완성
□ WatchService 완성
□ React UI 기본 구조
□ 검색 UI 완성
□ 마운트 관리 UI 완성
□ 전체 통합 테스트
□ 배포 패키징 완성
```

---

## 🎯 각 서브에이전트별 완료 확인 방법

```
작업 시작 전:
"서브에이전트 #X를 시작합니다. 
목표: [목표]
작업 내용: [내용]"

작업 완료 후:
"서브에이전트 #X 완료했습니다.
완료 기준 체크:
✅ [항목 1]
✅ [항목 2]
✅ [항목 3]

다음: 서브에이전트 #X+1로 진행하시겠습니까?"
```

---

## 💡 성공 팁

1. **순서 엄수**
   - 서브에이전트를 순서대로 진행
   - 이전 단계 완료 후 다음 진행

2. **완료 기준 확인**
   - 각 서브에이전트 완료 시 체크리스트 확인
   - 미완성 항목 있으면 다음 진행 금지

3. **테스트 주도**
   - 각 서비스 구현 후 즉시 테스트
   - 문제 발견 시 즉시 수정

4. **문서화**
   - 코드 주석 작성
   - 에러 로그 남기기

---

🚀 **준비 완료! 서브에이전트 #1부터 시작하세요!**
