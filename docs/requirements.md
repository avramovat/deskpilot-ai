# DeskPilot AI – Functional Requirements

## 1. Project Overview

DeskPilot AI is an AI-powered customer support management platform designed to help support teams manage tickets, customer conversations and company knowledge.

The system will use AI to assist agents with ticket categorization, priority estimation, ticket summarization, response suggestions and knowledge-based answers.

The platform will provide separate interfaces for administrators, support agents and customers. Customers will be able to submit support tickets and communicate with agents through a private ticket tracking page, without creating an account.

## 2. User Roles

### Admin
- Manage agent accounts.
- View and manage all tickets.
- Assign tickets to agents.
- Manage ticket categories.
- Manage knowledge base documents.
- View support analytics.

### Agent
- View assigned tickets.
- Update ticket status and priority.
- Reply to customer messages.
- Search and filter tickets.
- View ticket conversation history.
- Use AI-generated ticket analysis and response suggestions.
- Access the AI knowledge assistant.

### Customer
- Submit a support ticket through a public form.
- Access their ticket through a private tracking link.
- View ticket status and conversation history.
- Send additional messages to the support agent.
- Receive replies through the ticket tracking page.

## 3. Ticket Management

Each ticket must include:
- Unique ID.
- Subject.
- Description.
- Customer name.
- Customer email.
- Status.
- Priority.
- Category.
- Assigned agent.
- Creation date.
- Last updated date.

### Ticket Statuses
- OPEN
- IN_PROGRESS
- WAITING
- RESOLVED
- CLOSED

### Ticket Priorities
- LOW
- MEDIUM
- HIGH
- URGENT

### Ticket Creation
- Customers must provide a subject, description, name and email address when submitting a ticket.
- New tickets must have the following initial values:
  - Status: OPEN
  - Priority: MEDIUM
  - Category: Unclassified
  - Assigned agent: None
- The system must generate a unique, unpredictable tracking link for each ticket.
- Ticket creation must not depend on the availability of the AI service.

### Ticket Conversation
- Customers and agents must be able to exchange messages within a ticket.
- Each message must include its author, content and creation timestamp.
- Customers must only be able to access their own ticket through its tracking link.
- Agents must be able to view the complete conversation history.
- New customer messages must be visible to the assigned agent.
- Agents must be able to send replies through the ticket management interface.

## 4. Authentication and Authorization

- Users must be able to log in.
- The system must support ADMIN and AGENT roles.
- Access to protected resources must depend on the user's role.
- Passwords must be securely hashed.
- Only administrators can manage agent accounts and knowledge base documents.
- Agents can access and manage tickets according to their permissions.
- Customers do not need an account to submit or track a ticket.

## 5. Knowledge Base

- Admins can upload PDF and TXT documents.
- Admins can view and delete documents.
- The system must extract text from uploaded documents.
- Extracted text must be split into smaller chunks.
- The system must generate and store embeddings for document chunks.
- The system must support semantic search over the knowledge base.
- Deleted documents must no longer be used for AI retrieval.

## 6. AI Features

### 6.1. AI Ticket Analysis

- The system must automatically request AI analysis after a ticket is created.
- AI must suggest a ticket category.
- AI must suggest a ticket priority.
- AI must generate a short ticket summary.
- AI must generate a draft response using ticket context and relevant knowledge base content when available.

### 6.2. AI Suggestion Review

- Agents must be able to review AI suggestions.
- Agents must be able to accept, edit or reject individual suggestions.
- AI suggestions must not automatically modify ticket data.
- AI-generated responses must not be sent to customers without agent approval.
- Accepting a draft response must not automatically send it.
- Agents must explicitly send the final response.

### 6.3. AI Knowledge Assistant

- Agents must have access to a separate AI assistant interface.
- Agents must be able to ask questions about company procedures, products and services.
- The assistant must retrieve relevant content from the knowledge base using Retrieval-Augmented Generation (RAG).
- Answers must include references to the source documents.
- The assistant must indicate when the available information is insufficient to provide a reliable answer.

### 6.4. AI Reliability

- AI service failures must not prevent ticket creation or manual ticket management.
- Agents must be able to continue working without AI suggestions.
- The system must display an appropriate message when AI analysis fails.
- AI must not autonomously send messages, assign tickets or change ticket statuses.

## 7. Dashboard and Analytics

The dashboard must display:
- Total ticket count.
- Tickets by status.
- Tickets by priority.
- Resolved ticket count.
- Unassigned ticket count.
- Tickets by assigned agent.

## 8. Out of Scope for MVP

The following features are excluded from the initial version:
- Payment processing.
- Email integrations and notifications.
- Multi-tenant architecture.
- External CRM integrations.
- Mobile applications.
- Customer account registration.
- Customer-facing AI chatbot.
- Autonomous AI ticket management.
- Automatic AI-generated message sending.
