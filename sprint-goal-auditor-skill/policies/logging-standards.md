# Enterprise Logging Standards v2.1

## 1. Purpose
All Java/Spring Boot microservices must follow these logging standards for audit compliance, incident investigation, and regulatory reporting.

## 2. Required MDC Fields

Every incoming HTTP request MUST set these MDC fields before any business logic executes:

| MDC Key | Source | Required |
|---------|--------|----------|
| `correlationId` | `X-Correlation-Id` header (generate UUID if missing) | YES |
| `userId` | JWT `sub` claim or `X-User-Id` header | YES |
| `requestPath` | `HttpServletRequest.getRequestURI()` | YES |
| `traceId` | OpenTelemetry trace ID or `X-Trace-Id` header | YES |
| `clientApp` | `X-Client-App` header | RECOMMENDED |

## 3. Implementation

### 3.1 Spring Interceptor
Implement a `HandlerInterceptor` or `OncePerRequestFilter` that reads correlation headers, sets MDC fields via `MDC.put()`, and clears them in `afterCompletion()` via `MDC.clear()`.

### 3.2 Controller Logging
All `@RestController` classes MUST use `@Slf4j` (Lombok) or declare a Logger field. Log at INFO on method entry, ERROR on exceptions with full stack trace.

### 3.3 Logback Pattern
```
%d{ISO8601} [%thread] %-5level %logger{36} [correlationId=%X{correlationId}] [userId=%X{userId}] - %msg%n
```

## 4. Prohibited Practices
- Never log PII (names, emails, SSNs, account numbers) at INFO level
- Never use `System.out.println()` — use SLF4J
- Never log full request/response bodies in production
- Never hardcode log levels — use Spring profiles or config server
