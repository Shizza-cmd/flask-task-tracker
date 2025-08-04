# API Specification

## Authentication Flow

### OAuth2 Flow
1. User clicks "Login with Google/GitHub"
2. Redirect to OAuth provider
3. Provider redirects back to `/api/auth/oauth/callback`
4. Server creates session and sets cookie
5. Redirect to frontend with session established

### Session Management
- Sessions stored in database with user_id
- Cookies set with `HttpOnly` and `Secure` flags
- Session expiration: 30 days
- Automatic session refresh on API calls

## API Endpoints

### Authentication

#### POST /api/auth/register
**Request:**
```json
{
  "email": "user@example.com",
  "username": "username",
  "password": "password123"
}
```
**Response:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "username": "username",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /api/auth/login
**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```
**Response:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "username": "username"
  }
}
```

#### POST /api/auth/logout
**Response:**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

#### GET /api/auth/me
**Response:**
```json
{
  "user": {
    "id": 1,
    "email": "user@example.com",
    "username": "username",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

### Categories

#### GET /api/categories
**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `per_page` (optional): Items per page (default: 20)

**Response:**
```json
{
  "categories": [
    {
      "id": 1,
      "name": "Work",
      "description": "Work-related tasks",
      "color": "#007bff",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 1,
    "pages": 1
  }
}
```

#### POST /api/categories
**Request:**
```json
{
  "name": "Work",
  "description": "Work-related tasks",
  "color": "#007bff"
}
```
**Response:**
```json
{
  "category": {
    "id": 1,
    "name": "Work",
    "description": "Work-related tasks",
    "color": "#007bff",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

#### GET /api/categories/{id}
**Response:**
```json
{
  "category": {
    "id": 1,
    "name": "Work",
    "description": "Work-related tasks",
    "color": "#007bff",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

#### PUT /api/categories/{id}
**Request:**
```json
{
  "name": "Work Updated",
  "description": "Updated description",
  "color": "#28a745"
}
```

#### DELETE /api/categories/{id}
**Response:**
```json
{
  "success": true,
  "message": "Category deleted successfully"
}
```

### Tasks

#### GET /api/tasks
**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `per_page` (optional): Items per page (default: 20)
- `category_id` (optional): Filter by category
- `status` (optional): Filter by status (pending, in_progress, completed)
- `priority` (optional): Filter by priority (low, medium, high)

**Response:**
```json
{
  "tasks": [
    {
      "id": 1,
      "title": "Complete project",
      "description": "Finish the Flask task tracker",
      "status": "in_progress",
      "priority": "high",
      "due_date": "2024-01-15T00:00:00Z",
      "category": {
        "id": 1,
        "name": "Work"
      },
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 1,
    "pages": 1
  }
}
```

#### POST /api/tasks
**Request:**
```json
{
  "title": "Complete project",
  "description": "Finish the Flask task tracker",
  "category_id": 1,
  "status": "pending",
  "priority": "high",
  "due_date": "2024-01-15T00:00:00Z"
}
```

#### GET /api/tasks/{id}
**Response:**
```json
{
  "task": {
    "id": 1,
    "title": "Complete project",
    "description": "Finish the Flask task tracker",
    "status": "in_progress",
    "priority": "high",
    "due_date": "2024-01-15T00:00:00Z",
    "category": {
      "id": 1,
      "name": "Work"
    },
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

#### PUT /api/tasks/{id}
**Request:**
```json
{
  "title": "Updated title",
  "description": "Updated description",
  "status": "completed",
  "priority": "medium"
}
```

#### DELETE /api/tasks/{id}
**Response:**
```json
{
  "success": true,
  "message": "Task deleted successfully"
}
```

#### GET /api/categories/{id}/tasks
**Response:**
```json
{
  "tasks": [
    {
      "id": 1,
      "title": "Complete project",
      "description": "Finish the Flask task tracker",
      "status": "in_progress",
      "priority": "high",
      "due_date": "2024-01-15T00:00:00Z",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

## Error Responses

### 400 Bad Request
```json
{
  "error": "Validation error",
  "details": {
    "field": "error message"
  }
}
```

### 401 Unauthorized
```json
{
  "error": "Authentication required"
}
```

### 403 Forbidden
```json
{
  "error": "Access denied"
}
```

### 404 Not Found
```json
{
  "error": "Resource not found"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal server error"
}
``` 