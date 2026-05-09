# Bluetunnel Development Plan

## Project Positioning

Bluetunnel is a distributed multi-tenant SQL gateway with a decoupled
server-engine architecture. The server accepts client connections, normalizes
requests from multiple frontend protocols, manages sessions and operations, and
launches or discovers isolated engine processes that execute queries.

The first development goal is to build a minimal but correct end-to-end path:

```text
Client -> FrontendService -> BackendService -> SessionManager
    -> EngineRef / EnginePool -> Engine process -> Result fetching
```

After that path is stable, development should broaden toward multi-protocol
compatibility, multiple engine implementations, high availability, plugin-based
tenant customization, authentication, distribution packaging, and production
verification.

## Source Material

This plan is derived from the architecture diagrams in `docs/arc` and the
development rules in `AGENT.md`.

- `docs/arc/01-overall-architecture.png` defines the full client, server,
  service discovery, engine, and resource-layer topology.
- `docs/arc/02-server-internal-services.png` defines the main services inside
  `BluetunnelServer`.
- `docs/arc/03-query-execution-flow.png` defines the open-session,
  execute-statement, fetch-results, and close-session sequence.
- `docs/arc/04-engine-launch-process.png` defines engine discovery, locking,
  process launch, registration, and client creation.
- `docs/arc/05-engine-sharing-levels.png` and
  `docs/arc/06-server-local-vs-server.png` define engine sharing levels and the
  key ZooKeeper path difference between `SERVER_LOCAL` and `SERVER`.
- `docs/arc/07-zookeeper-service-discovery.png` defines ZooKeeper paths for
  server registration, engine registration, distributed locks, and sequence
  numbers.
- `docs/arc/08-plugin-system.png` defines plugin loading and invocation points.
- `docs/arc/09-frontend-protocol-routing.png` defines frontend protocol routing
  into a unified backend service.
- `docs/arc/10-engine-internal-architecture.png` defines the internal structure
  of engine processes.
- `docs/arc/11-authentication-flow.png` defines authentication, authorization,
  session limiting, session config overlay, group resolution, and engine share
  path selection.

## Architecture Principles

### Module Direction

Bluetunnel should keep a layered Maven module model:

```text
bluetunnel-common / bluetunnel-util
    -> bluetunnel-ha / bluetunnel-metrics / bluetunnel-rest-client / bluetunnel-zookeeper
    -> engines / bluetunnel-server
```

Lower modules own stable interfaces, configuration primitives, exceptions,
utility classes, serialization contracts, and shared abstractions. Higher
modules own runtime wiring, concrete services, engine adapters, frontend
protocol implementations, REST endpoints, and distribution resources.

Do not introduce reverse dependencies from shared modules into
`bluetunnel-server` or `engines/*`. If a lower module needs behavior from a
higher module, define the interface in the lower module and implement it in the
higher module.

### Naming And Compatibility

New production code should use Bluetunnel names:

- Java packages: `org.apache.bluetunnel.*`
- Maven modules and artifacts: `bluetunnel-*`
- Configuration keys: stable lower-case dot-separated keys
- Scripts and config files: Bluetunnel names such as `bluetunnel-server.sh`
  and `bluetunnel-server.yaml`

Source code must remain Java 8 compatible. Public or protected APIs require
Javadoc unless local style already provides a justified exception.

### Server And Engine Separation

The server should be responsible for client-facing behavior and control-plane
coordination. Engines should be independent processes responsible for executing
queries through a Thrift-compatible service interface.

This separation keeps session handling, protocol compatibility, authentication,
tenant policy, and service discovery in the server while allowing Spark, Flink,
JDBC, Hive, Trino, and future engines to evolve independently.

### Unified Backend

Frontend protocols should translate protocol-specific messages into a shared
backend service API. The server must avoid duplicating session, operation, and
engine-routing logic across REST, Thrift, MySQL, and Trino frontends.

### Service Discovery And Coordination

ZooKeeper is the first HA and service-discovery backend. It should provide:

- Server registration nodes.
- Engine registration nodes.
- Distributed locks for engine creation.
- Sequence-number paths for pool and naming coordination.
- Distinct path semantics for `SERVER_LOCAL` and `SERVER` engine sharing.

### Plugin-Based Tenant Policy

Tenant-specific behavior should be implemented through plugins rather than
hard-coded in frontend or backend services. Initial plugin extension points are:

- `SessionConfAdvisor`: overlays session configuration.
- `GroupProvider`: resolves user groups.
- `SessionLimiter`: enforces session admission and concurrency limits.

## Target Module Responsibilities

### `bluetunnel-common`

Owns APIs and data structures that are shared across the runtime:

