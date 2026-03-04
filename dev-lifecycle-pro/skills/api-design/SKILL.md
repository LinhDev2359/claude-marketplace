# Skill: API Design

## Trigger
Activate when the user needs to design REST APIs, GraphQL schemas, or gRPC contracts — phrases like "thiết kế API", "API design", "REST API", "endpoints", "OpenAPI", "swagger", "gRPC proto".

## Purpose
Design clean, consistent, versioned API contracts following industry best practices.

## Process

### Step 1 — Determine API Style
- **REST**: Standard CRUD, resource-oriented
- **GraphQL**: Flexible queries, nested data
- **gRPC**: High-performance, streaming, internal services
- **WebSocket**: Real-time bidirectional

### Step 2 — Resource Naming (REST)
Conventions:
- Use nouns, not verbs: `/users` not `/getUsers`
- Plural for collections: `/products`
- Hierarchical for sub-resources: `/users/{id}/orders`
- Kebab-case: `/user-profiles`

### Step 3 — Endpoint Catalog
```
## Authentication
POST   /api/v1/auth/register     → Register new user
POST   /api/v1/auth/login        → Login, returns JWT
POST   /api/v1/auth/refresh      → Refresh access token
DELETE /api/v1/auth/logout       → Invalidate token

## Users
GET    /api/v1/users             → List users (paginated)
GET    /api/v1/users/:id         → Get single user
PUT    /api/v1/users/:id         → Full update
PATCH  /api/v1/users/:id         → Partial update
DELETE /api/v1/users/:id         → Soft delete
```

### Step 4 — Request/Response Schemas
```yaml
# POST /api/v1/auth/login
Request:
  Content-Type: application/json
  Body:
    email: string (required, email format)
    password: string (required, min 8 chars)

Response 200:
  access_token: string (JWT)
  refresh_token: string
  expires_in: integer (seconds)

Response 401:
  error: "INVALID_CREDENTIALS"
  message: "Email or password is incorrect"
```

### Step 5 — Pagination, Filtering, Sorting
```
GET /api/v1/products?page=1&limit=20&sort=price:asc&filter[category]=electronics
```
Response envelope:
```json
{
  "data": [...],
  "meta": {
    "total": 150,
    "page": 1,
    "limit": 20,
    "totalPages": 8
  }
}
```

### Step 6 — Error Handling Standard
```json
{
  "error": "VALIDATION_ERROR",
  "message": "Request validation failed",
  "details": [
    { "field": "email", "message": "Must be a valid email" }
  ],
  "requestId": "uuid-v4",
  "timestamp": "ISO-8601"
}
```
HTTP Status codes:
- 200 OK, 201 Created, 204 No Content
- 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found
- 409 Conflict, 422 Unprocessable Entity
- 500 Internal Server Error

### Step 7 — Authentication & Authorization
```
Authorization: Bearer <JWT>
X-API-Key: <key>   (for service-to-service)
```
Define permission matrix:
| Endpoint | Public | User | Admin |
|---|---|---|---|
| GET /products | ✓ | ✓ | ✓ |
| POST /products | ✗ | ✗ | ✓ |

### Step 8 — OpenAPI/Swagger Spec Skeleton
Generate YAML spec header with all endpoints documented.

### Step 9 — Rate Limiting Headers
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1735689600
```

## Output Format
Endpoint catalog markdown, request/response schemas, OpenAPI YAML skeleton, error codes table.
