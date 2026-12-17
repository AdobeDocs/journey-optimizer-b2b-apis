---
title: Content Assets API Overview
description: Programmatically manage Emails, Email Templates, and Fragments in Adobe Journey Optimizer B2B Edition.
---

# Content Assets API Overview

The Journey Optimizer B2B **Content Assets API** lets external systems and partner integrations programmatically create, retrieve, update, clone, delete, and manage reusable **Emails**, **Email Templates**, and **Fragments** in Adobe Journey Optimizer B2B Edition.

For the full interactive endpoint and schema reference, see the [Content Assets API Reference](content-assets-api.md). For step-by-step endpoint guides and payload examples, see:

- [Emails API Guide](content-assets-emails.md)
- [Email Templates API Guide](content-assets-email-templates.md)
- [Fragments API Guide](content-assets-fragments.md)

## Base URL & Endpoint Format

All requests use your subscription's Munchkin host:

```text
https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/{type}/...
```

> **Important:** The `<MUNCHKIN_ID>` in the hostname (for example, `123-ABC-456.mktorest.com`) must match the AJO B2B subscription mapped to your `(x-gw-ims-org-id, x-sandbox-name)` pair. Calling a different subscription's hostname returns error `603` (`Access denied`).

## Authentication & Required Headers

All endpoints authenticate using **Adobe IMS** (both **OAuth Server-to-Server** credentials from Adobe Developer Console and **IMS User** tokens are supported). Include all four headers on every request:

| Header | Required | Description |
| --- | --- | --- |
| `Authorization` | Yes | `Bearer <IMS_ACCESS_TOKEN>` |
| `x-api-key` | Yes | Client ID from your Adobe Developer Console project |
| `x-gw-ims-org-id` | Yes | Adobe IMS Organization ID (for example, `12345@AdobeOrg`) |
| `x-sandbox-name` | Yes | Target AEP / AJO B2B sandbox name (for example, `prod`) |

### OAuth Server-to-Server Setup (Quick Start)

1. In [Adobe Developer Console](https://developer.adobe.com/console), create or open a project in your IMS Organization and add **OAuth Server-to-Server** credentials.
2. In Adobe Experience Platform (**Permissions → Roles**), open the **B2B Channel Manager** role (or a custom role) and attach:
   - The target **Sandbox**
   - Your **API Credential** (or **User**)
3. Generate an IMS access token using `client_credentials` and call the API with the four headers above.

## Authorization (Experience Platform Permissions)

Access is enforced per sandbox via Adobe Experience Platform Role-Based Access Control using permissions included in the out-of-the-box **B2B Channel Manager** role:

| Asset Type (`{type}`) | Read | Write / Delete | State Transition |
| --- | --- | --- | --- |
| `email` | `View B2B Emails` or `Manage B2B Emails` | `Manage B2B Emails` | *Not supported* |
| `emailtemplate` | `View B2B Templates` or `Manage B2B Templates` | `Manage B2B Templates` | `Manage B2B Templates` |
| `fragment` | `View B2B Fragments` or `Manage B2B Fragments` | `Manage B2B Fragments` | `Publish B2B Fragments` or `Manage B2B Fragments` |

## Supported Endpoints

Base path: `/rest/asset/ajob2b/v1/{type}/...` where `{type}` is `email`, `emailtemplate`, or `fragment`.

| Operation | Method & Path | Email | Email Template | Fragment | Required Access |
| --- | --- | --- | --- | --- | --- |
| Filter / List | `GET /{type}/filter` | Yes | Yes | Yes | Read |
| Get by ID | `GET /{type}/{id}` | Yes | Yes | Yes | Read |
| Create | `POST /{type}` | Yes | Yes | Yes | Write |
| Update | `POST /{type}/{id}/update` | Yes | Yes | Yes | Write |
| Clone | `POST /{type}/clone` | Yes | Yes | Yes | Write |
| Delete | `POST /{type}/{id}/delete` | Yes | Yes | Yes | Delete |
| State Transition | `POST /{type}/state/transition` | No | Yes | Yes | State Transition |
| Get Used By | `POST /{type}/usedby` | Yes | Yes | Yes | Read |
| Bulk Get (max 20) | `POST /{type}/bulk/get` | Yes | Yes | Yes | Read |
| Bulk Delete (max 20) | `POST /{type}/bulk/delete` | Yes | Yes | Yes | Delete |
| Bulk Used By (max 50) | `POST /{type}/bulk/usedby` | Yes | Yes | Yes | Read |

> **Note:** Standalone `state/transition` (`publish`, `unpublish`, `create_draft`, `discard`) applies to `emailtemplate` and `fragment` assets only; AJO B2B emails do not have an independent approval state machine.

## Sample Requests

### List Emails

```bash
curl -X GET "https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email/filter" \
  -H "Authorization: Bearer <IMS_ACCESS_TOKEN>" \
  -H "x-api-key: <CLIENT_ID>" \
  -H "x-gw-ims-org-id: <IMS_ORG_ID>" \
  -H "x-sandbox-name: <SANDBOX_NAME>"
```

### Create an Email

```bash
curl -X POST "https://<MUNCHKIN_ID>.mktorest.com/rest/asset/ajob2b/v1/email" \
  -H "Authorization: Bearer <IMS_ACCESS_TOKEN>" \
  -H "x-api-key: <CLIENT_ID>" \
  -H "x-gw-ims-org-id: <IMS_ORG_ID>" \
  -H "x-sandbox-name: <SANDBOX_NAME>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Q4 Product Launch Invite",
    "appData": {
      "journeyIds": ["<JOURNEY_ID>"]
    },
    "headers": {
      "subject": "You are invited to our Q4 launch",
      "fromEmail": "events@example.com",
      "fromName": "Example Events",
      "replyEmail": "events@example.com"
    },
    "data": {
      "html": {
        "body": "<html><body><p>Hello from Journey Optimizer B2B!</p></body></html>"
      },
      "text": {
        "body": "Hello from Journey Optimizer B2B!",
        "syncFromHtml": false
      }
    }
  }'
```

> **Note:** When creating or cloning an `email`, `appData.journeyIds` must contain the target Journey ID (for example, `["12345"]`).

## Common Auth & Error Codes

| Code | Meaning |
| --- | --- |
| `600` | Access token not specified (`Authorization: Bearer ...` missing) |
| `601` | Access token invalid |
| `602` | Access token expired |
| `603` | Access denied (insufficient permissions, or `<MUNCHKIN_ID>` in URL host does not match the subscription mapped to `x-gw-ims-org-id` and `x-sandbox-name`) |
| `611` | System error (temporary upstream or service error) |
| `614` | Invalid subscription (no AJO B2B subscription mapped to the org and sandbox) |
| `1003` | Invalid data (missing required header, missing request body, unsupported asset type, or unsupported operation) |
