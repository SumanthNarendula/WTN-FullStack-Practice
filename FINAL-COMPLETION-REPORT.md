# Final Completion Report

Project: `D:\WTN-FullStack-Practice` (Day-01 to Day-25 structure)
Assessment source: `HANDS-ON LAB EXERCISES.docx` (backend, React/Node, TypeScript/Angular, capstone, and daily submission requirements). The referenced PDF was not present; the DOCX was used as the source of truth. The Capstone Project is excluded.
Report date: 2026-12-24

## 1. Scope and Method
- Inspected the existing project before modifying it. Backend 01–07, React 01–09,
  TypeScript 01–04, and Angular 01–06 already contained implementations.
- Completed the missing/empty areas: Backend 08–12 code, Backend 13 GenAI/mini-project
  documentation, React 10 mini-project, Angular 07–10 applications, and the main README
  plus this final report.
- Verified with real command execution: Maven tests, `npm run build`, and
  `npm run typecheck`. No screenshots or passing results were fabricated.
- External runtime services (MySQL, Kafka broker, Eureka, gateway) were not available
  as live processes during the session; Docker Desktop's daemon was not running.
  Related end-to-end checks are therefore classified as pending manual verification,
  while embedded-test verification is reported as passing.

## 2. Status Definitions
1. **Completed and tested** — code exists, builds, and automated tests/builds pass.
2. **Implemented but not tested** — code/documentation exists but runtime/browser/E2E
   verification was not performed.
3. **Pending manual verification** — requires an external service, a live browser, or
   manual review that could not be completed here.

## 3. Backend Exercises
| Exercise | Implementation | Verification | Status |
|----------|----------------|--------------|--------|
| 01 Spring Boot REST API | Student CRUD controller/service/repository, validation, MockMvc | `mvn test`: 2 tests pass | Completed and tested |
| 02 Spring Data JPA | MySQL/MySQL-compatible config, entity, repository, custom queries, H2 test | `mvn test`: 1 test passes | Completed and tested |
| 03 Advanced JPA | Pagination/sorting, one-to-one/one-to-many/many-to-many, JPQL, relationships | `mvn test`: 2 tests pass | Completed and tested |
| 04 Exception Handling/Validation | Custom exceptions, `@ControllerAdvice`, `@Valid` validation | `mvn test`: 4 tests pass | Completed and tested |
| 05 JUnit/Mockito/MockMvc | Service unit tests with Mockito, integration tests | `mvn test`: 11 tests pass | Completed and tested |
| 06 Swagger/OpenAPI | springdoc OpenAPI, documentation test | `mvn test`: 1 test passes | Completed and tested |
| 07 Monolithic Architecture | Four modules in one deploy, seeder, API test | `mvn test`: 1 test passes (test isolation fixed) | Completed and tested |
| 08 Microservices | Student (8081), Course (8082), Marks (8083) services; separate H2 databases/schemas; CRUD and validation | Each `mvn test`: 2 + 1 + 1 tests pass | Completed and tested (unit/integration) |
| 09 Eureka/OpenFeign/LoadBalancer | Eureka server (8761) with `/eureka/apps` test; Feign client demo (8084) with mocked Feign test | `mvn test`: 1 + 1 tests pass | Completed and tested (integration wiring); live registration pending manual |
| 10 API Gateway | Three `lb://` routes, gateway Eureka client, route test | `mvn test`: 1 test passes | Completed and tested (routing config); live gateway pending manual |
| 11 Resilience4J | Circuit breaker, 4-call window, 50% threshold, 60s open, fallback | `mvn test`: 1 test passes (circuit opens, fallback returned) | Completed and tested |
| 12 Kafka | Producer/consumer on `student-events`, embedded-broker test | `mvn test`: 1 test passes (event produced and consumed) | Completed and tested (embedded); live broker pending manual |
| 13 GenAI + mini-project | GenAI exercise outputs, mini-project runbook/checklist, optional Compose, fixed build paths | Documentation inspected; Compose not executed | Implemented but not tested |

### Backend fixes/changes made
- Fixed Exercise 07 test isolation (clear tables before the CRUD flow) and made the
  data seeder idempotent; `mvn test` now passes.
- Added Eureka client dependencies/config to the three 08 services and a test property
  that disables discovery during unit tests; all three still pass.
