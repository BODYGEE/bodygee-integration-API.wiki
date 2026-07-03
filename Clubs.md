# Clubs

A **club** is a location within your company. Members always belong to a club. Use the `ClubId` values returned here as the `{clubId}` path segment in the [Members](Members) and [Members Data Export](Members-Data-Export) endpoints.

> Clubs are **read-only** through this API. They are configured as part of your Bodygee subscription.

## Club object

| Field | Type | Description |
|---|---|---|
| `Id` | int | Unique numeric id of the club in the Bodygee system (read-only) |
| `ClubId` | string | Your company-specific club id — use this in URLs |
| `ClubName` | string | Informational name of the club |

## Get list of clubs

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

### Example

```bash
curl "https://integration.service.bodygee.com/club" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Success — `200 OK`

Returns a **plain JSON array** (this endpoint is *not* paged):

```json
[
  { "Id": 1092, "ClubId": "AAA", "ClubName": "Downtown Studio" },
  { "Id": 1093, "ClubId": "BBB", "ClubName": "Airport Branch" }
]
```

## Get a single club

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

### Success — `200 OK`

```json
{ "Id": 1092, "ClubId": "AAA", "ClubName": "Downtown Studio" }
```

### Errors

| Status | When |
|---|---|
| `401 Unauthorized` | Token missing / expired |
| `404 Not Found` | `ClubId` does not exist in your company |

See [Conventions & Errors](Conventions-and-Errors) for the error body shape.
