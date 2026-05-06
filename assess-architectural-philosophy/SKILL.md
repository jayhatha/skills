---
name: assess-architectural-philosophy
description: Analyze a codebase for architectural coherence, stylistic consistency, historical design influences, and competing software philosophies. Use when the user wants to understand how a system organizes complexity, where its assumptions align or conflict, and which abstractions materially improve maintainability versus those that add indirection without leverage.
---

# Assess Architectural Philosophy

This skill analyzes a codebase as a system of encoded software beliefs.

It identifies:
- the dominant architectural philosophy,
- the historical traditions influencing the design,
- recurring structural assumptions,
- sources of consistency,
- sources of contradiction,
- and abstractions that create or reduce cognitive load.

The assessment focuses on:
- coherence,
- locality,
- conceptual compression,
- operational clarity,
- and change resilience.

The output should explain:
- how the system expects developers to think,
- where those expectations remain consistent,
- and where the architecture pulls maintainers in conflicting directions.

---

# Core Vocabulary

Use these terms consistently throughout the assessment.

## Philosophy

The recurring assumptions the system makes about:
- abstraction,
- ownership,
- state,
- dependency direction,
- extension,
- testing,
- and change.

Examples:
- rich domain modelling,
- procedural orchestration,
- immutable state transitions,
- message-oriented composition,
- dependency-injected runtime composition.

---

## Style

The repeated implementation instincts visible throughout the codebase.

Style includes:
- module shape,
- naming,
- composition patterns,
- dependency structure,
- state ownership,
- error handling,
- testing patterns,
- and interface design.

---

## Drift

Structural divergence between parts of the system.

Drift appears when:
- different modules assume incompatible ownership models,
- state follows different lifecycle rules,
- abstractions evolve unevenly,
- or teams adopted different architectural instincts over time.

---

## Contradiction

A direct conflict between architectural assumptions.

Examples:
- immutable state architecture wrapped around mutable caches,
- DDD terminology over procedural transaction scripts,
- dependency inversion applied inconsistently,
- repository abstractions bypassed through direct persistence access,
- event-driven coordination alongside synchronous orchestration assumptions.

---

## Locality

The concentration of behaviour, invariants, and operational understanding.

Strong locality:
- concentrates change,
- simplifies debugging,
- reduces coordination cost,
- and improves predictability.

Weak locality:
- distributes behaviour across orchestration layers,
- increases context-switching,
- and forces maintainers to reconstruct system behaviour manually.

---

## Conceptual Compression

How much complexity disappears once the system's governing assumptions are understood.

A coherent architecture becomes increasingly predictable as familiarity grows.

An incoherent architecture continuously introduces new rules, patterns, and exceptions.

---

## Cargo Culting

The persistence of patterns after the engineering pressures that historically justified them are absent.

Examples:
- repositories without persistence variability,
- factories around trivial constructors,
- event systems without asynchronous coordination pressure,
- microservices without independent operational scaling needs,
- CQRS without meaningful read/write divergence.

---

# Historical Design Traditions

Use these traditions as interpretive lenses.

Assess:
- where the system draws influence,
- how deeply those influences shape implementation,
- and whether the resulting architecture remains internally coherent.

---

# Object-Oriented Design

## Gang of Four

Look for:
- Strategy
- Adapter
- Factory
- Observer
- Decorator
- Command
- Composite

Assess:
- whether patterns simplify coordination and variation,
- whether they improve locality,
- and whether they reduce coupling materially.

Watch for:
- interface-per-class structures,
- indirection layers without behavioural leverage,
- inheritance-heavy extension systems,
- and ceremonial abstractions.

Distinguish:
- pressure-driven abstractions,
- from architecture assembled through pattern accumulation.

---

## SOLID

Evaluate each principle operationally.

### Single Responsibility Principle

Assess:
- whether modules change for coherent reasons,
- whether behaviour remains concentrated,
- and whether decomposition improves or harms locality.

Watch for:
- procedural fragmentation disguised as cleanliness.

---

### Open/Closed Principle

Assess:
- how extension occurs,
- where variability is expected,
- and whether extension paths remain understandable.

Watch for:
- configuration-heavy indirection,
- inheritance pyramids,
- and extension models that increase coordination cost.

---

### Liskov Substitution Principle

Assess:
- whether abstractions remain behaviourally truthful.

Look for:
- hidden side effects,
- ordering assumptions,
- exception inconsistencies,
- partial implementations,
- and interface contracts that differ across implementations.

---

### Interface Segregation Principle

Assess:
- whether interfaces align with caller needs,
- whether interfaces expose stable concepts,
- and whether fragmentation improves clarity.

Watch for:
- interface proliferation,
- ultra-thin abstractions,
- and unnecessary indirection.

---

### Dependency Inversion Principle

Assess:
- where seams exist,
- what volatility they isolate,
- and whether abstraction depth justifies coordination cost.

A seam with no meaningful variation pressure often indicates cargo-culted abstraction.

---

# Domain-Driven Design

Look for:
- explicit domain language,
- behavioural entities,
- aggregates,
- invariant ownership,
- bounded contexts,
- and domain events.

Assess:
- whether business meaning lives in the model,
- whether invariants remain concentrated,
- and whether naming reflects operational behaviour.

Watch for:
- anemic entities,
- procedural service layers,
- CRUD-oriented orchestration under DDD terminology,
- and domain language disconnected from implementation structure.

