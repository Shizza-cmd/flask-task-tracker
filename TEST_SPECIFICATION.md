# Test Specification

## Test Strategy

### Test Pyramid
- **Unit Tests** (70%): Models, services, utilities
- **Integration Tests** (20%): API endpoints, database operations
- **Acceptance Tests** (10%): End-to-end user flows

### Test Categories

## 1. Unit Tests

### Models Tests
- **User Model**
  - Test user creation with valid data
  - Test password hashing
  - Test email uniqueness validation
  - Test username uniqueness validation
  - Test OAuth user creation
  - Test user update operations

- **Category Model**
  - Test category creation with valid data
  - Test user ownership validation
  - Test category update operations
  - Test category deletion (cascade to tasks)

- **Task Model**
  - Test task creation with valid data
  - Test user ownership validation
  - Test category relationship validation
  - Test status transitions
  - Test priority validation
  - Test due date validation

### Services Tests
- **AuthService**
  - Test user registration
  - Test user login/logout
  - Test password verification
  - Test OAuth token handling
  - Test session management

- **CategoryService**
  - Test category CRUD operations
  - Test user-specific category filtering
  - Test category validation

- **TaskService**
  - Test task CRUD operations
  - Test user-specific task filtering
  - Test task filtering by category/status/priority
  - Test task validation

### Utils Tests
- **Validation Utils**
  - Test email validation
  - Test password strength validation
  - Test date validation
  - Test color code validation

- **Response Utils**
  - Test JSON response formatting
  - Test error response formatting
  - Test pagination formatting

## 2. Integration Tests

### API Endpoint Tests

#### Authentication Endpoints
- **POST /api/auth/register**
  - Test successful registration
  - Test duplicate email/username
  - Test invalid data validation
  - Test password strength requirements

- **POST /api/auth/login**
  - Test successful login
  - Test invalid credentials
  - Test session creation
  - Test cookie setting

- **POST /api/auth/logout**
  - Test successful logout
  - Test session destruction
  - Test cookie clearing

- **GET /api/auth/me**
  - Test authenticated user info
  - Test unauthenticated access
  - Test session validation

#### Category Endpoints
- **GET /api/categories**
  - Test list user categories
  - Test pagination
  - Test unauthenticated access
  - Test empty results

- **POST /api/categories**
  - Test category creation
  - Test validation errors
  - Test unauthenticated access

- **GET /api/categories/{id}**
  - Test get specific category
  - Test non-existent category
  - Test unauthorized access (other user's category)

- **PUT /api/categories/{id}**
  - Test category update
  - Test validation errors
  - Test unauthorized access

- **DELETE /api/categories/{id}**
  - Test category deletion
  - Test cascade to tasks
  - Test unauthorized access

#### Task Endpoints
- **GET /api/tasks**
  - Test list user tasks
  - Test filtering by category
  - Test filtering by status
  - Test filtering by priority
  - Test pagination
  - Test sorting

- **POST /api/tasks**
  - Test task creation
  - Test validation errors
  - Test category relationship
  - Test unauthenticated access

- **GET /api/tasks/{id}**
  - Test get specific task
  - Test non-existent task
  - Test unauthorized access

- **PUT /api/tasks/{id}**
  - Test task update
  - Test status transitions
  - Test validation errors
  - Test unauthorized access

- **DELETE /api/tasks/{id}**
  - Test task deletion
  - Test unauthorized access

- **GET /api/categories/{id}/tasks**
  - Test category tasks listing
  - Test non-existent category
  - Test unauthorized access

### Database Integration Tests
- **Session Management**
  - Test session creation
  - Test session validation
  - Test session expiration
  - Test session cleanup

- **Transaction Tests**
  - Test rollback on errors
  - Test cascade operations
  - Test concurrent access

## 3. Acceptance Tests

### User Flows

#### Registration and Login Flow
1. User visits application
2. User clicks "Register"
3. User fills registration form
4. User submits form
5. System creates user account
6. User is logged in automatically
7. User sees dashboard

#### OAuth Login Flow
1. User clicks "Login with Google"
2. User is redirected to Google
3. User authorizes application
4. Google redirects back to app
5. System creates/updates user account
6. User is logged in
7. User sees dashboard

#### Task Management Flow
1. User creates a category
2. User creates a task in that category
3. User updates task status
4. User filters tasks by category
5. User deletes a task
6. User deletes a category (cascades to tasks)

#### Dashboard Flow
1. User logs in
2. User sees task summary
3. User sees category list
4. User can filter and sort tasks
5. User can create new tasks/categories

## 4. Performance Tests

### Load Testing
- Test concurrent user sessions
- Test database query performance
- Test API response times
- Test memory usage under load

### Security Tests
- Test SQL injection prevention
- Test XSS prevention
- Test CSRF protection
- Test session hijacking prevention
- Test OAuth token security

## 5. Test Data

### Fixtures
- Sample users (regular, OAuth)
- Sample categories (different users)
- Sample tasks (different statuses, priorities)
- Sample sessions

### Test Environment
- Separate test database
- Mock OAuth providers
- Test configuration
- Cleanup procedures

## 6. Test Commands

```bash
# Run all tests
python -m pytest

# Run unit tests only
python -m pytest tests/unit/

# Run integration tests only
python -m pytest tests/integration/

# Run acceptance tests only
python -m pytest tests/acceptance/

# Run with coverage
python -m pytest --cov=app

# Run specific test file
python -m pytest tests/test_auth.py

# Run tests with verbose output
python -m pytest -v
``` 