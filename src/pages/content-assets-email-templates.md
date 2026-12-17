---
title: Email Templates API Guide
description: Use the Journey Optimizer B2B Edition Content Assets API to retrieve, create, update, publish, clone, delete, and inspect email templates.
---

# Email Templates API Guide

Use the Email Templates endpoints in Adobe Journey Optimizer B2B Edition to create, retrieve, filter, update, publish, clone, delete, and inspect reusable email templates programmatically.

For the complete interactive OpenAPI schema, see the [Content Assets API Reference](content-assets-api.md). Email templates are identified by their string `id` (for example, `6b0e63272fb148876d2a6a01`). Use this identifier in the URL path and in the `contentId`, `assetId`, and `assetIds` request fields.

## Request Headers

Include all four authentication and sandbox routing headers on every request. See [Content Assets API Overview](content-assets-overview.md) for base URL requirements and OAuth Server-to-Server setup steps.

```text
Authorization: Bearer <IMS_ACCESS_TOKEN>
x-api-key: <CLIENT_ID>
x-gw-ims-org-id: <IMS_ORG_ID>
x-sandbox-name: <SANDBOX_NAME>
```

## Required Permissions

Permissions are enforced per sandbox through Adobe Experience Platform Role-Based Access Control:

| Operation | Endpoint | Required Permission |
| --- | --- | --- |
| Get Email Template by ID | `GET /rest/asset/ajob2b/v1/emailtemplate/{id}` | `View B2B Templates` or `Manage B2B Templates` |
| Bulk Get Email Templates | `POST /rest/asset/ajob2b/v1/emailtemplate/bulk/get` | `View B2B Templates` or `Manage B2B Templates` |
| List / Filter Email Templates | `GET /rest/asset/ajob2b/v1/emailtemplate/filter` | `View B2B Templates` or `Manage B2B Templates` |
| Create Email Template | `POST /rest/asset/ajob2b/v1/emailtemplate` | `Manage B2B Templates` |
| Update Email Template | `POST /rest/asset/ajob2b/v1/emailtemplate/{id}/update` | `Manage B2B Templates` |
| Update Email Template Status | `POST /rest/asset/ajob2b/v1/emailtemplate/state/transition` | `Manage B2B Templates` |
| Clone Email Template | `POST /rest/asset/ajob2b/v1/emailtemplate/clone` | `Manage B2B Templates` |
| Delete Email Template | `POST /rest/asset/ajob2b/v1/emailtemplate/{id}/delete` | `Manage B2B Templates` |
| Bulk Delete Email Templates | `POST /rest/asset/ajob2b/v1/emailtemplate/bulk/delete` | `Manage B2B Templates` |
| Get Email Template Used By | `POST /rest/asset/ajob2b/v1/emailtemplate/usedby` | `View B2B Templates` or `Manage B2B Templates` |
| Bulk Get Email Templates Used By | `POST /rest/asset/ajob2b/v1/emailtemplate/bulk/usedby` | `View B2B Templates` or `Manage B2B Templates` |

## Email Template Object Fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier of the email template. |
| `name` | string | Email template name. |
| `description` | string | Email template description. |
| `appType` | string | Application type of the asset. |
| `metadata` | object | Audit timestamps and user identifiers (`createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`). |
| `status` | string | Lifecycle status (`draft`, `published`, or `published_with_draft`). |
| `state` | string | State of this version (`draft` or `published`). |
| `virtualId` | string | Identifier shared across versions of the email template. |
| `associatedStates` | array | Draft and published versions associated with this template. |
| `version` | integer | Version number of the email template. |
| `appData` | object | Editor metadata such as `editorType`. |
| `scriptEngine` | string | Personalization script engine (`AJO` or `VELOCITY`). |
| `data` | object | Template content (`html.body`, `text.body`). Returned by single, bulk get, create, update, clone, and state transition calls; omitted from filter responses. |

## Query Email Templates

### Get by ID

```http
GET https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/{id}
Authorization: Bearer <IMS_ACCESS_TOKEN>
x-api-key: <CLIENT_ID>
x-gw-ims-org-id: <IMS_ORG_ID>
x-sandbox-name: <SANDBOX_NAME>
```

### Bulk Get (Max 20)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/bulk/get
Content-Type: application/json
```

```json
{
  "assetIds": [
    "6b0e63272fb148876d2a6a01",
    "6b0e63272fb148876d2a6a02"
  ]
}
```

### Filter Email Templates

```http
GET https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/filter?status=published&pageSize=20
```

## Create an Email Template

Creates a new email template in `draft` state. The `name` field is required.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate
Content-Type: application/json
```

```json
{
  "name": "Quarterly Newsletter Template",
  "description": "Reusable layout for quarterly B2B newsletters",
  "data": {
    "html": {
      "body": "<html><body><h1>Quarterly Newsletter</h1><p>Template body.</p></body></html>"
    }
  }
}
```

## Update an Email Template

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/{id}/update
Content-Type: application/json
```

```json
{
  "name": "Quarterly Newsletter Template v2",
  "data": {
    "html": {
      "body": "<html><body><h1>Quarterly Newsletter</h1><p>Updated body.</p></body></html>"
    }
  }
}
```

## Manage State

Supported `action` values are `publish`, `unpublish`, `create_draft`, and `discard`.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/state/transition
Content-Type: application/json
```

```json
{
  "contentId": "6b0e63272fb148876d2a6a01",
  "action": "publish"
}
```

## Clone an Email Template

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/clone
Content-Type: application/json
```

```json
{
  "assetId": "6b0e63272fb148876d2a6a01",
  "newAsset": {
    "name": "Quarterly Newsletter Template Copy",
    "description": "Cloned template for regional campaigns"
  }
}
```

## Delete Email Templates

Unpublish a published template before deleting it.

### Single Delete

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/{id}/delete
```

### Bulk Delete (Max 20)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/bulk/delete
Content-Type: application/json
```

```json
{
  "assetIds": [
    "6b0e63272fb148876d2a6a01",
    "6b0e63272fb148876d2a6a02"
  ]
}
```

## Check Dependencies (Used By)

### Single Used By

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/usedby
Content-Type: application/json
```

```json
{
  "assetId": "6b0e63272fb148876d2a6a01"
}
```

### Bulk Used By (Max 50)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/emailtemplate/bulk/usedby
Content-Type: application/json
```

```json
{
  "assetIds": [
    "6b0e63272fb148876d2a6a01",
    "6b0e63272fb148876d2a6a02"
  ]
}
```
