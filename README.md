# The Golden Book · Middleware

Shared business and data-access layer of **The Golden Book**, a platform for selling new and antique books. Every application in the suite (the [REST API](https://github.com/jorgeoleaa/thegoldenbook-rest-api), the [server-rendered web store](https://github.com/jorgeoleaa/thegoldenbook-web) and the [desktop back-office](https://github.com/jorgeoleaa/thegoldenbook-desktop)) depends on this library, so the domain rules live in one place.

> **Status:** the data-access layer is built on plain JDBC. An early migration to Hibernate has been started on this branch.

## Highlights

- **Layered design**: domain model → DAO interfaces and JDBC implementations → service layer that exposes the business operations.
- **Rich domain**: books, authors, subjects, literary genres, formats, languages and reading age groups; customers, employees and addresses (country, region, locality); orders, order items and statuses; reviews.
- **Search with criteria objects** (`BookCriteria`, `OrderCriteria`, `ReviewCriteria`) and paginated results, with the SQL built dynamically from the filters.
- **Connection pooling** with c3p0 and explicit transaction handling in the service layer.
- **Cross-cutting services**: transactional email with Apache Commons Email, file storage for book and profile images, input validation and encrypted passwords with Jasypt.
- **Clear error model** with dedicated `DataException`, `ServiceException` and `MailException` types.
- **Unit tests** with JUnit 5.

## Structure

```
com.thegoldenbook
├── model      domain objects and search criteria
├── dao        DAO interfaces + JDBC implementations
├── service    business services + implementations
├── config     configuration loading
└── util       JDBC, SQL and date helpers
```

## Tech stack

Java · JDBC · c3p0 · MySQL · Jasypt · Apache Commons (Email, Validator, Lang) · Log4j 2 · JUnit 5 · Maven

## Using it

Requirements: JDK, Maven and MySQL.

1. Create the database and set the connection, mail and file paths in `thegoldenbook-cfg.properties`.
2. Build and install the library into your local Maven repository:
   ```bash
   mvn clean install
   ```
3. Add it as a dependency of the application that needs it (the REST API, the web store or the desktop app).

## Related repositories

- [thegoldenbook-rest-api](https://github.com/jorgeoleaa/thegoldenbook-rest-api): REST API (JAX-RS)
- [thegoldenbook-web](https://github.com/jorgeoleaa/thegoldenbook-web): server-rendered web store (Servlets/JSP)
- [thegoldenbook-desktop](https://github.com/jorgeoleaa/thegoldenbook-desktop): back-office desktop app (Swing)
- [thegoldenbook-spa](https://github.com/jorgeoleaa/thegoldenbook-spa) and [thegoldenbook-mobile](https://github.com/jorgeoleaa/thegoldenbook-mobile): clients of the REST API
