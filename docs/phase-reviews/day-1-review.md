# Day 1 – Requirement Analysis & Architecture Review

## Project
PrepAI – AI-powered Personal Knowledge and Memory Assistant

## Objective
Define the project's purpose, functional requirements, architecture, database design, and technology stack.

## Completed Work
1. Defined the project vision and MVP.
2. Identified three memory categories:
    - User Memory
    - Project Memory
    - Conversation Memory
3. Defined the core modules:
    - User Management
    - Conversation Management
    - Memory Management
    - Knowledge Retrieval
    - AI Assistant
4. Designed a layered Spring Boot architecture.
5. Created the initial database design containing users, conversations, messages, and memories.
6. Selected the initial technology stack.

## Architecture
Controller → Service → Repository → Database

AI and Retrieval services will provide AI-powered responses using relevant stored memories.

## Database
Initial tables:
- users
- conversations
- messages
- memories

## Technical Setup
- Spring Boot project generated.
- Maven configured.
- MySQL database created.
- Database configuration added.
- Spring Boot application successfully started.

## Review
The initial requirements and architecture are defined. The database design will be refined when implementing the corresponding entities and relationships.

## Status
Day 1 – Completed.
