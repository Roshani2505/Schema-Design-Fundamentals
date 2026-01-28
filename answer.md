# Schema Design Fundamentals – Relational Databases

## What schema design is and what a database schema represents

Schema design is the process of planning and structuring how data will be stored in a relational database. It defines **what tables exist**, **what columns they have**, **the data types of those columns**, and **how tables are related to each other**. A database schema represents the *blueprint* of the database. Just like a building plan shows rooms, doors, and connections, a schema shows entities (tables), attributes (columns), and relationships (foreign keys).

## Why schema design is required before writing backend code

Schema design must be done before backend development because backend logic depends entirely on how data is stored. APIs, queries, validations, and business rules all interact with the database schema. If the schema is unclear or keeps changing, backend code will break frequently. A well-designed schema ensures stable APIs, predictable queries, and faster development with fewer bugs.

## How poor schema design impacts data consistency, maintenance, and scalability

Poor schema design can lead to duplicated data, missing values, and inconsistent records. For example, storing user email in multiple tables may result in different values for the same user. Maintenance becomes difficult because updates must be made in many places. Scalability also suffers, as inefficient tables and relationships slow down queries and increase storage costs when data grows.

## What validations are in schema design and why databases enforce validations

Validations are rules applied at the database level to protect data integrity. Examples include:

* **NOT NULL**: ensures a column cannot be empty
* **UNIQUE**: prevents duplicate values (e.g., email)
* **DEFAULT**: assigns a value if none is provided
* **PRIMARY KEY**: uniquely identifies each record
  Databases enforce validations to ensure that invalid or incomplete data is never stored, even if backend code has bugs or is bypassed.

## Difference between a database schema and a database table

A database schema is the overall structure of the database, including all tables, relationships, constraints, and rules. A table is only one component inside a schema. For example, the schema defines both `users` and `orders` tables and the relationship between them, while each table only stores data related to one entity.

## Why a table should represent only one entity

Each table should represent a single real-world entity to avoid confusion and redundancy. For example, a `users` table should store only user-related data, not order details. Mixing multiple entities in one table makes data harder to manage, update, and scale, and violates normalization principles.

## Why redundant or derived data should be avoided in table design

Redundant data means storing the same information multiple times, while derived data is data that can be calculated from existing values. Both should be avoided because they increase inconsistency risk. For example, storing `total_order_amount` in the users table is unnecessary because it can be calculated from the orders table when needed.

## Importance of choosing correct data types while designing tables

Choosing correct data types ensures accuracy, performance, and storage efficiency. For example, using `INTEGER` for age prevents invalid values, and using `TIMESTAMP` for dates allows sorting and filtering. Wrong data types can cause logical errors, slow queries, and unnecessary memory usage.

## Conclusion

Schema design is the foundation of any reliable relational database. A well-thought-out schema ensures data integrity, simplifies backend development, improves performance, and supports long-term scalability. Poor schema design, on the other hand, creates technical debt and data problems that are difficult to fix later.
