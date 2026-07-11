# Enterprise AI Engineering Standard (EAIES) v3.0

# Volume III — Enterprise Software Engineering Standards

# Chapter 4 — Performance Engineering

---

## Document Metadata

| Field             | Value                                                                                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document ID       | EAIES-ENG-004                                                                                                                                        |
| Document Name     | Performance Engineering                                                                                                                              |
| Version           | 3.0 Draft                                                                                                                                            |
| Status            | Normative                                                                                                                                            |
| Classification    | Enterprise Engineering Standard                                                                                                                      |
| Owner             | Engineering Governance Board                                                                                                                         |
| Review Cycle      | Quarterly                                                                                                                                            |
| Applies To        | AI Coding Agents, Software Engineers, Architects, SRE, DevOps, QA, Performance Engineers                                                             |
| Related Documents | EAIES-GOV-002, EAIES-GOV-003, EAIES-GOV-004, EAIES-AOS-001, EAIES-AOS-002, EAIES-AOS-003, EAIES-AOS-004, EAIES-ENG-001, EAIES-ENG-002, EAIES-ENG-003 |

---

# 1. Executive Summary

This document defines the enterprise performance engineering standard for AI-assisted software engineering.

Performance Engineering ensures that software changes do not introduce avoidable latency, excessive resource usage, inefficient database access, unbounded processing, network waste, memory pressure, or scalability risk.

AI Coding Agents and human engineers MUST treat performance as an engineering quality attribute, not as an afterthought.

The central rule is:

```text
Performance changes must be evidence-based.
Performance risk must be assessed before implementation.
Performance claims must be verified before reporting.
```

This standard prevents:

- premature optimization
- performance regressions
- N+1 query defects
- unbounded loops
- excessive memory use
- unnecessary network round trips
- inefficient database queries
- over-caching
- unsafe concurrency
- misleading performance claims
- AI-generated inefficient code

---

# 2. Purpose

The purpose of this document is to define how performance-sensitive software changes must be reviewed, implemented, tested, and reported.

This standard helps ensure that software remains:

- responsive
- scalable
- resource-efficient
- observable
- stable under load
- cost-aware
- production-ready
- maintainable

Performance Engineering does not mean optimizing everything.

It means identifying performance risk, selecting appropriate controls, and verifying important performance claims with evidence.

---

# 3. Scope

This document applies when engineering work affects or may affect:

- latency
- throughput
- memory usage
- CPU usage
- database load
- query count
- network round trips
- payload size
- concurrency
- caching
- pagination
- batching
- background jobs
- queues
- file processing
- startup time
- build time
- cold starts
- user experience
- cloud cost
- operational stability

This document applies to:

- AI Coding Agents
- Software Engineers
- Architects
- Technical Leads
- QA Engineers
- SRE Teams
- DevOps Engineers
- Platform Engineers
- Code Reviewers
- Performance Engineers

---

# 4. Normative Language

The following keywords have specific meanings within this standard.

| Keyword    | Meaning                                                    |
| ---------- | ---------------------------------------------------------- |
| MUST       | Mandatory requirement                                      |
| MUST NOT   | Strict prohibition                                         |
| SHALL      | Enterprise-level mandatory requirement                     |
| SHALL NOT  | Enterprise-level prohibition                               |
| SHOULD     | Strong recommendation                                      |
| SHOULD NOT | Strong recommendation against                              |
| MAY        | Optional practice                                          |
| LATENCY    | Time required to complete an operation                     |
| THROUGHPUT | Amount of work completed per unit of time                  |
| HOT PATH   | Code path executed frequently or under high load           |
| N+1 QUERY  | Pattern causing one query plus additional queries per item |
| BASELINE   | Existing measured performance before change                |
| REGRESSION | Performance degradation compared with baseline             |
| BENCHMARK  | Controlled measurement of performance behavior             |

AI Coding Agents MUST clearly distinguish between measured performance, estimated performance, assumed performance, and unknown performance.

---

# 5. Definitions

## 5.1 Performance Engineering

