# DeskPilot AI – System Architecture

## 1. Architecture Overview

DeskPilot AI will follow a client-server architecture with a React frontend, a Spring Boot backend and a PostgreSQL database.

The backend will expose REST API endpoints used by the frontend. It will handle authentication, authorization, ticket management, customer conversations, knowledge base processing and AI integrations.

The AI functionality will be integrated into the backend through external AI APIs. The system will use Retrieval-Augmented Generation (RAG) to provide knowledge-based answers using uploaded company documents.

The application will initially be developed as a modular monolith. This means that all backend functionality will be part of one Spring Boot application, organized into separate modules based on responsibilities.

This approach keeps the architecture manageable while allowing future expansion.

## 2. High-Level Architecture

The system consists of the following main components:

- **Frontend:** React application used by administrators, agents and customers.
- **Backend:** Spring Boot application responsible for business logic and API communication.
- **Database:** PostgreSQL used to store application data.
- **Vector Storage:** pgvector extension used to store and search document embeddings.
- **AI Services:** External language model and embedding APIs.
- **Document Processing:** Backend functionality for extracting and preparing uploaded documents.

### Architecture Diagram

```mermaid
flowchart TD
    A[Admin / Agent] --> F[React Frontend]
    C[Customer] --> F

    F -->|REST API / HTTPS| B[Spring Boot Backend]

    B --> S[Spring Security]
    B --> T[Ticket Management]
    B --> K[Knowledge Base]
    B --> AI[AI Service]
    B --> D[(PostgreSQL + pgvector)]

    K --> P[Document Processing]
    P --> D

    AI --> L[LLM API]
    AI --> E[Embedding API]
    AI --> D
```

## 3. Frontend Architecture

### Technologies
- React
- TypeScript
- Vite
- Tailwind CSS

### Responsibilities

The frontend is responsible for displaying the user interface and communicating with the backend through REST API requests.

It will provide separate interfaces based on the user's role.

### Main Application Areas

**Public Customer Interface**
- Submit a support ticket.
- View a ticket through a private tracking link.
- View conversation history.
- Send additional messages.

**Authentication**
- Login page for administrators and agents.
- Store and manage authentication state.
- Handle protected routes.

**Admin Dashboard**
- View support statistics.
- Manage tickets and agents.
- Manage ticket categories.
- Upload and manage knowledge base documents.

**Agent Workspace**
- View assigned tickets.
- Search and filter tickets.
- Update ticket status and priority.
- View customer conversations.
- Review AI suggestions.
- Use the AI Knowledge Assistant.

### Frontend Structure

The frontend will be organized into:
- Components – reusable UI elements.
- Pages – application pages.
- Services – API communication.
- Hooks – reusable React logic.
- Context – shared application state.
- Types – TypeScript interfaces and types.

## 4. Backend Architecture

### Technologies
- Java
- Spring Boot
- Spring Web
- Spring Security
- Spring Data JPA
- Spring Validation

### Responsibilities

The backend is responsible for:
- Handling REST API requests.
- Authenticating users and authorizing access.
- Managing tickets and customer conversations.
- Managing agents and ticket categories.
- Processing knowledge base documents.
- Communicating with external AI APIs.
- Performing semantic searches.
- Managing database operations.

### Backend Modules

**Authentication Module**
- User login.
- Password verification.
- JWT generation and validation.
- Role-based access control.

**User Management Module**
- Manage administrator and agent accounts.
- Assign roles to users.
- Retrieve user information.

**Ticket Management Module**
- Create and retrieve tickets.
- Update ticket status and priority.
- Assign tickets to agents.
- Manage ticket categories.
- Search and filter tickets.

**Conversation Module**
- Store customer and agent messages.
- Retrieve conversation history.
- Send replies.
- Associate messages with tickets.

**Knowledge Base Module**
- Upload PDF and TXT documents.
- Extract document text.
- Split text into smaller chunks.
- Generate embeddings.
- Store document chunks and embeddings.
- Perform semantic searches.

**AI Module**
- Analyze newly created tickets.
- Suggest ticket category and priority.
- Generate ticket summaries.
- Generate draft responses.
- Answer questions using RAG.
- Return references to source documents.

**Analytics Module**
- Calculate ticket statistics.
- Group tickets by status and priority.
- Display unassigned tickets.
- Display tickets by assigned agent.

## 5. Database Architecture

### Technology

PostgreSQL will be used as the primary relational database.

The pgvector extension will provide vector storage and similarity search functionality for the RAG implementation.

### Main Database Entities

**User**
- id
- name
- email
- password
- role
- created_at

**Ticket**
- id
- subject
- description
- customer_name
- customer_email
- status
- priority
- category_id
- assigned_agent_id
- tracking_token
- created_at
- updated_at

**Message**
- id
- ticket_id
- sender_type
- sender_id
- content
- created_at

**Category**
- id
- name
- description

**KnowledgeDocument**
- id
- filename
- file_type
- processing_status
- uploaded_by
- uploaded_at

