# API Design Guidelines — Core Banking Platform v3.0

## 1. REST Conventions

### 1.1 URL Patterns
- Plural nouns: `/accounts`, `/transactions`, `/customers`
- Kebab-case for multi-word: `/payment-orders`
- Version prefix required: `/api/v1/accounts`
- Nested resources max ONE level: `/accounts/{id}/transactions`

### 1.2 HTTP Methods
| Operation | Method | Status | Idempotent |
|-----------|--------|--------|------------|
| List | GET | 200 | Yes |
| Get by ID | GET | 200/404 | Yes |
| Create | POST | 201 | No |
| Full update | PUT | 200 | Yes |
| Partial update | PATCH | 200 | No |
| Delete | DELETE | 204 | Yes |

### 1.3 Pagination (Required for all list endpoints)
- Use Spring Data `Pageable`: `?page=0&size=20&sort=createdAt,desc`
- Response includes: `content[]`, `totalElements`, `totalPages`, `number`, `size`
- Default page size: 20, Maximum: 100

## 2. Error Handling

### 2.1 Standard Error Response
```json
{"timestamp":"...","status":400,"error":"Bad Request","message":"Account number must be 10 digits","path":"/api/v1/accounts","correlationId":"abc-123"}
```

### 2.2 Requirements
- Use `@ControllerAdvice` with `@ExceptionHandler`
- Map domain exceptions to HTTP status codes
- Never expose stack traces in production
- Return 404 with clear message via `orElseThrow()`

## 3. Input Validation (Required)
- `@NotNull` for required fields, `@Size` for string length, `@Pattern` for format
- `@Valid` on `@RequestBody` in controllers
- `@Validated` on controller class for path/query param validation
- Custom `ConstraintValidator<>` for complex business rules

## 4. Backward Compatibility
- Never rename or remove existing JSON fields
- Never change field types
- Adding new optional fields is safe
- For breaking changes: new version `/api/v2/`
- DTO naming: `{Entity}CreateRequest`, `{Entity}Response`
- Never use JPA `@Entity` directly in API responses
