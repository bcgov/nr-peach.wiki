# Endpoint Notes

> [!NOTE]
> **Documentation on this page is still under construction**

This page outlines the general usage patterns and organization of the PEACH API. This article is intended for a technical audience, and for people who are planning on using the API endpoints.

## Table of Contents

- [Overview](#overview)
- [Processes](#processes)
- [Records](#records)
- [Systems](#systems)

## Overview

The PEACH API is documented using the OpenAPI Specification standard:

- [OpenAPI via Redocly](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/bcgov/nr-peach/refs/heads/main/src/docs/openapi.yaml) (Human Readable)
- [OpenAPI YAML](https://github.com/bcgov/nr-peach/blob/main/src/docs/openapi.yaml) (Raw YAML)

### Query Parameters

The PEACH API provides a RESTful interface for managing various resources related to PIES. One of the key principles for resource retrieval is the use of gentle fallback mechanisms.

#### Record Identification

For most endpoints, client applications should be able to retrieve resources using only the `record_id` for a specific record. However, in cases where just the `record_id` is not sufficient (e.g., when multiple records share the same ID), additional query parameters like `system_id` will be required to disambiguate the request.

```mermaid
---
title: Recommended Client Record Retrieval Flow
---

graph LR
    C1@{ shape: diamond, label: "Response" }
    C2@{ shape: diamond, label: "Response" }
    EN@{ shape: fr-circ, label: "End" }
    RR@{ shape: lean-r, label: "Try with record_id only" }
    RS@{ shape: lean-r, label: "Try with record_id and system_id" }
    ST@{ shape: sm-circ, label: "Start" }

    ST -- Partial Search --> RR
    ST -- Canonical Search --> RS
    RR --> C1
    C1 -- HTTP 2XX --> EN
    C1 -- HTTP 404 --> EN
    C1 -- HTTP 409 --> RS
    RS --> C2
    C2 -- HTTP 2XX --> EN
    C2 -- HTTP 404 --> EN
    C2 -- HTTP 409 --> EN
```

Client applications will know when disambiguation is required when the request yields an HTTP 409 Conflict response. Clients are strongly encouraged to handle this gracefully, either by always providing the `system_id` when retrieving records or by implementing logic to handle conflicts and retrying with the appropriate parameter expansion.

## Processes

> [!NOTE]
> **Behavior in this section is not finalized and may change over time**

Operations for managing Process Events.

### List Process Events

- **Endpoint**: `GET /process-events`
- **Description**: Retrieves a set of all known ProcessEvents associated with a record.

### Merge Process Events

- **Endpoint**: `POST /process-events`
- **Description**: Adds and merges all known ProcessEvents associated with a record.

### Assert Process Events

- **Endpoint**: `PUT /process-events`
- **Description**: Replaces all known ProcessEvents associated with a record.

### Delete Process Events

- **Endpoint**: `DELETE /process-events`
- **Description**: Deletes all known ProcessEvents associated with a record.

## Records

> [!NOTE]
> **Behavior in this section is not finalized and may change over time**

Operations for managing Records and Record Linkages.

### List Record Linkages

- **Endpoint**: `GET /record-linkages`
- **Description**: Retrieves a flattened set of all known RecordLinkages associated with a record.

### Add Record Linkage

- **Endpoint**: `PUT /record-linkages`
- **Description**: Adds RecordLinkages associated with a record.

### Delete Record Linkage

- **Endpoint**: `DELETE /record-linkages`
- **Description**: Deletes a specific RecordLinkage associated with a record.

## Systems

> [!NOTE]
> **Behavior in this section is not finalized and may change over time**

Operations for managing Systems. May potentially proxy to JIRA API.

### Check System

- **Endpoint**: `GET /systems`
- **Description**: Checks if a specific system has records being tracked. Returns true if the system is being tracked, false if system is known but not tracked, 404 if not found in JIRA ITSM (TBD in scope?).

### Get Record Header

- **Endpoint**: `GET /system-records`
- **Description**: Get a specific system record header

### Delete Record

- **Endpoint**: `DELETE /system-records`
- **Description**: Deletes a specific RecordLinkage associated with a record.