Performance Engineering is the discipline of designing, implementing, testing, and operating software so that it meets expected performance requirements under realistic conditions.

It includes:

- latency control
- throughput control
- resource efficiency
- scalability
- workload management
- capacity planning
- observability
- performance regression prevention

---

## 5.2 Performance Risk

Performance Risk is the possibility that a change may degrade system performance or increase operational cost.

Examples:

- slower API response
- increased database load
- memory leak
- CPU spike
- excessive network calls
- queue backlog
- larger payload
- slower startup
- longer build time
- cloud cost increase

---

## 5.3 Hot Path

A hot path is a code path executed frequently, by many users, or during critical system operations.

Examples:

- login
- checkout
- search
- dashboard loading
- authorization check
- request middleware
- database query helper
- background job processor
- API serialization

Hot paths require stricter performance review.

---

## 5.4 Performance Baseline

A baseline is the known or measured performance before a change.

Examples:

- current average latency
- current p95 latency
- current query count
- current memory usage
- current throughput
- current build time
- current bundle size

Without a baseline, performance improvement claims are limited.

---

## 5.5 Performance Regression

A performance regression occurs when a change makes performance worse.

Examples:

- p95 latency increases
- database query count increases
- memory usage increases
- CPU usage increases
- page load time increases
- background job duration increases
- payload size increases

---

# 6. Core Rule

AI Coding Agents and engineers MUST follow this rule:

```text
Do not optimize without evidence.
Do not ignore obvious performance risk.
Do not claim performance improvement without measurement.
Do not introduce unbounded resource usage.
```

Performance work must balance:

- correctness
- security
- maintainability
- reliability
- scalability
- cost
- operational safety

Performance must never be improved by sacrificing correctness or security.

---

# 7. Performance Engineering Principles

## 7.1 Correctness Before Performance

A fast wrong answer is still wrong.

Performance optimization MUST NOT break correctness, security, authorization, data integrity, or auditability.

---

## 7.2 Evidence Before Optimization

Optimization should be based on:

- measurements
- profiling
- production metrics
- logs
- benchmarks
- query plans
- load tests
- observed user impact

The agent SHOULD avoid speculative optimization unless the issue is obvious and local.

---

## 7.3 Optimize the Real Bottleneck

Before optimizing, identify where time or resources are actually spent.

Possible bottlenecks include:

- database
- network
- CPU
- memory
- serialization
- external API
- file system
- rendering
- cache misses
- queue processing
- lock contention

---

## 7.4 Avoid Premature Optimization

Premature optimization can create:

- complexity
- unreadable code
- fragile caching
- incorrect assumptions
- hidden bugs
- difficult maintenance

Optimize when there is evidence, risk, or clear requirement.

---

## 7.5 Prevent Obvious Regressions

Even without full benchmarking, AI Coding Agents MUST avoid obvious inefficient patterns such as:

- unbounded loops over large data
- N+1 queries
- repeated expensive computation
- repeated network calls in loops
- unnecessary full-table scans
- loading all records when pagination is needed
- serial processing where bounded parallelism is appropriate
- uncontrolled parallelism

---

## 7.6 Performance Must Be Observable

Performance-sensitive systems SHOULD expose:

- latency metrics
- error rates
- throughput
- queue depth
- resource usage
- cache hit rate
- query timing
- external service timing
- saturation indicators

If performance cannot be observed, it cannot be reliably managed.

---

## 7.7 Optimization Must Remain Maintainable

Performance improvements SHOULD preserve readability and maintainability.

Complex optimization requires stronger justification, tests, and documentation.

---

# 8. Performance Engineering Workflow

The standard performance workflow contains ten steps.

```text
Step 1  — Identify Performance Sensitivity
Step 2  — Establish Baseline
Step 3  — Identify Hot Path
Step 4  — Analyze Algorithmic Complexity
Step 5  — Analyze Data Access
Step 6  — Analyze Network and I/O
Step 7  — Analyze Memory and Resource Use
Step 8  — Select Safe Optimization
Step 9  — Verify Performance Evidence
Step 10 — Report Performance Impact
```

