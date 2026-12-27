# library-api

library-api is a backend for running a small library: the book catalog, its members and their loans. I built it step by step to learn Spring Boot, from a first endpoint to a containerized application with tests, monitoring and security checks.

## Features

- Browse and search the catalog by title, author, category, year and whether a copy is free.
- Add a book with only its ISBN: the title, description, year and page count are looked up in [Open Library](https://openlibrary.org).
- Sign up, borrow up to 3 books for 14 days each and return them. Members with an overdue book cannot borrow another.
- When two members ask for the last copy at the same moment, only one gets it.
- Overdue loans are marked every night and the member gets a reminder. Emails and SMS messages are written to the log instead of being sent.
- Members see only their own loans. Librarians manage the catalog and see every loan.
- Too many sign-in or sign-up attempts from one client are refused for a while.
- Every change is recorded: who did what, and whether it worked.
- Try every request in the browser with the interactive API documentation.
- Health checks and metrics for monitoring.

## Tech stack

| Category    | Technology                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------- |
| Framework   | [Spring Boot 4.2](https://spring.io/projects/spring-boot) with Spring Data JPA              |
| Language    | Java 21                                                                                     |
| Database    | [PostgreSQL 18](https://www.postgresql.org) with [Flyway](https://github.com/flyway/flyway) |
| Cache       | [Redis 8](https://redis.io)                                                                 |
| Sign-in     | [Spring Security](https://spring.io/projects/spring-security) with JWT                      |
| API docs    | [springdoc-openapi](https://springdoc.org) with Swagger UI                                  |
| Tests       | [JUnit](https://junit.org) and [Testcontainers](https://testcontainers.com)                 |
| Code checks | [Error Prone](https://errorprone.info) and [Spotless](https://github.com/diffplug/spotless) |
| Deployment  | [Docker Compose](https://docs.docker.com/compose/)                                          |

## Getting started

Requires JDK 21 or newer and Docker.

```sh
cp .env.example .env         # then set the passwords and JWT_SECRET in it
docker compose up -d --wait  # start PostgreSQL and Redis
./mvnw spring-boot:run       # http://localhost:8080
```

The API documentation is at `http://localhost:8080/swagger-ui.html`.

## Tests

```sh
./mvnw verify  # code checks and tests, needs Docker
```

## License

[MIT](LICENSE)