- Typed configuration API and common configuration options.
- Shared exceptions and error categories.
- Session, operation, and engine identifiers.
- Serializable request and response contracts.
- Annotations and common interfaces used across modules.

### `bluetunnel-util`

Owns reusable utilities that do not depend on server or engine implementations:

- Preconditions and validation helpers.
- Collection and concurrency utilities.
- Future, close, and resource-management helpers.
- Test utilities that are safe for lower-level modules.

### `bluetunnel-ha`

Owns high-availability abstractions:

- Service discovery interfaces.
- Registration abstractions.
- Distributed lock interfaces.
- Leader or ownership primitives if needed by later phases.

### `bluetunnel-zookeeper`

Owns ZooKeeper-backed implementations:

- Server registration and discovery.
- Engine registration and discovery.
- Distributed lock implementation.
- Path layout for pool sequence numbers and engine sharing.
- Embedded ZooKeeper or testing helpers.

### `bluetunnel-metrics`

Owns metrics abstractions and reporters:

- Metrics registry integration.
- Prometheus, JSON, and SLF4J sinks.
- Server, session, operation, and engine metrics.
- Reporter lifecycle and configuration.

### `bluetunnel-rest-client`

Owns Java client APIs and transport code for REST access:

- REST request and response models.
- Client configuration.
- Authentication propagation.
- Error mapping and retry policy where appropriate.

### `bluetunnel-server`

Owns the server process and control plane:

- `BluetunnelServer` entry point and lifecycle.
- Frontend services for REST, Thrift binary, Thrift HTTP, MySQL, and Trino.
- `BackendService` as the unified protocol-independent backend.
- `SessionManager` and session lifecycle.
- `OperationManager` and operation lifecycle.
- Engine pool, engine reference tracking, and engine Thrift clients.
- Plugin loading and invocation.
- Authentication and authorization flow.
- Auxiliary services such as periodic GC and Kerberos initialization.

### `engines/*`

Owns independent engine processes and engine-specific adapters:

- Engine entry points such as Spark, Flink, JDBC, Hive, and Trino engines.
- Internal Thrift frontend service.
- Engine-local backend, session manager, and operation manager.
- Engine registration into service discovery.
- Query execution and result fetching against the underlying engine.

### `bluetunnel-dist`

Owns distribution resources:

- Startup scripts.
- Default configuration files.
- Logging configuration.
- Packaging descriptors.
- Deployment examples for local, YARN, and Kubernetes modes.

## Development Roadmap

### Phase 0: Repository And Foundation

Goal: establish the build, naming, and shared primitives needed by all later
work.

Scope:

- Create the root Maven reactor and intended module layout.
- Port or implement common configuration APIs using Bluetunnel naming.
- Add shared exceptions, preconditions, utilities, annotations, and test
  helpers.
- Establish Checkstyle, Spotless, Maven, and test conventions.
- Add minimal documentation for module ownership and dependency direction.

Deliverables:

- `bluetunnel-common` and `bluetunnel-util` compile independently.
- Configuration options support typed values, descriptions, defaults,
  deprecated keys, and password redaction.
- Shared exceptions include recoverable API errors, retriable errors, and
  internal runtime errors.
- Unit tests cover configuration defaults, explicit values, invalid values, and
  redaction behavior.

Acceptance:

- `./mvnw -pl bluetunnel-common,bluetunnel-util -DskipITs test`
- `./mvnw -pl bluetunnel-common,bluetunnel-util spotless:check`

### Phase 1: Server Runtime Skeleton

Goal: build a minimal `BluetunnelServer` that can start, expose service
lifecycle hooks, and route requests into a shared backend abstraction.

Scope:

- Implement `BluetunnelServer` entry point and lifecycle.
- Implement service lifecycle contracts for frontend, backend, metrics, and
  auxiliary services.
- Implement `BackendService` with session and operation entry points.
- Implement initial `SessionManager` and `OperationManager` in memory.
- Implement metrics registry wiring with no-op or local reporters.
- Add periodic GC and auxiliary service lifecycle scaffolding.

Deliverables:

- Server starts and stops cleanly.
- Frontend services can be registered with the server lifecycle.
- Backend exposes open session, execute statement, fetch results, and close
  session APIs.
- Session and operation handles are generated and tracked.

Acceptance:

- Server lifecycle unit tests verify start, stop, idempotent close, and failure
  cleanup.
- Backend tests verify session and operation state transitions.
- Metrics lifecycle tests verify reporters are started and closed.

### Phase 2: Frontend Protocol Routing

Goal: route multiple client protocols into the same backend behavior.

Scope:

