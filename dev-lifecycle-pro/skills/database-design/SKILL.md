# Skill: Database Design

## Trigger
Activate when the user needs to design a database schema, data model, or asks about tables, entities, relationships — phrases like "thiết kế database", "schema", "ERD", "data model", "quan hệ giữa các bảng", "SQL schema", "MongoDB schema".

## Purpose
Design an optimized, normalized database schema with clear entity relationships, indexes, and migration scripts.

## Process

### Step 1 — Identify Entities & Attributes
From requirements, extract:
- Core entities (nouns)
- Attributes for each entity
- Business rules that affect data

### Step 2 — Entity-Relationship Diagram (Text)
```
[User] 1──────< [Order] >──────1 [Product]
         places         contains
```
Relationships:
- One-to-One (1:1)
- One-to-Many (1:N)
- Many-to-Many (M:N) → junction table

### Step 3 — Normalization
Apply up to 3NF:
- 1NF: Atomic values, no repeating groups
- 2NF: No partial dependencies on composite key
- 3NF: No transitive dependencies

### Step 4 — SQL Schema
```sql
CREATE TABLE users (
    id          BIGSERIAL PRIMARY KEY,
    email       VARCHAR(255) UNIQUE NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status      VARCHAR(50) NOT NULL DEFAULT 'pending',
    total_amount DECIMAL(12,2) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Step 5 — Indexes Strategy
```sql
-- Frequently queried columns
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);

-- Composite indexes for common query patterns
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
```

### Step 6 — NoSQL Schema (if applicable)
For MongoDB/document stores, define:
```json
{
  "_id": "ObjectId",
  "userId": "ref:users",
  "items": [{ "productId": "ref:products", "qty": 2 }],
  "status": "pending",
  "createdAt": "ISODate"
}
```

### Step 7 — Migration Plan
Versioned migration files:
- `V001__create_users.sql`
- `V002__create_orders.sql`
- `V003__add_indexes.sql`

### Step 8 — Performance Considerations
- Partitioning strategy (range, list, hash)
- Archiving strategy for old data
- Connection pooling recommendations

## Output Format
SQL DDL scripts, ERD text diagram, index recommendations, and migration file list.
