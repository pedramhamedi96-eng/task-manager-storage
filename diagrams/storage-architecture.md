
# Task Manager Storage Architecture Diagram

This diagram shows how the Task Manager application interacts with PostgreSQL, Redis, and MongoDB.

```mermaid
flowchart TD
    A[Task Manager Application]

    A --> B[Storage Layer]

    B --> C[Redis Cache]
    B --> D[PostgreSQL Database]
    B --> E[MongoDB Database]

    C --> F[Temporary and Frequently Accessed Data]
    D --> G[Users, Tasks and Projects]
    E --> H[Custom Fields and Flexible Data]

    C -. Cache Miss .-> D
    C -. Cache Miss .-> E
```
