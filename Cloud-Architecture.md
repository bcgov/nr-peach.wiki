# Cloud Architecture

> [!NOTE]
> **Documentation on this page is still under construction**

This page describes the planned architecture for deploying the PEACH API to the cloud.

## Network Diagram

The following diagram illustrates the high level network connectivity we are anticipating for deployment.

```mermaid
---
title: Cloud Network Diagram
---

graph LR
    subgraph Cloud Infrastructure
        API@{ shape: hex, label: "API Gateway" }
        P[PEACH]
        DB@{ shape: cyl, label: "Database" }
    end
    subgraph Client Infrastructure
        DCS@{ shape: procs, label: "Destination Client Systems" }
        SCS@{ shape: procs, label: "Source Client Systems" }
    end

    API <--> P
    API -->|Queries| DCS
    P <--> DB
    SCS -->|Pushes| API
```

The diagram is currently drawn to be platform agnostic; instead it focuses on the core fundamentals of what we envision a deployment would look like.

## References

- [Internal Documentation](https://apps.nrs.gov.bc.ca/int/confluence/display/PMT/%5BPEACH%5D+Permitting+Exchange%2C+Aggregation+and+Collection+Hub)