Workflow diagram:

```text
Performance Sensitivity
    ↓
Baseline
    ↓
Hot Path
    ↓
Algorithmic Complexity
    ↓
Data Access
    ↓
Network / I/O
    ↓
Memory / Resources
    ↓
Safe Optimization
    ↓
Performance Evidence
    ↓
Performance Report
```

---

# 9. Step 1 — Identify Performance Sensitivity

## 9.1 Objective

Determine whether the task affects performance-sensitive behavior.

---

## 9.2 Performance Sensitivity Questions

The AI Coding Agent SHOULD ask:

```text
Is this code executed frequently?
Is this code used by many users?
Is this code on a critical user path?
Does this code run in middleware?
Does this code query a database?
Does this code call external services?
Does this code process large data?
Does this code run in background jobs?
Does this code affect startup or build time?
Does this code affect mobile or low-bandwidth users?
```

---

## 9.3 Performance Sensitivity Template

```text
Performance Sensitivity Review

Task:
Affected path:
Hot path: Yes / No / Unknown
User-facing: Yes / No
High-volume: Yes / No / Unknown
Database involved: Yes / No
External service involved: Yes / No
Large data involved: Yes / No / Unknown
Performance risk level:
```

---

# 10. Step 2 — Establish Baseline

## 10.1 Objective

Understand current performance before claiming improvement or regression.

---

## 10.2 Baseline Sources

Possible sources include:

- existing benchmarks
- test output
- application logs
- production metrics
- APM traces
- query plans
- browser performance tools
- local measurement
- CI performance reports
- previous incident reports
- user-reported latency

---

## 10.3 Baseline Metrics

Useful baseline metrics include:

```text
Average latency
p95 latency
p99 latency
Throughput
CPU usage
Memory usage
Database query count
Database query duration
Network calls
Payload size
Bundle size
Queue processing time
Job duration
Startup time
Build time
Cold start time
```

---

## 10.4 Baseline Template

```text
Performance Baseline

Metric:
Current value:
Measurement method:
Environment:
Dataset size:
Command or tool:
Confidence:
Limitations:
```

---

## 10.5 Baseline Rule

The agent MUST NOT claim performance improvement without a baseline and post-change measurement.

If no baseline is available, report:

```text
Performance improvement not verified.
No baseline measurement was available.
```

---

# 11. Step 3 — Identify Hot Path

## 11.1 Objective

Determine whether the change affects frequently executed or critical code.

---

## 11.2 Hot Path Examples

Hot paths include:

- authentication middleware
- authorization checks
- API request handlers
- database query helpers
- list rendering
- search
- checkout
- login
- dashboard load
- file upload
- background workers
- queue consumers
- serialization logic
- validation middleware

---

## 11.3 Hot Path Review Questions

```text
How often is this path executed?
How many users depend on it?
Is it part of every request?
Is it part of a critical workflow?
Does it scale with number of users, records, or requests?
Does it run synchronously?
Can it block other operations?
```

---

## 11.4 Hot Path Template

```text
Hot Path Review

Path:
Execution frequency:
Critical workflow:
Scales with:
Synchronous or asynchronous:
Blocking risk:
Performance risk:
```

---

# 12. Step 4 — Analyze Algorithmic Complexity

## 12.1 Objective

Identify whether the change introduces inefficient computation.

---

## 12.2 Complexity Risks

Common risks include:

- nested loops over large inputs
- repeated sorting
- repeated filtering
- repeated parsing
- recursive logic without bounds
- exponential algorithms
- full scans where indexing is possible
- recomputing results that could be reused safely
- synchronous CPU-heavy work in request path

---

## 12.3 Complexity Review Questions

```text
What is the input size?
How does runtime grow with input size?
Is there a nested loop?
Is sorting repeated?
Is expensive computation repeated?
Is the operation bounded?
Can the work be streamed, paginated, cached, or batched?
```

---

