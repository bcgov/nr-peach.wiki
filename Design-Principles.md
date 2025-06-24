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

The architecture of PEACH emphasizes a loosely coupled approach, offering flexibility to adapt to evolving data and exchange standards. This approach enables line-of-business (LOB) systems to modernize incrementally at their own pace. Additionally, it provides a reliable and standardizable mechanism to ensure the consumption and provision of consistent, standardized permitting data that can be utilized across various sectors and services.

## Design Scope

> [!NOTE]
> Behavior in this section is not finalized and may change over time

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
  - PEACH will assume that all PIES data pushed to it is considered correct and valid by the originating system.
  - Originating systems may require an interim ETL service to pull data from their syste m and push it into PEACH.

## LRU Cache Strategy

> [!NOTE]
> Behavior in this section is not finalized and may change over time

We have implemented an abstraction of a reusable and atomic LRU (Least Recently Used) memory cache for arbitrary database table records. This cache is designed to efficiently store and retrieve **singleton** records while maintaining a fixed size, automatically evicting the least recently used records when the cache is full, or when a record expires.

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

## Merge Algorithm

> [!NOTE]
> Behavior in this section is not finalized and may change over time
