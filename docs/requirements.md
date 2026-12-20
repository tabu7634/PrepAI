# PrepAI – Functional Requirements Document

## 1. Project Overview

PrepAI is an AI-powered personal knowledge and memory assistant that stores, organizes, and retrieves important information from user conversations and documents.

Its primary objective is to provide context-aware responses using previously stored information.

## 2. Core Modules

1. User Management
2. Conversation Management
3. Memory Management
4. Knowledge Retrieval
5. AI Assistant

## 3. Functional Requirements

### 3.1 User Management

- FR-01: Users can register.
- FR-02: Users can securely log in.
- FR-03: Users can view their profiles.
- FR-04: Users can update profile information.
- FR-05: Users can delete their accounts.

### 3.2 Conversation Management

- FR-06: Users can create conversations.
- FR-07: Users can send messages.
- FR-08: The system stores conversation history.
- FR-09: Users can retrieve previous conversations.
- FR-10: Users can delete conversations.

### 3.3 Memory Management

- FR-11: The system automatically identifies important information from conversations.
- FR-12: The system stores user-related memories.
- FR-13: The system stores project-related memories.
- FR-14: The system maintains conversation summaries.
- FR-15: Users can view stored memories.
- FR-16: Users can update or delete stored memories.

### 3.4 Knowledge Retrieval

- FR-17: The system searches stored memories.
- FR-18: The system retrieves relevant information.
- FR-19: The system supports semantic search.
- FR-20: The system provides relevant context to the AI assistant.

### 3.5 AI Assistant

- FR-21: AI generates responses to user messages.
- FR-22: AI uses relevant retrieved memories.
- FR-23: AI maintains context across conversations.
- FR-24: AI summarizes lengthy conversations.

## 4. Memory Architecture

PrepAI will initially support three memory categories.

### User Memory
Stores information about the user's learning, preferences and interests.

Example: User is learning Java and Spring Boot.

### Project Memory
Stores information about the user's projects, progress and technical decisions.

Example: User is developing a Banking Management System using Java.

### Conversation Memory
Stores conversation summaries and important discussion history.

Example: Previous discussion about Spring Boot dependency injection.

## 5. Non-Functional Requirements

- NFR-01: The application should provide secure authentication.
- NFR-02: User information must remain private.
- NFR-03: The application should support multiple users.
- NFR-04: The system should retrieve relevant memories efficiently.
- NFR-05: The application should be maintainable and scalable.
- NFR-06: The application should support future cloud deployment.
- NFR-07: Database operations should maintain data consistency.

## 6. MVP Scope

The initial version will include:

1. User registration and login.
2. Conversation management.
3. Conversation history storage.
4. Automatic memory extraction.
5. Three memory categories.
6. Memory retrieval.
7. AI-powered contextual responses.

## 7. Future Enhancements

Features planned for future versions:

- Document and PDF processing.
- Voice-based interaction.
- Advanced semantic search using vector databases.
- RAG (Retrieval-Augmented Generation).
- Memory importance scoring.
- Memory expiration and cleanup.
- Multi-language support.
- Cloud deployment.
- Usage analytics and monitoring.

## 8. Development Approach

PrepAI will be developed incrementally using Java and Spring Boot.

Each development phase will include:

1. Requirement analysis.
2. Implementation.
3. Testing.
4. Learning and documentation.
5. Phase review and upgrade discussion.