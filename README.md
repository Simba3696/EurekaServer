# EurekaServer

A Netflix Eureka Service Discovery Server built with Spring Boot and Spring Cloud. Acts as the service registry for microservices in the Scaler system.

## Tech Stack

- Java 21
- Spring Boot 4.1.0
- Spring Cloud 2025.1.2
- Netflix Eureka Server 5.0.1

## Configuration

| Property | Value | Description |
|---|---|---|
| `server.port` | `8761` | Default Eureka server port |
| `eureka.client.register-with-eureka` | `false` | Prevents the server from registering itself |
| `eureka.client.fetch-registry` | `false` | Disables registry fetching on the server node |

## Running the Server

```bash
./mvnw spring-boot:run
```

The Eureka dashboard is available at [http://localhost:8761](http://localhost:8761).

## Registering a Client Service

Add the following dependency to client services:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

Point the client at this server via `application.properties`:

```properties
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
```

## Building

```bash
./mvnw clean package
```

## Running Tests

```bash
./mvnw test
```
