# Changelog

All notable changes to the Task Analysis project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Fixed
- Rate limiting and request logging interceptors never ran because their path patterns included the `/api` context path; they now apply to all endpoints except `/actuator/**`
- `/api/actuator/health` is reachable without authentication again (Docker healthcheck no longer gets 403)
- Rate limit client IP now comes from `X-Real-IP` (set by Nginx) or the remote address; the spoofable `X-Forwarded-For` header is ignored
- Removed the ineffective CORS mapping from `WebConfig` (CORS is configured in `SecurityConfig`)
- `Retry-After` on auth 429 responses was always 0 because the refill time was read from the wrong bucket; it is now correct and rounded up
- Request logs now use the same client IP as rate limiting (`X-Real-IP`, then remote address), so `X-Forwarded-For` can no longer spoof the logged IP
- `429` response messages are now in Hungarian
- Moving a template to a category that already has a template with the same name now returns a `400` conflict message instead of failing on the database unique constraint
- Changing only the case or accents of a template name in the same category no longer fails with a false name conflict
- `PUT /templates/{id}` business and not-found error messages are now in Hungarian (validation messages are unchanged)
- Task card headers on the Tasks page are readable in both themes: a theme-aware neutral surface replaces the fixed purple gradient, and the header outline buttons (export, AI, points, edit, delete) reach at least 4.5:1 contrast at rest, on hover and on keyboard focus
- Card headers and footers app-wide use the new theme-aware `--card-header-bg` and now separate from the card body in dark mode; the admin tags and template card headers follow the theme as well
- Light-theme secondary text (`--text-secondary`) is darker (`#495057`) for readability on tinted surfaces
- `bg-info` and `bg-warning` badges use dark text in both themes

### Security
- `POST /auth/forgot-password` and `POST /auth/reset-password` share a strict limit of 5 requests / 15 minutes / IP
- `docker-compose.prod.yml` no longer publishes the MySQL and backend ports
- `docker-compose.prod.yml` refuses to start when `JWT_SECRET`, `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD` or `MAIL_PASSWORD` is missing, instead of using default values

### Changed
- Added `.gitattributes` to keep LF line endings in the repository

---

## [1.1.0] - 2026-03-01

### Added - Security Hardening Phase 🔒

#### Security Features
- **Rate Limiting** using Bucket4j
  - 100 requests/minute for general API endpoints
  - 5 requests/minute for authentication endpoints
  - IP-based tracking with X-Forwarded-For support
  - Automatic cache cleanup after 1 hour inactivity
  
- **Account Lockout Mechanism**
  - Maximum 5 failed login attempts
  - 15-minute lockout period after max attempts
  - Email-based tracking
  - Automatic unlock after timeout
  - Clear feedback with remaining attempts counter
  
- **Password Policy Enforcement**
  - Custom `@StrongPassword` validation annotation
  - Minimum 8 characters
  - Requires uppercase, lowercase, digit, and special character
  - Applied to user registration
  
- **Global Exception Handler**
  - Standardized JSON error responses
  - Field-level validation errors
  - Secure error messages (no sensitive data leakage)
  - Debug mode for development
  - Proper HTTP status codes
  
- **Structured Logging**
  - JSON-formatted logs using Logstash encoder
  - Request ID tracking (MDC)
  - IP address tracking
  - Separate log files:
    - `taskanalysis.log` - general logs
    - `taskanalysis-error.log` - errors only
    - `security-audit.log` - security events
  - Rolling file policy (10MB/file, 30 days retention)
  - Request/response logging interceptor
  
- **Enhanced Input Validation**
  - Task description max length: 5000 characters
  - Subtask count max: 100 (DOS protection)
  - Category name validation
  - Comprehensive field validation

#### Custom Exceptions
- `RateLimitExceededException` - for rate limit violations
- `AccountLockedException` - for locked accounts
- `ResourceNotFoundException` - for 404 errors
- `AccessDeniedException` - for authorization failures
- `BusinessException` - for business logic violations

