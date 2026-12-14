# Task Manager Storage Architecture

## 1. Overview

The Task Manager system uses three different storage technologies to manage its data efficiently.

Each database has a specific responsibility.

- PostgreSQL: Stores core application data.
- Redis: Stores frequently accessed and temporary data.
- MongoDB: Stores flexible and changing data.

## 2. Data Flow

When a user interacts with the Task Manager:

1. The application receives the user's request.
2. For frequently accessed data, the application checks Redis first.
3. If the data is not available in Redis, it retrieves the data from PostgreSQL or MongoDB, depending on the data type.
4. The application can store frequently accessed results in Redis for future requests.
5. Changes to core data are saved in PostgreSQL.
6. Flexible data is stored in MongoDB.

## 3. Database Responsibilities

### PostgreSQL
- Primary source of truth.
- Stores users, tasks, and projects.
- Maintains relationships and data consistency.

### Redis
- Provides fast access to cached data.
- Reduces repeated database queries.
- Uses expiration times (TTL) for temporary data.

### MongoDB
- Stores flexible documents.
- Supports custom fields and project settings.
- Handles data with changing structures.

## 4. Data Consistency

PostgreSQL is the main source of truth for core application data.

Redis stores temporary copies of frequently accessed information. When core data changes, related cached entries should be updated or invalidated.

MongoDB stores flexible data separately from the relational core data.

## 5. Conclusion

This architecture separates data based on its purpose and characteristics.

It improves performance, maintains data consistency, and provides flexibility for future development.
