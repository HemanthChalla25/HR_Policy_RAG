# 📘 HR Policy RAG Assistant

An AI-powered **HR Policy Assistant** built using **Retrieval-Augmented Generation (RAG)**. It allows users to ask questions about HR policies and receive relevant, context-based answers from uploaded company documents.

The application uses Google's Gemini models for AI-powered responses and ChromaDB for vector-based document retrieval.

## 🚀 Project Overview

The HR Policy RAG Assistant helps employees quickly find information from HR policy documents without manually searching through lengthy files.

Users can ask questions related to:

- Annual Leave Policies
- Work From Home Policies
- Salary and Payroll Information
- Employee Benefits
- Expense Reimbursement
- Other HR-related policies

The system retrieves relevant document sections and uses them to generate answers.

## ✨ Features

- **AI-Powered Question Answering:** Ask HR-related questions in natural language.
- **RAG Architecture:** Generates answers using retrieved policy information.
- **Document Support:** Supports PDF, DOCX, TXT, and Markdown documents.
- **Vector Database:** Uses ChromaDB to store and retrieve document embeddings.
- **Gemini Integration:** Uses Google's Gemini models for response generation.
- **Source References:** Displays retrieved document sections with relevance information.
- **Re-index Documents:** Refresh the knowledge base when documents are updated.
- **Interactive Chat Interface:** Built using Streamlit.
- **Chat Management:** Clear chat history and start a new conversation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Streamlit | User interface |
| Google Gemini | LLM for answer generation |
| ChromaDB | Vector database |
| Embeddings | Semantic document retrieval |
| RAG | Retrieval-Augmented Generation |

## 🏗️ Project Architecture

1. **Document Loading:** Load HR policy documents in PDF, DOCX, TXT, or MD format.
2. **Text Processing:** Extract and prepare document content.
3. **Chunking:** Divide documents into smaller text sections.
4. **Embedding Generation:** Convert text chunks into vector embeddings.
5. **Vector Storage:** Store embeddings in ChromaDB.
6. **Question Processing:** Accept user questions through Streamlit.
7. **Semantic Retrieval:** Retrieve the most relevant document chunks.
8. **Answer Generation:** Use Gemini to generate answers based on retrieved context.
9. **Source Display:** Show the retrieved policy sections to the user.

## 📂 Project Structure

```text
HR_Policy_RAG/
│
├── app.py
├── config.py
├── ingest.py
├── rag.py
├── requirements.txt
├── .env.example
├── .gitignore
├── .python-version
│
├── data/
│   └── hr_policy/
│
└── chroma_db/
```

*Note: This is the intended project structure based on the application imports and configuration. Keep only the files and folders that exist in your actual repository.*

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the project folder

```bash
cd HR_Policy_RAG
```

### Step 3: Create a virtual environment

```bash
python -m venv .venv
```

### Step 4: Activate the virtual environment

For Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 5: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure API Key

Create a `.env` file in the project root directory.

```env
GEMINI_API_KEY=your_gemini_api_key
```

Keep your API key private. Never upload your `.env` file to GitHub.

### Step 7: Add HR policy documents

Place your HR policy documents inside the configured data directory.

Supported formats:
- PDF
- DOCX
- TXT
- MD

### Step 8: Run the application

```bash
streamlit run app.py
```

The application will open in your browser.

## 💡 Example Questions

- How many annual leave days do employees receive?
- What is the work-from-home policy?
- When is monthly salary paid?
- What documents are needed for expense reimbursement?

## 🎯 Learning Outcomes

Through this project, I gained practical knowledge of:

- Generative AI applications
- Retrieval-Augmented Generation (RAG)
- LLM integration
- Text embeddings
- Semantic search
- Vector databases
- Document processing
- Prompt engineering
- Building AI applications with Streamlit

## 🔮 Future Enhancements

- Support for additional document formats.
- Improved retrieval accuracy.
- Conversation memory.
- User authentication.
- Document upload directly through the interface.
- Advanced RAG evaluation and monitoring.

## 👨‍💻 Author

**Challa Hemanth**

Aspiring Generative AI Developer | Python | Machine Learning | RAG | LLMs

---

⭐ If you find this project interesting, consider giving the repository a star!
