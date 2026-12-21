# DeskPilot AI

**AI-Powered Customer Support Management System**

DeskPilot AI is a full-stack customer support management platform designed to help businesses organize customer inquiries, manage support tickets, and improve customer service workflows using Artificial Intelligence.

## Project Overview

The platform combines traditional ticket management functionality with AI-powered assistance. Support agents can manage customer requests, while the AI assistant helps them find relevant information and generate suggested responses based on the company's knowledge base.

## Core Features

- User authentication and role-based access control
- Customer and ticket management
- Ticket categorization and prioritization
- Ticket conversations and status tracking
- AI-powered response suggestions
- AI ticket categorization
- Document-based knowledge base
- Retrieval-Augmented Generation (RAG)
- Analytics dashboard

## Technology Stack

### Frontend
- React
- TypeScript
- Tailwind CSS
- Vite

### Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- JWT Authentication

### Database
- PostgreSQL
- pgvector

### Artificial Intelligence
- Gemini API
- Embeddings
- Retrieval-Augmented Generation (RAG)

### Testing & DevOps
- JUnit
- Mockito
- Vitest
- Docker
- Git & GitHub

## Architecture

The application follows a client-server architecture:

- React frontend communicates with the backend through REST APIs.
- Spring Boot handles business logic, authentication and data processing.
- PostgreSQL stores application data and vector embeddings.
- The AI service processes user queries and retrieves relevant information from the knowledge base.

## Project Status

🚧 Currently in development.

## Author

Developed as an individual full-stack and AI engineering portfolio project.
