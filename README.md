# RAG-based-AI-Teaching-Assistant - Setup & Testing Guide

## Prerequisites

- Python 3.13 (or 3.8+)
- Node.js 16+ and npm
- Groq API Key (get one at https://console.groq.com/)

## Step 1: Backend Setup

### 1.1 Activate Virtual Environment

```bash
cd /Users/g.o.a.t/Desktop/Project
source venv/bin/activate
```

### 1.2 Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 1.3 Set Up Environment Variables

Create a `.env` file in the project root (if it doesn't exist):

```bash
cd /Users/g.o.a.t/Desktop/Project
echo "GROQ_API_KEY=your_groq_api_key_here" > .env
```

Replace `your_groq_api_key_here` with your actual Groq API key from https://console.groq.com/

### 1.4 Start Backend Server

```bash
cd backend
uvicorn main:app --reload
```

The backend will start on `http://127.0.0.1:8000`

You should see:
```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process
INFO:     Started server process
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

## Step 2: Frontend Setup

### 2.1 Install Node Dependencies

Open a **new terminal window** (keep backend running):

```bash
cd /Users/g.o.a.t/Desktop/Project/Frontend
npm install
```

### 2.2 Start Frontend Development Server

```bash
npm run dev
```

The frontend will start on `http://localhost:5173` (or another port if 5173 is busy)

You should see:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

## Step 3: Testing the Application

### 3.1 Open the Application

Open your browser and navigate to: `http://localhost:5173`

### 3.2 Test PDF Upload

1. **Upload a PDF:**
   - Click "Browse Files" or drag & drop a PDF file
   - Wait for the success message: "PDF [filename] uploaded successfully!"

2. **Verify Backend:**
   - Check the backend terminal - you should see the upload being processed
   - The PDF will be chunked, embedded, and stored in `backend/data/SML/`

### 3.3 Test Question & Answer with Different Styles

1. **Select Explanation Style:**
   - Choose one of: **Beginner**, **Exam**, or **Teacher**

2. **Ask a Question:**
   - Type a question about the uploaded PDF content
   - Click Send or press Enter
   - Wait for the response (shows "Thinking..." while processing)

3. **Test All Three Styles:**
   - Ask the same question with different explanation styles
   - Notice how the answers differ in tone and structure:
     - **Beginner**: Simple, everyday language
     - **Exam**: Concise, key points focused
     - **Teacher**: Step-by-step, detailed explanations

### 3.4 Example Test Questions

- "What is the main topic of this document?"
- "Explain the key concepts"
- "Summarize the important points"
- "What are the main conclusions?"

## Step 4: Verify Everything Works

### ✅ Checklist

- [ ] Backend server running on port 8000
- [ ] Frontend server running on port 5173
- [ ] PDF uploads successfully
- [ ] Questions return answers
- [ ] Different explanation styles produce different response styles
- [ ] No CORS errors in browser console
- [ ] No errors in backend terminal

## Troubleshooting

### Backend Issues

**Error: Module not found**
```bash
# Make sure virtual environment is activated
source venv/bin/activate
pip install -r requirements.txt
```

**Error: GROQ_API_KEY not found**
- Check that `.env` file exists in project root
- Verify the API key is correct
- Restart the backend server after creating/updating `.env`

**Error: Port 8000 already in use**
```bash
# Use a different port
uvicorn main:app --reload --port 8001
# Then update CORS in main.py to include the new port
```

### Frontend Issues

**Error: Cannot connect to backend**
- Verify backend is running on `http://127.0.0.1:8000`
- Check browser console for CORS errors
- Ensure CORS middleware is configured in `backend/main.py`

**Error: npm install fails**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### API Testing (Optional)

You can also test the API directly using curl:

**Upload PDF:**
```bash
curl -X POST "http://127.0.0.1:8000/upload/SML" \
  -F "file=@/path/to/your/file.pdf"
```

**Ask Question:**
```bash
curl -X POST "http://127.0.0.1:8000/ask" \
  -H "Content-Type: application/json" \
  -d '{
    "course": "SML",
    "question": "What is this document about?",
    "explanation_style": "beginner"
  }'
```

## Project Structure

```
Project/
├── backend/
│   ├── main.py          # FastAPI app with endpoints
│   ├── qa.py            # RAG Q&A logic with explanation styles
│   ├── ingest.py         # PDF processing & indexing
│   ├── vectorstore.py   # FAISS vector store management
│   ├── llm.py           # Groq LLM configuration
│   ├── schemas.py       # Pydantic models
│   └── data/            # Stored vector indices
├── Frontend/
│   └── src/
│       └── App.tsx      # React UI with style selector
└── .env                 # Environment variables (create this)
```

## Next Steps

- Upload different PDFs and test with various questions
- Experiment with the three explanation styles
- Check the backend logs to see RAG retrieval in action
- View the vector store files in `backend/data/SML/` after uploading

Happy testing! 🚀

# RAG-based-AI-Teaching-Assistant-
