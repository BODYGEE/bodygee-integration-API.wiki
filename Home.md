# Bodygee Integration API

The Bodygee Integration API lets your systems synchronise members, read body-measurement data, and open the Bodygee apps for a member on their behalf.

> Using this API requires working knowledge of REST and OAuth2 client-credentials. A valid `CLIENT-ID` / `CLIENT-SECRET` pair is issued with your subscription. Contact us at https://bodygee.com to request one.

## General Definitions

| Placeholder | Description | Value |
|---|---|---|
| `BASE-URL-ID` | Base URL used to create your `access_token` | `https://identity.service.bodygee.com` |
| `BASE-URL-API` | Base URL of all API endpoints | `https://integration.service.bodygee.com` |
| `CLIENT-ID` | Your company-specific client id | *(issued to you)* |
| `CLIENT-SECRET` | Your company-specific secret key | *(issued to you)* |

## Contents

1. [Authorization](Authorization) — obtain an `access_token`
2. [Clubs](Clubs) — list the clubs (locations) in your company
3. [Members](Members) — list, add, get, edit, delete members
4. [Members Data Export](Members-Data-Export) — read a member's scan measurements
5. [Members Tokens and logins](Members-Tokens-and-logins) — Coach App link, Client App token, 3D Viewer token
6. [Conventions & Errors](Conventions-and-Errors) — JSON casing, paging, rate limits, error codes

## Conventions at a glance

- **Authentication:** every endpoint (except the health-check root `GET /`) requires the header `Authorization: Bearer <ACCESS-TOKEN>`. See [Authorization](Authorization).
- **JSON casing:** request and response bodies use **PascalCase** property names (`BodygeeId`, `FirstName`, `ScanDate`). This is not camelCase.
- **Dates:** all date-times are UTC, ISO-8601 (e.g. `2021-07-23T11:39:47Z`). `DateOfBirth` is a date only, `YYYY-MM-DD`.
- **Paging:** list endpoints return a paged envelope and accept `page` / `pagesize` query parameters. Defaults: `page=1`, `pagesize=99`.
- **Rate limits:** 600 requests/minute and 9,600 requests/hour per client. See [Conventions & Errors](Conventions-and-Errors).

See [Conventions & Errors](Conventions-and-Errors) for the full detail on all of the above.
