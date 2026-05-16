# Cloud Architecture

This page describes the general architecture for deploying the PEACH API to the cloud.

## Network Diagram

The following diagram illustrates the high level network connectivity we are anticipating for deployment.

```mermaid
---
title: Cloud Network Diagram
---

graph LR
    subgraph Cloud Infrastructure
        FD@{ shape: hex, label: "Front Door" }
        P[PEACH]
        DB@{ shape: cyl, label: "Database" }
    end
    subgraph Client Infrastructure
        CS@{ shape: procs, label: "Consumer Systems" }
        PS@{ shape: procs, label: "Provider Systems" }
    end

    CS -->|Reads| FD
    FD -->|Forwards| P
    P -->|Manages| DB
    PS -->|Writes| FD
```

While PEACH is deployed on Azure Cloud, the diagram is currently drawn to be relatively platform agnostic. It focuses
on the core fundamentals of what a deployment would look like.

## References

- [Internal Documentation](https://apps.nrs.gov.bc.ca/int/confluence/display/PMT/%5BPEACH%5D+Permitting+Exchange,+Aggregation+and+Collection+Hub#id-[PEACH]PermittingExchange,AggregationandCollectionHub-Architecture)
