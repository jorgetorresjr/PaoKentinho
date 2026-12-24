# Pão Kentinho Backend

REST API for a bakery production tracking application. It manages bread types and bake batches, and exposes each batch''s scheduled ready time.

The companion static frontend is available at [PaoKentinhoFront](https://github.com/jorgetorresjr/PaoKentinhoFront).

## Features

- Create and list bread types, and retrieve a bread type by ID.
- Register a bake batch for an existing bread type.
- List bake batches.
- Retrieve calculated batch status, including whether it is ready and the remaining minutes.

## Tech stack

- Java 17
- Spring Boot 3.5.4
- Gradle
- MySQL
- JDBC repositories

## Requirements

- JDK 17 or later
- MySQL Server
- Git (to clone the repository)

## Database setup

The application connects to a local MySQL database named `paokentinho`. Create the database and tables using the repository''s `ScriptBD` file, or run:

```sql
CREATE DATABASE paokentinho;
```

The application currently has `spring.jpa.hibernate.ddl-auto=update`, but its repositories use JDBC and expect the `pao` and `fornada` tables. Create those tables with `ScriptBD` before starting the API.

Configure the connection in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/paokentinho?useSSL=false&serverTimezone=UTC
spring.datasource.username=YOUR_MYSQL_USER
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

Update the username and password to match your local MySQL account.

## Run locally

From the repository root, use the Gradle wrapper:

Windows:

```powershell
.\gradlew.bat bootRun
```

macOS/Linux:

```bash
./gradlew bootRun
```

The API runs at `http://localhost:8080`.

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/paes` | List bread types |
| `GET` | `/paes/{id}` | Get one bread type |
| `POST` | `/paes` | Create a bread type |
| `GET` | `/fornadas` | List bake batches |
| `POST` | `/fornadas/{paoId}` | Register a batch for a bread type |
| `GET` | `/cliente/status-fornadas` | List batches with readiness status and remaining minutes |

### Example: create a bread type

```http
POST /paes
Content-Type: application/json

{
  "tipo": "Sourdough",
  "descricao": "Naturally leavened bread",
  "tempoForno": 45
}
```

### Data shape

A bread type uses the fields `id`, `tipo`, `descricao`, and `tempoForno`. A batch includes `id`, a nested `pao` object, and `horarioSaida` in `HH:mm:ss` format. The status endpoint wraps each batch in a `FornadaDTO` with `fornada`, `pronto`, and `minRestantes`.

## Frontend

The static pages use `http://localhost:8080` as their API base URL. Start this backend before opening a frontend page. The controllers allow cross-origin browser requests.

## Project structure

- `controllers`: REST endpoints for bread, batches, and customer status.
- `models/entities`: `Pao` and `Fornada` data objects.
- `models/repositories`: JDBC persistence and repository facade.
- `dtos`: response object for calculated batch status.
- `ScriptBD`: MySQL database and table setup script.

## License

No license file is currently included in this repository.

