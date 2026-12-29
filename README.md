# Wipro TalentNext – Full Stack Practice (Day-wise, Day-01 to Day-25)

This repository contains the complete Wipro TalentNext full-stack practice: Java/Spring Boot
backend, microservices/cloud, Kafka, GenAI exercises, React/Node.js, TypeScript, and Angular.
All 25 day folders live directly in this directory. Source was reorganized from the previous
technology-based `WTN-Assignments` tree without rewriting working code.

> **Assessment source note:** the referenced PDF was not present in the project or Downloads.
> The attached `HANDS-ON LAB EXERCISES.docx` was used as the source of truth. The 25-day
> grouping is a reorganization of the documented exercises into day folders; no exercise
> requirements were invented. The Capstone Project is excluded per the request.

## Quick Links

- [Final Completion Report](FINAL-COMPLETION-REPORT.md)
- [Reorganization Report](REORGANIZATION-REPORT.md)
- [Screenshot Checklist](SCREENSHOT-CHECKLIST.md)
- [Root README](#day-index)

## Day Index

| Day | Folder | Contents / exercises | Status |
|-----|--------|----------------------|--------|
| 01 | [Day-01-Spring-Boot-REST-API](Day-01-Spring-Boot-REST-API/README.md) | Spring Boot REST API: Student CRUD, validation, MockMvc | Completed and tested |
| 02 | [Day-02-Spring-Data-JPA](Day-02-Spring-Data-JPA/README.md) | Spring Data JPA, entities/repositories/custom queries, MySQL scripts | Completed and tested |
| 03 | [Day-03-Advanced-JPA](Day-03-Advanced-JPA/README.md) | Pagination/sorting, relationships, JPQL, custom queries | Completed and tested |
| 04 | [Day-04-Exception-Handling-and-Validation](Day-04-Exception-Handling-and-Validation/README.md) | Custom exceptions, `@ControllerAdvice`, `@Valid` | Completed and tested |
| 05 | [Day-05-JUnit-Mockito-Testing](Day-05-JUnit-Mockito-Testing/README.md) | JUnit, Mockito, MockMvc (11 tests) | Completed and tested |
| 06 | [Day-06-Swagger-and-OpenAPI](Day-06-Swagger-and-OpenAPI/README.md) | springdoc OpenAPI and endpoint documentation | Completed and tested |
| 07 | [Day-07-Monolithic-Architecture](Day-07-Monolithic-Architecture/README.md) | Four-module monolith, seeder, API test | Completed and tested (unit); live 8080 blocked |
| 08 | [Day-08-Microservices](Day-08-Microservices/README.md) | Student (8081), Course (8082), Marks (8083) services; Postman; DB schema | Completed and tested (unit + live 8081–8083 smoke) |
| 09 | [Day-09-Eureka-Service-Discovery](Day-09-Eureka-Service-Discovery/README.md) | Eureka server (8761), Feign/LoadBalancer client (8084) | Completed and tested (unit); live registration pending |
| 10 | [Day-10-API-Gateway](Day-10-API-Gateway/README.md) | API gateway routes, Postman collection/environment, testing guide | Completed and tested (routing config); live gateway pending |
| 11 | [Day-11-Resilience4J](Day-11-Resilience4J/README.md) | Circuit breaker, fallback, resilience test | Completed and tested |
| 12 | [Day-12-Kafka-Integration](Day-12-Kafka-Integration/README.md) | Kafka producer/consumer with EmbeddedKafka test | Completed and tested (embedded); live broker pending |
| 13 | [Day-13-GenAI-and-Backend-Mini-Project](Day-13-GenAI-and-Backend-Mini-Project/README.md) | GenAI prompts/evaluations, backend mini-project, Compose, integration Postman | Implemented/documented; Compose and live E2E pending |
| 14 | [Day-14-React-Setup-and-JSX](Day-14-React-Setup-and-JSX/README.md) | React setup, JSX, project structure | Build passes; browser runtime pending |
| 15 | [Day-15-React-Components-and-Props](Day-15-React-Components-and-Props/README.md) | Components, props, composition | Build passes; browser runtime pending |
| 16 | [Day-16-React-State-and-Events](Day-16-React-State-and-Events/README.md) | State, events, forms basics | Build passes; browser runtime pending |
| 17 | [Day-17-React-Forms-and-Validation](Day-17-React-Forms-and-Validation/README.md) | Controlled/uncontrolled forms and validation | Build passes; browser runtime pending |
| 18 | [Day-18-React-Hooks-and-Lifecycle](Day-18-React-Hooks-and-Lifecycle/README.md) | useRef, useEffect, lifecycle concepts | Build passes; browser runtime pending |
| 19 | [Day-19-React-HOC-Context-and-Router](Day-19-React-HOC-Context-and-Router/README.md) | HOC/render props, Context API, React Router/protected routes (3 exercise subfolders) | Builds pass; browser runtime pending |
| 20 | [Day-20-NodeJS-and-React-Integration](Day-20-NodeJS-and-React-Integration/README.md) | Node.js HTTP/modules/buffers/streams/FS; React–Spring Boot integration; screenshots | Node demos run; React 10 browser CRUD verified |
| 21 | [Day-21-TypeScript-Fundamentals](Day-21-TypeScript-Fundamentals/README.md) | Setup, variables/types, arrays/objects, functions, loops/conditions (2 exercise subfolders) | Build, typecheck, and compiled execution pass |
| 22 | [Day-22-TypeScript-Classes-and-Inheritance](Day-22-TypeScript-Classes-and-Inheritance/README.md) | Classes/constructors/properties/methods, inheritance, interfaces, Student examples (2 subfolders) | Build, typecheck, and compiled execution pass |
| 23 | [Day-23-Angular-Setup-and-Components](Day-23-Angular-Setup-and-Components/README.md) | Angular CLI/setup, components, interpolation/binding/two-way binding (2 subfolders) | Builds pass; browser runtime pending |
| 24 | [Day-24-Angular-Directives-Services-and-Lifecycle](Day-24-Angular-Directives-Services-and-Lifecycle/README.md) | Structural directives, ngClass/ngStyle, pipes, parent-child/EventEmitter, lifecycle hooks, services/DI (4 subfolders) | Builds pass; browser runtime pending |
| 25 | [Day-25-Angular-Routing-Forms-and-Material](Day-25-Angular-Routing-Forms-and-Material/README.md) | Routing, HttpClient, template/reactive forms/validation, Angular Material dashboard (4 subfolders) | Builds pass; browser runtime and Material dialog pending |

## Verification Summary

- **Backend:** all 15 Maven modules pass `mvn test` (31 surefire report entries, 0 failures/errors),
  including 11 tests in Exercise 05. Live 8081–8083 CRUD smoke passed.
- **React:** all 10 projects pass `npm run build`; React 09 Node demos run; React 10 browser CRUD
  was verified against the live Student Service, with a real screenshot in
  `Day-20-NodeJS-and-React-Integration/screenshots/`.
- **TypeScript:** all 4 projects pass build and `typecheck`; compiled demos were executed with `node`.
- **Angular:** all 10 projects pass production `ng build`; browser runtime remains pending manual
  verification.
- **Database/Postman:** SQL scripts and Postman JSON are present and syntactically valid; live
  MySQL/Kafka/Eureka/gateway runs and Postman execution remain pending manual verification.
- **Blocked:** port 8080 is held by an unrelated Java/Jetty process (PID 9400, HTTP 403), so the
  monolith and API gateway cannot bind their documented port in this environment. See
  [FINAL-COMPLETION-REPORT.md](FINAL-COMPLETION-REPORT.md) for the exact error.

## Repository / Git Notes

- All assignment work is inside this folder. No exercise code remains in the old
  `WTN-Assignments/Backend`, `/React`, `/Angular`, `/TypeScript`, `/Database-Scripts`,
  `/Postman-Collections`, `/Documentation`, or `/Screenshots` technology folders.
- The existing Git repository and `.git` folder were left intact. No commit or push was made;
  GitHub submission requires explicit approval.
- Generated build outputs (`target`, `dist`, `node_modules`, `.angular`) are not part of the
  deliverable source and were removed during cleanup.
