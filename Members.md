# Members

Synchronise your members with the Bodygee system: list, add, get, edit and delete. All member endpoints live under a club.

Base path: `<BASE-URL-API>/club/{clubId}/member`

## Member object

| Field | Type | Add | Edit | Notes |
|---|---|---|---|---|
| `BodygeeId` | string | — (must be empty/null) | **required** | Unique id of the member in the Bodygee system. Read-only; assigned by Bodygee. Used for concurrency on edit (see below). |
| `ClubId` | string | **required** | **required** | Your club id. Must equal the `{clubId}` in the URL. |
| `MemberId` | string | **required** | **required** | Your member id. On edit, must equal the `{memberId}` in the URL. |
| `FirstName` | string | **required** | editable | Max 100 characters. |
| `LastName` | string | **required** | editable | Max 100 characters. |
| `Gender` | enum | optional | editable | One of `male`, `female`, `other`. |
| `DateOfBirth` | string | optional | editable | Format `YYYY-MM-DD`. Age must be **2–120 years**. |
| `Email` | string | optional | editable | Must be a valid, **unique** email across your whole company. Required for Client App / 3D Viewer logins ([tokens](Members-Tokens-and-logins)). |
| `Size` | int | optional | editable | Height in cm, range **50–250**. Normally set automatically by the 3D scan. |
| `SendMailOn1stScan` | bool | optional (add only) | — | If `true` **and** an `Email` is provided, Bodygee emails the member when their first scan is published. Defaults to `false`. |

### Validation rules

| Field | Rule |
|---|---|
| `MemberId` | 3–100 chars, characters `A–Z a–z 0–9 _ -` only; unique within your company |
| `FirstName` / `LastName` | required, max 100 chars |
| `DateOfBirth` | `YYYY-MM-DD`; resulting age 2–120 years |
| `Email` | valid format; unique within your company (case-insensitive) |
| `Size` | 50–250 (cm) |
| `Gender` | `male` \| `female` \| `other` |

Validation failures return `422 Unprocessable Entity` — see the [error-code table](Conventions-and-Errors).

---

## Get list of members

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member?page={n}&pagesize={m}` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

Paged (defaults `page=1`, `pagesize=99`). Returns the standard [paged envelope](Conventions-and-Errors):

### Success — `200 OK`

```json
{
  "TotalItems": 2,
  "Page": 1,
  "TotalPages": 1,
  "Results": [
    {
      "BodygeeId": "A1B2C3",
      "ClubId": "AAA",
      "MemberId": "M039378",
      "FirstName": "Jane",
      "LastName": "Doe",
      "Gender": "female",
      "DateOfBirth": "1990-05-12",
      "Email": "jane.doe@example.com",
      "Size": 172
    }
  ]
}
```

> Optional fields that are unset are omitted or `null`. `Gender` always returns one of the three enum values.

---

## Add a new member

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member` |
| **Method** | `POST` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |
| **Body** | Member object (see above) |

`BodygeeId` **must be empty or omitted** — Bodygee assigns it. `ClubId` in the body must match the URL.

### Example

```bash
curl -X POST "https://integration.service.bodygee.com/club/AAA/member" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "ClubId": "AAA",
    "MemberId": "M039378",
    "FirstName": "Jane",
    "LastName": "Doe",
    "Gender": "female",
    "DateOfBirth": "1990-05-12",
    "Email": "jane.doe@example.com",
    "Size": 172,
    "SendMailOn1stScan": true
  }'
```

### Success — `201 Created`

Returns the created member (now including the assigned `BodygeeId`):

```json
{
  "BodygeeId": "A1B2C3",
  "ClubId": "AAA",
  "MemberId": "M039378",
  "FirstName": "Jane",
  "LastName": "Doe",
  "Gender": "female",
  "DateOfBirth": "1990-05-12",
  "Email": "jane.doe@example.com",
  "Size": 172
}
```

### Common errors — `422`

| Error | Meaning |
|---|---|
| `IntApiMemberBodygeeIdMustBeEmpty` | You sent a `BodygeeId` on add |
| `IntApiMemberIdAlreadyExists` | `MemberId` already used in your company |
| `IntApiMemberEmailAlreadyUsed` | `Email` already used by another member |
| `IntApiMemberIdIsInvalid` / `…TooShort` | `MemberId` breaks the format/length rule |
| `IntApiMemberSizeNotInRange` / `…DateOfBirthNotInRange` / `…GenderIsInvalid` / `…EmailIsInvalid` | Field-level validation failed |

---

## Get a single member

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member/{memberId}` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

### Success — `200 OK`

Returns a single member object (same shape as the list `Results` items).

---

## Edit a member

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member/{memberId}` |
| **Method** | `POST` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |
| **Body** | Member object |

> **Concurrency requirement — read this.** Edit uses optimistic concurrency. You must first **GET the member**, then send the object back **including the exact `BodygeeId` you received**. If the `BodygeeId` in your body does not match the current record, the request is rejected with `422 IntApiMemberBodygeeIdDoesNotMatchRecord` and you must GET again. `ClubId` and `MemberId` in the body must also match the URL.

Only the fields you send are considered; changed values are written and audited. Changing `Email` also updates the member's login username (fails with `IntApiMemberLoginLocked` if the account is locked).

### Example

```bash
curl -X POST "https://integration.service.bodygee.com/club/AAA/member/M039378" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "BodygeeId": "A1B2C3",
    "ClubId": "AAA",
    "MemberId": "M039378",
    "FirstName": "Jane",
    "LastName": "Smith",
    "Size": 173
  }'
```

### Success — `200 OK`

Returns the updated member object.

---

## Delete a member

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member/{memberId}` |
| **Method** | `DELETE` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

### Success — `204 No Content`

> Deletion is a **soft delete** — the member is marked deleted and no longer appears in listings, but the record (and its previously-used email address) is retained internally. To reuse the same email on a new member, contact Bodygee support.

### Errors (all member endpoints)

| Status | When |
|---|---|
| `401 Unauthorized` | Token missing / expired |
| `404 Not Found` | `ClubId` or `MemberId` not found |
| `422 Unprocessable Entity` | Validation / concurrency / duplicate errors (see tables above and [error codes](Conventions-and-Errors)) |
