# Blogging Platform API

A RESTful blogging platform API developed with Java,
Spring Boot, and PostgreSQL as part of the Roadmap.sh
backend learning path.

The project demonstrates layered backend architecture,
relational database persistence, request validation,
structured error handling, and integration testing.

**Original assignment:**
[Blogging Platform API](https://roadmap.sh/projects/blogging-platform-api)

## Features

- Create, retrieve, update, and delete blog posts.
- Organize posts using categories and tags.
- Search posts by title, content, or category.
- Perform case-insensitive partial text matching.
- Validate incoming post data.
- Automatically maintain creation and modification timestamps.
- Return structured JSON error responses.
- Run the application and database using Docker Compose.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 21 | Application development |
| Spring Boot 3.5.3 | Backend framework |
| Spring MVC | REST API |
| Spring Data JPA | Database access |
| Hibernate | Object-relational mapping |
| PostgreSQL | Relational database |
| Jakarta Bean Validation | Request validation |
| Lombok | Reduction of boilerplate code |
| Gradle 8.14.2 | Build and dependency management |
| JUnit and MockMvc | Integration testing |
| H2 | In-memory test database |
| Docker and Docker Compose | Containerized environment |

## Architecture

```text
HTTP request
     |
     v
PostController
     |
     v
PostService --------> PostMapper
     |                     |
     |                     +-- DTO validation
     v
PostRepository
     |
     v
PostgreSQL
```

A global exception handler provides structured API error
responses across controller operations.

## Project Structure

The main application package is located under:

`src/main/java/io/github/patri22k/blogging/platform/api/`

```text
controller/     REST endpoints
dto/            Request data transfer objects
exception/      Structured errors and exception handling
mapper/         DTO mapping and validation
model/          JPA entities
repository/     Database access
service/        Application logic
```

The repository also includes integration tests,
Gradle Wrapper files, and Docker configuration.

## Data Model

Each blog post contains the following fields:

| Field | Description |
| --- | --- |
| `id` | Database-generated identifier |
| `title` | Post title |
| `content` | Post content |
| `category` | Post category |
| `tags` | List of associated tags |
| `createdAt` | Creation timestamp |
| `updatedAt` | Last modification timestamp |

Post creation and update requests require non-blank
title, content, and category fields, as well as a
non-empty list of non-blank tags.

## Prerequisites

For containerized execution:

- Docker
- Docker Compose

For local development and testing:

- Java Development Kit (JDK) 21

The Gradle Wrapper is included in the repository.

## Running with Docker Compose

Create a `.env` file in the repository root:

```dotenv
POSTGRES_DB=blogging
POSTGRES_USER=blogging
POSTGRES_PASSWORD=replace_with_a_secure_password
```

Build and start the application and database:

```bash
docker compose up -d --build
```

The API is available at:

`http://localhost:8080`

PostgreSQL is exposed on port 5432 by the original
Docker Compose configuration.

Stop the application:

```bash
docker compose down
```

The historical Compose configuration does not define
an explicit persistent database volume. Do not rely
on it for long-term data storage.

## Local Development

With a running PostgreSQL instance, configure the
following environment variables:

```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/blogging
export SPRING_DATASOURCE_USER=blogging
```

Set `SPRING_DATASOURCE_PASSWORD` to the corresponding
database password.

Start the application:

```bash
bash ./gradlew bootRun
```

Build the executable application:

```bash
bash ./gradlew bootJar
```

The generated JAR is located in `build/libs/`.

## API Endpoints

| Method | Endpoint | Success status |
| --- | --- | --- |
| POST | `/posts` | 201 Created |
| GET | `/posts` | 200 OK |
| GET | `/posts/{id}` | 200 OK |
| PUT | `/posts/{id}` | 200 OK |
| DELETE | `/posts/{id}` | 204 No Content |
| GET | `/posts?term=value` | 200 OK |

Requests for nonexistent posts return `404 Not Found`.

Invalid requests generally return `400 Bad Request`.

## Example Requests

### Create a post

```bash
curl -X POST http://localhost:8080/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Learning Spring Boot",
    "content": "Building a REST API with Java.",
    "category": "Technology",
    "tags": ["Java", "Spring Boot"]
  }'
```

### Retrieve posts

```bash
curl http://localhost:8080/posts
curl http://localhost:8080/posts/1
```

### Search posts

```bash
curl "http://localhost:8080/posts?term=java"
```

Search uses case-insensitive partial matching across
the title, content, and category fields.

### Delete a post

```bash
curl -X DELETE http://localhost:8080/posts/1
```

## Integration Tests

The original test suite uses Spring Boot, JUnit,
MockMvc, and an in-memory H2 database.

A separate PostgreSQL instance is not required
to execute the tests.

Run the tests:

```bash
bash ./gradlew test
```

The test report is generated at:

`build/reports/tests/test/index.html`

### Test Coverage

| Test class | Test methods |
| --- | ---: |
| PostControllerIntegrationTest | 2 |
| GetControllerIntegrationTest | 2 |
| UpdateControllerIntegrationTest | 2 |
| DeleteControllerIntegrationTest | 2 |
| Total | 8 |

Tests follow a behavior-driven naming convention:

`action_whenCondition_shouldReturnExpectedResult`

The suite primarily covers HTTP status codes,
request validation, and selected response fields.

## Known Limitations

- Authentication and authorization are not implemented.
- Post listing and search results are not paginated.
- General exceptions are mapped to HTTP 400 responses.
- Internal exception messages may be exposed to clients.
- PostgreSQL uses an unpinned Docker image tag.
- Docker Compose does not define a database healthcheck
  or an explicit persistent database volume.
- Integration tests do not cover every API behavior.
- H2 tests do not guarantee PostgreSQL compatibility.
- The successful deletion test does not assert the
  resulting HTTP response status.

The application is intended for educational use rather
than public production deployment.

## Project Status

This project was developed as a backend learning exercise
in 2025.

The original implementation, configuration, integration
tests, and Git history have been recovered from the
historical backend monorepo.

The project is archived and is no longer actively maintained.

## Author

Patrik Bajzík

- [GitHub](https://github.com/patrik-bajzik)
- [Website](https://www.patrikbajzik.sk/)
