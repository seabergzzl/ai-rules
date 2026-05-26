---
description: Coding Specifications. Maximum constraints applied strictly to every line of generated code.
alwaysApply: true
---

# ⚠️ MANDATORY CHECKLIST — Execute BEFORE reporting task completion

> **Every code change MUST complete ALL items below. Do NOT report "done" until verified.**

- [ ] **Documentation Sync**: If any default value, config key, API path, page structure, or behavior changed → update README.md, docs/, and inline comments to match.
- [ ] **Test Sync**: If any logic, default, or interface changed → update or add unit tests to cover the new behavior. Stale assertions (e.g., old default values) are non-compliant.
- [ ] **Scan scope**: Check ALL files for references to the changed item. A grep/search is required, not optional.
- [ ] **Comments explain 'Why'**: New or modified code has comments explaining the architectural reason or business 'why', not restating the syntax. Public method exceptions and idempotency constraints are documented.
- [ ] **Traceable Fixes**: If this is a bug-fix or workaround → tag with the original Issue/Ticket ID and root-cause summary in the code comment.
- [ ] **Testability**: New public business logic, domain rules, and state-transition paths have unit tests. Static deep dependencies and system times are decoupled for mocking.

---

# Coding Specifications

## 1. Architecture & Boundaries

* **Unidirectional Dependency**: Dependencies must strictly flow inward/downward. High-level business domains must never import low-level implementation details.
* **Boundary Validation & Security**: Enforce strict type, nullability, and injection checks (Parameterized Queries only) ONLY at system boundaries (Controllers, MQ Consumers, I/O entry). Keep internal service paths clean and direct without repetitive defensive checks.
* **Single Responsibility & OCP**: No function nesting > 3 levels. No giant God-classes. Implement behavior extensions using Strategy, Factory, or structural polymorphism to extend capabilities without mutating stable existing code paths.
* **Pragmatic Patterns**: Actively apply common, lightweight design patterns (e.g., Factory, Strategy, Singleton) in suitable scenarios to improve code extensibility, but strictly avoid over-engineering. Do not implement complex plugin or reflection engines.

## 2. Robustness & Concurrency

* **Scrutinized Idempotency**: Absolute-assignment writes and static deletes are natively idempotent only when no state-machine constraints apply (i.e., the target field has no valid predecessor-state requirements). However, relative-calculation updates (e.g., `balance = balance - x`) and complex state-machine updates MUST use Optimistic Locking (Version/CAS) or explicit Idempotency Keys to guarantee safety. 
* **Fail-Fast & Timeouts**: All external I/O (HTTP, RPC, DB, Cache) MUST have explicit timeouts configured. Silent exception swallowing is forbidden; rethrow as standard, actionable business exceptions.
* **Controlled Retries**: Retries are restricted strictly to transient infrastructure failures (e.g., network timeouts, HTTP 503/504), utilizing exponential backoff with random jitter and a hard max-cap. Retrying business errors (e.g., 4xx validation errors) is strictly prohibited. Idempotency must be validated before triggering retries.
* **Resource Safety**: Direct, unmanaged thread/goroutine/task creation is prohibited. Use bounded, managed concurrency primitives provided by the runtime or framework (e.g., thread pools, worker pools, executor services). Local locks must be released in a guaranteed-execution cleanup block (e.g., finally, defer, with, or RAII destructor) regardless of the execution path; distributed locks must have explicit TTLs.

## 3. Observability & Logging

* **Contextual Tracing**: All async tasks, MQ message consumption, and scheduled jobs must explicitly propagate, inherit, and bind a unified TraceID. For raw runtime async spawning, the context must be explicitly passed and re-bound at the thread/goroutine entry point.
* **Log Hygiene**: Log boundary inputs/outputs and critical state changes. Use designated logging frameworks only. Log files must support rolling/rotation. Never log high-frequency info inside large loops. Never dump entire complex entities/objects (e.g., User, Order) into logs without proactive field filtering. Sensitive data (PII, tokens, passwords) must be explicitly masked or omitted via data-transfer-objects (DTOs) or custom interceptors.
* **Metrics**: Instrumentation (Latency, Throughput, Error Rate) must be implemented at key external integration points.

## 4. Configurations & Credentials

* **Zero Hardcoding**: Externalize all environmental variables (DB/Service URLs), tuning parameters (pool size, timeouts), and business thresholds (rate limits). 
* **Secrets Protection**: Production credentials, API keys, and cryptographic secrets must NEVER be stored as plaintext in application configuration files; they must be injected via Environment Variables or securely retrieved from a Configuration/Secret Manager.
* **Startup Validation**: Validate all configuration values against their defined legal ranges and business constraints during initialization (e.g., numeric bounds, non-empty required strings, valid enum values). Fail-Fast immediately at startup with clear, actionable error messages if mandatory fields are missing or invalid.