- Implement REST frontend first for fast manual and automated testing.
- Implement Thrift binary and Thrift HTTP frontends for JDBC, Beeline, PyHive,
  and PySpark style clients.
- Add MySQL and Trino protocol frontends after the shared backend contract is
  stable.
- Normalize protocol-specific errors into shared API exceptions.
- Ensure all frontend protocols delegate session and operation behavior to
  `BackendService`.

Deliverables:

- REST, Thrift binary, and Thrift HTTP frontends can open sessions, execute
  statements, fetch results, and close sessions.
- MySQL and Trino frontends route to the same backend contract when introduced.
- Protocol-specific tests do not duplicate backend state-machine assertions.

Acceptance:

- Protocol tests validate request mapping and response mapping.
- Backend behavior tests remain protocol independent.
- Manual smoke tests can execute the same query through REST and at least one
  Thrift mode.

### Phase 3: Engine Lifecycle And Sharing

Goal: implement engine discovery, creation, registration, reference tracking,
and sharing policy.

Scope:

- Define engine identity, engine type, engine share level, and engine reference
  models.
- Implement `EngineRef`, `EnginePool`, and engine Thrift client creation.
- Implement `ProcBuilder` abstractions for Spark, Flink, JDBC, Hive, and Trino.
- Implement engine discovery before launch.
- Acquire a distributed lock before creating a shared engine.
- Double-check registration after acquiring the lock.
- Launch the process on Local, YARN, or Kubernetes.
- Poll service discovery until the engine registers its host and port.
- Release locks and reference counts safely.

Engine sharing levels:

- `CONNECTION`: one engine per connection; strongest isolation.
- `USER`: one engine per user; default.
- `GROUP`: one engine per user group.
- `SERVER_LOCAL`: one engine per Bluetunnel server instance.
- `SERVER`: one global engine shared by all servers.

`SERVER_LOCAL` and `SERVER` must use different discovery path semantics.
`SERVER_LOCAL` includes server host address in the path, while `SERVER` omits
host address so every server can discover the same global engine.

Deliverables:

- Server can connect to an existing engine if it is already registered.
- Server can create an engine if no matching engine exists.
- Concurrent servers coordinate engine creation through distributed locks.
- Engine references are released when sessions close.
- Failed launches do not leak locks or stale references.

Acceptance:

- Unit tests cover share-level path calculation.
- ZooKeeper integration tests cover register, discover, lock, double-check, and
  stale-node cleanup behavior.
- Engine lifecycle tests cover existing engine, successful creation, failed
  creation, timeout while waiting for registration, and reference release.

### Phase 4: ZooKeeper HA And Service Discovery

Goal: make server and engine discovery usable in a multi-server deployment.

Scope:

- Implement ZooKeeper namespace layout under a stable Bluetunnel root.
- Register server nodes with host, port, and server metadata.
- Register engine nodes as ephemeral nodes containing host, port, version,
  engine reference ID, and attributes.
- Implement distributed lock paths for group, user, and other share scopes.
- Implement sequence-number paths for pool names or IDs.
- Add watchers or polling where needed for discovery updates.

Deliverables:

- Multiple server instances can register independently.
- Engines register ephemeral nodes on startup.
- Servers can discover engines created by other servers.
- Stale registrations disappear when server or engine processes terminate.

Acceptance:

- Embedded ZooKeeper tests cover registration and session expiration.
- Path construction tests prevent accidental compatibility drift.
- Concurrent creation tests prove only one shared engine is created for the same
  share key.

### Phase 5: Plugin System And Tenant Policy

Goal: make session configuration, group resolution, and admission control
extensible.

Scope:

- Implement plugin configuration options.
- Load plugin implementations at server startup.
- Provide default implementations:
  - File-backed or static `SessionConfAdvisor`.
  - No-op `SessionConfAdvisor`.
  - LDAP or static `GroupProvider`.
  - No-op `SessionLimiter`.
- Invoke plugins during session creation in this order:
  - Authenticate user.
  - Check `SessionLimiter`.
  - Apply `SessionConfAdvisor`.
  - Resolve groups through `GroupProvider`.
  - Determine engine share-level path.
  - Create session.
- Ensure plugin failures return clear user-facing errors.

Deliverables:

- Plugins can be configured without changing server code.
- Default no-op behavior keeps local development simple.
- Session creation consistently applies tenant policy before engine selection.

Acceptance:

- Plugin loading tests cover configured, missing, invalid, and default plugins.
- Session creation tests verify invocation order.
- Admission-control tests verify rejected sessions do not allocate engines.

### Phase 6: Authentication And Authorization

Goal: implement the authentication flow shown in the architecture diagram and
connect it to session policy.

