# MedSphere API Gateway

A centralized, edge-routing gateway service built on **Spring Cloud Gateway** to provide intelligent traffic routing, unified security, and CORS management for the MedSphere ecosystem.

---

## 1. System Role & Routing Topology

The API Gateway acts as the sole public-facing reverse proxy. It receives all client requests from the frontend and routes them to downstream microservices discovered via **Netflix Eureka**.

```text
             +-----------------------+
             |   Client Requests     |
             +-----------+-----------+
                         |
                         v
             +-----------+-----------+
             |  API Gateway (:7000)  |
             +-----------+-----------+
                         |
     +-------------------+-------------------+
     |                   |                   |
     v                   v                   v

+-----------------+ +-----------------+ +-----------------+
| Doctor Service  | | Medical Service | | Appt. Service   |
| (:9002)         | | (:9004)         | | (:9003)         |
+-----------------+ +-----------------+ +-----------------+
```

### Request Flow

```text
Frontend
   |
   | HTTP/REST
   v
API Gateway :7000
   |
   | Service Discovery
   v
Netflix Eureka
   |
   +------> DOCTOR-SERVICE
   |
   +------> MEDICAL-SERVICE
   |
   +------> APPOINTMENT-SERVICE
```

---

## 2. Key Responsibilities

### Dynamic Service Discovery Routing

The gateway resolves downstream services using:

```text
lb://SERVICE-NAME
```

Service instances are discovered dynamically through Netflix Eureka, allowing the gateway to route requests without hard-coding individual service hosts.

### Global CORS Negotiation

The gateway handles browser CORS requirements globally, including:

* `OPTIONS` preflight requests
* `GET`
* `POST`
* `PUT`
* `DELETE`
* `PATCH`

The current configuration allows requests from all origins:

```yaml
allowedOrigins: "*"
```

> For production environments, consider restricting `allowedOrigins` to trusted frontend domains.

### Path Rewriting & Validation

The gateway exposes API routes under:

```text
/api/v1/*
```

and forwards matching requests to the appropriate internal microservice.

---

## 3. Configuration

Configuration is located at:

```text
src/main/resources/application.yml
```

### `application.yml`

```yaml
server:
  port: 7000

spring:
  application:
    name: api-gateway

  cloud:
    gateway:
      globalcors:
        corsConfigurations:
          '[/**]':
            allowedOrigins: "*"
            allowedMethods:
              - GET
              - POST
              - PUT
              - DELETE
              - OPTIONS
              - PATCH
            allowedHeaders: "*"

      routes:
        - id: doctor-service-route
          uri: lb://DOCTOR-SERVICE
          predicates:
            - Path=/api/v1/doctors/**

        - id: medical-service-route
          uri: lb://MEDICAL-SERVICE
          predicates:
            - Path=/api/v1/medical-services/**, /api/v1/services/**

        - id: appointment-service-route
          uri: lb://APPOINTMENT-SERVICE
          predicates:
            - Path=/api/v1/appointments/**

eureka:
  instance:
    preferIpAddress: false

  client:
    serviceUrl:
      defaultZone: http://vm-node-a.platform:9001/eureka/,http://vm-node-b.platform:9001/eureka/,http://vm-node-c.platform:9001/eureka/
```

---

## 4. Route Mapping

| Public API Route              | Target Service        | Service Port |
| ----------------------------- | --------------------- | -----------: |
| `/api/v1/doctors/**`          | `DOCTOR-SERVICE`      |       `9002` |
| `/api/v1/medical-services/**` | `MEDICAL-SERVICE`     |       `9004` |
| `/api/v1/services/**`         | `MEDICAL-SERVICE`     |       `9004` |
| `/api/v1/appointments/**`     | `APPOINTMENT-SERVICE` |       `9003` |

The gateway uses Eureka service discovery rather than directly routing to these ports.

---

## 5. Eureka Service Discovery

The API Gateway connects to multiple Eureka server instances for service discovery and availability.

Configured Eureka servers:

```text
http://vm-node-a.platform:9001/eureka/
http://vm-node-b.platform:9001/eureka/
http://vm-node-c.platform:9001/eureka/
```

The gateway uses:

```yaml
eureka:
  instance:
    preferIpAddress: false
```

This configuration allows Eureka to advertise service hostnames rather than IP addresses.

---

## 6. Health Checks & Diagnostics

### Gateway Health

Check the gateway's health using:

```http
GET http://localhost:7000/actuator/health
```

Expected endpoint:

```text
http://localhost:7000/actuator/health
```

### Route Discovery

To inspect the routes registered by Spring Cloud Gateway:

```http
GET http://localhost:7000/actuator/gateway/routes
```

Expected endpoint:

```text
http://localhost:7000/actuator/gateway/routes
```

These endpoints are useful for verifying gateway availability, route registration, and service-discovery configuration.

---

## 7. Build & Run

### Prerequisites

Ensure the following are installed:

* Java 17+ or the version required by the project
* Maven
* Access to the configured Eureka servers

### Build the Application

Run:

```bash
mvn clean package -DskipTests
```

This creates the packaged JAR inside the `target` directory.

### Run the Gateway

```bash
java -jar target/api-gateway-0.0.1-SNAPSHOT.jar --server.port=7000
```

The gateway will be available on:

```text
http://localhost:7000
```

---

## 8. Example API Requests

### Doctor Service

```http
GET http://localhost:7000/api/v1/doctors/
```

The request is routed to:

```text
DOCTOR-SERVICE
```

### Medical Service

```http
GET http://localhost:7000/api/v1/medical-services/
```

The request is routed to:

```text
MEDICAL-SERVICE
```

### Appointment Service

```http
GET http://localhost:7000/api/v1/appointments/
```

The request is routed to:

```text
APPOINTMENT-SERVICE
```

---

## 9. Architecture Summary

The MedSphere API Gateway provides a centralized entry point for the frontend and abstracts the internal microservice architecture.

```text
                         MedSphere Frontend
                                |
                                | HTTP/REST
                                v
                    +------------------------+
                    |   API Gateway :7000    |
                    +-----------+------------+
                                |
                         Service Discovery
                                |
                                v
                    +------------------------+
                    |     Netflix Eureka     |
                    +-----------+------------+
                                |
              +-----------------+-----------------+
              |                 |                 |
              v                 v                 v
       +-------------+   +-------------+   +-------------+
       |   Doctor    |   |   Medical   |   | Appointment |
       |   Service   |   |   Service   |   |   Service   |
       |    :9002    |   |    :9004    |   |    :9003    |
       +-------------+   +-------------+   +-------------+
```

The architecture provides:

* Centralized API access
* Dynamic service discovery
* Load-balanced service routing
* Global CORS handling
* Consistent API paths
* Health and diagnostic endpoints
* Separation between public APIs and internal microservices
