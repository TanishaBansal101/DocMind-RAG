# DocMind – RAG-Based Document Chat Application

DocMind is an AI-powered document chat application that allows users to upload documents and ask questions about their content using natural language.

It uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from uploaded documents and generate context-aware answers using an AI language model.

Instead of manually searching through lengthy documents, users can interact with their files through a simple chat interface.

## Features

- **User Authentication:** Secure registration and login using JWT-based authentication.
- **Document Upload:** Upload and manage documents through the application.
- **Document Processing:** Extract text from uploaded documents and divide it into smaller chunks.
- **AI-Powered Question Answering:** Ask questions about uploaded documents and receive AI-generated answers.
- **RAG-Based Retrieval:** Retrieve relevant document content using vector similarity search.
- **Vector Storage:** Store document embeddings using PostgreSQL and pgvector.
- **Source Citations:** Display relevant document references, page numbers, and content snippets.
- **Conversation Management:** Maintain chat conversations and conversation history.
- **Document Search:** Find relevant document sections using similarity-based search.
- **User-Based Document Isolation:** Ensure document retrieval is scoped to the authenticated user.

## Technology Stack

### Backend
- Java 21
- Spring Boot
- Spring AI
- Spring Security
- Spring Data JPA
- JWT Authentication
- Maven

### Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS
- Zustand
- Axios
- React Router
- Framer Motion

### Database and AI
- PostgreSQL
- pgvector
- OpenAI API
- OpenAI Embeddings
- Docker

## How It Works

DocMind follows a Retrieval-Augmented Generation (RAG) workflow.

1. **Document Upload:** The user uploads a document through the frontend.
2. **Text Extraction:** The backend extracts text from the uploaded document.
3. **Text Chunking:** Extracted text is divided into smaller chunks for efficient processing.
4. **Embedding Generation:** The application generates vector embeddings for the document chunks.
5. **Vector Storage:** Embeddings and associated metadata are stored in PostgreSQL using pgvector.
6. **Question Processing:** The user asks a question through the chat interface.
7. **Similarity Search:** The backend retrieves the most relevant document chunks using vector similarity search.
8. **AI Response Generation:** Retrieved content is provided to the AI model to generate a relevant response.
9. **Source References:** Relevant document information is returned along with the answer.

## Project Structure

```text
DocMind/
│
├── src/
│   ├── main/
│   │   ├── java/com/substring/docmind/
│   │   │   ├── config/          # Application configuration
│   │   │   ├── controller/      # REST API controllers
│   │   │   ├── dto/              # Data transfer objects
│   │   │   ├── entity/           # Database entities
│   │   │   ├── exception/        # Exception handling
│   │   │   ├── repository/       # Database repositories
│   │   │   └── service/          # Business logic and RAG services
│   │   │
│   │   └── resources/            # Application configuration files
│   │
│   └── test/                     # Backend tests
│
├── frontend/
│   ├── docmind-frontend/
│   │   ├── public/
│   │   └── src/
│   │       ├── components/       # Reusable UI components
│   │       ├── pages/            # Login and registration pages
│   │       ├── services/         # API integration
│   │       ├── store/            # State management
│   │       └── types/            # TypeScript types
│   │
│   └── screenshots/              # Application screenshots
│
├── docs/                          # Project documentation
├── docker-compose.yml             # PostgreSQL container setup
├── init.sql                       # Database initialization
├── pom.xml                        # Maven dependencies
└── README.md
```

## Prerequisites

Make sure the following tools are installed:

- Java 21 or later
- Node.js and npm
- Maven (or use the included Maven wrapper)
- Docker Desktop
- OpenAI API Key

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/DocMind-RAG.git
cd DocMind-RAG
```

### 2. Start PostgreSQL with pgvector

Make sure Docker Desktop is running.

```bash
docker compose up -d
```

This starts a PostgreSQL database with pgvector enabled.

Default local database configuration:

- Database: `docmind`
- Username: `postgres`
- Password: `postgres`
- Port: `5434`

### 3. Configure the Backend

Set your OpenAI API key as an environment variable.

PowerShell:

```powershell
$env:OPENAI_API_KEY="your-openai-api-key"
```

Configure the JWT secret before running the application:

```powershell
$env:JWT_SECRET="your-secure-secret"
```

The backend configuration is available in:

```text
src/main/resources/application-dev.yml
```

Update database and AI configuration if required.

### 4. Run the Backend

From the project root directory:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

The backend runs at:

```text
http://localhost:8081
```

### 5. Run the Frontend

Open another terminal:

```bash
cd frontend/docmind-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Application API

The backend provides REST APIs for:

- User registration and authentication
- Document upload and management
- Document-based question answering
- Similarity-based document search
- Conversation management

The frontend communicates with the backend through REST APIs.

## RAG Architecture

```text
          User
            |
            v
      Upload Document
            |
            v
       Text Extraction
            |
            v
        Text Chunking
            |
            v
   Embedding Generation
            |
            v
    PostgreSQL + pgvector
            |
            |
       User Question
            |
            v
      Similarity Search
            |
            v
   Retrieve Relevant Chunks
            |
            v
       OpenAI LLM
            |
            v
     Generated Answer
            |
            v
     Source References
```

## Future Improvements

- Support for additional document formats.
- Improved document processing and retrieval.
- Enhanced chat experience.
- Advanced search and filtering.
- Performance optimization and scalability.

---

**DocMind – Making document interaction smarter with AI.**
