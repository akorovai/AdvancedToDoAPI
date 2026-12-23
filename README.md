# Advanced To-Do API

A REST API for tasks that are more than a checkbox: tasks have categories, priorities, due dates, subtasks, a workflow and a history of changes.

**Stack:** Java 17 · Spring Boot 3 · Spring Data JPA · H2 · ModelMapper · Log4j2 · springdoc OpenAPI · JUnit 5 · Mockito

## Task types

| Type | Subtasks | How it moves forward |
|---|---|---|
| `SIMPLE` | None | `CREATED` → `IN_PROGRESS` → `DONE` |
| `ORDERED` | At least two | Subtasks are completed one by one, in order |
| `SUMMARY` | At least two | Subtasks are completed in any order. The task is done when all of them are |

Creating, changing, moving or deleting a task adds a record to its history.

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/categories` | List categories |
| `POST` | `/categories` | Create a category |
| `PUT` | `/categories/{id}` | Change a category |
| `DELETE` | `/categories/{id}` | Delete a category |
| `GET` | `/tasks/{id}` | Get a task with its subtasks |
| `GET` | `/tasks/sorted` | List tasks sorted by status or due date |
| `POST` | `/tasks` | Create a task |
| `PUT` | `/tasks/{id}` | Change a task |
| `PUT` | `/tasks/{id}/next` | Move a task one step forward |
| `PUT` | `/tasks/{id}/previous` | Move a task one step back |
| `DELETE` | `/tasks/{id}` | Delete a task |
| `GET` | `/tasks-history` | Browse the history of changes |

## Quick start

You need JDK 17 and Maven.

```bash
git clone https://github.com/akorovai/AdvancedToDoAPI.git
cd AdvancedToDoAPI
mvn spring-boot:run
```

Swagger UI opens at `http://localhost:8080/advanced-to-do-api`. The app uses a local H2 database in `data/`, recreates it on every start and fills it with sample tasks.

## Tests

36 unit and integration tests cover the controllers, services and a repository:

```bash
mvn test
```
