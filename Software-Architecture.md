# Software Architecture

This page outlines the general architecture and design principles of PEACH. It is mainly intended for a technical audience and for people who want to have a better understanding of how the system works.

## Table of Contents

- [Database Schema](#database-schema)
- [Code Design](#code-design)

## Database Schema

The PostgreSQL database is written and handled via managed, code-first migrations and additive seeding. We generally store tables containing normalized PIES data and how they relate to each other. As PEACH is a back-end microservice, lines of business can leverage PEACH without being tied to a specific framework or language. The following link describes the current working database schema of the PEACH database:

- [NR-PEACH Schema](https://dbdiagram.io/d/NR-Peach-Schema-67cb8c3e263d6cf9a0a5582d)

Database design focuses on simplicity and succinctness, storing the essentials to represent PIES messages. We enforce foreign key integrity by invoking `onUpdate` and `onDelete` cascades in Postgres. This ensures that we do not have dangling references when entries are removed from the system. The relationships between system records are mapped as a many-to-many relationship using the record linkage join table.

### Auditing

We use a generic audit schema table to track any update and delete operations performed on the database. This table is only modified by the database via table triggers and is not normally accessible by the PEACH application itself. This should meet most general security, tracking, and auditing requirements.

## Code Design

PEACH is a relatively small and compact microservice with a very focused approach to handling and managing system records. However, not all design choices are self-evident just from inspecting the codebase. The following section will cover some of the main reasons why the code was designed the way it is.

### Organization

The code structure in PEACH follows a simple, layered structure adhering to best practice recommendations from Express, Node, and TypeScript coding styles. The application has the following discrete layers:

| Layer        | Purpose                                                                                      |
| ------------ | -------------------------------------------------------------------------------------------- |
| controllers  | Contains controller Express logic for determining what services to invoke and in what order  |
| db           | Contains the direct database scaffolding, migrations, seeds, and connectivity logic          |
| docs         | Contains the OpenAPI specification                                                           |
| middlewares  | Contains middleware functions for handling authorization, validation, and feature toggles    |
| public       | Contains static and publicly accessible assets                                               |
| repositories | Contains standard table queries and builders                                                 |
| routes       | Contains defined Express routes for defining the PEACH API shape and invoking controllers    |
| services     | Contains logic for interacting with the database repository for specific tasks               |
| types        | Contains the TypeScript types and domains to transform between                               |
| utils        | Contains useful utilities and functions that are generic and may be used across the codebase |
| validators   | Contains logic that examines and enforces incoming request shapes and patterns               |

Each layer is designed to focus on one specific aspect of business logic. Calls between layers are designed to be deliberate, scoped, and contained. This hopefully makes it easier to tell at a glance what each piece of code is doing and what it depends on. For example, the validation layer sits between the routes and controllers. It ensures that incoming network calls are properly formatted before proceeding with execution.

```mermaid
---
title: Software Stack Diagram
---

graph LR
    routes --> middlewares
    middlewares --> validators
    validators --> controllers
    controllers --> services
    services --> repositories
```

#### Middleware & Routing

PEACH middleware focuses on ensuring that the appropriate business logic filters are applied as early as possible. Concerns such as feature toggles, authentication, and authorization are handled here. Express executes middleware in the order of introduction. It will sequentially execute and then invoke the next callback as a part of its call stack. Because of this, we must ensure that the order we introduce and execute our middleware adheres to the following pattern:

1. Ensure authentication and authorization is valid.
2. Ensure that the contents, query, and params within the request are structurally sound.
3. Ensure that the request contents contain only correct data.
4. Perform any remaining middleware hooks prior to invoking the controller logic.

#### Controllers, Services, and Repositories

Our software stack follows the [Controller-Service-Repository design pattern](https://tom-collings.medium.com/controller-service-repository-16e29a4684e5). In a nutshell, we separate out the levels of concern into the following:

- Controllers manage the REST interface responses and invoke the necessary services to perform a business function.
- Services focus on the business logic implementations and break down tasks into sequences of operations.
- Repositories focus on storing the SQL queries and their associated query builders.

In summary, a Controller focuses on how to respond to the REST client, while the Service focuses on what business functions must occur. Repositories focus on assembling the SQL queries to perform operations but do not actually execute them. Instead, that is delegated to the Service to manage, as the Service knows the business logic and functions needed. You should consider the repository layer a glorified query builder layer that holds all of the recipes for doing the work, whereas the Service orchestrates all of the work to be done.