- Added the Eureka client to the gateway and corrected its YAML (validated by build/test).
- Fixed Resilience4J property accessor, gateway Flux collection, Hamcrest import, and
  Kafka `CopyOnWriteArrayList` import.

## 4. React and Node.js Exercises
| Exercise | Status | Verification |
|----------|--------|--------------|
| 01 Setup/JSX | Completed and tested | `npm run build` passes |
| 02 Components/Props | Completed and tested | Build passes |
| 03 State/Events | Completed and tested | Build passes |
| 04 Forms/Validation | Completed and tested | Build passes |
| 05 Hooks/Lifecycle | Completed and tested | Build passes |
| 06 HOC/Render Props | Completed and tested | Build passes |
| 07 Context API | Completed and tested | Build passes |
| 08 React Router | Completed and tested | Build passes |
| 09 Node.js (HTTP, modules, buffers, streams, fs) | Implemented; demos executed | All four demo scripts exit 0 with output (modules, buffers, streams, fs) |
| 10 React + Spring Boot mini-project | Completed and tested (runtime) | Production build passes; browser CRUD verified against the Student Service (students 2 and 3 created, table rendered); screenshot saved |

React 10 uses `fetch` against `http://localhost:8081/api/students` (or a Vite proxy),
with loading/error/success states, search, create/update/delete, and validation.

## 5. TypeScript Exercises
| Exercise | Status | Verification |
|----------|--------|--------------|
| 01 Setup/variables/templates | Completed and tested (build/typecheck) | `tsc --noEmit` passes |
| 02 Data types/functions/arrays | Completed and tested (build/typecheck) | `tsc --noEmit` passes |
| 03 Classes/objects | Completed and tested (build/typecheck) | `tsc --noEmit` passes |
| 04 Inheritance/interfaces | Completed and tested (build/typecheck) | `tsc --noEmit` passes |

Compiled output is produced by `npm run build`; the compiled demos were executed with
`node dist/...` for all four exercises and produced the expected student/grade output.

## 6. Angular Exercises
| Exercise | Status | Verification |
|----------|--------|--------------|
| 01 Setup/CLI | Completed and tested (pre-existing) | `npm run build` passes |
| 02 Components/Binding | Completed and tested (pre-existing) | Build passes |
| 03 Directives/Pipes | Completed and tested (template fixes) | Build passes |
| 04 Parent/Child | Completed and tested (template fixes) | Build passes |
| 05 Lifecycle | Completed and tested (template fixes) | Build passes |
| 06 Services/DI | Completed and tested (template/type fixes) | Build passes |
| 07 Routing | Completed this pass | Build passes; routing runtime not browser-tested |
| 08 HttpClient Integration | Completed this pass | Build passes; backend runtime not exercised |
| 09 Forms/Validation | Completed this pass | Build passes; submission to backend not exercised |
| 10 Angular Material Dashboard | Completed this pass | Build passes; API runtime not exercised |

Angular 07–10 were initially empty shells; routing pages, HttpClient service/components,
template-driven and reactive forms, and the Material dashboard (table/sort/paginator/search/
dialog/CRUD) were implemented. Build errors from literal `@Input`/`@if` text, missing
`src/styles.css`, and missing modules were fixed.

## 7. Database and Postman
- `Day-02-Spring-Data-JPA/Database-Scripts/`: database creation, tables, sample data, relationships, required/
  custom queries are present (valid SQL files, sizes listed).
- `Day-08-Microservices/Database-Scripts/06-microservices-schemas.sql`: microservice schemas.
- `Day-08-Microservices/Postman/`: Student, Course, Marks collections.
- `Day-10-API-Gateway/Postman/`: API Gateway collection, local environment, README, and testing guide.
- `Day-13-GenAI-and-Backend-Mini-Project/Postman/Microservices-Integration.postman_collection.json`: end-to-end flow.
  All parse as valid JSON. Collections were not executed against a live gateway in this session.

Status: artifacts present and syntactically valid; live request execution is pending manual
verification unless the services are running.

## 8. Documentation
- Per-exercise READMEs exist for Backend 01–13, React 01–10, TypeScript 01–04, and
  Angular 01–10 (07–10 were added/updated in this pass). They are now organized under
  Day-01…Day-25, with multi-exercise days using numbered subfolders.