## 12.4 Complexity Template

```text
Algorithmic Complexity Review

Input size:
Current complexity:
New complexity:
Unbounded behavior: Yes / No
Potential bottleneck:
Mitigation:
Verification:
```

---

# 13. Step 5 — Analyze Data Access

## 13.1 Objective

Prevent inefficient or unsafe database access.

---

## 13.2 Data Access Risks

Common risks include:

- N+1 queries
- full-table scans
- missing indexes
- loading all rows into memory
- filtering in application instead of database
- excessive joins
- unbounded pagination
- expensive count queries
- transaction locks
- long-running migrations
- query inside loop
- repeated ORM lazy loading

---

## 13.3 Database Review Questions

```text
How many queries are executed?
Does query count grow with result size?
Are queries inside loops?
Are indexes used?
Is pagination required?
Is filtering done in database or application?
Does this increase lock time?
Does this affect migration performance?
Does this affect read replica or primary database load?
```

---

## 13.4 N+1 Query Rule

AI Coding Agents MUST actively check for N+1 query risk when modifying:

- list endpoints
- serializers
- ORM relationships
- dashboard queries
- reports
- search results
- nested resource loading
- loops that call repositories or services

---

## 13.5 Data Access Template

```text
Data Access Review

Database involved:
Queries affected:
Query count risk:
N+1 risk:
Index impact:
Pagination required:
Transaction impact:
Migration impact:
Mitigation:
Verification:
```

---

# 14. Step 6 — Analyze Network and I/O

## 14.1 Objective

Identify unnecessary or unsafe network and I/O behavior.

---

## 14.2 Network and I/O Risks

Common risks include:

- external API call inside loop
- repeated file reads
- large synchronous file processing
- large payload transfer
- missing timeout
- missing retry control
- excessive retries
- serial calls where batching is available
- uncontrolled parallel requests
- no backoff
- no circuit breaker where needed

---

## 14.3 Network Review Questions

```text
Does this call an external service?
How many network calls are made?
Can calls be batched?
Are timeouts configured?
Are retries bounded?
Could this create thundering herd behavior?
Does this increase payload size?
Does this affect mobile or low-bandwidth clients?
```

---

## 14.4 Network and I/O Template

```text
Network / I/O Review

External calls:
File I/O:
Payload size:
Round trips:
Timeouts:
Retry behavior:
Batching opportunity:
Failure behavior:
Performance risk:
```

---

# 15. Step 7 — Analyze Memory and Resource Use

## 15.1 Objective

Prevent excessive memory, CPU, disk, or resource consumption.

---

## 15.2 Resource Risks

Common risks include:

- loading large datasets into memory
- holding large buffers
- memory leaks
- unbounded cache growth
- CPU-heavy synchronous operations
- excessive object creation
- large JSON serialization
- large file processing without streaming
- excessive logging
- unclosed handles
- uncontrolled goroutines, promises, or threads

---

## 15.3 Resource Review Questions

```text
Does input size have an upper bound?
Does memory usage grow with data size?
Can large data be streamed?
Are resources closed properly?
Is cache size bounded?
Is concurrency bounded?
Does this run on request path?
Does this affect serverless cold start?
Does this increase cloud cost?
```

---

## 15.4 Resource Review Template

```text
Resource Review

CPU impact:
Memory impact:
Disk impact:
Concurrency impact:
Cache impact:
Resource cleanup:
Cost impact:
Mitigation:
Verification:
```

---

# 16. Step 8 — Select Safe Optimization

## 16.1 Objective

Choose an optimization that reduces performance risk without compromising correctness or maintainability.

---

## 16.2 Optimization Options

Possible options include:

- better algorithm
- database index
- query batching
- eager loading
- pagination
- streaming
- caching
- memoization
- compression
- payload reduction
- async processing
- queue-based processing
- bounded concurrency
- connection pooling
- lazy loading
- precomputation
- CDN usage
- avoiding repeated computation

---

## 16.3 Optimization Selection Rules

The selected optimization SHOULD be:

