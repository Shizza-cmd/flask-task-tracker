# Auth
POST        /api/auth/register
POST        /api/auth/login
POST        /api/auth/logout
GET         /api/auth/me
POST        /api/auth/oauth/callback

# Users
POST        /api/users/me
PUT         /api/users/me
DELETE      /api/users/me

# Categories
GET         /api/categories
POST        /api/categories
GET         /api/categories/{id}
PUT         /api/categories/{id}
DELETE      /api/categories/{id}

# Tasks
GET         /api/tasks
POST        /api/tasks
GET         /api/tasks/{id}
PUT         /api/tasks/{id}
DELETE      /api/tasks/{id}
GET         /api/categories/{id}/tasks