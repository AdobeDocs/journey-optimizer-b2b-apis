---
title: Journey Optimizer B2B APIs
description: Programmatically manage B2B content assets and integrate custom external journey actions with Adobe Journey Optimizer B2B Edition.
hideBreadcrumbs: true
---

<Superhero slots="heading, text" />

# Journey Optimizer B2B APIs

The Journey Optimizer B2B APIs include:

- **[Content Assets API](content-assets-overview.md)** - Programmatically create, update, retrieve, clone, delete, and manage Emails, Email Templates, and Fragments using Adobe IMS and Experience Platform role-based permissions. See the [Content Assets API Reference](content-assets-api.md).
- **[External Actions API](data-flow.md)** - Enables external services to integrate with Journey Optimizer B2B Edition through custom journey actions.

## External Actions API

The External Actions API enables:

- Asynchronous processing: Adobe sends requests that your service processes asynchronously.
- Flexible entity types: Support leads, accounts, and account-person relationships.
- Data mapping: Map Adobe data to your service fields.
- Error handling: Report request and processing failures.
- Authentication: Use API key authentication, HTTP Basic authentication, or OAuth 2.0.

Start building your External Actions API service with the following documentation:

- To define your service's OpenAPI contract, start with [Specification requirements](openapi-spec-requirements.md).
- To declare capabilities and payload definitions, implement the [Service definition](service-definition.md) endpoint, `GET /getServiceDefinition`.
- To accept data for asynchronous processing, implement the [Execution request](execution-request.md) endpoint, `POST /submitAsyncAction`.
- To return processing results, send a [Callback response](callback-response.md) to the supplied `callbackUrl`.
- To support split-path routing, define [Path condition accessors](path-condition-accessors.md).
- To report failures, follow the [Error handling](error-handling.md) guidance.

To test your integration, use the [Code examples](examples.md) and [Postman collection](postman.md). For endpoint schemas, see the [API reference](external-actions-api.md).