- evidence-based
- scoped
- testable
- observable
- reversible where possible
- compatible with existing behavior
- safe under failure
- maintainable

---

## 16.4 Optimization Tradeoff Template

```text
Optimization Decision

Problem:
Baseline:
Options considered:
Chosen optimization:
Why chosen:
Tradeoffs:
Correctness risk:
Security risk:
Maintainability risk:
Rollback:
Verification plan:
```

---

# 17. Step 9 — Verify Performance Evidence

## 17.1 Objective

Verify performance claims with evidence.

---

## 17.2 Verification Methods

Possible methods include:

- benchmark
- load test
- query count test
- query plan review
- memory profiling
- CPU profiling
- bundle size check
- APM trace comparison
- before/after measurement
- synthetic test
- staging smoke test
- production canary metrics

---

## 17.3 Performance Verification Template

```text
Performance Verification

Metric:
Before:
After:
Environment:
Dataset:
Command or tool:
Result:
Confidence:
Limitations:
```

---

## 17.4 Performance Claim Rule

The agent MUST NOT claim:

```text
Faster
Optimized
Scalable
Efficient
No performance impact
```

unless supported by evidence or clearly labeled as an assumption.

Better wording:

```text
Performance impact was not benchmarked.
Static review suggests query count should decrease because the previous per-item lookup was replaced by one batched query.
```

---

# 18. Step 10 — Report Performance Impact

## 18.1 Objective

The final report must clearly state performance impact, evidence, and limitations.

---

## 18.2 Standard Performance Report

```md
## Performance Review

Hot path affected:
Database impact:
Network impact:
Memory impact:
Algorithmic complexity:
Caching impact:
Performance tests:
Benchmark evidence:
Not verified:
Remaining risk:
```

---

## 18.3 Performance Evidence Report

Example:

```text
Performance Review:
- Replaced per-item database lookup with one batched query.
- Query count reduced from 101 to 2 in local test dataset of 100 items.
- Ran `npm test -- dashboard-query` → 12/12 passing.
- Full load test not run; recommend staging validation before release.
```

---

# 19. Performance Requirements by Change Type

## 19.1 API Changes

API changes SHOULD review:

- response latency
- payload size
- serialization cost
- database query count
- external calls
- pagination
- compatibility

---

## 19.2 Database Changes

Database changes SHOULD review:

- query plan
- index usage
- lock behavior
- transaction duration
- migration duration
- rollback or recovery
- large table behavior

---

## 19.3 Frontend Changes

Frontend changes SHOULD review:

- bundle size
- render frequency
- unnecessary re-renders
- large state objects
- network request count
- image size
- lazy loading
- hydration cost
- mobile performance

---

## 19.4 Background Job Changes

Background job changes SHOULD review:

- job duration
- retry behavior
- queue backlog risk
- idempotency
- concurrency
- external service limits
- memory usage
- failure handling

---

## 19.5 Dependency Changes

Dependency changes SHOULD review:

- bundle size
- runtime performance
- startup time
- security risk
- transitive dependencies
- breaking changes

---

## 19.6 Infrastructure Changes

Infrastructure changes SHOULD review:

- resource limits
- autoscaling behavior
- cold start time
- connection pooling
- network latency
- deployment region
- capacity
- cost

---

# 20. Caching Policy

## 20.1 Core Rule

Caching can improve performance but can also create correctness and consistency risk.

Caching MUST be intentional.

---

## 20.2 Caching Review Questions

```text
What is cached?
Who invalidates it?
How long does it live?
Can stale data harm users?
Does cache include sensitive data?
Is cache key correct?
Is cache size bounded?
What happens on cache failure?
```

---

## 20.3 Caching Anti-Patterns

Avoid:

- caching sensitive data without protection
- unbounded cache growth
- missing invalidation
- user-specific data with shared cache key
- stale authorization decisions
- cache hiding data corruption
- cache as only correctness mechanism

---

# 21. Pagination and Batching Policy

## 21.1 Pagination Rule

