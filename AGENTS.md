# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## Build & Run

```bash
# Build
./mvnw clean install

# Run the process-application module (http://localhost:8080) — the main module participants work in
cd services/process-application && ../../mvnw spring-boot:run

# Run a specific solution
cd solutions/exercise-01 && ../../mvnw spring-boot:run

# Load a reference solution into the process-application module (catch-up; valid: 00-07, two-digit; 00 = starter)
./mvnw -pl services/process-application antrun:run@load-solution -Dsolution=02

# Run all tests
./mvnw test

# Run a single test class
./mvnw test -Dtest=<TestClassName> -Dsurefire.failIfNoSpecifiedTests=false

# Optional: EnterpriseGlue The Bridge (additional UI, needs Docker; NOT required to run the app)
cd stack && docker-compose up -d
```

Operaton Cockpit: `http://localhost:8080/operaton/app/cockpit/` (admin/admin)

H2 console: `http://localhost:8080/h2-console` — JDBC URL `jdbc:h2:file:~/.operaton-training/exercise`, user `sa`,
empty password (the login form pre-fills `jdbc:h2:~/test`; replace it).

**Database:** no Docker, nothing to install or start. The app runs the engine on an embedded, file-based H2
(`~/.operaton-training/exercise.mv.db`), created on first start; the engine creates its `act_*` tables itself
(`operaton.bpm.database.schema-update: true`). State survives restarts; reset = stop the app and delete
`~/.operaton-training` (Windows: `%USERPROFILE%\.operaton-training`).
The running app locks the file — external DB tools cannot open it meanwhile (use the H2 console). If the
`TODO Exercise 1` block in `application.yaml` stays commented out while the pom deps are enabled, the app still
starts, but Spring Boot falls back to a throwaway in-memory H2 (log shows `jdbc:h2:mem:…`): no admin user (webapps
redirect to the Admin "Operaton Setup" page instead of a login), no H2 console (404 with `mvnw spring-boot:run`),
nothing survives a restart. Process tests (Exercise 4+) use the `test` profile with a separate in-memory H2
(`jdbc:h2:mem:operaton-test`).

