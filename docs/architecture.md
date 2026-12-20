# PrepAI – System Architecture

## 1. Architecture Overview

PrepAI will follow a layered architecture using Spring Boot.

The application will separate API handling, business logic, database operations and AI integration into different layers.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Java 17 | Backend programming |
| Spring Boot | Backend application framework |
| Spring MVC | REST API development |
| Spring Data JPA | Database interaction |
| Hibernate | ORM implementation |
| MySQL | Relational database |
| Maven | Dependency management |
| Git & GitHub | Version control |
| AI API | AI-powered responses |
| Docker | Future deployment |

## 3. Application Layers

### 3.1 Controller Layer

Package: com.prepai.controller

Responsibility:
- Handle HTTP requests.
- Accept user input.
- Call appropriate service methods.
- Return HTTP responses.

### 3.2 Service Layer

Package: com.prepai.service

Responsibility:
- Implement business logic.
- Coordinate different components.
- Validate business rules.
- Manage application workflows.

### 3.3 Repository Layer

Package: com.prepai.repository

Responsibility:
- Perform database operations.
- Save, retrieve, update and delete records.
- Communicate with MySQL through Spring Data JPA.

### 3.4 Entity Layer

Package: com.prepai.entity

Responsibility:
- Represent database tables.
- Define entity attributes.
- Maintain relationships between entities.

### 3.5 DTO Layer

Package: com.prepai.dto

Responsibility:
- Transfer data between client and backend.
- Separate API request/response structures from database entities.

### 3.6 AI Integration Layer

Package: com.prepai.service

Responsibility:
- Communicate with an external AI provider.
- Send user messages and relevant context.
- Receive and process AI-generated responses.

### 3.7 Memory and Retrieval Layer

Package: com.prepai.service

Responsibility:
- Extract important information from conversations.
- Store user, project and conversation memories.
- Retrieve relevant memories for future AI responses.

## 4. Database Architecture

PrepAI will initially use MySQL.

Planned database entities:

1. User
2. Conversation
3. Message
4. Memory

These entities will be connected through appropriate relationships.

## 5. AI Request Flow

When a user sends a message:

1. Controller receives the request.
2. ChatService processes the message.
3. Message is stored in the database.
4. RetrievalService searches relevant memories.
5. AiService sends the user message and retrieved context to the AI provider.
6. AI generates a contextual response.
7. Response is stored in the conversation history.
8. Controller returns the response to the user.

## 6. Memory Architecture

PrepAI will support three memory categories.

### User Memory
Stores user-related information.

### Project Memory
Stores project-related information and progress.

### Conversation Memory
Stores conversation summaries and important discussion history.

Automatic memory extraction will identify important information and categorize it appropriately.

Users will have the ability to review, update and delete stored memories.

## 7. Security Architecture

Planned security features:

- Spring Security.
- JWT-based authentication.
- Password hashing.
- User-specific data access.
- Secure API configuration.
- Environment variables for sensitive credentials.

## 8. Future Architecture Improvements

- Vector database integration.
- Retrieval-Augmented Generation (RAG).
- Redis caching.
- Docker containerization.
- Cloud deployment.
- API monitoring.
- Automated testing and CI/CD.

## 9. Development Strategy

The application will be developed incrementally.

Each phase will introduce the required components without unnecessarily complicating the initial architecture.

Architecture improvements will be discussed during phase reviews.