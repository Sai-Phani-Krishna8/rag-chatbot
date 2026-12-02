# 🤖 Mini RAG Chatbot

A lightweight **Retrieval-Augmented Generation (RAG) Chatbot** built using **Node.js, Supabase, Google Gemini API, and Tailwind CSS**.

This project enables users to upload documents, convert their content into vector embeddings, store them in a Supabase database, and retrieve relevant information using semantic search.

By combining document retrieval with Google's Gemini AI, the chatbot generates context-aware responses based on the information available in the uploaded documents.

---

## 🚀 Features

- 📄 **Document Ingestion:** Upload and process documents for knowledge retrieval.
- ✂️ **Text Chunking:** Split large documents into smaller, manageable chunks.
- 🧠 **Vector Embeddings:** Convert text into numerical vector representations.
- 🗄️ **Vector Database:** Store embeddings using Supabase PostgreSQL and pgvector.
- 🔍 **Semantic Search:** Retrieve relevant information based on the meaning of user queries.
- 🤖 **AI-Powered Responses:** Generate intelligent responses using Google Gemini.
- 💬 **Context-Aware Chatbot:** Answer questions using retrieved document content.
- 🎨 **Responsive UI:** Build a modern and responsive interface using Tailwind CSS.
- 🧩 **Modular Architecture:** Maintainable and reusable project structure.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML | Application structure |
| CSS | Styling |
| Tailwind CSS | Responsive frontend styling |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Supabase | Database and backend services |
| PostgreSQL | Relational database |
| pgvector | Vector storage and similarity search |
| Google Gemini API | AI-powered response generation |

---

## 🧠 How It Works

This chatbot follows a Retrieval-Augmented Generation (RAG) architecture.

### RAG Workflow

1. **Document Upload:** Users upload documents containing relevant information.
2. **Text Extraction:** Extract readable text from uploaded documents.
3. **Text Chunking:** Divide the extracted content into smaller chunks.
4. **Embedding Generation:** Convert each chunk into vector embeddings.
5. **Vector Storage:** Store embeddings and document content in Supabase.
6. **User Query:** Users submit questions through the chatbot interface.
7. **Query Embedding:** Convert the question into a vector embedding.
8. **Semantic Search:** Search Supabase for the most relevant document chunks.
9. **Context Retrieval:** Retrieve relevant information from the database.
10. **AI Response:** Send the retrieved context to Gemini to generate an answer.
11. **Display Response:** Show the generated answer in the chatbot interface.

### Architecture

```text
             USER
              |
              v
       FRONTEND (Tailwind CSS)
              |
              v
        NODE.JS BACKEND
              |
       -----------------
       |               |
       v               v
 DOCUMENT UPLOAD    USER QUERY
       |               |
       v               v
 TEXT EXTRACTION   QUERY EMBEDDING
       |               |
       v               v
 TEXT CHUNKING     SEMANTIC SEARCH
       |               |
       v               v
 EMBEDDING         SUPABASE
 GENERATION        VECTOR DATABASE
       |               |
       v               v
 SUPABASE         RETRIEVED CONTEXT
 VECTOR DATABASE       |
                       v
                GOOGLE GEMINI
                       |
                       v
                 AI RESPONSE
                       |
                       v
                 CHAT INTERFACE
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/mini-rag-chatbot.git

cd mini-rag-chatbot
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
GEMINI_API_KEY=your_google_gemini_api_key
```

Replace the placeholder values with your actual credentials.

**Security Note:** Never upload your `.env` file or expose your Supabase service role key and Gemini API key in frontend code or public repositories.

### 4. Configure Supabase

1. Create a project in Supabase.
2. Enable the pgvector extension.
3. Create the required database tables.
4. Configure the vector similarity search function.
5. Set up appropriate database permissions.

### 5. Run the Application

```bash
npm run dev
```

*Make sure the command matches the scripts configured in your `package.json`.*

---

## 🔑 Required Services

| Service | Purpose |
|---|---|
| Supabase | Database and vector storage |
| Google AI Studio | Gemini API access |

### Useful Documentation

- [Supabase Documentation](https://supabase.com/docs)
- [Google AI Studio](https://aistudio.google.com/)
- [Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [pgvector Documentation](https://github.com/pgvector/pgvector)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Node.js Documentation](https://nodejs.org/docs/latest/api/)

---

## 🎯 Use Cases

- Personal document question-answering systems.
- AI-powered PDF assistants.
- Company knowledge-base chatbots.
- Educational document assistants.
- Technical documentation search.
- Intelligent information retrieval systems.

---

## 📚 Key Concepts Learned

- Retrieval-Augmented Generation (RAG).
- Vector embeddings and semantic similarity.
- Text chunking and document ingestion.
- PostgreSQL and Supabase.
- pgvector and vector similarity search.
- Large Language Models (LLMs).
- Prompt engineering.
- Frontend development with Tailwind CSS.
- Backend development with Node.js.
- AI application integration using Gemini API.

---
