
# Task Manager Storage Architecture

```mermaid
flowchart TD
    A[Task Manager Application]
    B[Storage Layer]
    C[Redis Cache]
    D[PostgreSQL Database]
    E[MongoDB Database]

    A --> B
    B -->|Check Cache| C

    C -->|Cache Hit| F[Return Cached Data]
    C -->|Cache Miss| G[Application Reads Data]

    G -->|Core Data| D
    G -->|Flexible Data| E

    D --> H[Users, Tasks and Projects]
    E --> I[Custom Fields and Project Settings]

    D -->|Cache Update| C
    E -->|Cache Update| C
</mermaid>
```
