# springboot-vaadin-crud

[![Java CI with Maven](https://github.com/hendisantika/springboot-vaadin-crud/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/springboot-vaadin-crud/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot)
![Vaadin](https://img.shields.io/badge/Vaadin-25-00B4F0?logo=vaadin)

Simple CRUD application with a [Vaadin Flow](https://vaadin.com/flow) frontend and a Spring Data JPA backend.

## Tech Stack

| Component        | Version / Notes                                   |
|------------------|---------------------------------------------------|
| Java             | 25 (LTS)                                          |
| Spring Boot      | 4.2.0                                             |
| Vaadin           | 25.x (`vaadin-spring-boot-starter`)               |
| Persistence      | Spring Data JPA (Hibernate), Jakarta Validation   |
| Database         | H2 (default, in-memory) / MySQL (`mysql-connector-j`) |
| DB migration     | Flyway (`src/main/resources/db/migration`)        |
| Monitoring       | Spring Boot Actuator                              |
| Build            | Maven 3.9.11 via Maven Wrapper                    |

## Requirements

- JDK 25 (e.g. [Temurin](https://adoptium.net/) or Amazon Corretto)
- No local Maven installation needed – use the bundled `./mvnw`

## Getting Started

```bash
git clone https://github.com/hendisantika/springboot-vaadin-crud.git
cd springboot-vaadin-crud

# Run the application (H2 in-memory database)
./mvnw spring-boot:run
```

Open http://localhost:8080 in your browser. Actuator health endpoint: http://localhost:8080/actuator/health

### Using MySQL

By default an in-memory H2 database is used. To use MySQL instead, provide the datasource settings, e.g.:

```bash
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--spring.datasource.url=jdbc:mysql://localhost:3306/vaadin_crud --spring.datasource.username=root --spring.datasource.password=secret"
```

Flyway creates the `person` table automatically on startup.

## Build & Test

```bash
# Compile, run tests and package the executable jar
./mvnw clean package

# Run the packaged jar
java -jar target/springboot-vaadin-crud-0.0.1-SNAPSHOT.jar
```

## Project Structure

```
src/main/java/com/hendisantika/springbootvaadincrud
├── SpringbootVaadinCrudApplication.java   # Spring Boot entry point
└── backend
    ├── Person.java                        # JPA entity
    └── PersonRepository.java              # Spring Data repository
src/main/resources
├── application.properties
└── db/migration                           # Flyway migration scripts
```

## CI/CD & Dependency Updates

- **GitHub Actions** (`.github/workflows/maven.yml`) builds and tests the project with JDK 25 (Temurin) on every push and
  pull request to `master`, and submits the dependency graph to GitHub.
- **Dependabot** (`.github/dependabot.yml`):
  - Maven updates daily (05:00 Asia/Jakarta), grouped into `spring-boot`, `vaadin`, `database` and `maven-plugins`.
  - GitHub Actions updates weekly (Monday), grouped into a single PR.
  - Major upgrades of Spring Boot and Vaadin are ignored (done manually).
  - PRs are labeled and use conventional commit prefixes (`chore(deps)`, `ci(deps)`).

## Author

**Hendi Santika**

- Email: hendisantika@gmail.com
- Telegram: [@hendisantika34](https://t.me/hendisantika34)
- Link: [s.id/hendisantika](https://s.id/hendisantika)
