# **MaxDown Note AI Architecture: MCP & Local RAG**

## **1. 개념도 (Concept)**

graph LR  
    User[사용자] -->|작성/수정| Editor[MaxDown Editor]  
    Editor -->|자동 저장| FileSystem[로컬 파일 (.md)]  
      
    subgraph "MaxDown Background Process"  
        FileSystem -->|Watch| Indexer[Indexer Service]  
        Indexer -->|1. 텍스트 청킹| Chunker  
        Chunker -->|2. 임베딩 변환| Embedder[Local Embedding Model]  
        Embedder -->|3. 벡터 저장| VectorDB[(LanceDB)]  
    end  
      
    subgraph "External World"  
        Claude[Claude Desktop / Cursor] -->|MCP Protocol| MCPServer[MaxDown MCP Server]  
    end  
      
    MCPServer -->|Query| VectorDB  
    MCPServer -->|Read| FileSystem

## **2. 기술 스택 상세**

### **A. Vector Database: LanceDB**

* **선정 이유:**  
  * **Serverless:** 별도의 도커(Docker)나 파이썬 서버를 띄울 필요가 없음.  
  * **Node.js Native:** Electron 앱 내부에 라이브러리처럼 포함(npm install lancedb) 가능.  
  * **Speed:** 파일 기반이라 매우 가볍고 빠름.

### **B. Embedding Strategy (임베딩 전략)**

사용자의 하드웨어 사양에 따라 두 가지 옵션을 제공합니다.

1. **완전 로컬 (Privacy Mode):**  
   * 라이브러리: Transformers.js (ONNX Runtime)  
   * 모델: Xenova/all-MiniLM-L6-v2 (매우 작고 빠름, 한국어 성능 준수)  
   * 장점: 인터넷 불필요, 데이터 유출 0%.  
   * 단점: 앱 용량이 약 50~100MB 증가.  
2. **하이브리드 (API Mode):**  
   * OpenAI API Key 등을 입력받아 사용.  
   * 장점: 품질이 더 좋음.  
   * 단점: 비용 발생, 인터넷 필수.

## **3. MCP 도구 정의 (Tools Definition)**

MaxDown Note가 외부 AI에게 제공할 기능(Tools) 목록입니다.

// MCP Tool Definition Example

{  
  name: "search_notes",  
  description: "사용자의 MaxDown Note 노트에서 의미적으로 관련된 내용을 검색합니다. (RAG)",  
  inputSchema: {  
    type: "object",  
    properties: {  
      query: { type: "string", description: "검색할 질문 내용" },  
      limit: { type: "number", description: "가져올 문서 개수 (기본 5)" }  
    },  
    required: ["query"]  
  }  
},  
{  
  name: "read_note",  
  description: "특정 파일 경로의 노트 전체 내용을 읽어옵니다.",  
  inputSchema: {  
    type: "object",  
    properties: {  
      filePath: { type: "string" }  
    },  
    required: ["filePath"]  
  }  
}

## **4. 사용자 시나리오 (User Flow)**

1. **준비:** 사용자가 MaxDown Note를 켜둡니다. (MCP 서버가 백그라운드에서 실행됨)  
2. **연결:** Claude Desktop 설정 파일에 MaxDown Note를 등록합니다.  
3. **질문:** Claude에게 **"지난주 회의록에서 언급된 프로젝트 A의 마감일이 언제지?"** 라고 물어봅니다.  
4. **동작:**  
   * Claude가 search_notes("프로젝트 A 마감일") 도구를 호출합니다.  
   * MaxDown Note가 LanceDB를 뒤져서 가장 관련 있는 노트 조각 3개를 반환합니다.  
   * Claude가 그 조각을 읽고 **"회의록에 따르면 12월 25일입니다."**라고 답합니다.
