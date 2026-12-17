---
title: Fragments API Guide
description: Use the Journey Optimizer B2B Edition Content Assets API to retrieve, create, update, publish, clone, delete, and inspect content fragments.
---

# Fragments API Guide

Use the Fragments endpoints in Adobe Journey Optimizer B2B Edition to create, retrieve, filter, update, publish, clone, delete, and inspect reusable content fragments programmatically.

For the complete interactive OpenAPI schema, see the [Content Assets API Reference](content-assets-api.md). Fragments are identified by their string `id` (for example, `6b0e63572fb148876d2a6a03`). Use this identifier in the URL path and in the `contentId`, `assetId`, and `assetIds` request fields.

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
| Get Fragment by ID | `GET /rest/asset/ajob2b/v1/fragment/{id}` | `View B2B Fragments` or `Manage B2B Fragments` |
| Bulk Get Fragments | `POST /rest/asset/ajob2b/v1/fragment/bulk/get` | `View B2B Fragments` or `Manage B2B Fragments` |
| List / Filter Fragments | `GET /rest/asset/ajob2b/v1/fragment/filter` | `View B2B Fragments` or `Manage B2B Fragments` |
| Create Fragment | `POST /rest/asset/ajob2b/v1/fragment` | `Manage B2B Fragments` |
| Update Fragment | `POST /rest/asset/ajob2b/v1/fragment/{id}/update` | `Manage B2B Fragments` |
| Update Fragment Status | `POST /rest/asset/ajob2b/v1/fragment/state/transition` | `Publish B2B Fragments` or `Manage B2B Fragments` |
| Clone Fragment | `POST /rest/asset/ajob2b/v1/fragment/clone` | `Manage B2B Fragments` |
| Delete Fragment | `POST /rest/asset/ajob2b/v1/fragment/{id}/delete` | `Manage B2B Fragments` |
| Bulk Delete Fragments | `POST /rest/asset/ajob2b/v1/fragment/bulk/delete` | `Manage B2B Fragments` |
| Get Fragment Used By | `POST /rest/asset/ajob2b/v1/fragment/usedby` | `View B2B Fragments` or `Manage B2B Fragments` |
| Bulk Get Fragments Used By | `POST /rest/asset/ajob2b/v1/fragment/bulk/usedby` | `View B2B Fragments` or `Manage B2B Fragments` |

## Fragment Object Fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier of the fragment. |
| `name` | string | Fragment name. |
| `description` | string | Fragment description. |
| `appType` | string | Application type of the asset. |
| `metadata` | object | Audit timestamps and user identifiers (`createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`). |
| `settings` | object | Fragment configuration: `fragmentType` (`visual` or `expression`), optional `fragmentSubType`, and `supportedChannels` (for example, `["email"]`). |
| `thumbnail` | object | Contains `url` with the thumbnail image data URI when available. |
| `status` | string | Lifecycle status (`draft`, `published`, or `published_with_draft`). |
| `state` | string | State of this version (`draft` or `published`). |
| `virtualId` | string | Identifier shared across versions of the fragment. |
| `associatedStates` | array | Draft and published versions associated with this fragment. |
| `appData` | object | Editor metadata such as `editorType`. |
| `editorContext` | object | Editor context containing `dynamicContent`. |
| `scriptEngine` | string | Personalization script engine (`AJO` or `VELOCITY`). |
| `themeId` | string | Identifier of the theme associated with the fragment. |
| `data` | object | Fragment content (`html.body`, `text.body`). Returned by single, bulk get, create, update, clone, and state transition calls; omitted from filter responses. |

## Query Fragments

### Get by ID

```http
GET https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/{id}
Authorization: Bearer <IMS_ACCESS_TOKEN>
x-api-key: <CLIENT_ID>
x-gw-ims-org-id: <IMS_ORG_ID>
x-sandbox-name: <SANDBOX_NAME>
```

### Bulk Get (Max 20)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/bulk/get
Content-Type: application/json
```

```json
{
  "assetIds": [
    "6b0e63572fb148876d2a6a03",
    "6b0e63572fb148876d2a6a04"
  ]
}
```

### Filter Fragments

```http
GET https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/filter?fragmentType=visual&status=published&pageSize=20
```

## Create a Fragment

Creates a new fragment in `draft` state. The `name`, `settings.fragmentType`, and `settings.supportedChannels` fields are required.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment
Content-Type: application/json
```

```json
{
  "name": "Standard Brand Footer",
  "description": "Reusable footer fragment for B2B email campaigns",
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><p>Copyright Example Corporation. All rights reserved.</p></div>"
    }
  }
}
```

## Update a Fragment

The `settings` fields (`fragmentType`, `fragmentSubType`, and `supportedChannels`) are immutable after creation and must be omitted from update requests.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/{id}/update
Content-Type: application/json
```

```json
{
  "name": "Standard Brand Footer v2",
  "data": {
    "html": {
      "body": "<div><p>Updated reusable footer content.</p></div>"
    }
  }
}
```

## Manage State

Supported `action` values are `publish`, `unpublish`, `create_draft`, and `discard`.

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/state/transition
Content-Type: application/json
```

```json
{
  "contentId": "6b0e63572fb148876d2a6a03",
  "action": "publish"
}
```

## Clone a Fragment

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/clone
Content-Type: application/json
```

```json
{
  "assetId": "6b0e63572fb148876d2a6a03",
  "newAsset": {
    "name": "Standard Brand Footer Copy",
    "description": "Cloned footer for regional emails"
  }
}
```

## Delete Fragments

Unpublish a published fragment and remove active references before deleting it.

### Single Delete

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/{id}/delete
```

### Bulk Delete (Max 20)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/bulk/delete
Content-Type: application/json
```

```json
{
  "assetIds": [
    "6b0e63572fb148876d2a6a03",
    "6b0e63572fb148876d2a6a04"
  ]
}
```

## Check Dependencies (Used By)

### Single Used By

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/usedby
Content-Type: application/json
```

```json
{
  "assetId": "6b0e63572fb148876d2a6a03"
}
```

### Bulk Used By (Max 50)

```http
POST https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/fragment/bulk/usedby
Content-Type: application/json
```

```json
{
  "assetIds": [
    "6b0e63572fb148876d2a6a03",
    "6b0e63572fb148876d2a6a04"
  ]
}
```
