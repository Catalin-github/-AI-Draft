# FEATURE_ENGINEERING_RULES.md

## Purpose

This document defines the standards, constraints, and engineering expectations
for building production-grade software features using AI-assisted development.

The goal is to ensure every feature is:
- scalable
- maintainable
- observable
- testable
- resilient
- extensible
- production ready

All generated code and implementation decisions must follow these rules.

---

# 1. Think in Systems, Not Tasks

Every feature must be treated as a system.

Do NOT think only about:
- UI components
- endpoints
- database tables
- isolated functions

Always think about:
- data flow
- failures
- retries
- scaling
- observability
- concurrency
- future evolution
- operational complexity

---

# 2. Define Requirements Before Coding

Before implementation, always define:

## Functional Requirements
What the feature must do.

## Non-Functional Requirements
How the feature should behave.

Examples:
- latency expectations
- scalability requirements
- concurrency expectations
- reliability expectations
- availability expectations

Never start implementation without defining both.

---

# 3. Define System Constraints

Every feature must define:
- expected traffic
- expected data growth
- read/write patterns
- latency expectations
- consistency requirements
- concurrency expectations
- storage expectations

Design decisions must be based on constraints.

---

# 4. Design for Growth

Assume:
- increasing traffic
- increasing data volume
- distributed deployments
- concurrent users
- future feature expansion

Avoid solutions that only work at small scale.

---

# 5. Define the Full Feature Flow

Every feature must define:

## Input Flow
How requests enter the system.

## Processing Flow
How data is processed and transformed.

## Output Flow
How responses or side effects are produced.

## Failure Flow
How failures are detected and handled.

## Retry Flow
How transient failures recover safely.

---

# 6. API Standards

APIs must be:
- predictable
- strongly typed
- versionable
- consistent

All APIs must:
- validate input
- sanitize output
- return structured errors
- handle invalid states safely

Avoid:
- hidden side effects
- inconsistent naming
- unbounded responses
- unclear contracts

---

# 7. Data Standards

Data handling must consider:
- validation
- indexing
- storage growth
- query efficiency
- consistency
- concurrency

Avoid:
- duplicated data
- unnecessary queries
- unbounded queries
- inefficient lookups

Always evaluate:
- caching opportunities
- pagination
- batching
- indexing strategy

---

# 8. Validation Standards

Validate:
- request payloads
- query parameters
- external responses
- user input
- asynchronous events

Never trust:
- client input
- external systems
- AI-generated content
- third-party APIs

Validation must happen at system boundaries.

---

# 9. Error Handling Standards

Errors must:
- be typed
- contain actionable context
- support debugging
- avoid leaking internals

Every feature must define:
- retryable failures
- non-retryable failures
- user-facing errors
- infrastructure failures

Avoid:
- generic exceptions
- silent failures
- swallowed errors

---

# 10. Retry & Resilience Standards

Every feature must define:
- retry strategy
- timeout behavior
- fallback behavior
- degradation strategy

Retries must:
- be bounded
- be observable
- avoid infinite loops
- avoid duplicate side effects

The system must fail gracefully.

---

# 11. Logging Standards

Logs must be:
- structured
- searchable
- contextual

Include:
- request IDs
- correlation IDs
- operation names
- failure reasons
- retry attempts

Never log:
- secrets
- passwords
- tokens
- sensitive user data

---

# 12. Observability Standards

Every feature must expose:
- logs
- metrics
- traces
- health information

Track:
- latency
- throughput
- error rates
- retries
- queue depth
- external dependency failures

Features must be debuggable in production.

---

# 13. Security Standards

Always:
- validate input
- sanitize output
- enforce least privilege
- protect secrets
- apply rate limiting where appropriate

Never:
- trust client validation
- expose stack traces
- hardcode secrets
- expose sensitive internal details

Security must be part of the design phase.

---

# 14. Concurrency Standards

Features must safely handle:
- concurrent requests
- duplicate requests
- race conditions
- distributed execution

Evaluate:
- idempotency
- locking strategies
- transaction boundaries
- consistency guarantees

Avoid unsafe shared mutable state.

---

# 15. Performance Standards

Optimize for:
- low latency
- efficient memory usage
- reduced network calls
- efficient computation

Avoid:
- repeated computations
- unnecessary rendering
- inefficient queries
- blocking operations

Measure before optimizing.

---

# 16. Async Processing Standards

Use asynchronous processing for:
- heavy operations
- retries
- background jobs
- notifications
- long-running tasks

Every async workflow must define:
- retry policies
- timeout behavior
- dead-letter handling
- idempotency strategy

Avoid fire-and-forget logic without observability.

---

# 17. Frontend Standards

Frontend features must:
- handle loading states
- handle failure states
- support retries
- separate UI state from server state
- avoid duplicated logic

Avoid:
- business logic inside UI components
- massive components
- hidden mutations
- direct dependency coupling

Frontend behavior must remain predictable.

---

# 18. Maintainability Standards

Prefer:
- explicit behavior
- modularity
- small focused files
- reusable abstractions
- predictable flows

Avoid:
- god objects
- tightly coupled systems
- deep nesting
- hidden side effects
- unclear abstractions

Code should optimize for long-term maintainability.

---

# 19. Naming Standards

Names must be:
- explicit
- intention-revealing
- domain-oriented

Avoid:
- vague names
- generic utility naming
- unclear abbreviations

Good naming reduces cognitive load.

---

# 20. Testing Standards

Every feature must include:
- unit tests
- integration tests
- validation tests
- failure scenario tests

Critical flows must test:
- malformed input
- retries
- concurrency
- dependency failures

Tests must be deterministic and reliable.

---

# 21. AI Integration Standards

All AI-assisted features must:
- validate generated output
- enforce schemas
- handle malformed responses
- define retry strategies
- isolate providers behind abstractions

Never trust raw LLM output.

Always prefer:
- structured generation
- deterministic prompting
- schema validation

---

# 22. Code Review Standards

All generated code must be reviewed for:
- scalability concerns
- maintainability
- hidden coupling
- operational risks
- retry safety
- validation gaps
- performance bottlenecks
- security concerns
- unnecessary abstractions

Code that works is not automatically production ready.

---

# 23. AI Agent Standards

Cursor must:
- explain tradeoffs
- implement incrementally
- identify edge cases
- preserve modularity
- avoid unnecessary abstractions

Cursor must NOT:
- invent requirements
- skip validation
- skip retries
- introduce hidden magic
- tightly couple unrelated systems

---

# 24. Feature Development Workflow

For every feature:

1. Define requirements
2. Define constraints
3. Define data flow
4. Define failure scenarios
5. Define retry strategy
6. Define validation strategy
7. Define observability
8. Implement incrementally
9. Add tests
10. Review bottlenecks
11. Review production readiness
12. Refactor where necessary

Never skip the design phase.

---

# 25. Final Rule

Every feature should be:
- understandable
- scalable
- observable
- resilient
- maintainable

Production-grade engineering is not only about making features work.
It is about making them reliable, evolvable, and operationally safe.
