# Access Control

This document defines the access permissions for three user roles in the Task Manager system.

## 1. Member

- View their own tasks.
- Create new tasks.
- Edit their own tasks.
- Delete their own tasks.
- Update task status.

## 2. Manager

- View all tasks within their project.
- Create, edit, and delete tasks within their project.
- Assign tasks to members.
- Manage project members.
- View project reports.

## 3. Admin

- Access all projects and tasks.
- Create, edit, and delete user accounts.
- Assign and change user roles.
- Manage system settings.
- View system-wide reports.

## Access Control Rules

- Members cannot access other users' private data.
- Managers can only manage projects they are responsible for.
- Only Admins can change user roles.
- Every user must be authenticated before accessing protected resources.
