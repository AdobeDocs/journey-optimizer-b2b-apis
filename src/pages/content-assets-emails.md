---
title: Emails API Guide
description: Use the Journey Optimizer B2B Edition Content Assets API to retrieve, create, update, clone, delete, and inspect email assets.
---

# Emails API Guide

Use the Emails endpoints in Adobe Journey Optimizer B2B Edition to create, retrieve, filter, update, clone, delete, and inspect email assets programmatically.

For the complete interactive OpenAPI schema, see the [Content Assets API Reference](content-assets-api.md). Emails are identified by their string `id` (for example, `1466`). Use this identifier in the URL path and in the `assetId` and `assetIds` request fields.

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
| Get Email by ID | `GET /rest/asset/ajob2b/v1/email/{id}` | `View B2B Emails` or `Manage B2B Emails` |
| Bulk Get Emails | `POST /rest/asset/ajob2b/v1/email/bulk/get` | `View B2B Emails` or `Manage B2B Emails` |
| List / Filter Emails | `GET /rest/asset/ajob2b/v1/email/filter` | `View B2B Emails` or `Manage B2B Emails` |
| Create Email | `POST /rest/asset/ajob2b/v1/email` | `Manage B2B Emails` |
| Update Email | `POST /rest/asset/ajob2b/v1/email/{id}/update` | `Manage B2B Emails` |
| Clone Email | `POST /rest/asset/ajob2b/v1/email/clone` | `Manage B2B Emails` |
| Delete Email | `POST /rest/asset/ajob2b/v1/email/{id}/delete` | `Manage B2B Emails` |
| Bulk Delete Emails | `POST /rest/asset/ajob2b/v1/email/bulk/delete` | `Manage B2B Emails` |
| Get Email Used By | `POST /rest/asset/ajob2b/v1/email/usedby` | `View B2B Emails` or `Manage B2B Emails` |
| Bulk Get Emails Used By | `POST /rest/asset/ajob2b/v1/email/bulk/usedby` | `View B2B Emails` or `Manage B2B Emails` |

## Email Object Fields

Successful responses include `success`, `requestId`, and (for non-delete endpoints) `result`.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier of the email. |
| `name` | string | Email name. |
| `description` | string | Email description. |
| `appType` | string | Application type of the asset. |
| `headers` | object | Message headers: `subject`, `fromName`, `fromEmail`, `replyEmail`, `preheader`, and `ccEmails`. |
| `metadata` | object | Audit timestamps and user identifiers (`createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`). |
| `settings` | object | Delivery and tracking settings (`isOperational`, `isWebPageView`, `isTextOnly`, `disableOpenTracking`, `enableUrlTracking`, `brandedDomain`). |
| `state` | string | Current state of the email. |
| `virtualId` | string | Identifier shared across versions of the email. |
| `appData` | object | Journey context of the email, including `journeyIds` and `editorType`. |
| `templateId` | string | Identifier of the email template used to create the email. |
| `editorContext` | object | Editor context containing `dynamicContent`. |
| `scriptEngine` | string | Personalization script engine (`AJO` or `VELOCITY`). |
| `data` | object | Email content (`html.body`, `text.body`, `text.syncFromHtml`). Returned by single, bulk get, create, update, and clone calls; omitted from filter responses. |

## Query Emails

### Get by ID

```http
GET https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/{id}
Authorization: Bearer <IMS_ACCESS_TOKEN>
x-api-key: <CLIENT_ID>
x-gw-ims-org-id: <IMS_ORG_ID>
x-sandbox-name: <SANDBOX_NAME>
```

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "1466",
      "name": "Q4 Launch Email",
      "headers": {
        "subject": "You are invited to our Q4 launch",
        "fromEmail": "events@example.com",
        "fromName": "Ayesha Patel",
        "replyEmail": "events@example.com"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "mail.example.com"
      },
      "state": "published",
      "appData": {
        "journeyIds": [
          "12345"
        ]
      },
      "scriptEngine": "AJO",
      "data": {
        "html": {
          "body": "<html><body><h1>Q4 Launch</h1></body></html>"
        },
        "text": {
          "body": "Q4 Launch",
          "syncFromHtml": false
        }
      }
    }
  ]
}
```

### Bulk Get (Max 20)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/bulk/get
Content-Type: application/json
```

```json
{
  "assetIds": [
    "1466",
    "1467"
  ]
}
```

### Filter Emails

Supported query parameters include `name`, `status`, `templateId`, `scriptEngine`, `pageIndex`, `pageSize` (max 50), `sortKey` (for example, `name` or `metadata.modifiedAt`), `sortOrder` (`ASC` or `DESC`), `createdAtStart`, `createdAtEnd`, `modifiedAtStart`, `modifiedAtEnd`, `isCreatedByMe`, `isModifiedByMe`, and `includeArchived`.

```http
GET https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/filter?name=Launch&pageSize=20&sortKey=metadata.modifiedAt&sortOrder=DESC
```

## Create an Email

The `name`, `headers.subject`, and `appData.journeyIds` (single journey ID) fields are required.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email
Content-Type: application/json
```

```json
{
  "name": "Q4 Launch Email",
  "description": "Invitation email for Q4 product launch",
  "appData": {
    "journeyIds": [
      "12345"
    ]
  },
  "headers": {
    "subject": "Hello {{profile.person.name.firstName}} - Q4 Launch",
    "fromEmail": "events@example.com",
    "fromName": "Ayesha Patel",
    "replyEmail": "events@example.com"
  },
  "data": {
    "html": {
      "body": "<html><body><p>Hello {{profile.person.name.firstName}}!</p></body></html>"
    },
    "text": {
      "body": "Hello {{profile.person.name.firstName}}!",
      "syncFromHtml": false
    }
  }
}
```

## Update an Email

Update `name`, `description`, `headers`, `settings`, `data`, `editorContext`, or `templateId` on an existing email.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/{id}/update
Content-Type: application/json
```

```json
{
  "headers": {
    "subject": "Updated: Q4 launch invitation",
    "fromEmail": "events@example.com",
    "fromName": "Ayesha Patel",
    "replyEmail": "events@example.com"
  },
  "data": {
    "html": {
      "body": "<html><body><p>Updated email body.</p></body></html>"
    }
  }
}
```

## Clone an Email

Include `assetId`, `newAsset.name`, and `newAsset.appData.journeyIds`.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/clone
Content-Type: application/json
```

```json
{
  "assetId": "1466",
  "newAsset": {
    "name": "Q4 Launch Email Copy",
    "description": "Cloned email for follow-up journey",
    "appData": {
      "journeyIds": [
        "12345"
      ]
    }
  }
}
```

## Delete Emails

### Single Delete

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/{id}/delete
```

### Bulk Delete (Max 20)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/bulk/delete
Content-Type: application/json
```

```json
{
  "assetIds": [
    "1466",
    "1467"
  ]
}
```

## Check Dependencies (Used By)

### Single Used By

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/usedby
Content-Type: application/json
```

```json
{
  "assetId": "1466"
}
```

### Bulk Used By (Max 50)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/bulk/usedby
Content-Type: application/json
```

```json
{
  "assetIds": [
    "1466",
    "1467"
  ]
}
```

> **Note:** Standalone state transitions (`POST /rest/asset/ajob2b/v1/email/state/transition`) are not supported for emails in Adobe Journey Optimizer B2B Edition and return error `1003`.
