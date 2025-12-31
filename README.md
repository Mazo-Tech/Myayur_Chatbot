# MyAyur Health Chatbot

A sophisticated AI-powered healthcare chatbot application designed to provide Ayurvedic health information and connect users with healthcare practitioners. Built with FastAPI, integrated with Qdrant vector database, and powered by Groq's LLM for intelligent, context-aware responses.

## 🌟 Features

- **AI-Powered Conversations**: Real-time streaming responses using Groq's Llama 3.3 70B model
- **Vector Database Search**: Intelligent document retrieval using Qdrant for accurate, context-aware answers
- **Doctor Recommendations**: Smart matching of health queries with relevant Ayurvedic practitioners
- **Streaming Responses**: Server-Sent Events (SSE) for real-time, word-by-word response streaming
- **Modern UI**: Clean, responsive chat interface with smooth animations
- **Azure Ready**: Configured for deployment on Azure App Service
- **CORS Enabled**: Cross-origin support for flexible frontend integration

## 📋 Prerequisites

- Python 3.8 or higher
- Qdrant Cloud account (or self-hosted Qdrant instance)
- Groq API key
- Azure account (for deployment)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Myayur_Azure_Deploy-main
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
QDRANT_URL=https://your-qdrant-instance.qdrant.io
QDRANT_API_KEY=your-qdrant-api-key
GROQ_API_KEY=your-groq-api-key
```

Alternatively, you can use a `secrets.toml` file (for backward compatibility):

```toml
QDRANT_URL = "https://your-qdrant-instance.qdrant.io"
QDRANT_API_KEY = "your-qdrant-api-key"
GROQ_API_KEY = "your-groq-api-key"
```

### 4. Run the Application

#### Development Mode

```bash
python app.py
```

The application will be available at `http://localhost:3000`

#### Production Mode (using Gunicorn)

```bash
gunicorn app:application --bind 0.0.0.0:3000 --workers 4 --worker-class uvicorn.workers.UvicornWorker
```

## 📁 Project Structure

```
Myayur_Azure_Deploy-main/
├── app.py                 # Main FastAPI application
├── requirements.txt       # Python dependencies
├── .env                  # Environment variables (create this)
├── static/
│   ├── script.js         # Frontend JavaScript
│   └── styles.css        # CSS styles
└── templates/
    └── index.html        # Main HTML template
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `QDRANT_URL` | Qdrant instance URL | Yes |
| `QDRANT_API_KEY` | Qdrant API key | Yes |
| `GROQ_API_KEY` | Groq API key for LLM | Yes |

### Qdrant Collection

The application expects a Qdrant collection named `myayurhealth_docs` with the following structure:
- **Collection Name**: `myayurhealth_docs`
- **Payload Fields**:
  - `text`: Document content
  - `metadata`: Dictionary containing document metadata
    - `type`: Document type (e.g., "doctor", "condition", "general")
    - Other custom metadata fields

## 🌐 API Endpoints

### `GET /`
Serves the main chat interface HTML page.

### `POST /ask/stream`
Streams AI responses to user queries.

**Request Body:**
```json
{
  "question": "What Ayurvedic treatments are available for arthritis?"
}
```

**Response:**
Server-Sent Events (SSE) stream with JSON messages:
```json
{"token": "word "}
```

## 🎨 Frontend Configuration

Update the API URL in `static/script.js`:

```javascript
const CHAT_CONFIG = {
    API_URL: "https://your-deployment-url.azurewebsites.net",
    // ... other config
};
```

## 🚢 Azure Deployment

### Prerequisites
- Azure App Service instance
- Application Insights (optional, for monitoring)

### Deployment Steps

1. **Set Environment Variables in Azure Portal:**
   - Navigate to your App Service → Configuration → Application Settings
   - Add the following:
     - `QDRANT_URL`
     - `QDRANT_API_KEY`
     - `GROQ_API_KEY`

2. **Deploy using Azure CLI:**
   ```bash
   az webapp up --name <your-app-name> --resource-group <your-resource-group> --runtime "PYTHON:3.11"
   ```

3. **Or deploy via Git:**
   ```bash
   git push azure main
   ```

### Azure-Specific Configuration

The application uses `gunicorn` for production deployment. Ensure your `startup.sh` or Azure configuration includes:

```bash
gunicorn app:application --bind 0.0.0.0:8000 --workers 4 --worker-class uvicorn.workers.UvicornWorker
```

## 🧪 Testing

### Test the API Endpoint

```bash
curl -X POST "http://localhost:3000/ask/stream" \
  -H "Content-Type: application/json" \
  -d '{"question": "Tell me about Ayurvedic medicine"}'
```

### Test the Frontend

1. Start the server: `python app.py`
2. Open `http://localhost:3000` in your browser
3. Type a question in the chat interface

## 📝 Usage Examples

### Example Queries

- **Doctor Search**: "Find me a doctor specializing in digestive disorders"
- **Health Information**: "What are Ayurvedic treatments for diabetes?"
- **General Questions**: "Explain the concept of doshas in Ayurveda"

## 🛠️ Troubleshooting

### Common Issues

1. **Vector DB Connection Error**
   - Verify `QDRANT_URL` and `QDRANT_API_KEY` are correct
   - Ensure the collection `myayurhealth_docs` exists
   - Check network connectivity to Qdrant instance

2. **Groq API Errors**
   - Verify `GROQ_API_KEY` is valid
   - Check API rate limits
   - Ensure sufficient API credits

3. **Empty Responses**
   - Verify documents exist in Qdrant collection
   - Check collection has points with matching content
   - Review search query keywords

4. **CORS Issues**
   - Update `allow_origins` in `app.py` for production
   - Ensure frontend URL matches allowed origins

## 📞 Support

For assistance, contact:
- **Email**: contactus@myayurhealth.com
- **Phone**: +1-612-203-7355

## 📄 License

[Specify your license here]

## 🤝 Contributing

[Add contribution guidelines if applicable]

## 🔄 Version History

- **v1.0.0**: Initial release with FastAPI, Qdrant, and Groq integration

---

For detailed technical documentation, see [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)

