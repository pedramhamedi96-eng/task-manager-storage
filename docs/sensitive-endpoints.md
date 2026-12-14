# Sensitive Endpoints

This document identifies the sensitive API endpoints in the Task Manager system.

## 1. Authentication Endpoints

- `POST /api/auth/login` — User login.
- `POST /api/auth/logout` — User logout.
- `POST /api/auth/register` — User registration.

## 2. User Management Endpoints

- `GET /api/users` — View user information.
- `PUT /api/users/{id}/role` — Change a user's role.
- `DELETE /api/users/{id}` — Delete a user account.

## 3. Task Management Endpoints

- `GET /api/tasks/{id}` — View task details.
- `PUT /api/tasks/{id}` — Update a task.
- `DELETE /api/tasks/{id}` — Delete a task.
- `PUT /api/tasks/{id}/assign` — Assign a task to a user.

## 4. Project Management Endpoints

- `POST /api/projects` — Create a project.
- `PUT /api/projects/{id}` — Update project information.
- `DELETE /api/projects/{id}` — Delete a project.

## Security Requirements

- Require authentication for protected endpoints.
- Check user roles and permissions before allowing access.
- Validate all input data.
- Prevent users from accessing resources they do not own or manage.
- Log important security-related actions.
