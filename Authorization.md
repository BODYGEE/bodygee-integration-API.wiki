# Authorization

The API is protected using **JWT Bearer authentication** with the OAuth2 **client-credentials** flow. Request an `access_token` first, then send it as a Bearer token on every API call.

## Request an access token

| | |
|---|---|
| **URL** | `<BASE-URL-ID>/connect/token` |
| **Method** | `POST` |
| **Content-Type** | `application/x-www-form-urlencoded` |

### Body parameters

| Parameter | Value |
|---|---|
| `grant_type` | `client_credentials` |
| `scope` | `bodygee-integrations` |
| `client_id` | `<CLIENT-ID>` |
| `client_secret` | `<CLIENT-SECRET>` |

### Example

```bash
curl -X POST "https://identity.service.bodygee.com/connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "scope=bodygee-integrations" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

### Success — `200 OK`

```json
{
  "access_token": "eyJhbGciOi...",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

The token is valid for **`expires_in` seconds (3600 = 1 hour)**. Cache and reuse it until it is close to expiry rather than requesting a new token per call — token requests count against your [rate limit](Conventions-and-Errors).

### Error — `400 Bad Request`

```json
{
  "error": "invalid_grant",
  "error_description": "Invalid password"
}
```

> The token endpoint returns the standard OAuth2 error shape (`error` / `error_description`), which is **different** from the error shape returned by the API endpoints (see [Conventions & Errors](Conventions-and-Errors)). If you get a `400`, verify every body parameter matches the table above exactly.

## Using the token

Send it on every request to `<BASE-URL-API>`:

```
Authorization: Bearer <ACCESS-TOKEN>
```

A missing, malformed, or expired token returns `401 Unauthorized`. Request a new token and retry.