EnterpriseGlue The Bridge (optional additional UI, Docker): `http://localhost:8081`
(`admin@enterpriseglue.com` / `adminadmin`). Register the engine under
Platform settings → Engines → Add engine with endpoint URL `http://host.docker.internal:8080/engine-rest`,
"How EnterpriseGlue connects" = "Connect directly to the engine" and username/password `admin`/`admin`
(the Bridge backend runs in Docker, so it reaches the host engine via `host.docker.internal`; the
engine ignores the credentials, but the Bridge won't store a credential-less direct engine).
The Bridge enforces an HTTPS-only "engine endpoint policy" in production mode; the
`EG_ENGINE_ALLOWED_HOSTS` / `EG_ENGINE_ALLOW_PRIVATE_HOSTS` / `EG_ALLOW_INSECURE_ENGINE_HTTP`
variables in `stack/docker-compose.yml` opt the plain-HTTP training engine back in.

## Architecture

Hexagonal architecture (ports & adapters), enforced at build time via ArchUnit tests (see "Architecture Rules" for the modules covered):

```
REST / JavaDelegates           Application              Operaton / Database
  (inbound adapters)   →   ports + services   →     (outbound adapters)
                               ↑
                            Domain
                        (engine-neutral)
```

**Package layout** under `src/main/java/io/miragon/training/`:

- `adapter/inbound/rest/` — Spring MVC REST controllers
- `adapter/inbound/operaton/` — JavaDelegate implementations (`DelegateExpression`)
- `adapter/outbound/operaton/` — Process engine adapter (start process instances, correlate messages)
- `adapter/outbound/db/` — JPA persistence adapter
- `application/port/inbound/` — Use case interfaces
- `application/port/outbound/` — Repository and process port interfaces
- `application/service/` — Use case implementations
- `domain/` — Pure Java domain model (records), no framework dependencies

## Key Technologies

- **Operaton** — Community-driven fork of Camunda 7, runs embedded in Spring Boot
- **JavaDelegate** — Service and send tasks use `DelegateExpression` (e.g. `#{sendWelcomeMailDelegate}`) to bind to Spring beans
- **ArchUnit** — Architecture tests in `ArchitectureTest.java`

## Project Structure

Multi-module Maven project:
- `services/process-application/` — The main module participants work in. Ships in the Aufgabe-1 (Hybrid) state:
  full hexagonal skeleton present, but Operaton deps/config/`@SpringBootApplication` (`TODO Exercise 1`)
  and the business-layer beans are commented out. The early ramp is gradual: Exercise 1 = switch the
  engine on + run the given start-form / Manual-Task model (no code); Exercise 2 = model a User Task
  with a self-made Generated Form + uncomment/implement the JavaDelegate (`TODO Exercise 2`, Cockpit
  start); Exercise 3 = uncomment the REST / persistence / message-correlation / confirm-endpoint /
  capacity-gateway layer and implement its engine stubs (`TODO Exercise 3`). The confirm endpoint
  (`POST /api/memberships/{id}/confirm`, `TaskService` query by business key) stays in every later
  solution; from Exercise 3 on the confirm User Task has no form.
- `templates/exercise-07/logistics-service/` — Aufgabe 7 starter for the remote-owner service, kept OUT of
  `services/` (and the default reactor) so `services/` stays clean for exercises 0–6. In Aufgabe 7 the
  participant copies it into `services/logistics-service` and adds the `<module>` line. It OWNS a small
  `sendWelcomeKit` process (Signal-Start → external task `shipWelcomeKit` → End), deploys its own BPMN into
  the engine at start-up, fulfils the task via the external-task client, and drives the engine via a typed
  client it **generates itself** (`openapi-generator-maven-plugin`, spec `operaton-engine-rest-openapi`,
  package `org.operaton.rest.client.*`) — Operaton has no published Java REST client (unlike the CIB seven
  training, which uses the CIB seven community REST client here). Runs on :8090. Ships dormant/compilable with
  `TODO Exercise 7` (the generator block + client wiring are commented out). Verified in CI via the
  `-Pexercise-07` profile.
  (Replaces the former `notification-service` / the separate `operaton-engine-client` module.)
- `templates/process-application-starter/` — Byte copy of the starter state of `services/process-application`
  (`src/` + `pom.xml`), outside the reactor; the baseline `load-solution` resets to. **Contract:** must stay
  byte-identical to the work module (CI: `diff -r`). After changing the starter, sync it:
  `rm -rf templates/process-application-starter/src && cp -R services/process-application/src templates/process-application-starter/ && cp services/process-application/pom.xml templates/process-application-starter/`
- `docs/` — Per-exercise instructions (`exercise-00.md … exercise-07.md`, `exercise-04-addon.md`, `extra-task-1.md`) + assets.
- `solutions/exercise-{01-07}/` + `solutions/extra-task-1/` — Cumulative solutions, each building on the previous.
  Extra Task 1 is nested like Exercise 7: `process-application/` (process-engine-api via the Operaton embedded
  adapter) + `logistics-service/` (process-engine-api via the Operaton remote adapter, which talks to `/engine-rest`
  through the holunda `c7-rest-client` Feign starter, `feign.client.config.default.url`; its model is deployed by
  the worker library's auto-deployment, `worker.deployment.enabled`, which runs in the process-engine-api lifecycle
  and so works with the remote adapter since process-engine-worker 0.9.0).
  Exercise 7 is nested into two sub-services: `solutions/exercise-07/process-application/` (the generic
  engine host, which additively broadcasts `Signal_MemberActivated`) + `solutions/exercise-07/logistics-service/`
  (the remote owner of the `sendWelcomeKit` process; generates its own typed engine client in-module).
- Startup check: `./mvnw verify` starts every service under `solutions/` once (`spring-boot:start`/`stop`,
  execution `startup-check` in `solutions/pom.xml`, in-memory H2, random port) and fails if it does not become
  ready. It runs on the runtime classpath, so it catches dependencies a library bump stops bringing
  transitively, which the tests (test classpath) miss. Per-service overrides: the exercise-07 logistics-service
  uses JMX port 9002, the extra-task-1 logistics-service runs without worker auto-deployment (no engine in CI).
- Generated process API: the solutions from Exercise 4 on commit `adapter/process/`, written by bpmn-to-code on every
  build. After a `.bpmn` change run `./mvnw generate-sources` and commit the result; `build.yml` fails when it is stale.
- `models/` — Reference BPMN/DMN models
- `stack/docker-compose.yml` runs only the optional **EnterpriseGlue The Bridge** (frontend on host `:8081`;
  backend + its own database are internal, not published), an additional UI that connects to the engine's
  `/engine-rest`. Docker is needed for nothing else; every exercise is completable without it. Set up in the
  optional last step of Exercise 1. It needs no code changes in any module — every module already exposes
  `engine-rest`.
- All modules (process-application + every solution) run on the same port (`8080`) and the same H2 file
  (`~/.operaton-training/exercise.mv.db`) — one module at a time; a second instance fails at startup with
  "Database may be already in use".
- `load-solution` (`-Dsolution=NN`, 00–07; 00 = starter) puts `services/process-application` into the "Exercise NN
  solved" state, deterministically (same NN → same `src/` + `pom.xml`, whatever was loaded before): backs up `src/` +
  `pom.xml` to `services/process-application/.load-solution-backup/<timestamp>/` (git-ignored); resets `src/main`,
  `src/test/java/.../process` and `src/test/resources` to the starter template, leaving out every file containing
  `TODO Exercise M` with M ≤ NN; copies solution NN on top (`src/main`, process tests, test resources); rebuilds
  `pom.xml` = starter pom with the `@exercise-N` blocks for N ≤ NN uncommented; deletes `target/`. `ArchitectureTest`
  is never touched. Afterwards: reload Maven; after going back, delete `~/.operaton-training`. No catch-up for
  `extra-task-1` and the `logistics-service` half of Exercise 7.
  - **Contract:** `TODO Exercise N` in a starter file under `src/` is load-bearing — solution N and every later
    solution must contain that file, unless it is dropped on purpose. Conversely,
    an unmarked starter file is always restored (a solution can only overwrite it), so a file a solution deletes or
    renames needs a marker. A new exercise number needs a new `solvedExercises` condition in the Ant task and in
    `validate_nn` of `.github/scripts/check-load-solution.sh`; the last exercise is nested (special case in both).
  - Prepared pom blocks: every dependency/plugin a solution pom adds must exist in the starter pom as one, or
    `load-solution` won't bring it. Format: a `TODO Exercise N` comment for participants, then
    `<!-- @exercise-N[-suffix]:begin – … -->`, `<!--` on its own line, the XML, `-->` on its own line,
    `<!-- @exercise-N[-suffix]:end -->`. Existing: `@exercise-1` (Operaton starters), `@exercise-4`
    (`operaton-bpm-assert`, Process Test Coverage `io.github.ronalders:operaton-process-test-coverage-spring-test`,
    `kotlin-reflect`), `@exercise-4-addon` ×2 (`bpmn-to-code-runtime`, `bpmn-to-code-maven` plugin).

- Process Test Coverage (Exercise 4+, activated by `src/test/resources/META-INF/spring/…AutoConfiguration.imports`):
  the Operaton port 1.0.0 registers a compensation event handler with a non-null payload parameter, so every
  process test that throws compensation fails with a `NullPointerException`. The provided test class
  `process/util/CompensationCoverageWorkaround` (starter, solutions 06/07) removes that handler again; the report
  misses only compensation boundary events. Drop it once a fixed extension version is out.

## Domain

All exercises use the MiraVelo Inner Circle membership ("Membership") from Aufgabe 0. The BPMN file is
`membership.bpmn`, the process key is `membership` and the start message is `Message_MembershipRequested`.

Workflow: register → send confirmation mail → wait for confirmation (with timer retry/abort) → send welcome mail.

## Architecture Rules (ArchUnit)

Architecture constraints are verified at test time by the `ArchitectureTest` of `services/process-application` (and its starter copy), `solutions/extra-task-1/process-application` and `solutions/extra-task-1/logistics-service`. Domain classes must have zero framework imports; adapters must only depend on application ports. Run `./mvnw test -Dtest=ArchitectureTest -Dsurefire.failIfNoSpecifiedTests=false` to verify; the flag skips the modules without that test.

The solutions `exercise-01` to `exercise-07` have no `ArchitectureTest` of their own. To check one, load it into `services/process-application` (`load-solution`); the module's test stays in place.
