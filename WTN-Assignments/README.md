# Wipro TalentNext – Full Stack Practice Assignment

This repository contains the complete, locally organized practice work for the
**Wipro TalentNext – Day-wise Lab Practice Exercises**, covering Java/Spring Boot,
microservices and Spring Cloud, Kafka, GenAI exercises, React/Node.js, TypeScript,
and Angular.

## Quick Start
1. Open the exercise folder under `Backend/`, `React/`, `TypeScript/`, or `Angular/`.
2. Follow that exercise's `README.md` for setup and run commands.
3. Run the build/test command documented there (Maven, `npm run build`, or
   `npm run typecheck`).
4. Record screenshots in `Screenshots/` only after a real run.

> The original assessment source used for this revision is
> `HANDS-ON LAB EXERCISES.docx` (the lab exercise document). No separate PDF was
> present in the workspace at the start of this work.

## Repository Map
```
Backend/
  01-Spring-Boot-REST-API
  02-Spring-Data-JPA
  03-Advanced-JPA
  04-Exception-Handling-Validation
  05-JUnit-Mockito-Testing
  06-Swagger-OpenAPI
  07-Monolithic-Architecture
  08-Microservices/            (student, course, marks services)
  09-Eureka-Service-Discovery/ (eureka server + Feign/LoadBalancer client)
  10-API-Gateway/
  11-Resilience4J/
  12-Kafka-Integration/
  13-GenAI-Exercises/          (GenAI outputs + backend mini-project runbook)
React/
  01-React-Setup … 10-React-SpringBoot-Integration
TypeScript/
  01-Setup-Basics … 04-Inheritance-Interfaces
Angular/
  01-Angular-Setup … 10-Angular-Material
Database-Scripts/
Postman-Collections/
Documentation/
Screenshots/
```

## Verification Summary (as of the final report)
| Area | Build/Test Status |
|------|-------------------|
| Backend 01–07 | All modules build; JUnit/Mockito/MockMvc tests pass |
| Backend 08–12 | All modules build; service, gateway, Resilience4J, and Kafka integration tests pass |
| Backend 13 | Documentation/GenAI artifacts and mini-project runbook complete; Docker Compose not executed |
| React 01–10 | All production builds pass; React 09 demos and React 10 browser CRUD verified; screenshot in `Screenshots/React/10-react-springboot.png` |
| TypeScript 01–04 | `tsc --noEmit`/build passes; runtime execution not fully exercised |
| Angular 01–10 | All production builds pass; 07–10 completed during this pass |
| Database scripts | 6 SQL scripts present (schemas, data, relationships, queries, microservices) |
| Postman | 5 collections + environment present and valid JSON |

Runtime checks also passed for React 09’s Node demos, React 10’s browser CRUD flow, and the compiled TypeScript demos; all 15 Maven modules pass with 0 failures. Angular builds pass, but Angular browser runtime remains pending manual verification.

See `Documentation/Final-Completion-Report.md` for the three-status report
(completed and tested / implemented but not tested / pending manual verification).

## Important Notes
- Do not push to GitHub without explicit approval.
- Screenshots are not fabricated. If a runtime screenshot is required, start the
  application and capture it; otherwise document the manual-verification requirement.
- External services (MySQL, Kafka broker, Eureka, gateway) are optional for the
  automated tests; several tests use embedded H2/EmbeddedKafka so they pass without
  them. Live end-to-end runs are marked as pending manual verification.