- `Day-02…Day-25` contain the moved guides: database setup, Postman testing, React,
  TypeScript, Angular, backend, and architecture diagrams. `SCREENSHOT-CHECKLIST.md`
  documents where screenshots belong; `Day-20…/screenshots/` holds the one real React capture.
  No fake screenshots were created.

## 9. Final Status Counts
- Completed and tested: Backend 01–12 (31 surefire report entries, 0 failures, plus a live
  8081–8083 CRUD smoke), React 01–10
  builds, React 09 demo scripts, React 10 browser CRUD, TypeScript 01–04 builds/typechecks
  and compiled execution, Angular 01–10 builds, database/Postman artifacts.
- Implemented but not tested: Backend 13 Compose/mini-project execution and GenAI content
  review beyond inspection, Angular browser runtime.
- Pending manual verification: live MySQL/Kafka/Eureka/gateway end-to-end run (port 8080
  currently occupied), Angular browser screenshots/E2E, Postman live runs, and GitHub push
  (requires user approval; not done).

## 10. Known Limitations
1. Docker Desktop's daemon was not available, so the optional Compose stack and live
   MySQL/Kafka/Eureka/gateway flows were not executed.
2. Several automated tests use embedded H2/EmbeddedKafka or mocked Feign clients to keep
   them deterministic; this does not replace a live distributed-system run.
3. The assessment PDF referenced in the request was not present; the `.docx` lab exercise
   document was used as the source of truth.
4. Port 8080 is already occupied by a Jetty service returning HTTP 403 in this environment.
   The monolithic app (07) and the API gateway (10) both document port 8080, so their live
   end-to-end runs are blocked until that port is freed. The three 08 microservices were
   still smoke-tested live on 8081–8083.
5. No changes were pushed to GitHub (approval not given).
6. The project was reorganized into Day-01…Day-25 folders; the old `WTN-Assignments`
   technology tree and generated build outputs were removed after verification.
   See `REORGANIZATION-REPORT.md` for the moved-file mapping and verification results.

## 10.1 Runtime Verification Log (this pass)
| Check | Command / action | Result |
|-------|------------------|--------|
| All Maven modules | `mvn test` from each module directory | 15/15 exit 0; 0 failures/errors (including 11 tests in Exercise 05) |
| React 01–10 | `npm run build` | all exit 0 |
| React 09 Node demos | `node 01-modules-demo.js`, `02-buffers-demo.js`, `03-streams-demo.js`, `04-filesystem-demo.js` | all exit 0 with output |
| React 10 runtime | `npm run preview` on 5175 + Student Service on 8081; browser CRUD | Students created and listed (ids 2 and 3 via browser, id 1 via API); success banner and table rendered |
| React 10 screenshot | `capture_screenshot()` in the browser harness | `Day-20-NodeJS-and-React-Integration/screenshots/10-react-springboot.png` (canonical) |
| TypeScript 01–04 | `npm run build`, `npm run typecheck`, then `node dist/...` | all exit 0; compiled demos printed student/grade output |
| Angular 01–10 | `npm run build` | all exit 0 (production builds) |
| Live 08 microservice smoke | Start student/course/marks on 8081–8083; POST/GET via curl | Student 8081 returned 3 records; Course 8082 created CS101 id 1; Marks 8083 created id 1 with grade A+ and `/api/marks/student/3` returned it |
| Live gateway/Eureka/monolith | Start Eureka (8761), gateway (8080), monolith (8080) | Not run: port 8080 is held by `java.exe` PID 9400 (Services session), which returns HTTP 403/Jetty. The monolith startup exited 1 with `Web server failed to start. Port 8080 was already in use.` The gateway cannot bind its documented port either. |

Note: the browser harness’s synthetic coordinate click did not always trigger the React
form’s submit; dispatching the form’s submit event (or a real click after scrolling) did.
The application itself was not changed for this harness behavior. The resulting screenshot
shows the populated table and the success banner.

## 11. Recommended Next Steps
1. Start MySQL/Kafka/Eureka and run the mini-project through the gateway; capture real
   screenshots under the relevant day's `screenshots/` folder.
2. Run the Postman collections against the gateway and record responses.
3. Run React 10 with the Student Service and exercise CRUD/search in the browser, capturing
   screenshots under `Day-20-NodeJS-and-React-Integration/screenshots/`.
4. Run each Angular app with `ng serve` and capture the required screens.
5. Push to GitHub only after explicit approval.
