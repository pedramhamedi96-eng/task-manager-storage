# Task Manager - Storage Architecture

## Project Overview

This project proposes a suitable storage architecture for a Task Manager system.

The goal is to separate data into three categories: core data, cache data, and flexible data.

## Storage Technologies

| Technology | Purpose | Examples |
|---|---|---|
| PostgreSQL (SQL) | Core Data | Users, Tasks, Projects |
| Redis | Cache Data | Dashboard statistics, Sessions |
| MongoDB | Flexible Data | Custom Fields, Project Settings |

## 1. PostgreSQL - Main Database

PostgreSQL stores the main and structured application data.

It provides relational data management, transactions, and data consistency.

## 2. Redis - Cache

Redis stores frequently accessed and temporary data.

It improves performance and reduces repeated database queries.

## 3. MongoDB - Flexible Storage

MongoDB stores data with changing or flexible structures.

It is suitable for custom fields and project-specific settings.

## Architecture

The architecture separates storage responsibilities between the three databases.

See the [Architecture Diagram](diagrams/storage-architecture.md).

## Project Documentation

- [Data Classification](docs/data-classification.md)
- [Database Selection](docs/database-selection.md)
- [Storage Architecture](docs/architecture.md)
- [Architecture Diagram](diagrams/storage-architecture.md)

## Conclusion

Using PostgreSQL, Redis, and MongoDB provides a suitable approach for managing structured, temporary, and flexible data in a Task Manager system.
# Security Risks and Mitigations

This document identifies five security risks in the Task Manager system and provides solutions for each risk.

## 1. Unauthorized Access

**Risk:** Unauthorized users may access private tasks or project information.

**Mitigation:** Implement authentication and role-based access control (RBAC).

## 2. SQL Injection

**Risk:** Attackers may exploit unsafe database queries to access or modify sensitive data.

**Mitigation:** Use parameterized queries and validate user inputs.

## 3. Weak Passwords

**Risk:** Weak passwords may allow attackers to gain access to user accounts.

**Mitigation:** Enforce strong password policies and securely hash passwords.

## 4. Data Leakage

**Risk:** Sensitive user or project information may be exposed to unauthorized users.

**Mitigation:** Apply proper access restrictions and encrypt sensitive data.

## 5. Session Hijacking

**Risk:** Attackers may misuse stolen session information to access user accounts.

**Mitigation:** Use secure session management, HTTPS, and session expiration.

## Conclusion

Applying these security measures helps protect user accounts, project data, and the overall Task Manager system.
