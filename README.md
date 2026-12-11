# Discovery Service

Netflix Eureka service registry for the [Gym CRM](https://github.com/march1830/gym-crm) microservices ecosystem.

## Tech Stack

- Java 21, Spring Boot 3.5.7, Spring Cloud 2025.0.0
- Spring Cloud Netflix Eureka Server
- Spring Boot Actuator (`/actuator/health`)

## Running

Runs on port `8761`. See the `docker-compose.yml` setup in [gym-crm](https://github.com/march1830/gym-crm) to start the full stack, or build locally with:

```bash
./mvnw clean package
```