Scope:

- Support `NONE` for anonymous local or test deployments.
- Support `PLAIN` username and password authentication.
- Support `KERBEROS` through SASL GSSAPI and server-side Kerberos
  initialization.
- Support `LDAP` bind with username and password.
- Support token-based authentication using JWT or a custom token provider.
- Connect authenticated identity to session creation, group resolution,
  `SessionLimiter`, and engine share-path selection.

Deliverables:

- Authentication type is configured through typed configuration options.
- Authentication errors are clear and do not leak secrets.
- Authorization context is available to backend and plugin code.
- Session creation is rejected before engine allocation when authentication or
  session limiting fails.

Acceptance:

- Unit tests cover successful and failed auth for each supported type.
- Secret values are redacted from logs, exceptions, and test snapshots.
- Integration tests cover at least one password-based mode and one anonymous
  local mode.

### Phase 7: Engine Implementations

Goal: provide usable engine processes for the main execution backends.

Scope:

- Implement common engine process bootstrap:
  - Main entry point.
  - Internal Thrift frontend service.
  - Engine-local backend service.
  - Engine-local session and operation managers.
  - ZooKeeper registration on startup.
- Implement supported Thrift operations:
  - `OpenSession`
  - `ExecuteStatement`
  - `FetchResults`
  - `CloseSession`
  - Metadata operations such as `GetSchemas`, `GetTables`, and `GetColumns`
- Implement process builders:
  - Spark through `spark-submit`.
  - Flink through `flink run`.
  - Trino through `trino --server`.
  - JDBC through a Java command.
  - Hive through `beeline`.
- Add resource-layer support for Local first, then YARN and Kubernetes.

Deliverables:

- At least one engine can execute an end-to-end query through the server.
- Engine registration includes enough metadata for compatibility checks.
- Engine-local operation state can fetch incremental result batches.
- Engine shutdown releases local resources.

Acceptance:

- Engine unit tests cover local session and operation lifecycle.
- End-to-end integration tests cover open session, execute statement, fetch
  results, and close session.
- Process builder tests verify command construction without launching real
  clusters.

### Phase 8: Distribution And Operations

Goal: make Bluetunnel installable, configurable, observable, and verifiable.

Scope:

- Add `bluetunnel-dist` packaging.
- Provide `bluetunnel-server.sh` and environment scripts.
- Provide `bluetunnel-server.yaml` with documented defaults.
- Provide logging configuration.
- Provide sample configs for local, ZooKeeper, and engine modes.
- Add operational documentation for startup, protocol ports, authentication,
  plugins, engine sharing, and troubleshooting.
- Add metrics dashboards or documented metric names for Prometheus and JSON
  reporters.

Deliverables:

- Distribution package can start a local server.
- Default config supports local development.
- Operator docs explain the main ports:
  - REST: `10099`
  - Thrift binary: `10009`
  - Thrift HTTP: `10009`
  - MySQL: `10040`
  - Trino: `10050`
- Troubleshooting docs cover engine launch, ZooKeeper discovery, auth failures,
  and session limits.

Acceptance:

- Distribution smoke test starts and stops the server.
- Config docs are generated or manually updated with every new public option.
- Metrics tests verify reporter lifecycle and key metric registration.

## End-To-End Milestones

### Milestone 1: Local Minimal Query

Target:

- One server process.
- One local engine process.
- REST or Thrift frontend.
- Anonymous or simple auth.
- `USER` engine sharing.

Done when a client can open a session, execute a simple query, fetch results,
and close the session through the server.

### Milestone 2: Shared Backend Across Protocols

Target:

- REST and Thrift frontends both use `BackendService`.
- Session and operation behavior is identical across protocols.
- Protocol mapping tests cover request and response conversion.

Done when the same logical query path works through at least two frontend
protocols without duplicating backend lifecycle code.

### Milestone 3: ZooKeeper-Backed Engine Discovery

Target:

- Server and engine registrations are stored in ZooKeeper.
- Server can connect to an already registered engine.
- Concurrent server attempts do not create duplicate shared engines.

Done when multi-server tests prove discovery and distributed locking behavior.

### Milestone 4: Multi-Tenant Policy

Target:

- Authentication context is available in session creation.
- `SessionLimiter`, `SessionConfAdvisor`, and `GroupProvider` are invoked in
  the intended order.
- Engine share path reflects user or group policy.

Done when rejected sessions do not allocate engines and accepted sessions carry
the expected merged config and group information.

### Milestone 5: Multi-Engine Operation

Target:

- At least two engine implementations share the common engine lifecycle.
- Process builders support Local mode.
- YARN or Kubernetes support is added for at least one engine.

