---
title: Postman Collection
description: Setup and usage guide for the Postman collection used to test External Actions endpoints.
hideBreadcrumbs: true
---

# Postman Collection

The Postman collection provides a complete set of pre-configured requests for testing all API endpoints, including service discovery, execution requests, and callback responses.

## Collection Contents

The collection includes requests for:

- Service Definition - Get service capabilities and configuration
- Execution Requests - Test entity submissions (lead, account, `accountPerson`)
- Callback Responses - Test callback submissions to Adobe
- Health Check - Verify service availability

## Setup

1. Download [external-actions-postman.json](https://raw.githubusercontent.com/AdobeDocs/journey-optimizer-b2b-apis/main/static/external-actions-postman.json).
1. Open Postman Desktop or Web.
1. Click Import and select `external-actions-postman.json` from your download location.
1. Click Import.

### Configure Environment Variables

Create a new environment in Postman with these variables:

| Variable | Description | Example |
| --- | --- | --- |
| `serviceUrl` | Your service base URL | `https://your-service.com` |
| `adobeCallbackUrl` | Exact `callbackUrl` supplied in the execution request | Copy from the execution request |
| `apiKey` | API key for your service | `your-service-api-key` |
| `adobeApiKey` | Adobe Developer Console client ID for callbacks | `your-adobe-client-id` |
| `callbackToken` | Exact `token` supplied in the execution request | Copy from the execution request |
| `callbackAccessToken` | Adobe OAuth Server-to-Server access token for callbacks | `your-adobe-access-token` |
| `imsOrgId` | Adobe IMS organization ID for callbacks | `your-org@AdobeOrg` |
| `requestId` | Request ID for callback tracking | `your-request-id` |
| `bearerToken` | OAuth bearer token (if using OAuth) | `your-bearer-token` |

The collection uses API key authentication for your service by default. Keep your service credentials separate from the Adobe credentials used for callbacks.

Alternatively, create a Postman environment file. This example configures your service and leaves the callback URL and token empty until Adobe supplies them. Add the remaining callback variables before sending a callback:

```json
{
  "name": "External Actions - Development",
  "values": [
    {
      "key": "serviceUrl",
      "value": "https://dev.your-service.com",
      "enabled": true
    },
    {
      "key": "adobeCallbackUrl",
      "value": "",
      "enabled": true
    },
    {
      "key": "apiKey",
      "value": "dev-api-key",
      "enabled": true
    },
    {
      "key": "callbackToken",
      "value": "",
      "enabled": true
    }
  ]
}
```

### Test Your First Request

1. Select Get Service Definition request.
1. Ensure your environment is selected.
1. Click Send.
1. Verify the response matches your service definition.

## Testing Workflows

### Test Service Definition

Verify your service declares capabilities correctly.

1. Select Get Service Definition
1. Click Send
1. Verify response contains:
   - `supportedEntityType`
   - `invocationPayloadDef`
   - `callbackPayloadDef`
   - `enableSplitPaths`

### Test Execution Request

Verify your service accepts and processes execution requests.

1. Select an execution request:
   - Submit Lead Entity
   - Submit Account Entity
   - Submit AccountPerson Entity
1. Customize the request body as needed.
1. Click Send.
1. Verify the response:
   - HTTP 200 OK
   - Response contains `requestId`

### Test Callback Response

Verify Adobe accepts your callback responses.

1. After your service processes a request, select a request from the Callback Responses folder.
1. Set `adobeCallbackUrl` and `callbackToken` to the exact `callbackUrl` and `token` from your execution request.
1. Configure all [required callback headers](callback-response.md#required-headers) with your Adobe credentials and request ID.
1. Click Send.
1. Verify HTTP 200 OK.

## Advanced Features

### Callback Tokens

Adobe supplies an encrypted correlation token in each execution request. Copy this value into `callbackToken` without modifying it. Do not generate a random token or log the token. Use synthetic tokens only when testing against your own mock callback endpoint.

### Response Validation Tests

To validate the response to a Submit Entity request, add these tests to that request's test script:

```javascript
// Tests Tab
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has required fields", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('status');
    pm.expect(jsonData).to.have.property('requestId');
});

pm.test("Response time is acceptable", function () {
    pm.expect(pm.response.responseTime).to.be.below(5000);
});
```

## Authentication

### API Key Authentication

Set in Headers:

```
X-API-Key: {{apiKey}}
```

### OAuth 2.0

Set in Authorization:

- Type: Bearer Token
- Token: `{{bearerToken}}`

### Basic Authentication

Set in Authorization:

- Type: Basic Auth
- Username: `{{username}}`
- Password: `{{password}}`

## Testing Scenarios

### Scenario 1: Lead Enrichment

1. Get Service Definition - Verify lead entity support.
1. Submit Lead Entity - Send lead data.
1. Send Success Callback - Lead - Return enriched data with accessor values.

### Scenario 2: Error Handling

1. Submit Lead Entity - Send invalid data and verify the synchronous error response.
1. For a request accepted before processing fails, use Send Error Callback to return error details.

### Scenario 3: Split Path Decisioning

1. Submit Lead Entity - Send lead data with `enableSplitPaths: true`.
1. Send Success Callback - Lead - Return accessor values for journey routing.

