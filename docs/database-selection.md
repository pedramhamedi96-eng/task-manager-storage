# Database Selection and Justification

## 1. PostgreSQL (SQL) - Main Database

PostgreSQL is selected as the primary database for the Task Manager system.

**Reasons for selection:**
- Supports structured and relational data.
- Provides ACID transactions.
- Ensures data consistency and integrity.
- Supports relationships between users, projects, and tasks.
- Provides reliable querying using SQL.

**Stored Data:**
- Users
- Tasks
- Projects
- Task status and deadlines

## 2. Redis - Cache Database

Redis is selected for caching frequently accessed and temporary data.

**Reasons for selection:**
- Very fast data access.
- Stores data in memory.
- Reduces the load on the main database.
- Improves application performance.
- Supports expiration time (TTL) for temporary data.

**Stored Data:**
- Dashboard statistics
- Frequently accessed task lists
- Temporary user sessions
- Frequently used search results

## 3. MongoDB - Flexible Data Storage

MongoDB is selected for data that may have different or changing structures.

**Reasons for selection:**
- Flexible document-based data model.
- Supports JSON-like documents.
- Suitable for custom fields.
- Handles data with varying structures.

**Stored Data:**
- Custom task fields
- Project-specific settings
- Flexible activity metadata

## Conclusion

Using PostgreSQL, Redis, and MongoDB allows the Task Manager system to manage different types of data efficiently.

PostgreSQL handles reliable core data, Redis improves performance through caching, and MongoDB provides flexibility for changing data structures.