List endpoints and large data retrieval SHOULD use pagination or bounded limits.

The agent MUST avoid loading unbounded data into memory.

---

## 21.2 Batching Rule

Repeated calls SHOULD be batched where practical, especially for:

- database lookups
- external API calls
- authorization checks
- metadata lookup
- report generation
- notification sending

---

## 21.3 Pagination / Batching Template

```text
Pagination / Batching Review

Data size:
Current retrieval:
Limit applied:
Pagination:
Batching:
Backpressure:
Risk:
```

---

# 22. Concurrency Policy

## 22.1 Core Rule

Concurrency must be bounded and safe.

---

## 22.2 Concurrency Risks

Risks include:

- race conditions
- lock contention
- resource exhaustion
- duplicate processing
- out-of-order effects
- retry storms
- deadlocks
- inconsistent state
- external rate limit violations

---

## 22.3 Concurrency Review Questions

```text
Is work parallelized?
Is concurrency bounded?
Is operation idempotent?
Are shared resources protected?
Are retries controlled?
Can duplicate execution occur?
Can ordering matter?
Can external limits be exceeded?
```

---

# 23. Performance Testing Policy

## 23.1 When Performance Testing Is Needed

Performance testing SHOULD be considered when changes affect:

- hot paths
- query-heavy endpoints
- large data processing
- background jobs
- caching
- concurrency
- external service calls
- infrastructure sizing
- public APIs with high traffic
- performance incident remediation

---

## 23.2 Performance Test Types

Performance tests may include:

- microbenchmark
- load test
- stress test
- soak test
- query count test
- memory profile
- browser performance test
- bundle size test
- API latency test
- queue throughput test

---

## 23.3 Performance Test Report

```text
Performance Test Report

Test type:
Environment:
Dataset:
Workload:
Baseline:
Result:
Regression threshold:
Pass / Fail:
Limitations:
```

---

# 24. Performance Regression Thresholds

## 24.1 Objective

Define when performance changes require attention.

---

## 24.2 Example Thresholds

Teams MAY define thresholds such as:

```text
p95 latency increase > 10%
query count increase > 10%
bundle size increase > 5%
memory usage increase > 10%
job duration increase > 15%
error rate increase > 1%
```

Thresholds should be adapted to system criticality.

---

## 24.3 Regression Rule

If a performance regression exceeds the agreed threshold, the change SHOULD be reviewed, justified, mitigated, or blocked.

---

# 25. Observability for Performance

## 25.1 Objective

Performance-sensitive changes should be observable after deployment.

---

## 25.2 Recommended Signals

Signals include:

- latency
- throughput
- error rate
- saturation
- queue depth
- CPU usage
- memory usage
- database query time
- cache hit rate
- external service latency
- retry count
- timeout count

---

## 25.3 Observability Template

```text
Performance Observability

Metric added or verified:
Logs:
Traces:
Dashboard:
Alert:
Post-deployment check:
Owner:
```

---

# 26. AI-Generated Code Performance Review

AI-generated code MUST be reviewed for common performance defects.

Check for:

```text
Nested loops over large data
Database calls inside loops
Network calls inside loops
Unbounded recursion
Unbounded parallelism
Loading entire dataset
Repeated parsing
Repeated serialization
Excessive logging
Inefficient data structures
Unnecessary dependencies
Cache without invalidation
Large client bundle impact
```

AI Coding Agents MUST NOT assume generated code is performant because it appears concise.

---

# 27. Performance Depth by Risk Level

## 27.1 Low Risk

Examples:

- documentation update
- comment change
- formatting-only change

Minimum performance review:

- confirm no runtime performance impact

---

## 27.2 Medium Risk

Examples:

- local logic change
- UI behavior change
- validation update

Minimum performance review:

- check obvious complexity risk
- check hot path relevance
- run normal tests
- report no benchmark if not benchmarked

---

## 27.3 High Risk

Examples:

- shared query helper
- API endpoint logic
- dashboard loading
- background job processing
- caching
- dependency upgrade

Minimum performance review:

