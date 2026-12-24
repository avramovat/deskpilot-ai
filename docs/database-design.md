
# DeskPilot AI – Database Design

## 1. Overview

This document describes the database structure of DeskPilot AI, an AI-powered customer support management platform.

The database uses PostgreSQL and consists of five main entities:

- User
- Ticket
- TicketMessage
- Category
- KnowledgeDocument

The database is designed to support ticket management, customer communication, agent assignment, ticket categorization, and AI-powered knowledge assistance.

## 2. Database Entities

### 2.1 User

Stores information about system users, including administrators and support agents.

| Field | Data Type | Constraints | Description |
|---|---|---|---|
| id | BIGINT | PK | Unique user identifier |
| full_name | VARCHAR(100) | NOT NULL | Full name |
| email | VARCHAR(150) | UNIQUE, NOT NULL | Email address |
| password_hash | VARCHAR(255) | NOT NULL | Hashed password |
| role | VARCHAR(20) | NOT NULL | ADMIN or AGENT |
| is_active | BOOLEAN | NOT NULL | Account status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update timestamp |

### 2.2 Ticket

Stores customer support requests and their current information.

| Field | Data Type | Constraints | Description |
|---|---|---|---|
| id | BIGINT | PK | Unique ticket identifier |
| subject | VARCHAR(200) | NOT NULL | Ticket subject |
| description | TEXT | NOT NULL | Problem description |
| customer_name | VARCHAR(100) | NOT NULL | Customer name |
| customer_email | VARCHAR(150) | NOT NULL | Customer email |
| status | VARCHAR(30) | NOT NULL | Ticket status |
| priority | VARCHAR(20) | NOT NULL | Ticket priority |
| category_id | BIGINT | FK, NULL | Associated category |
| assigned_agent_id | BIGINT | FK, NULL | Assigned support agent |
| created_at | TIMESTAMPTZ | NOT NULL | Creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update timestamp |

Possible status values:
- OPEN
- IN_PROGRESS
- WAITING
- RESOLVED
- CLOSED

Possible priority values:
- LOW
- MEDIUM
- HIGH
- URGENT

### 2.3 TicketMessage

Stores messages exchanged between customers and support agents within a ticket.

| Field | Data Type | Constraints | Description |
|---|---|---|---|
| id | BIGINT | PK | Unique message identifier |
| ticket_id | BIGINT | FK, NOT NULL | Associated ticket |
| sender_user_id | BIGINT | FK, NULL | User who sent the message |
| sender_type | VARCHAR(20) | NOT NULL | CUSTOMER, AGENT or ADMIN |
| content | TEXT | NOT NULL | Message content |
| is_internal | BOOLEAN | NOT NULL | Indicates an internal note |
| created_at | TIMESTAMPTZ | NOT NULL | Message timestamp |

The sender_user_id is nullable because customers can submit messages without having a registered account.

### 2.4 Category

Stores categories used to organize and classify support tickets.

| Field | Data Type | Constraints | Description |
|---|---|---|---|
| id | BIGINT | PK | Unique category identifier |
| name | VARCHAR(100) | UNIQUE, NOT NULL | Category name |
| description | TEXT | NULL | Category description |
| is_active | BOOLEAN | NOT NULL | Category status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation timestamp |

### 2.5 KnowledgeDocument

Stores knowledge documents used by the AI Assistant to provide context-aware answers through Retrieval-Augmented Generation (RAG).

| Field | Data Type | Constraints | Description |
|---|---|---|---|
| id | BIGINT | PK | Unique document identifier |
| title | VARCHAR(200) | NOT NULL | Document title |
| description | TEXT | NULL | Document description |
| source_type | VARCHAR(20) | NOT NULL | FILE, URL or MANUAL |
| source_reference | VARCHAR(500) | NULL | File path or source reference |
| content | TEXT | NULL | Extracted or manually entered content |
| status | VARCHAR(20) | NOT NULL | Processing status |
| uploaded_by | BIGINT | FK, NOT NULL | User who uploaded the document |
| created_at | TIMESTAMPTZ | NOT NULL | Creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update timestamp |

Possible document status values:
- UPLOADED
- PROCESSING
- READY
- FAILED
- ARCHIVED

## 3. Relationships

The database contains the following relationships:

1. User – Ticket (1:N): One agent can be assigned multiple tickets. Each ticket can have zero or one assigned agent.
2. Category – Ticket (1:N): One category can contain multiple tickets. Each ticket can have zero or one category.
3. Ticket – TicketMessage (1:N): One ticket can contain multiple messages. Each message belongs to one ticket.
4. User – TicketMessage (1:N): One user can send multiple messages. Customer messages can have no associated system user.
5. User – KnowledgeDocument (1:N): One user can upload multiple knowledge documents. Each document is associated with one uploader.

## 4. Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ TICKETS : "assigned to"
    CATEGORIES o|--o{ TICKETS : "categorizes"
    TICKETS ||--o{ TICKET_MESSAGES : "contains"
    USERS o|--o{ TICKET_MESSAGES : "sends"
    USERS ||--o{ KNOWLEDGE_DOCUMENTS : "uploads"

    USERS {
        BIGINT id PK
        VARCHAR full_name
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR role
        BOOLEAN is_active
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    TICKETS {
        BIGINT id PK
        VARCHAR subject
        TEXT description
        VARCHAR customer_name
        VARCHAR customer_email
        VARCHAR status
        VARCHAR priority
        BIGINT category_id FK
        BIGINT assigned_agent_id FK
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    TICKET_MESSAGES {
        BIGINT id PK
        BIGINT ticket_id FK
        BIGINT sender_user_id FK
        VARCHAR sender_type
        TEXT content
        BOOLEAN is_internal
        TIMESTAMPTZ created_at
    }

    CATEGORIES {
        BIGINT id PK
        VARCHAR name
        TEXT description
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    KNOWLEDGE_DOCUMENTS {
        BIGINT id PK
        VARCHAR title
        TEXT description
        VARCHAR source_type
        VARCHAR source_reference
        TEXT content
        VARCHAR status
        BIGINT uploaded_by FK
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }
```

## 5. Database Constraints and Rules

- Every entity has a primary key.
- User email addresses must be unique.
- Category names must be unique.
- Foreign keys maintain referential integrity.
- A ticket can exist without an assigned agent or category.
- Customer messages do not require a registered user account.
- User passwords must be stored as secure hashes, never as plain text.
- User roles, ticket statuses, priorities and document statuses must use predefined values.
- Only users with the AGENT role can be assigned to tickets.
- Only ADMIN and AGENT users can upload knowledge documents.

## 6. Future Extensions

The database structure can be extended to support additional AI functionality.

Potential future entities include:

- KnowledgeChunk – stores document chunks used for RAG retrieval.
- DocumentEmbedding – stores vector embeddings for semantic search.
- AIInteraction – stores AI-generated suggestions and interactions.
- AuditLog – records important system activities.

These entities are not part of the initial database model and can be introduced when implementing the corresponding functionality.

## 7. Technology

- Database: PostgreSQL
- Backend: Java and Spring Boot
- ORM: Spring Data JPA / Hibernate
- Database management: Docker
