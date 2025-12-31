# Technical Documentation

## MyAyur Health Chatbot - Technical Architecture

This document provides comprehensive technical documentation for the MyAyur Health Chatbot application.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Technology Stack](#technology-stack)
3. [System Components](#system-components)
4. [API Documentation](#api-documentation)
5. [Data Flow](#data-flow)
6. [Database Schema](#database-schema)
7. [Configuration](#configuration)
8. [Security Considerations](#security-considerations)
9. [Performance Optimization](#performance-optimization)
10. [Error Handling](#error-handling)
11. [Logging](#logging)
12. [Deployment Architecture](#deployment-architecture)

---

## Architecture Overview

The MyAyur Health Chatbot is built on a microservices-oriented architecture with the following layers:

```
┌─────────────────────────────────────────┐
│         Frontend (HTML/CSS/JS)          │
│     Chat Interface with SSE Support     │
└──────────────┬──────────────────────────┘
               │ HTTP/SSE
┌──────────────▼──────────────────────────┐
│         FastAPI Backend                 │
│  ┌──────────────────────────────────┐   │
│  │   AyurvedaExpertSystem          │   │
│  │   - Query Processing            │   │
│  │   - Response Generation         │   │
│  └──────────┬───────────┬──────────┘   │
│             │           │               │
│  ┌──────────▼──┐  ┌─────▼──────────┐   │
│  │ VectorDB    │  │ Groq LLM       │   │
│  │ Service     │  │ (Llama 3.3)    │   │
│  └─────────────┘  └────────────────┘   │
└──────────────┬──────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│      External Services                  │
│  - Qdrant Vector Database              │
│  - Groq API                            │
└─────────────────────────────────────────┘
```

---

## Technology Stack

### Backend
- **FastAPI** (v0.104+): Modern, fast web framework for building APIs
- **Uvicorn**: ASGI server for FastAPI
- **Gunicorn**: Production WSGI/ASGI server
- **Python 3.8+**: Programming language

### AI/ML Services
- **Groq API**: LLM provider (Llama 3.3 70B Versatile)
- **Phi Agent**: Agent framework for LLM interactions
- **Qdrant**: Vector database for semantic search

### Frontend
- **Vanilla JavaScript**: No framework dependencies
- **HTML5/CSS3**: Modern web standards
- **Server-Sent Events (SSE)**: Real-time streaming

### Utilities
- **python-dotenv**: Environment variable management
- **toml**: Configuration file parsing (backward compatibility)
- **Jinja2**: Template engine

---

## System Components

### 1. FastAPI Application (`app.py`)

#### Main Application Instance
```python
app = FastAPI()
application = app  # For Gunicorn
```

#### Middleware
- **CORS Middleware**: Enables cross-origin requests
  - `allow_origins=["*"]`: Configure for production
  - `allow_credentials=True`
  - `allow_methods=["*"]`
  - `allow_headers=["*"]`

#### Static Files & Templates
- Static files mounted at `/static`
- Templates directory: `templates/`
- Jinja2 template engine

### 2. VectorDBService Class

**Purpose**: Manages interactions with Qdrant vector database.

**Key Methods**:
- `__init__(api_url, api_key)`: Initializes Qdrant client
- `search(query, limit=5)`: Performs document search

**Search Algorithm**:
1. Retrieves all documents from collection (up to 1000)
2. Performs keyword-based matching (word overlap scoring)
3. Returns top `limit` results sorted by relevance

**Note**: Current implementation uses simple keyword matching. For production, consider:
- Pre-computed embeddings
- Qdrant's native vector search
- SentenceTransformer models

**Data Structure**:
```python
@dataclass
class DocumentResponse:
    content: str           # Document text
    confidence: float      # Relevance score (0-1)
    metadata: Dict         # Document metadata
    is_doctor_info: bool   # Doctor information flag
```

### 3. AyurvedaExpertSystem Class

**Purpose**: Core intelligence layer that processes queries and generates responses.

**Initialization**:
- Connects to VectorDBService
- Initializes Groq LLM agent
- Configures agent instructions

**Query Processing Flow**:
```
User Query
    │
    ├─→ Keyword Detection
    │   ├─→ Doctor Query → process_doctor_query()
    │   ├─→ Health Query → process_health_query()
    │   └─→ General Query → process_general_query()
    │
    ├─→ Vector DB Search
    │   └─→ Retrieve relevant documents
    │
    ├─→ Context Building
    │   └─→ Combine documents into context
    │
    └─→ LLM Response Generation
        └─→ Stream response to client
```

**Query Types**:

1. **Doctor Queries**: Keywords: `doctor`, `practitioner`, `physician`, `vaidya`
   - Searches for doctor information
   - Filters results by `is_doctor_info` flag
   - Generates doctor recommendations

2. **Health Queries**: Keywords: `treat`, `cure`, `healing`, `medicine`, `therapy`, `disease`, `condition`, `problem`, `pain`
   - Searches for condition information
   - Also searches for related doctors
   - Provides treatment information + doctor recommendations

3. **General Queries**: All other queries
   - General information retrieval
   - Ayurvedic knowledge base queries

**Agent Configuration**:
```python
Agent(
    model=Groq(id="llama-3.3-70b-versatile"),
    stream=True,
    description="Expert Ayurvedic healthcare assistant",
    instructions=[
        "Provide accurate Ayurvedic information based on available documentation",
        "Only recommend doctors that are explicitly mentioned in the documentation",
        "For health issues, explain Ayurvedic treatment approaches and recommend relevant doctors",
        "Be clear when information comes from documentation versus general knowledge"
    ]
)
```

### 4. Frontend Components

#### ChatInterface Class (`script.js`)

**Features**:
- Real-time SSE message streaming
- Auto-resizing textarea
- Loading indicators
- Error handling with retries
- Responsive design

**Key Methods**:
- `initialize()`: Sets up DOM and event listeners
- `handleUserInput()`: Processes user messages
- `sendMessageToServer()`: HTTP POST to `/ask/stream`
- `handleServerResponse()`: Parses SSE stream
- `appendMessage()`: Adds messages to chat UI

**Configuration**:
```javascript
const CHAT_CONFIG = {
    API_URL: "https://myayurbot.azurewebsites.net",
    BOT_NAME: 'MyAyur Health Assistant',
    TYPING_DELAY: 300,
    MAX_RETRIES: 3,
    RETRY_DELAY: 1000,
};
```

---

## API Documentation

### Endpoint: `GET /`

**Description**: Serves the main chat interface.

**Response**: HTML page (`templates/index.html`)

**Status Codes**:
- `200 OK`: Success

---

### Endpoint: `POST /ask/stream`

**Description**: Processes user queries and streams AI responses using Server-Sent Events.

**Request**:
```http
POST /ask/stream
Content-Type: application/json

{
  "question": "What are Ayurvedic treatments for arthritis?"
}
```

**Request Body Schema**:
```python
class Question(BaseModel):
    question: str  # Required, non-empty string
```

**Response**:
- **Content-Type**: `text/event-stream`
- **Format**: Server-Sent Events (SSE)

**SSE Message Format**:
```
data: {"token": "word "}

data: {"token": "next "}

data: {"error": "Error message"}
```

**Response Flow**:
1. Receives question
2. Processes through `AyurvedaExpertSystem`
3. Searches vector database
4. Generates LLM response
5. Streams response word-by-word via SSE

**Status Codes**:
- `200 OK`: Streaming started
- `500 Internal Server Error`: Processing error

**Error Response**:
```json
{"error": "Error processing query: <error message>"}
```

---

## Data Flow

### Complete Request-Response Cycle

```
1. User types question in frontend
   │
2. Frontend sends POST /ask/stream
   │
3. FastAPI receives request
   │
4. AyurvedaExpertSystem.process_query()
   │
   ├─→ Detects query type (doctor/health/general)
   │
   ├─→ VectorDBService.search()
   │   │
   │   ├─→ Connects to Qdrant
   │   ├─→ Retrieves documents
   │   ├─→ Scores by relevance
   │   └─→ Returns top results
   │
   ├─→ Builds context from documents
   │
   ├─→ Generates prompt
   │
   └─→ Groq LLM generates response
       │
5. Response streamed via SSE
   │
6. Frontend receives tokens
   │
7. UI updates in real-time
```

---

## Database Schema

### Qdrant Collection: `myayurhealth_docs`

**Collection Configuration**:
- **Name**: `myayurhealth_docs`
- **Vector Size**: Depends on embedding model (if using vectors)
- **Distance Metric**: Cosine (typical for semantic search)

**Point Structure**:
```json
{
  "id": "<unique_id>",
  "vector": [0.1, 0.2, ...],  // Optional, if using embeddings
  "payload": {
    "text": "Full document content here...",
    "metadata": {
      "type": "doctor|condition|general",
      "title": "Document title",
      "source": "Source information",
      // ... other custom fields
    }
  }
}
```

**Payload Fields**:
- `text` (string, required): Document content for search
- `metadata` (dict, required): Document metadata
  - `type` (string): Document classification
  - Additional fields as needed

**Indexing Strategy**:
- Current: Keyword-based search (simple word overlap)
- Recommended: Vector embeddings with semantic search

---

## Configuration

### Environment Variables

#### Required Variables

**QDRANT_URL**
- **Type**: String (URL)
- **Format**: `https://<instance-id>.<region>.gcp.cloud.qdrant.io`
- **Example**: `https://5b0cccfe-e220-49b7-8f69-2bf1a5a7b7f6.europe-west3-0.gcp.cloud.qdrant.io`
- **Description**: Qdrant instance endpoint

**QDRANT_API_KEY**
- **Type**: String
- **Description**: API key for Qdrant authentication
- **Security**: Store securely, never commit to version control

**GROQ_API_KEY**
- **Type**: String
- **Description**: API key for Groq LLM service
- **Security**: Store securely, never commit to version control

### Configuration Loading Order

1. Environment variables (from `.env` file or system environment)
2. `secrets.toml` file (backward compatibility)
3. Default values (if any)

### Configuration Function

```python
def load_config():
    config = {
        "QDRANT_URL": os.getenv("QDRANT_URL", "<default>"),
        "QDRANT_API_KEY": os.getenv("QDRANT_API_KEY", ""),
        "GROQ_API_KEY": os.getenv("GROQ_API_KEY", "")
    }
    # Fallback to secrets.toml if needed
    return config
```

---

## Security Considerations

### 1. API Keys
- **Never commit** API keys to version control
- Use environment variables or secure secret management
- Rotate keys regularly
- Use Azure Key Vault for production

### 2. CORS Configuration
- **Current**: `allow_origins=["*"]` (permissive)
- **Production**: Restrict to specific domains:
  ```python
  allow_origins=["https://yourdomain.com", "https://www.yourdomain.com"]
  ```

### 3. Input Validation
- FastAPI automatically validates request bodies
- Consider additional sanitization for user queries
- Implement rate limiting for production

### 4. Error Messages
- Avoid exposing sensitive information in error messages
- Log detailed errors server-side
- Return generic messages to clients

### 5. HTTPS
- Always use HTTPS in production
- Configure Azure App Service for HTTPS
- Use SSL certificates

---

## Performance Optimization

### 1. Vector Database
- **Current**: Retrieves all documents (up to 1000) for search
- **Optimization**: Implement proper vector search with embeddings
- **Caching**: Cache frequent queries
- **Indexing**: Ensure proper Qdrant indexes

### 2. LLM Responses
- **Streaming**: Already implemented for better UX
- **Caching**: Consider caching common responses
- **Rate Limiting**: Implement to prevent abuse

### 3. Frontend
- **Lazy Loading**: Load chat interface on demand
- **Message History**: Implement pagination for long conversations
- **Debouncing**: Debounce user input if needed

### 4. Server
- **Workers**: Configure Gunicorn workers based on load
  ```bash
  gunicorn app:application --workers 4 --worker-class uvicorn.workers.UvicornWorker
  ```
- **Connection Pooling**: Reuse database connections
- **Async Operations**: Already using async/await

---

## Error Handling

### Error Types

1. **Vector DB Errors**
   - Connection failures
   - Collection not found
   - Empty collection
   - Search errors

2. **LLM Errors**
   - API key invalid
   - Rate limit exceeded
   - Model unavailable
   - Response generation errors

3. **Application Errors**
   - Invalid request format
   - Missing required fields
   - Internal server errors

### Error Response Format

**SSE Error**:
```
data: {"error": "Error message"}
```

**HTTP Error**:
```json
{
  "detail": "Error description"
}
```

### Error Handling Strategy

- **Graceful Degradation**: Continue operation with limited features if possible
- **User-Friendly Messages**: Don't expose technical details
- **Comprehensive Logging**: Log all errors with context
- **Retry Logic**: Frontend implements retry (3 attempts)

---

## Logging

### Logging Configuration

```python
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
```

### Log Levels

- **INFO**: Normal operations, successful connections
- **WARNING**: Missing configuration, degraded functionality
- **ERROR**: Failures, exceptions

### Logged Events

- Environment variable loading
- Vector DB connection status
- LLM initialization
- Query processing
- Error occurrences

### Production Logging

For Azure deployment:
- Use Azure Application Insights
- Configure structured logging
- Set up log aggregation
- Monitor error rates

---

## Deployment Architecture

### Azure App Service Configuration

**Runtime Stack**:
- Python 3.11 (or latest supported)
- Linux-based App Service Plan

**Startup Command**:
```bash
gunicorn app:application --bind 0.0.0.0:8000 --workers 4 --worker-class uvicorn.workers.UvicornWorker
```

**Application Settings** (Environment Variables):
- `QDRANT_URL`
- `QDRANT_API_KEY`
- `GROQ_API_KEY`
- `PORT` (if different from default)

**Scaling**:
- Configure auto-scaling based on CPU/memory
- Set minimum/maximum instance counts
- Consider Premium plans for better performance

### Deployment Checklist

- [ ] Environment variables configured
- [ ] CORS origins updated for production
- [ ] HTTPS enabled
- [ ] Application Insights configured
- [ ] Health check endpoint (if needed)
- [ ] Logging configured
- [ ] Error monitoring set up
- [ ] Backup strategy in place

---

## Future Enhancements

### Recommended Improvements

1. **Vector Search Enhancement**
   - Implement proper embedding-based search
   - Use SentenceTransformer models
   - Improve relevance scoring

2. **Caching Layer**
   - Redis for query caching
   - Response caching for common queries

3. **Authentication**
   - User authentication
   - API key management
   - Rate limiting per user

4. **Analytics**
   - Query analytics
   - User behavior tracking
   - Performance metrics

5. **Multi-language Support**
   - Internationalization
   - Language detection
   - Multi-language responses

6. **Conversation History**
   - Persistent chat history
   - Context-aware conversations
   - User preferences

---

## Contact & Support

For technical support:
- **Email**: contactus@myayurhealth.com
- **Phone**: +1-612-203-7355

---

**Document Version**: 1.0.0  
**Last Updated**: 2024

