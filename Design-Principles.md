# Design Principles

> [!NOTE]
> Documentation on this page is still under construction

This page describes the general design principles and guidelines driving the development of the PEACH API.

## Table of Contents

- [Core Features](#core-features)
- [Design Scope](#design-scope)
- [LRU Cache Strategy](#lru-cache-strategy)
- [Merge Algorithm](#merge-algorithm)

## Core Features

The NR Permitting Exchange, Aggregation and Collection Hub is a microservice designed with the following core features:

- **Permitting Exchange**: Facilitates the exchange of standardized PIES permitting data between different systems.
- **Aggregation**: Collects and aggregates PIES permitting data from various sources.
- **Collection**: Provides a centralized hub for collecting and managing PIES permitting data.

The architecture of PEACH emphasizes a loosely coupled approach, offering flexibility to adapt to evolving data and exchange standards. This approach enables line-of-business (LOB) systems to modernize incrementally at their own pace. Additionally, it provides a reliable and standardizable mechanism to ensure the consumption and provision of consistent, standardized permitting data that can be utilized across various sectors and services. It aims to act as a "record discovery" service, eventually allowing consuming systems to traverse relationships between PIES records and autonomously discover related records as needed.

## Design Scope

We envision the PEACH API to be one of the potentially many microservices and systems that will leverage the [PIES](https://bcgov.github.io/nr-pies/) ecosystem. While PEACH will initially serve as a primary hub for PIES structured data, it will not be the only system to do so. Other systems may also implement PIES data structures and exchange mechanisms, and PEACH may interact with these systems as needed.

Some of the core design principles and boundaries for what PEACH will and will not do include:

- Data Scope
  - PEACH shall behave as a derivative, caching source of truth for transformed standardized [PIES](https://bcgov.github.io/nr-pies/) formated data.
  - PEACH shall not be a primary source of truth for PIES data, but rather act as a convenient hub that aggregates and collects data from various sources.
  - PEACH will consider all PIES data inserted by originating systems as canonical once it has been transformed and stored in the hub.
  - PEACH will not implement custom data formats, definitions or structures outside of the PIES ecosystem.
- Data Structure
  - PEACH shall only accept transformed standardized PIES formatted data.
  - PEACH shall only provide responses in transformed standardized PIES format.
  - PEACH shall be an idempotent service, meaning that it will actively de-duplicate information within the hub to ensure consistency and reliability.
  - PEACH will not alter the meaning or context of the PIES data it processes.
- Data Organization
  - PEACH shall be responsible for JSON Schema validation and some basic semantic codeword validation of the PIES data it receives.
  - PEACH will assume that all PIES data pushed to it is considered correct and valid by the originating system.
  - Originating systems may require an interim ETL service to pull data from their systems and push it into PEACH.
  - Originating systems or intermediate ETL processes shall act as the authoritative `system_id` for the data they push to PEACH.
  - PEACH will be able to store and manage the relationships between PIES records, allowing for data discoverability and record traversal based on these relationships.
  - PEACH will not perform complex data transformations, aggregations or validations beyond the scope of PIES data structures.

In essence, think of PEACH as a specialized microservice that acts as a caching and aggregation microservice for PIES data. Its job is to make it easier to transmit and exchange PIES data between systems, but PEACH will not become the primary source of truth for PIES data. Instead, it serves as a convenient hub that collects and aggregates data from various sources, eventually allowing for data discoverability and record traversal based on the relationships of the records stored.

## LRU Cache Strategy

We have implemented an abstraction of a reusable and atomic LRU (Least Recently Used) memory cache for arbitrary singleton database table records. This cache is designed to efficiently store and retrieve **singleton** records while maintaining a fixed size, automatically evicting the least recently used records when the cache is full, or when a record expires.

Services may opt-in to use this cache for frequently accessed records, allowing for faster retrieval and reduced database load. Under certain conditions, the cache can improve response times significantly, as many lookups are highly repetitive in nature and can benefit from in-memory caching. We have intentionally designed our cacheWrapper pattern to be hot-swappable with the underlying repository logic, allowing us to easily switch between cached and non-cached operations without significant code changes.

```mermaid
---
title: General LRU Cache Strategy
---

graph LR
    DB@{ shape: cyl, label: "Database" }
    EN@{ shape: fr-circ, label: "End" }
    LC@{ shape: st-rect, label: "LRU Cache" }
    LG@{ shape: diamond, label: "LRU Get" }
    LS@{ shape: lin-rect, label: "LRU Set" }
    RP@{ shape: fr-rect, label: "Repository Subroutine" }
    ST@{ shape: sm-circ, label: "Start" }

    ST ==> LG
    LC -.-> LG
    LG == Cache Hit ==> EN
    LG == Cache Miss ==> RP
    LS -.-> LC
    RP ==> EN
    RP --> LS
    RP -.- DB
```

While the LRU cache implementation can theoretically work with queries that yield an array of responses, we intend for the LRU cache to only be used for singleton records. This is because the complexity of managing cache invalidation becomes significantly higher when dealing with multiple records as each record may have different lifetimes and update frequencies. By focusing on singleton records, we can ensure that the cache remains efficient and easy to manage, while still providing substantial performance benefits for frequently accessed data.

## Merge Algorithm

> [!NOTE]
> Behavior in this section is not finalized and may change over time

The PEACH API accepts ProcessEventSet records as either an assertion (`PUT /process-events`) or a merge operation (`POST /process-events`). The assertion operation takes whatever is provided in the request body and hard replaces all of the content in that record, assuming the content passes validation. On the other hand, the merge operation is designed to intelligently deduce and combine new ProcessEvents with existing ones, ensuring that the record reflects the most up-to-date state of its associated processes.

Depending on the maturity and frequency of updates from originating systems, they may choose to use either the assertion or merge operation. The merge operation is particularly useful for systems that frequently update their ProcessEvents, as it allows them to submit only differential changes without needing to resend the entire set of events. Originating systems may use either operation depending on their needs, but they must ensure that the request body complies with the [ProcessEventSet](https://bcgov.github.io/nr-pies/docs/spec/element/message/process_event_set) message element definition.

### Merge Evaluation Logic

On a high level, the merge algorithm will evaluate the following aspects of the incoming ProcessEvent elements:

```pseudocode
Let `ExistingPEs` be the set of known Process Events in the record.
Let `IncomingPEs` be the set of Process Events in the incoming request.

For each `ExistingPE` in `ExistingPEs`:
  Search for `IncomingPE` in `IncomingPEs` such that:
    `IncomingPE.Process.Code == ExistingPE.Process.Code`
    If no match is found:
      Add `IncomingPE` to `ExistingPEs`
    Else:
      Compare `IncomingPE` and `ExistingPE`:
        If `IncomingPE == ExistingPE`:
          Do nothing
        Else if `ExistingPE` contains more precise information:
          Do nothing
        Else if `IncomingPE` contains more precise information:
          Update `ExistingPE` with `IncomingPE`
        Else if `IncomingPE` and `ExistingPE` contain divergent information:
          Overwrite `ExistingPE` with `IncomingPE`
```

### Event Matching

### Process Matching

### Divergence Handling