- hot path review
- database/network/resource review
- targeted performance evidence where practical
- regression tests
- deployment monitoring recommendation

---

## 27.4 Critical Risk

Examples:

- high-traffic endpoint rewrite
- large database migration
- infrastructure scaling change
- production incident performance fix
- queue system redesign

Minimum performance review:

- formal performance plan
- baseline and target metrics
- staging or production-like validation where possible
- rollback plan
- monitoring plan
- approval record

---

# 28. Performance Checklist

Before completion, confirm:

```text
[ ] Performance sensitivity was assessed.
[ ] Hot path impact was reviewed.
[ ] Baseline was identified where possible.
[ ] Algorithmic complexity was reviewed.
[ ] Database access was reviewed.
[ ] N+1 query risk was reviewed.
[ ] Network and I/O impact was reviewed.
[ ] Memory and resource usage were reviewed.
[ ] Caching impact was reviewed where relevant.
[ ] Pagination or batching was considered where relevant.
[ ] Concurrency risk was reviewed where relevant.
[ ] Performance claims are supported by evidence.
[ ] Unverified performance items are disclosed.
[ ] Performance monitoring is recommended where needed.
```

---

# 29. Performance Anti-Patterns

## 29.1 Premature Optimization

Bad:

```text
Rewrite simple clear code into complex optimized code without evidence.
```

Good:

```text
Keep code simple unless measurement or risk justifies optimization.
```

---

## 29.2 N+1 Query

Bad:

```text
Loop over users and query orders for each user.
```

Good:

```text
Batch order lookup by user IDs or use appropriate eager loading.
```

---

## 29.3 Unbounded Data Loading

Bad:

```text
Load all records into memory for an endpoint.
```

Good:

```text
Use pagination, streaming, or bounded limits.
```

---

## 29.4 Network Call in Loop

Bad:

```text
Call external API once per item without batching or rate control.
```

Good:

```text
Batch calls, cache safely, or apply bounded concurrency with retry limits.
```

---

## 29.5 Unsafe Cache

Bad:

```text
Cache user-specific authorization result with shared global key.
```

Good:

```text
Use correct user-specific key, bounded TTL, and safe invalidation.
```

---

## 29.6 Claim Without Measurement

Bad:

```text
This is optimized now.
```

Good:

```text
Static review suggests fewer queries, but no benchmark was run.
```

---

## 29.7 Unbounded Concurrency

Bad:

```text
Start one async task per record for 100,000 records.
```

Good:

```text
Use bounded concurrency and backpressure.
```

---

# 30. Examples

## 30.1 Example — N+1 Query Fix

Task:

Dashboard endpoint is slow when loading users and orders.

Safe approach:

```text
1. Inspect endpoint and repository layer.
2. Identify query count grows with user count.
3. Replace per-user query with batched query.
4. Add test or instrumentation for query count where practical.
5. Verify existing dashboard behavior still works.
6. Report performance evidence and limits.
```

Report:

```text
Performance Review:
- Replaced per-user order lookup with batched lookup.
- Query count reduced from N+1 to 2 by static review and local query logging.
- Full load test not run.
- Recommend staging validation with production-like dataset.
```

---

## 30.2 Example — Frontend Bundle Size Risk

Task:

Add charting library to dashboard.

Performance concerns:

```text
- bundle size increase
- initial load delay
- mobile performance
- lazy loading opportunity
```

Safer approach:

```text
- lazy-load chart component
- import only required modules
- verify bundle size if tooling exists
- report bundle impact
```

---

## 30.3 Example — Background Job Optimization

Task:

Improve notification sending job.

Performance review:

```text
- external provider rate limits
- retry behavior
- idempotency
- queue backlog
- bounded concurrency
- failure handling
```

Safer approach:

```text
Use bounded concurrency and exponential backoff.
Avoid unlimited parallel sends.
Track success, failure, and retry metrics.
```

---

## 30.4 Example — Premature Optimization Avoided

Task:

Refactor simple validation function.

Bad approach:

