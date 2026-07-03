# Conventions & Errors

Cross-cutting behaviour that applies to every `<BASE-URL-API>` endpoint.

## JSON casing

Request and response bodies use **PascalCase** property names — `BodygeeId`, `FirstName`, `ScanDate`, `TotalItems`. They are **not** camelCase. Deserialize accordingly.

## Dates & times

- All date-times are **UTC, ISO-8601** — e.g. `2021-07-23T11:39:47Z`.
- `DateOfBirth` is a **date only**: `YYYY-MM-DD`.

## Paging

List endpoints (`GET …/member`, `GET …/member/{memberId}/data`) accept:

| Query param | Default | Rule |
|---|---|---|
| `page` | `1` | must be > 0 |
| `pagesize` | `99` | must be > 0 |

A `page` or `pagesize` ≤ 0 returns `422 IntApilPagingInvalid`.

They return a **paged envelope**:

```json
{
  "TotalItems": 128,
  "Page": 1,
  "TotalPages": 2,
  "Results": [ /* items for this page */ ]
}
```

> The `GET /club` and `GET /club/{clubId}` endpoints are **not** paged — they return a raw array / object respectively.

## Rate limits

Requests are limited **per client**:

| Window | Limit |
|---|---|
| 1 minute | 600 requests |
| 1 hour | 9,600 requests |

Exceeding a limit returns an error with a message of the form:
> *"We limit number of requests to keep our system healthy. Maximum allowed: {n} per {window}. Please try again in {s} second(s)."*

Cache your `access_token` (valid 1 hour) and page through data rather than polling tight loops.

## Error response shape

API endpoints (everything under `<BASE-URL-API>`) return errors as:

```json
{
  "Error": 60172,
  "Name": "IntApiMemberEmailAlreadyUsed",
  "Details": "Another member with the same email address already exists"
}
```

`Error` is the **numeric** code, `Name` is its string identifier, `Details` is a human-readable message. Branch on `Error` or `Name` (both are stable); treat `Details` as informational only.

> The **token endpoint** (`<BASE-URL-ID>/connect/token`) is the exception — it uses the OAuth2 shape `{ "error": "...", "error_description": "..." }`. See [Authorization](Authorization).

## HTTP status codes

| Status | Meaning |
|---|---|
| `200 OK` | Success (GET, edit) |
| `201 Created` | Member added |
| `204 No Content` | Member deleted |
| `400 Bad Request` | Authentication/client configuration problem, or unexpected server error |
| `401 Unauthorized` | Access token missing, invalid, or expired |
| `404 Not Found` | `ClubId` / `MemberId` / resource not found |
| `422 Unprocessable Entity` | Validation, duplicate, concurrency, or paging error |

## Error codes

`Error` values are stable. The table below is the complete set the Integration API can return.

| `Error` | `Name` | Status | Meaning |
|---|---|---|---|
| `1200` | `GeneralParsingError` | 400 | Request body could not be parsed / model binding failed |
| `60001` | `IntApiUnexpectedError` | 400 | Unexpected server error |
| `60011` | `IntApiAccessDenied` | 400/401 | Access denied for this client |
| `60041` | `IntApiResourceNotFound` | 404 | Requested resource not found |
| `60081` | `IntApilPagingInvalid` | 422 | `page`/`pagesize` ≤ 0 |
| `60091` | `IntApiAuthenticationError` | 400 | `client_id` missing or client store misconfigured |
| `60100` | `IntApiMemberBodygeeIdIsEmpty` | 422 | `BodygeeId` missing on edit |
| `60101` | `IntApiMemberBodygeeIdIsInvalid` | 422 | `BodygeeId` malformed |
| `60102` | `IntApiMemberBodygeeIdNotFound` | 404 | `BodygeeId` not found |
| `60103` | `IntApiMemberBodygeeIdMustBeEmpty` | 422 | `BodygeeId` sent on add |
| `60104` | `IntApiMemberBodygeeIdDoesNotMatchRecord` | 422 | `BodygeeId` stale — GET the member again |
| `60110` | `IntApiMemberClubIdIsEmpty` | 422 | `ClubId` missing from body |
| `60111` | `IntApiMemberClubIdIsInvalid` | 422 | `ClubId` malformed |
| `60112` | `IntApiMemberClubIdDoesNotMatchUrl` | 422 | `ClubId` in body ≠ URL |
| `60120` | `IntApiMemberIdIsEmpty` | 422 | `MemberId` missing |
| `60121` | `IntApiMemberIdIsInvalid` | 422 | `MemberId` breaks `[A-Za-z0-9_-]{3,100}` |
| `60122` | `IntApiMemberIdDoesNotMatchUrl` | 422 | `MemberId` in body ≠ URL (edit) |
| `60123` | `IntApiMemberIdNotFound` | 404 | `MemberId` not found |
| `60124` | `IntApiMemberIdTooShort` | 422 | `MemberId` outside the 3–100 char range — returned for **both** too-short and too-long values |
| `60125` | `IntApiMemberIdTooLong` | — | *Reserved. Not currently emitted — length violations return `60124` above.* |
| `60126` | `IntApiMemberIdAlreadyExists` | 422 | `MemberId` already exists in company (or duplicate found) |
| `60130` | `IntApiMemberFirstNameIsEmpty` | 422 | `FirstName` missing |
| `60131` | `IntApiMemberFirstNameIsInvalid` | 422 | `FirstName` invalid |
| `60132` | `IntApiMemberFirstNameTooLong` | 422 | `FirstName` > 100 chars |
| `60140` | `IntApiMemberLastNameIsEmpty` | 422 | `LastName` missing |
| `60141` | `IntApiMemberLastNameIsInvalid` | 422 | `LastName` invalid |
| `60142` | `IntApiMemberLastNameTooLong` | 422 | `LastName` > 100 chars |
| `60150` | `IntApiMemberGenderIsEmpty` | 422 | `Gender` empty |
| `60151` | `IntApiMemberGenderIsInvalid` | 422 | `Gender` not `male`/`female`/`other` |
| `60160` | `IntApiMemberDateOfBirthIsEmpty` | 422 | `DateOfBirth` empty |
| `60161` | `IntApiMemberDateOfBirthIsInvalid` | 422 | `DateOfBirth` not `YYYY-MM-DD` |
| `60162` | `IntApiMemberDateOfBirthNotInRange` | 422 | Age outside 2–120 years |
| `60170` | `IntApiMemberEmailIsEmpty` | 422 | `Email` empty |
| `60171` | `IntApiMemberEmailIsInvalid` | 422 | `Email` format invalid |
| `60172` | `IntApiMemberEmailAlreadyUsed` | 422 | `Email` already used by another member |
| `60173` | `IntApiMemberEmailNotEditable` | 422 | `Email` cannot be edited |
| `60180` | `IntApiMemberSizeIsEmpty` | 422 | `Size` empty |
| `60181` | `IntApiMemberSizeIsInvalid` | 422 | `Size` invalid |
| `60182` | `IntApiMemberSizeNotInRange` | 422 | `Size` outside 50–250 cm |
| `60501` | `IntApiMemberHasNoLogin` | 422 | Token requested for a member without an email/login |
| `60502` | `IntApiMemberLoginLocked` | 422 | Member login is locked — contact support |
