# Spring Boot Microservices: Gateway, OAuth2 and Resilience

[![build](https://github.com/juan-pablo-marin/spring-microservices/actions/workflows/build.yml/badge.svg)](https://github.com/juan-pablo-marin/spring-microservices/actions/workflows/build.yml)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Gateway%20%7C%20OpenFeign-6DB33F?logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)

A small microservices system I built to practice the patterns that matter in production: a single entry point, token-based security, service-to-service calls, and fault tolerance.

## Architecture

```mermaid
flowchart LR
    client([Client]) -->|1. client_credentials| auth[micro-security-service<br/>OAuth2 Authorization Server<br/>:9000]
    auth -->|2. JWT| client
    client -->|3. Bearer JWT| gw[micro-gateway-service<br/>Spring Cloud Gateway<br/>:8082]
    gw -.->|validates JWT via JWKS| auth
    gw -->|/api/maker/**| m1[microservicio1<br/>Maker API<br/>:8080]
    gw -->|/micro/**| m2[microservicio2<br/>:8083]
    m2 -->|OpenFeign + Circuit Breaker| m1
    m1 --> db1[(MySQL<br/>rest_api_db)]
    m2 --> db2[(MySQL<br/>rest_api_db2)]
```

| Service | Port | Responsibility |
|---|---|---|
| `micro-security-service` | 9000 | **Spring Authorization Server**. Issues JWTs with the `client_credentials` grant (30-minute tokens) and publishes the JWKS. |
| `micro-gateway-service` | 8082 | **Spring Cloud Gateway** (reactive). Validates the JWT on every request, routes traffic, applies **circuit breakers** (Resilience4j), **retries** and **fallbacks**, and aggregates the Swagger docs of every service. |
| `microservicio1` | 8080 | Read-only Maker REST API backed by MySQL. |
| `microservicio2` | 8083 | Maker CRUD API. Also consumes `microservicio1` with **OpenFeign** and copies records from it (`POST /micro/savetoapi/{id}`). |

## Key features

- **Security at the edge:** only the gateway is exposed. Every route except Swagger requires a valid JWT signed by the authorization server.
- **Resilience:** circuit breakers with sliding windows, a time limiter and retries on 5xx responses. Fallback endpoints return a controlled response when a service is down.
- **Service-to-service communication** with OpenFeign.
- **Layered design:** controller → service → DAO → repository, with DTOs, MapStruct mappers and global exception handling (`@RestControllerAdvice`).
- **Observability** with Spring Boot Actuator: `health`, `metrics` and `circuitbreakers` endpoints.
- **API docs:** Swagger UI for every service, aggregated in the gateway.
- **Configuration through environment variables**, with defaults for local development.

## Running locally

Requirements: JDK 21+ and MySQL 8 (or Docker).

```bash
# MySQL for local development
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 mysql:8

# Start each service in its own terminal, in this order
cd micro-security-service && ./mvnw spring-boot:run
cd microservicio1         && ./mvnw spring-boot:run
cd microservicio2         && ./mvnw spring-boot:run
cd micro-gateway-service  && ./mvnw spring-boot:run
```

Get a token and call an API through the gateway:

```bash
TOKEN=$(curl -s -u web01:secretweb \
  -d "grant_type=client_credentials&scope=mcc-token" \
  http://localhost:9000/oauth2/token | jq -r .access_token)

curl -H "Authorization: Bearer $TOKEN" http://localhost:8082/api/maker/getAll
```

Swagger UI (aggregated): <http://localhost:8082/swagger-ui.html>

### Environment variables

| Variable | Default | Used by |
|---|---|---|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | local MySQL, `root` / `root` | microservicio1, microservicio2 |
| `MICROSERVICE1_URL` / `MICROSERVICE2_URL` | `http://localhost:8080` / `:8083` | gateway, microservicio2 |
| `URL_SECURITY_SERVICE_OAUTH` | `http://localhost:9000/oauth2/jwks` | gateway |
| `CLIENT_SECRET` | `secretweb` (development only) | security service |

## CI

GitHub Actions builds and tests the four services on every push. The two data services run their tests against a real MySQL service container.

## Roadmap

- `docker-compose.yml` to start the whole system with one command
- Service discovery (Eureka) instead of fixed URLs
- Integration tests with Testcontainers
