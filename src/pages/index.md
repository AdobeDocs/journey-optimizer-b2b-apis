---
title: Journey Optimizer B2B APIs
description: The Journey Optimizer B2B External Actions API allows you to integrate your custom service with Adobe directly.
hideBreadcrumbs: true
---

<Superhero slots="heading, text" />

# Journey Optimizer B2B APIs

The [External Actions API](data-flow.md) enables external services to integrate with Adobe Journey Optimizer B2B Edition through custom journey actions.

The External Actions API enables:

- Asynchronous processing: Adobe sends requests that your service processes asynchronously.
- Flexible entity types: Support leads, accounts, and account-person relationships.
- Data mapping: Map Adobe data to your service fields.
- Error handling: Report request and processing failures.
- Authentication: Use API key authentication, HTTP Basic authentication, or OAuth 2.0.

Start building your External Actions API service with the following documentation:

1. To define your service's OpenAPI contract, start with [Specification requirements](openapi-spec-requirements.md).
1. To declare capabilities and payload definitions, implement the [Service definition](service-definition.md) endpoint, `GET /getServiceDefinition`.
1. To accept data for asynchronous processing, implement the [Execution request](execution-request.md) endpoint, `POST /submitAsyncAction`.
1. To return processing results, send a [Callback response](callback-response.md) to the supplied `callbackUrl`.
1. To support split-path routing, define [Path condition accessors](path-condition-accessors.md).
1. To report failures, follow the [Error handling](error-handling.md) guidance.

To test your integration, use the [Code examples](examples.md) and [Postman collection](postman.md). For endpoint schemas, see the [API reference](external-actions-api.md).