---

# Sandi Metz / Practical Object Design

Look for:
- small public interfaces,
- message-oriented coordination,
- low knowledge coupling,
- composition-oriented structure,
- and stable dependency direction.

Assess:
- how much callers must know,
- where volatility leaks,
- and whether testing requires reconstructing large portions of the system.

Watch for:
- excessive orchestration,
- shallow object decomposition,
- and coordination logic distributed across many tiny modules.

---

# Functional Design

Look for:
- immutable state,
- explicit data flow,
- deterministic transforms,
- isolated side effects,
- algebraic modelling,
- and composability.

Assess:
- whether functional structure improves reasoning,
- whether invariants remain discoverable,
- and whether state ownership stays clear.

Watch for:
- parameter threading,
- orchestration pipelines with weak locality,
- reducer-heavy coordination structures,
- and behavioural logic distributed across transforms.

---

# Unix / Systems Tradition

Look for:
- composable primitives,
- operational clarity,
- explicit interfaces,
- and simple coordination models.

Assess:
- whether operational behaviour remains understandable,
- whether deployment topology matches system complexity,
- and whether tooling boundaries remain sharp.

Watch for:
- distributed complexity without operational pressure,
- excessive service fragmentation,
- and coordination systems that exceed scaling requirements.

---

# Frontend Reactive Architectures

Look for:
- state ownership clarity,
- predictable update flow,
- rendering boundaries,
- effect isolation,
- and cache consistency.

Assess:
- whether the frontend follows a coherent mental model,
- whether async behaviour remains predictable,
- and whether state coordination scales cleanly.

Watch for:
- multiple overlapping state systems,
- duplicated cache ownership,
- ad hoc side-effect coordination,
- and inconsistent async assumptions.

---

# Process

## 1. Explore the Codebase

Use the Agent tool with `subagent_type=Explore`.

Read:
- ADRs,
- architecture documentation,
- dependency structure,
- naming systems,
- testing conventions,
- persistence layers,
- state management systems,
- deployment topology,
- module organization,
- and public interfaces.

Focus on:
- recurring implementation instincts,
- repeated coordination structures,
- abstraction depth,
- and areas where the system becomes difficult to reason about.

Track:
- where assumptions stay stable,
- where assumptions drift,
- and where different architectural models collide.

---

## 2. Infer the Governing Philosophy

Produce a concise architectural profile.

Structure:

### Dominant Philosophy

Describe the primary organizational model of the system.

Example:
> "Service-oriented transactional backend with partial domain-driven modelling and reducer-oriented frontend state coordination."

---

### Historical Influences

Identify major influences.

Examples:
- GoF Adapter and Strategy
- SOLID dependency inversion
- Sandi Metz composition-oriented design
- functional reducer architecture
- Unix composability principles

---

### Operational Style

Describe how the system actually coordinates behaviour.

Focus on:
- control flow,
- ownership,
- dependency structure,
- and behavioural concentration.

---

## 3. Assess Architectural Coherence

Determine:
- whether the architecture follows stable assumptions,
- whether module boundaries remain understandable,
- whether naming reflects operational reality,
- and whether extension paths remain predictable.

Identify:
- strong areas of consistency,
- transitional architecture,
- competing models,
- and systemic drift.

---

## 4. Surface Contradictions

For each contradiction provide:

### Contradiction

Describe the competing architectural assumptions.

---

### Evidence

Reference:
- modules,
- naming systems,
- dependency structures,
- state coordination models,
- testing approaches,
- or orchestration patterns.

---

### Operational Consequences

Explain effects on:
- onboarding,
- debugging,
- extension,
- testing,
- change isolation,
- and cognitive load.

---

### Suggested Direction

Suggest:
- consolidation,
- sharper ownership boundaries,
- abstraction removal,
- seam clarification,
- or explicit architectural partitioning.

Keep recommendations evolutionary and pressure-driven.

---

## 5. Evaluate Abstraction Legitimacy

For each major abstraction ask:
- what engineering pressure historically justified this pattern?
- does that pressure exist here?
- does the abstraction improve locality or coordination?
- what complexity disappears if removed?
- what complexity reappears elsewhere if removed?

Apply the deletion test aggressively.

Examples:
- repositories,
- factories,
- event systems,
- service layers,
- dependency injection containers,
- CQRS structures,
- plugin systems,
- orchestration frameworks.

---

## 6. Analyze Testing Philosophy

Testing reveals the system's assumptions about stability and change.

Assess:
- what seams are treated as stable,
- what behaviours are mocked,
- where integration pressure exists,
- and how tightly tests couple to implementation details.

Look for:
- interface-oriented testing,
- implementation-coupled testing,
- excessive mocking,
- unstable integration composition,
- and unit tests compensating for weak locality.

Interpret testing strategy as architectural evidence.

---

## 7. Produce the Final Assessment

Structure the final report as:

# Architectural Philosophy Assessment

## Dominant Philosophy

## Historical Influences

## Operational Style

## Areas of Strong Coherence

## Areas of Philosophical Drift

## Architectural Contradictions

## Cargo-Culted Patterns

## Strong Design Decisions

## Likely Sources of Maintenance Friction

## Suggested Architectural Direction

The assessment should read like architectural criticism grounded in software history, operational behaviour, and maintenance economics.