Done when engine-specific code is isolated under `engines/*` and server code
selects engines through shared abstractions.

### Milestone 6: Production-Ready Distribution

Target:

- Packaged server distribution.
- Default configuration and scripts.
- Metrics and operational docs.
- Integration verification matrix.

Done when a new user can start a local deployment from the distribution and
follow docs to run a smoke query.

## Cross-Cutting Requirements

### Configuration

- Define configuration with typed `ConfigOption<T>` fields.
- Use stable lower-case dot-separated keys.
- Use `Duration`, `MemorySize`, and `Password` for semantic values.
- Redact secrets in logs, exceptions, and generated docs.
- Add docs and tests for defaults, explicit values, invalid values, deprecated
  keys, and fallback keys where applicable.

### Error Handling

- Validate public inputs at module boundaries.
- Use project preconditions and domain-specific exceptions.
- Preserve causal chains when wrapping failures.
- Keep user-facing messages actionable.
- Avoid leaking secrets in auth, token, LDAP, Kerberos, and engine launch
  failures.

### Concurrency And Resources

- Use project concurrency utilities rather than direct forbidden constructs.
- Keep lock scopes small.
- Make `close()` idempotent.
- Release resources in reverse order when order matters.
- Avoid sleeps in tests when latches, futures, or test schedulers can make
  behavior deterministic.

### Testing Strategy

- Unit tests for pure path calculation, config parsing, state machines, and
  command construction.
- Module tests for server lifecycle, frontend routing, plugin invocation, and
  metrics reporters.
- Integration tests for ZooKeeper registration, distributed locks, engine
  startup, and end-to-end query execution.
- Compatibility tests for protocol behavior and configuration aliases once
  external clients are supported.

### Documentation Strategy

- Keep architecture diagrams in `docs/arc`.
- Add or update user-facing docs when adding public configuration, ports,
  startup scripts, authentication modes, plugin contracts, or engine share
  behavior.
- Use explicit language when referencing Fluss-derived implementation patterns:
  "Reference implementation uses ..." and "Bluetunnel target code should use
  ...".

## Verification Matrix

Use the narrowest command that proves the changed area, then broaden when a
change crosses module boundaries.

Documentation-only changes:

```bash
git diff --check
```

Single module Java changes:

```bash
./mvnw -pl <module> -DskipITs test
./mvnw -pl <module> spotless:check
```

Shared API or cross-module changes:

```bash
./mvnw -pl <module> -am -DskipITs test
./mvnw -pl <module> -am spotless:check
```

Integration behavior:

```bash
./mvnw -pl <module> verify
```

Before commit or PR:

```bash
./mvnw spotless:check
./mvnw validate
./mvnw verify
```

If the workspace does not yet contain the full root Maven reactor for a planned
phase, state which narrower checks were possible and why full verification was
not run.

## Risks And Decisions To Track

### Protocol Compatibility

MySQL, Trino, and Thrift clients have different expectations for metadata,
error codes, session properties, and result fetching. The shared backend API
must be stable before broad protocol work begins.

### Engine Sharing Semantics

The `SERVER_LOCAL` and `SERVER` distinction depends on ZooKeeper path layout.
Changing path semantics after release would affect compatibility and running
deployments, so path construction should be tested early.

### Engine Launch Reliability

Engine creation includes distributed locking, process launch, registration
polling, timeout handling, and reference tracking. This area needs deterministic
tests for failure paths to avoid leaked locks or stale sessions.

### Authentication Scope

Authentication must run before session policy and engine allocation. Token,
LDAP, and Kerberos support should avoid embedding secrets in configs, logs, or
test snapshots.

### Resource Layer Differences

Local, YARN, and Kubernetes process builders have different lifecycle and
failure semantics. Shared abstractions should model command construction,
registration, and timeout behavior without assuming a single resource manager.

### Migration From Reference Code

The workspace contains `fluss-common` as a reference implementation. Any copied
or adapted code must be translated to Bluetunnel module names, package names,
artifact names, configuration keys, shaded dependency prefixes, tests, and
documentation.

## Recommended Execution Order

1. Build lower-level modules first: `bluetunnel-common` and `bluetunnel-util`.
2. Add `bluetunnel-server` lifecycle without external protocol complexity.
3. Add one simple frontend and one simple local engine to prove the full query
   loop.
4. Add ZooKeeper discovery and distributed locking before global engine sharing.
5. Add plugins and authentication before multi-tenant production scenarios.
6. Add additional frontend protocols and engines once the shared contracts are
   stable.
7. Add distribution packaging and operator docs after runtime behavior is
   verified.