#### Testing
- **Unit Tests** (29 tests total)
  - `StrongPasswordValidatorTest` - 11 tests
  - `LoginAttemptServiceTest` - 9 tests
  - `RateLimitServiceTest` - 9 tests
- Test documentation in `backend/src/test/java/README.md`

#### Documentation
- **Security Features Documentation** - `docs/SECURITY_FEATURES.md`
  - Complete API error response formats
  - Testing examples
  - Configuration guide
  - Migration notes
  - Frontend integration examples
- **Testing Guide** - `backend/src/test/java/README.md`
- Updated main README with security overview

#### Dependencies
- `bucket4j-core` 8.1.0 - Rate limiting
- `caffeine` - In-memory cache
- `logstash-logback-encoder` 7.4 - Structured logging

### Changed
- `RegisterRequest` - Updated password validation from `@Size(min=6)` to `@StrongPassword`
- `AuthService` - Integrated LoginAttemptService for lockout tracking
- `WebConfig` - Added RateLimitInterceptor and RequestLoggingInterceptor
- Error responses now follow standardized format across all endpoints

### Security
- Brute force attack protection via rate limiting
- Account lockout after repeated failed logins
- Enhanced password security requirements
- Comprehensive security event logging
- Protected against DOS attacks via input limits

---

## [1.0.0] - 2026-02-18

### Added - Initial Release

#### Backend Features
- Spring Boot 3.2.2 application setup
- MySQL database integration
- Flyway database migrations
- JWT authentication (Access + Refresh tokens)
- User registration and login
- Task management CRUD operations
- Subtask management
- Category management
- Timer functionality (start/stop)
- Time entry tracking
- Excel export functionality (email + download)
- Email service integration

#### Frontend Features
- Angular Standalone Components architecture
- User authentication (login/register)
- Dashboard with analytics
- Task management UI
- Category management
- Timer controls
- Export functionality (adaptive mobile/desktop)

#### Infrastructure
- Docker support (development)
- Docker Compose setup
- Production Docker configuration
- AWS deployment documentation
- Nginx configuration for frontend

#### Documentation
- Product Requirements Document (PRD)
- Architecture Documentation
- Export Feature Documentation
- AWS Deployment Guide
- Testing Guide

---

## [Unreleased]

### Planned Features
- Category Analytics Dashboard
- Task Template System
- AI-Powered Insights (OpenAI integration)
- PDF Export
- Weekly Report Emails
- Performance Optimizations
- Integration Tests
- E2E Tests

---

## Version History Summary

- **v1.1.0** (2026-03-01) - Security Hardening Phase ✅
- **v1.0.0** (2026-02-18) - Initial Release ✅

---

## Breaking Changes

### v1.1.0
- **Password Requirements**: New users must provide passwords with minimum 8 characters including uppercase, lowercase, digit, and special character
- **Error Response Format**: All error responses now follow standardized JSON structure
  ```json
  {
    "timestamp": "...",
    "status": 400,
    "error": "Error Type",
    "message": "User-friendly message",
    "path": "/api/...",
    "validationErrors": { ... }
  }
  ```
- **Rate Limiting**: All API endpoints are now rate-limited (100/min general, 5/min auth)

### Migration Guide v1.0.0 → v1.1.0

**Backend:**
- No database migration needed
- Existing passwords are NOT affected
- New registrations require strong passwords

**Frontend:**
```typescript
// Update error handling to use new format
.catch(error => {
  const errorResponse = error.response.data;
  
  // Handle validation errors
  if (errorResponse.validationErrors) {
    // Display field-level errors
  }
  
  // Handle rate limiting
  if (errorResponse.status === 429) {
    // Show retry message with retryAfter seconds
  }
  
  // General message
  showMessage(errorResponse.message);
});
```

---

**Maintained by:** BMad  
**Project:** Task Analysis  
**Repository:** taskanalysis-prj
