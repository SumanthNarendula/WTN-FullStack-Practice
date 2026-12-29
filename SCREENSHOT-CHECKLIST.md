# Screenshot Checklist (Day-wise)

> **Honesty Policy:** No fake screenshots are generated in this repository. Capture real
> screenshots from your local machine after running the corresponding services/UI apps and
> save them in the `screenshots/` folder of the day listed below. The one existing capture is
> marked `[x]`.

## Day-01 — Spring Boot REST API (`Day-01-Spring-Boot-REST-API/screenshots/`)
- [ ] `01-rest-api-tests.png` — `mvn test` passing output
- [ ] `01-rest-api-postman.png` — Postman `GET /api/students` & `POST /api/students`

## Day-02 — Spring Data JPA (`Day-02-Spring-Data-JPA/screenshots/`)
- [ ] `02-jpa-mysql-table.png` — MySQL `SELECT * FROM students;`
- [ ] `02-jpa-custom-queries.png` — Postman custom query results

## Day-03 — Advanced JPA (`Day-03-Advanced-JPA/screenshots/`)
- [ ] `03-adv-jpa-paged.png` — Postman paginated & sorted response
- [ ] `03-adv-jpa-tables.png` — Relationship tables (1:1, 1:N, M:N)

## Day-04 — Exception Handling & Validation (`Day-04-Exception-Handling-and-Validation/screenshots/`)
- [ ] `04-validation-400.png` — Postman `400` validation error JSON
- [ ] `04-notfound-404.png` — Postman `404` error JSON

## Day-05 — JUnit/Mockito (`Day-05-JUnit-Mockito-Testing/screenshots/`)
- [ ] `05-junit-mockito-results.png` — Terminal showing 11 passing tests

## Day-06 — Swagger/OpenAPI (`Day-06-Swagger-and-OpenAPI/screenshots/`)
- [ ] `06-swagger-ui.png` — Swagger UI listing Student endpoints
- [ ] `06-swagger-try-it-out.png` — Swagger Try-it-out response

## Day-07 — Monolithic Architecture (`Day-07-Monolithic-Architecture/screenshots/`)
- [ ] `07-monolith-modules.png` — Postman calls to all 4 monolith modules

## Day-08 — Microservices (`Day-08-Microservices/screenshots/`)
- [ ] `08-microservices-running.png` — Terminals running ports 8081, 8082, 8083

## Day-09 — Eureka/Feign (`Day-09-Eureka-Service-Discovery/screenshots/`)
- [ ] `09-eureka-dashboard.png` — Eureka UI showing the services UP

## Day-10 — API Gateway (`Day-10-API-Gateway/screenshots/`)
- [ ] `10-api-gateway-routing.png` — Gateway request/response showing routing

## Day-11 — Resilience4J (`Day-11-Resilience4J/screenshots/`)
- [ ] `11-resilience4j-fallback.png` — Fallback response & circuit-breaker state

## Day-12 — Kafka (`Day-12-Kafka-Integration/screenshots/`)
- [ ] `12-kafka-event-flow.png` — Producer/consumer logs side-by-side

## Day-14 to Day-19 — React (`Day-14…Day-19.../screenshots/`)
- Days 14–18:
  - [ ] `01-react-setup.png` — JSX Student app
  - [ ] `02-components-props.png` — StudentCard list & details panel
  - [ ] `03-state-events.png` — Counter, calculator, live search
  - [ ] `04-forms-validation.png` — Validation errors & successful registration
  - [ ] `05-hooks-lifecycle.png` — Mount/update/unmount lifecycle log
- Day-19:
  - [ ] `06-hoc-render-props.png` — `withLogger` and render-props UI/console
  - [ ] `07-context-api.png` — Theme/auth/student context state
  - [ ] `08-react-router.png` — Protected dashboard/nested route

## Day-20 — Node.js and React Integration (`Day-20-NodeJS-and-React-Integration/screenshots/`)
- [ ] `09-nodejs-server.png` — `http://localhost:3001/api/students` JSON
- [x] `10-react-springboot.png` — Full CRUD connected to Spring Boot (captured live 2026-12-24 with Student Service on 8081; 3 students visible)
- [ ] `React-10-dashboard.png` — Alternate root-level capture kept for reference

## Day-21 / Day-22 — TypeScript (`Day-21…/Day-22.../screenshots/`)
- [ ] `01-setup-basics.png` — TS setup demo output
- [ ] `02-data-types-functions.png` — Grade/array demo output
- [ ] `03-classes-objects.png` — StudentManager CRUD output
- [ ] `04-inheritance-interfaces.png` — UG/PG polymorphism output

## Day-23 to Day-25 — Angular (`Day-23…/Day-24…/Day-25.../screenshots/`)
- [ ] `01-angular-setup.png` — Home/Header/Footer/Student layout
- [ ] `02-components-binding.png` — Two-way `ngModel` demo
- [ ] `03-directives-pipes.png` — Filtered table with custom pipes
- [ ] `04-parent-child.png` — StudentCard emitting events
- [ ] `05-lifecycle-hooks.png` — Lifecycle hooks log
- [ ] `06-services-di.png` — Service-backed CRUD view
- [ ] `07-routing.png` — Dynamic route `/students/1`
- [ ] `08-httpclient.png` — Live Spring Boot API data in Angular
- [ ] `09-forms-validation.png` — Template/reactive validation messages
- [ ] `10-angular-material.png` — Material dashboard/table/paginator/dialog

## Database & Postman
- [ ] `Day-02-Spring-Data-JPA/screenshots/database-queries.png` — `SHOW DATABASES/TABLES` and query output
- [ ] `Day-10-API-Gateway/screenshots/postman-runner.png` — Collection Runner all green
