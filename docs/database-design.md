# PrepAI – Database Design

## 1. Database Overview

PrepAI will initially use MySQL as its relational database.

The database will store user information, conversations, messages and extracted memories.

Database Name: prepai

## 2. Database Tables

The initial database will contain four main tables:

1. users
2. conversations
3. messages
4. memories

## 3. Table Definitions

### 3.1 Users

Purpose: Stores registered user information.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

### 3.2 Conversations

Purpose: Stores conversations created by users.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| title | VARCHAR(200) | NOT NULL |
| user_id | BIGINT | Foreign Key |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

### 3.3 Messages

Purpose: Stores individual messages inside conversations.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| conversation_id | BIGINT | Foreign Key |
| role | VARCHAR(20) | NOT NULL |
| content | TEXT | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |

Possible message roles:

- USER
- ASSISTANT

### 3.4 Memories

Purpose: Stores important information extracted from conversations.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| user_id | BIGINT | Foreign Key |
| conversation_id | BIGINT | Nullable Foreign Key |
| memory_type | VARCHAR(30) | NOT NULL |
| content | TEXT | NOT NULL |
| importance | INT | Default 1 |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Memory categories:

- USER
- PROJECT
- CONVERSATION

## 4. Database Relationships

### User and Conversation

One user can have multiple conversations.

Relationship: One-to-Many.

### User and Memory

One user can have multiple memories.

Relationship: One-to-Many.

### Conversation and Message

One conversation can contain multiple messages.

Relationship: One-to-Many.

### Conversation and Memory

One conversation can be the source of multiple extracted memories.

Relationship: One-to-Many.

The conversation reference in the Memory table will be optional because some memories may be created or maintained independently of a specific conversation.

## 5. Primary Keys and Foreign Keys

Primary keys uniquely identify database records.

Foreign keys establish relationships between database tables.

Every user, conversation, message and memory will have its own unique primary key.

Foreign keys will maintain referential integrity between related records.

## 6. Future Database Improvements

The following improvements are planned for future versions:

- Memory embeddings for semantic search.
- Vector database integration.
- Memory expiration and lifecycle management.
- Memory source tracking.
- Conversation archiving.
- Database indexing and query optimization.
- Soft deletion where appropriate.

## 7. Database Design Strategy

The initial database design will remain simple and relational.

Additional tables and fields will be introduced when new application requirements arise.

Database changes will be documented and reviewed during development phases.