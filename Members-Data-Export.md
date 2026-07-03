# Members Data Export

Read a member's body-scan history: one record per published 3D avatar, with circumference measurements and derived body-composition values.

## Get member data

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member/{memberId}/data?page={n}&pagesize={m}` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

Paged (defaults `page=1`, `pagesize=99`). Records are ordered by scan date (oldest first).

## Response shape

Each record has this structure — note that circumferences and composition are **nested objects**, both of which may be `null` if the scan has no usable data:

| Field | Type | Description |
|---|---|---|
| `MemberId` | string | Your member id |
| `AvatarId` | string | Unique id of the 3D avatar — a **10-digit zero-padded number** (e.g. `"0000123456"`) |
| `ScanDate` | string | Date/time of the scan, UTC ISO-8601 (`2021-07-23T11:39:47Z`) |
| `Modified` | string \| null | Date/time the avatar was last changed; `null` if never modified |
| `Circumference` | object \| null | Circumference measurements — see below |
| `BodyComposition` | object \| null | Derived composition values — see below |

### `Circumference` (all values in **cm**, rounded to 0.5 cm, each nullable)

`Chest`, `Waist`, `Belly`, `Hip`, `UpperArmLeft`, `UpperArmRight`, `ThighLeft`, `ThighRight`, `CalfLeft`, `CalfRight`

### `BodyComposition` (each value nullable)

| Field | Unit | Notes |
|---|---|---|
| `Weight` | kg | Only present if a weight ≥ 0.5 kg was recorded for the scan |
| `Bodyfat` | % | |
| `BodyfatKg` | kg | Requires both weight and body-fat % |
| `LeanMass` | % | |
| `LeanMassKg` | kg | Requires weight |
| `BMI` | kg/m² | Requires weight and `Size` |
| `RMR` | kcal | Integer. Requires weight, `Size`, `DateOfBirth`, `Gender` |
| `WHR` | ratio | Waist-to-hip ratio |

> **Why values may be `null`.** Body-composition values are **computed on the fly** from the scan's circumferences plus the member's `Weight`, `Size`, `DateOfBirth` and `Gender`. If any required input is missing (e.g. no weight was entered, or the member has no date of birth), the dependent fields are omitted/`null`. A `null` `Circumference` object means the scan produced no usable measurement blob.

## Example

```bash
curl "https://integration.service.bodygee.com/club/AAA/member/M039378/data?page=1&pagesize=99" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Success — `200 OK`

```json
{
  "TotalItems": 1,
  "Page": 1,
  "TotalPages": 1,
  "Results": [
    {
      "MemberId": "M039378",
      "AvatarId": "0000123456",
      "ScanDate": "2021-07-23T11:39:47Z",
      "Modified": "2021-07-24T08:15:00Z",
      "Circumference": {
        "Chest": 98.5,
        "Waist": 82.0,
        "Belly": 88.5,
        "Hip": 101.0,
        "UpperArmLeft": 31.5,
        "UpperArmRight": 31.5,
        "ThighLeft": 58.0,
        "ThighRight": 58.5,
        "CalfLeft": 38.0,
        "CalfRight": 38.0
      },
      "BodyComposition": {
        "Weight": 74.3,
        "Bodyfat": 22.4,
        "BodyfatKg": 16.6,
        "LeanMass": 77.6,
        "LeanMassKg": 57.7,
        "BMI": 25.1,
        "RMR": 1580,
        "WHR": 0.81
      }
    }
  ]
}
```

### Errors

| Status | When |
|---|---|
| `401 Unauthorized` | Token missing / expired |
| `404 Not Found` | `ClubId` or `MemberId` not found |
| `422 Unprocessable Entity` | Invalid paging (`page`/`pagesize` ≤ 0) |

See [Conventions & Errors](Conventions-and-Errors) for the error body shape and codes.
