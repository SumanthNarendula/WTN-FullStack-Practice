# Screenshots Directory & Capture Checklist

> **Honesty Policy:** No fake screenshots are generated in this repository. Please capture real screenshots from your local machine after running the corresponding services/UI apps and save them using the exact filenames below.

## Backend (`Screenshots/Backend/`)
- [ ] `01-rest-api-tests.png` — `mvn test` passing output for `01-Spring-Boot-REST-API`
- [ ] `01-rest-api-postman.png` — Postman `GET /api/students` & `POST /api/students`
- [ ] `02-jpa-mysql-table.png` — MySQL `SELECT * FROM students;`
- [ ] `02-jpa-custom-queries.png` — Postman custom query results
- [ ] `03-adv-jpa-paged.png` — Postman paginated & sorted response
- [ ] `03-adv-jpa-tables.png` — Database tables showing 1:1, 1:N, M:N relationships
- [ ] `04-validation-400.png` — Postman `400 Bad Request` validation error JSON
- [ ] `04-notfound-404.png` — Postman `404 Not Found` error JSON
- [ ] `05-junit-mockito-results.png` — Terminal showing 11 passing JUnit/Mockito/MockMvc tests
- [ ] `06-swagger-ui.png` — Swagger UI (`http://localhost:8080/swagger-ui.html`)
- [ ] `06-swagger-try-it-out.png` — Swagger Try-it-out response
- [ ] `07-monolith-modules.png` — Postman calls to all 4 monolith modules
- [ ] `08-microservices-running.png` — Terminals running ports 8081, 8082, 8083
- [ ] `09-eureka-dashboard.png` — Eureka UI (`http://localhost:8761`) showing all 3 services UP
- [ ] `10-api-gateway-routing.png` — Postman gateway request showing custom routing header
- [ ] `11-resilience4j-fallback.png` — Fallback response & `/actuator/circuitbreakers` state
- [ ] `12-kafka-event-flow.png` — Producer log & Consumer `@KafkaListener` log side-by-side

## React & Node.js (`Screenshots/React/`)
- [ ] `01-react-setup.png` — Browser showing JSX Student app
- [ ] `02-components-props.png` — StudentCard list & StudentDetails panel
- [ ] `03-state-events.png` — Counter, Marks Calculator, and live Search
- [ ] `04-forms-validation.png` — Validation errors & successful registration
- [ ] `05-hooks-lifecycle.png` — Lifecycle log panel showing mount/update/unmount
- [ ] `06-hoc-render-props.png` — Console + UI showing `withLogger` & Render Props
- [ ] `07-context-api.png` — Theme toggle & Auth/Student context state
- [ ] `08-react-router.png` — Protected Dashboard nested route
- [ ] `09-nodejs-server.png` — `http://localhost:3001/api/students` JSON response
- [x] `10-react-springboot.png` — Full CRUD connected to Spring Boot backend (captured live on 2026-12-24 with the Student Service on 8081; 3 students visible)

## TypeScript (`Screenshots/TypeScript/`)
- [ ] `01-setup-basics.png` — Terminal running TS setup demo
- [ ] `02-data-types-functions.png` — Terminal output for grade & array demos
- [ ] `03-classes-objects.png` — Terminal output for StudentManager CRUD
- [ ] `04-inheritance-interfaces.png` — Terminal output for UG/PG polymorphism

## Angular (`Screenshots/Angular/`)
- [ ] `01-angular-setup.png` — Home/Header/Footer/Student layout
- [ ] `02-components-binding.png` — Two-way `ngModel` binding demo
- [ ] `03-directives-pipes.png` — Filtered table with custom pipes
- [ ] `04-parent-child.png` — Reusable StudentCard emitting events
- [ ] `05-lifecycle-hooks.png` — Console + UI showing all 8 lifecycle hooks
- [ ] `06-services-di.png` — Service-backed CRUD view
- [ ] `07-routing.png` — Dynamic route `/students/1`
- [ ] `08-httpclient.png` — Live Spring Boot API data in Angular
- [ ] `09-forms-validation.png` — Reactive & template-driven validation messages
- [ ] `10-angular-material.png` — Material Toolbar/Sidenav/Table/Paginator/Dialog dashboard

## Database & Postman (`Screenshots/Database/`, `Screenshots/Postman/`)
- [ ] `Database/mysql-schemas.png` — `SHOW DATABASES;` and `SHOW TABLES;`
- [ ] `Database/queries-output.png` — Join & aggregation query results
- [ ] `Postman/collection-runner.png` — Postman Collection Runner all green checks
