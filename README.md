<h1 align="center">Cloud-Native Patient Management System</h1>

<p align="center">
  Event-driven healthcare backend in Java 21: six Spring Boot services behind a JWT gateway, talking over REST, gRPC and Kafka, with an AWS CDK stack for LocalStack.
</p>

<p align="center">
  <img alt="Java 21" src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white" />
  <img alt="Spring Boot 3.4" src="https://img.shields.io/badge/Spring_Boot-3.4-6DB33F?logo=springboot&logoColor=white" />
  <img alt="Spring Cloud Gateway" src="https://img.shields.io/badge/Spring_Cloud_Gateway-2024.0-6DB33F?logo=spring&logoColor=white" />
  <img alt="Apache Kafka" src="https://img.shields.io/badge/Kafka-Protobuf-231F20?logo=apachekafka&logoColor=white" />
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-1.69-244C5A?logo=grpc&logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-cache_%2B_rate_limit-DC382D?logo=redis&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white" />
  <img alt="AWS CDK" src="https://img.shields.io/badge/AWS_CDK-Java-FF9900?logo=amazonwebservices&logoColor=white" />
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-metrics-E6522C?logo=prometheus&logoColor=white" />
</p>

<p align="center">
  <img src="docs/diagrams/architecture-runtime.svg" alt="Runtime architecture: client, API gateway, auth, patient, billing, appointment and analytics services, Kafka, Redis, PostgreSQL, Prometheus and Grafana" width="100%" />
</p>