**DocumentChunk**
- id
- document_id
- content
- chunk_index
- embedding

**AISuggestion**
- id
- ticket_id
- suggestion_type
- suggested_value
- status
- created_at
- reviewed_at
- reviewed_by

### Database Relationships

- One user can be assigned multiple tickets.
- One category can be associated with multiple tickets.
- One ticket can contain multiple messages.
- One ticket can have multiple AI suggestions.
- One knowledge document can contain multiple document chunks.
- One administrator can upload multiple knowledge documents.

## 6. AI Integration Architecture

AI functionality will be integrated through external APIs accessed by the Spring Boot backend.

The frontend will never communicate directly with the AI provider. API keys and AI requests will be managed securely by the backend.

### 6.1. AI Ticket Analysis

When a customer submits a ticket:

1. The backend validates the submitted information.
2. A new ticket is created in the database.
3. The system generates a private tracking token.
4. The backend triggers AI analysis.
5. The AI service analyzes the ticket subject and description.
6. The system generates suggestions for category, priority, summary and draft response.
7. AI suggestions are stored in the database.
8. The agent can review, edit, accept or reject the suggestions.

AI analysis must not block ticket creation. If the AI service is unavailable, the ticket must still be created and remain accessible for manual processing.

### 6.2. Retrieval-Augmented Generation (RAG)

RAG will allow the AI system to answer questions using company knowledge base documents.

**Document Processing Flow**

1. An administrator uploads a PDF or TXT document.
2. The backend extracts text from the document.
3. The extracted text is divided into smaller chunks.
4. An embedding is generated for each chunk.
5. The chunks and embeddings are stored in PostgreSQL using pgvector.

**Question Answering Flow**

1. An agent submits a question through the AI Knowledge Assistant.
2. The backend generates an embedding for the question.
3. pgvector searches for semantically similar document chunks.
4. Relevant chunks are retrieved.
5. The backend sends the question and retrieved context to the LLM API.
6. The LLM generates an answer based on the provided context.
7. The backend returns the answer and references to the source documents.

If relevant information cannot be found, the assistant must indicate that the available knowledge base does not provide sufficient information.

## 7. Authentication and Authorization

Spring Security will be used to protect backend resources.

JWT (JSON Web Token) will be used for authentication between the frontend and backend.

### Roles

**ADMIN**
- Full administrative access.
- Manage agents and categories.
- Manage all tickets.
- Manage knowledge base documents.
- View analytics.

**AGENT**
- Access assigned tickets.
- Manage ticket conversations.
- Update ticket status and priority.
- Review AI suggestions.
- Use the AI Knowledge Assistant.

**CUSTOMER**
- Does not require an account.
- Can submit a ticket through the public form.
- Can access a ticket using its private tracking token.
- Can view and send messages only within that ticket.

Customer tracking tokens must be randomly generated and difficult to guess. Ticket access must be validated by the backend.

## 8. API Communication

The frontend and backend will communicate through REST APIs using JSON.

The backend will expose endpoints organized by resource.

Initial API groups:

- `/api/auth` – authentication.
- `/api/users` – user management.
- `/api/tickets` – ticket management.
- `/api/public/tickets` – public ticket submission and tracking.
- `/api/messages` – ticket conversations.
- `/api/categories` – ticket categories.
- `/api/knowledge-base` – document management.
- `/api/ai` – AI analysis and knowledge assistant.
- `/api/analytics` – dashboard statistics.

The exact endpoints and request/response structures will be defined during backend implementation.

## 9. Error Handling and Reliability

- The backend must validate incoming requests.
- API errors must return appropriate HTTP status codes.
- The frontend must display understandable error messages.
- AI service failures must not prevent manual ticket management.
- Failed document processing must be reported to the administrator.
- Database operations must preserve data consistency.
- Sensitive configuration values must be stored in environment variables.

## 10. Testing Strategy

### Backend Testing
- JUnit for unit tests.
- Mockito for mocking dependencies.
- Spring Boot Test for integration tests.

### Frontend Testing
- Vitest for unit tests.
- React Testing Library for component tests.

### Main Testing Areas
- Authentication and authorization.
- Ticket creation and management.
- Customer tracking access.
- Message creation and retrieval.
- Knowledge document processing.
- AI suggestion generation and review.
- RAG retrieval and source references.
- Error handling.

## 11. Deployment and Infrastructure

Docker Compose will be used to run the application services locally.

Initial services:

- Frontend – React application.
- Backend – Spring Boot application.
- Database – PostgreSQL with pgvector extension.

Uploaded documents will initially be stored using local persistent storage.

Environment variables will be used for:
- Database connection details.
- JWT secret.
- AI provider API key.
- AI model configuration.

Docker volumes will be used to preserve database data and uploaded documents.

## 12. Future Improvements

The architecture should allow future extensions such as:
- Email notifications and integrations.
- Customer-facing AI chatbot.
- Automated ticket assignment.
- Additional AI-powered workflows.
- External CRM integrations.
- Cloud document storage.
- Multi-tenant architecture.
- Background job processing and message queues.