```text
Introduce complex memoization without evidence.
```

Better approach:

```text
Keep validation simple.
Add regression tests.
Report no performance benchmark because change is not performance-sensitive.
```

---

# 31. Performance Evidence Register

For high-risk and critical-risk performance work, maintain a Performance Evidence Register.

Template:

```text
Performance Evidence Register

Task:
Risk level:
Hot path:
Baseline:
Target:
Optimization:
Measurement method:
Before result:
After result:
Dataset:
Environment:
Commands/tools:
Limitations:
Owner:
Approval:
Date:
```

Example:

```text
Task: Optimize dashboard order loading
Risk level: High
Hot path: Dashboard API
Baseline: 101 queries for 100 users
Target: Fewer than 5 queries
Optimization: Batched order lookup
After result: 2 queries for 100 users
Measurement method: Local query logging
Limitations: No production-like load test
Owner: API Team
Approval: Technical Lead required
Date: 2026-01-01
```

---

# 32. Performance Metrics

Organizations SHOULD track:

- p50 latency
- p95 latency
- p99 latency
- throughput
- error rate
- CPU usage
- memory usage
- database query duration
- database query count
- cache hit rate
- queue depth
- job duration
- bundle size
- page load time
- cold start time
- cloud cost per transaction
- performance regression count
- performance incident count
- AI-generated performance defect rate

---

# 33. Audit Criteria

An auditor SHOULD be able to confirm:

- performance sensitivity was assessed
- hot path impact was reviewed
- baseline was used where claims required it
- algorithmic complexity was considered
- database impact was reviewed
- N+1 query risk was considered
- network and I/O impact was considered
- memory and resource impact was considered
- caching was reviewed where relevant
- performance claims were supported by evidence
- unverified performance items were disclosed
- high-risk performance work had appropriate review
- critical performance work had monitoring and rollback considerations

---

# 34. Relationship to Other EAIES Documents

This document builds on:

```text
Volume-III-Engineering/README.md
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
```

It operationalizes:

```text
Volume-II-Agent-Operating-System/04-Evidence-Based-Verification.md
```

It supports governance defined in:

```text
Volume-I-Governance/03-Engineering-Gates.md
Volume-I-Governance/04-Risk-Based-Governance.md
```

It is expanded by later operational standards:

```text
Volume-V-Operations/01-Deployment-Safety.md
Volume-V-Operations/02-Observability.md
Volume-V-Operations/03-Rollback-Plan.md
Volume-VI-Templates-Checklists-Playbooks/03-Production-Readiness-Checklist.md
```

---

# 35. Summary

Performance Engineering ensures that software remains responsive, scalable, efficient, and safe under realistic workloads.

The essential rules are:

```text
Correctness before performance.
Evidence before optimization.
Avoid obvious performance regressions.
Check hot paths.
Check database access.
Check N+1 query risk.
Check network and I/O.
Check memory and resource use.
Do not claim improvement without measurement.
Disclose unverified performance items.
```

AI Coding Agents and engineers must avoid both extremes:

- ignoring performance risk
- over-optimizing without evidence

Good performance engineering is measured, scoped, safe, maintainable, and observable.

---

# 36. Revision History

| Version   | Date | Description                                      | Author                       |
| --------- | ---- | ------------------------------------------------ | ---------------------------- |
| 3.0 Draft | 2026 | Initial Enterprise AI Engineering Standard draft | Engineering Governance Board |

---

# 37. Volume III Completion Note

This document completes the first Enterprise Software Engineering Standards set:

```text
Volume-III-Engineering/README.md
Volume-III-Engineering/01-Architecture-Review.md
Volume-III-Engineering/02-Code-Modification-Policy.md
Volume-III-Engineering/03-Testing-Standard.md
Volume-III-Engineering/04-Performance-Engineering.md
```

After saving this file, continue with:

```text
Volume-IV-Security-Risk-Compliance/README.md
```

Volume IV defines the enterprise standards for secure coding, OWASP controls, secret management, and compliance mapping.