This is a learning project, built while following a Spring microservices course (see [Credits](#credits)). The service code is small on purpose. What is worth looking at is how the pieces are wired together: gateway auth, a synchronous gRPC call with a Kafka fallback, event-fed read models, caching, metrics, and an infrastructure stack written in Java.

## What this demonstrates

| Skill | Evidence |
|---|---|
| API gateway with centralized auth | [`JwtValidationGatewayFilterFactory`](api-gateway/src/main/java/com/pm/apigateway/filter/JwtValidationGatewayFilterFactory.java) calls the auth service before routing; routes in [`application.yml`](api-gateway/src/main/resources/application.yml) |
| JWT issue and verify | [`JwtUtil`](auth-service/src/main/java/com/pm/authservice/util/JwtUtil.java) (JJWT, HMAC, 10 hour expiry), BCrypt passwords in [`SecurityConfig`](auth-service/src/main/java/com/pm/authservice/config/SecurityConfig.java) |
| Rate limiting | Redis-backed `RequestRateLimiter`, 5 requests/s with burst 5 per client IP: [`application.yml`](api-gateway/src/main/resources/application.yml), [`RateLimiterConfig`](api-gateway/src/main/java/com/pm/apigateway/config/RateLimiterConfig.java) |
| Synchronous RPC with a contract | [`billing_service.proto`](patient-service/src/main/proto/billing_service.proto), client [`BillingServiceGrpcClient`](patient-service/src/main/java/com/pm/patientservice/grpc/BillingServiceGrpcClient.java), server [`BillingGrpcService`](billing-service/src/main/java/com/pm/billingservice/grpc/BillingGrpcService.java) |
| Resilience | Resilience4j circuit breaker and retry around the gRPC call, with a fallback that publishes to Kafka: [`BillingServiceGrpcClient`](patient-service/src/main/java/com/pm/patientservice/grpc/BillingServiceGrpcClient.java), thresholds in [`application.properties`](patient-service/src/main/resources/application.properties) |
| Event-driven messaging | Protobuf events on Kafka: [`KafkaProducer`](patient-service/src/main/java/com/pm/patientservice/kafka/KafkaProducer.java), consumers in [appointment](appointment-service/src/main/java/com/pm/appointmentservice/kafka/KafkaConsumer.java), [billing](billing-service/src/main/java/com/pm/billingservice/kafka/KafkaConsumer.java) and [analytics](analytics-service/src/main/java/com/pm/analyticsservice/kafka/KafkaConsumer.java) |
| Local read model fed by events | Appointment service keeps a `cached_patient` table updated from patient events instead of calling patient-service: [`CachedPatient`](appointment-service/src/main/java/com/pm/appointmentservice/entity/CachedPatient.java), [`AppointmentService`](appointment-service/src/main/java/com/pm/appointmentservice/service/AppointmentService.java) |
| Caching | Redis cache manager with 10 minute TTL, `@Cacheable` on the paged patient query: [`RedisCacheConfig`](patient-service/src/main/java/com/pm/patientservice/cache/RedisCacheConfig.java), [`PatientService`](patient-service/src/main/java/com/pm/patientservice/service/PatientService.java) |
| Observability | Actuator and Micrometer Prometheus endpoint, an AOP cache-miss counter, and a Prometheus scrape config: [`PatientServiceMetrics`](patient-service/src/main/java/com/pm/patientservice/aspects/PatientServiceMetrics.java), [`prometheus.yml`](monitoring/prometheus.yml) |
| Infrastructure as code | AWS CDK (Java) stack with VPC, ECS Fargate, RDS, MSK, ElastiCache and ALBs: [`LocalStack.java`](infrastructure/src/main/java/com/pm/stack/LocalStack.java), [`localstack-deploy.sh`](infrastructure/localstack-deploy.sh) |
| Containers | Multi-stage Dockerfile per service, plus a [`compose.yaml`](compose.yaml) that runs the whole stack |
| API testing | REST Assured tests against the gateway: [`integration-tests`](integration-tests/src/test/java); `.http` request files in [`api-requests`](api-requests) |

## Services

| Service | Port | Responsibility | Tech |
|---|---|---|---|
| [`api-gateway`](api-gateway) | 4004 | Single entry point. Routes `/auth/**` and `/api/patients/**`, validates JWTs on patient routes, rate limits | Spring Cloud Gateway, Redis (reactive) |
| [`auth-service`](auth-service) | 4005 | `POST /login` returns a JWT, `GET /validate` checks one. Seeds one user | Spring Security, JJWT, JPA, PostgreSQL, springdoc |
| [`patient-service`](patient-service) | 4000 | Patient CRUD with paging, sorting and name search. Creates a billing account over gRPC and publishes events | Spring Web, JPA, PostgreSQL, Redis, Kafka, gRPC, Resilience4j, Actuator, springdoc |
| [`billing-service`](billing-service) | 4001 HTTP, 9001 gRPC | gRPC server for `CreateBillingAccount`. Also consumes the `billing-account` topic | grpc-spring-boot-starter, Kafka |
| [`appointment-service`](appointment-service) | 4006 | `GET /appointments?from=&to=` by start time range. Keeps a local copy of patient names from Kafka | Spring Web, JPA, PostgreSQL, Kafka |
| [`analytics-service`](analytics-service) | none set (see notes) | Kafka consumer that logs patient events | Spring Kafka, Protobuf |
| [`monitoring`](monitoring) | 9090 | Prometheus config; scrapes `patient-service` only | Prometheus |

Notes:
- `analytics-service` has no `server.port` in its properties, so it listens on Spring's default 8080 unless `SERVER_PORT` is set. The Dockerfile and the CDK stack both assume 4002. [`compose.yaml`](compose.yaml) sets `SERVER_PORT=4002`.
- `appointment-service` is not routed through the gateway and has no write endpoint. Its seed data comes from [`data.sql`](appointment-service/src/main/resources/data.sql).

## How data flows

**REST (steps 1 to 3 in the diagram).** A client calls the gateway on `:4004`. `/auth/**` goes to auth-service with the `/auth` prefix stripped. `/api/patients/**` first passes the `JwtValidation` filter, which sends the `Authorization` header to auth-service `GET /validate`, then goes to patient-service `/patients/**`. Every route, including `/auth/**`, goes through the Redis rate limiter.

**gRPC (step 4).** `POST /patients` saves the patient, then calls `BillingService.CreateBillingAccount` on billing-service (`:9001`, plaintext). The call is wrapped in `@CircuitBreaker(billingService)` and `@Retry(billingRetry)`. If it fails or the circuit is open, the fallback publishes a `BillingAccountEvent` to the `billing-account` topic and returns a `PENDING` response. The create still succeeds.

**Kafka (steps 5 and 6).** After the gRPC call, patient-service publishes `patient.created`; updates publish `patient.updated`. Payloads are Protobuf (`PatientEvent`: patientId, name, email). Appointment-service consumes both topics and upserts `cached_patient`. Billing-service consumes `billing-account` (it only logs the event today).

| Topic | Producer | Consumer |
|---|---|---|
| `patient.created` | patient-service | appointment-service |
| `patient.updated` | patient-service | appointment-service |
| `billing-account` | patient-service (gRPC fallback only) | billing-service |

## Run it locally

Requirements: Docker with Compose. Java and Maven are not needed, the Dockerfiles build the services.

```bash
docker compose up --build -d
```

[`compose.yaml`](compose.yaml) starts three PostgreSQL 17 databases, Redis, a single-node Kafka (KRaft), the six services, Prometheus and Grafana. The credentials and JWT secret in it are throwaway local values. The first build downloads Maven dependencies for each service and takes several minutes.

Log in with the seeded user from [`auth-service/src/main/resources/data.sql`](auth-service/src/main/resources/data.sql) (`testuser@test.com`, password `password123`) and call the API through the gateway:

```bash
TOKEN=$(curl -s -X POST localhost:4004/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"testuser@test.com","password":"password123"}' | sed 's/.*"token":"\([^"]*\)".*/\1/')

curl -s -H "Authorization: Bearer $TOKEN" 'localhost:4004/api/patients?page=1&size=5'

curl -s -X POST localhost:4004/api/patients \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":"Jane Smith","email":"jane.smith.new@example.com","address":"456 Oak Avenue","dateOfBirth":"1985-06-22","registeredDate":"2025-01-10"}'
```

Other useful URLs: Swagger UI at `localhost:4000/swagger-ui.html` (patient) and `localhost:4005/swagger-ui.html` (auth), OpenAPI JSON through the gateway at `localhost:4004/api-docs/patients` and `/api-docs/auth`, patient metrics at `localhost:4000/actuator/prometheus`, appointments at `localhost:4006/appointments?from=2025-05-20T00:00:00&to=2025-06-20T23:59:59`, Prometheus at `localhost:9090`.

Stop and remove everything with `docker compose down -v`.

### Configuration the services read

| Variable | Used by | Purpose |
|---|---|---|
| `SPRING_DATASOURCE_URL`, `_USERNAME`, `_PASSWORD` | auth, patient, appointment | PostgreSQL connection. Appointment defaults to `appointment-service-db` and `admin_user`/`password`; the other two have no default |
| `SPRING_JPA_HIBERNATE_DDL_AUTO`, `SPRING_SQL_INIT_MODE` | auth, patient, appointment | Schema updates and running `data.sql` |
| `JWT_SECRET` | auth | Base64 HMAC key (required, no default) |
| `SPRING_KAFKA_BOOTSTRAP_SERVERS` | patient, billing, analytics, appointment | Kafka address. Appointment defaults to `kafka:9092`; the others fall back to Spring's `localhost:9092` |
| `SPRING_DATA_REDIS_HOST` | patient | Redis host (default `localhost`) |
| `BILLING_SERVICE_ADDRESS`, `BILLING_SERVICE_GRPC_PORT` | patient | gRPC target (defaults `localhost`, `9001`) |
| `AUTH_SERVICE_URL`, `REDIS_HOST`, `REDIS_PORT` | gateway | Token validation target and rate limiter store |
| `SPRING_PROFILES_ACTIVE=prod` | gateway | Routes to `*.patient-management.local` names used on ECS |

The routes in the gateway's default `application.yml` use the Docker hostnames `auth-service` and `patient-service`, so running the gateway outside a Docker network needs those names to resolve.

## Infrastructure (AWS CDK on LocalStack)

<p align="center">
  <img src="docs/diagrams/architecture-aws-cdk.svg" alt="AWS CDK stack: VPC with public and private subnets, ALB, ECS Fargate services, RDS, ElastiCache, MSK, and a separate Grafana VPC" width="100%" />
</p>

[`LocalStack.java`](infrastructure/src/main/java/com/pm/stack/LocalStack.java) defines one stack:

- VPC across 2 AZs (public and private subnets, NAT gateways).
- ECS cluster with a Cloud Map namespace `patient-management.local`, and Fargate services (256 CPU, 512 MiB) for auth, billing, analytics, patient and Prometheus, plus the gateway behind an internet-facing ALB.
- Two RDS PostgreSQL 17.2 instances (`db.t2.micro`) with generated credentials in Secrets Manager.
- One ElastiCache Redis node, and an MSK cluster (2 brokers, `kafka.m5.xlarge`).
- Grafana behind its own ALB on port 3000. Because that service is not given the cluster, CDK creates a second VPC and cluster for it.

To synthesize the template (it writes `infrastructure/cdk.out/localstack.template.json`):

```bash
cd infrastructure
mvn compile org.codehaus.mojo:exec-maven-plugin:3.5.0:java -Dexec.mainClass=com.pm.stack.LocalStack
```

[`localstack-deploy.sh`](infrastructure/localstack-deploy.sh) then uploads that template to a `cf-templates` bucket on `localhost:4566`, recreates the `patient-management` CloudFormation stack and prints the gateway ALB DNS name. It needs the `aws` CLI and a running LocalStack. The synth command above was run and works; the deploy script was not run, so the deploy itself is untested.

## Testing

- `patient-service`, `billing-service` and `analytics-service` each have a `contextLoads` Spring Boot test in `src/test`. They are smoke tests, not behavior tests.
- [`integration-tests`](integration-tests/src/test/java) uses REST Assured against `http://localhost:4004`: login success and failure, an authorized patient list, and a loop of 10 requests that expects at least one HTTP 429. Start the stack first, then run the command below (all 4 tests passed against the compose stack):

```bash
cd integration-tests
mvn test
```

There is no CI workflow in the repository.

## Limitations and next steps

- **Analytics consumes a topic nobody publishes.** [`analytics-service`'s listener](analytics-service/src/main/java/com/pm/analyticsservice/kafka/KafkaConsumer.java) subscribes to `patient`, but patient-service publishes `patient.created` and `patient.updated`. As written, analytics never receives an event.
- **Billing is a stub.** `BillingGrpcService` returns a fixed account id and nothing is stored; the Kafka consumer only logs.
- **Authorization is authentication only.** The gateway filter ([`JwtValidationGatewayFilterFactory`](api-gateway/src/main/java/com/pm/apigateway/filter/JwtValidationGatewayFilterFactory.java)) checks that the token is valid. The `role` claim is not checked anywhere, and the patient and appointment services are reachable directly on their own ports without a token.
- **Patient service is slow by design.** `getPatients` has a `Thread.sleep(2000)` so cache hits are visible. Remove it before using the code for anything real.
- **No gRPC deadline.** The billing stub has no deadline. In a test with billing-service stopped, `POST /patients` took about 30 seconds before the circuit breaker fallback ran and the request returned 200.
- **Event publishing is not transactional.** Patient events are sent after the database save with no outbox, and send failures are only logged.
- **Secrets in the repo.** The CDK stack hard-codes a `JWT_SECRET` for auth-service and the seed user has a known password. Both are fine for a demo and should come from a secret store otherwise.
- **Security defaults.** Auth-service permits all requests and disables CSRF (the gateway is expected to be the only way in), gRPC is plaintext, and service-to-service traffic is not authenticated.
- **Tests are thin.** There are no unit tests for the services, no Testcontainers, and no contract tests for the Protobuf schemas (the `.proto` files are copied into each service).
- **CDK stack gaps.** Images are referenced by plain name (no ECR), appointment-service is not in the stack, and Prometheus scrapes only patient-service.
- **Next steps worth doing:** fix the analytics topic, add Testcontainers tests for the Kafka and gRPC paths, add a GitHub Actions build and test workflow, move the `.proto` files to a shared module, add an outbox for events, and put real authorization on the gateway.

## Credits

Based on a Spring microservices course by Chris Blakely. This repository is for learning and has no license file.
