# Task Manager - Data Classification

## 1. Core Data (داده‌های اصلی)

These are the essential and permanent data of the Task Manager system.

Examples:
- User information
- Task titles and descriptions
- Task status
- Creation and due dates
- Project information

**Storage:** PostgreSQL (SQL)

## 2. Cache Data (داده‌های کش)

These are frequently accessed or temporary data used to improve system performance.

Examples:
- Dashboard statistics
- Frequently accessed task lists
- User session data
- Frequently used search results

**Storage:** Redis

## 3. Flexible Data (داده‌های متغیر)

These are data that may have different structures or custom fields.

Examples:
- Custom task fields
- Project-specific settings
- Flexible activity metadata
- User-defined task attributes

**Storage:** MongoDB

## Summary

The Task Manager system uses PostgreSQL for core data, Redis for caching, and MongoDB for flexible data structures.
