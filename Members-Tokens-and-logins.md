# Members Tokens and Logins

Generate member-specific links that open a Bodygee app already pointed at (and, where applicable, signed in as) that member.

All three endpoints share the same response fields:

| Field | Description |
|---|---|
| `BodygeeId` | Bodygee id of the member |
| `ClubId` | Your club id |
| `MemberId` | Your member id |
| `Link` | The URL to open |
| `LinkAlternative` | Deep-link variant (Client App only) |
| `Expires` | UTC ISO-8601 expiry of the link/token |

---

## Get Coach App link

Returns a deep link into the Bodygee **Coach App** result page for the member. Intended for a coach who is already using the Coach App.

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member/{memberId}/token/coach-app` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

### Success — `200 OK`

```json
{
  "BodygeeId": "A1B2C3",
  "ClubId": "AAA",
  "MemberId": "M039378",
  "Link": "https://app.bodygee.com/client/135989/dashboard",
  "Expires": "2026-08-02T08:45:00Z"
}
```

> Notes:
> - The `Link` contains the member's **internal Bodygee id** in the path (`/client/{id}/dashboard`), not your `MemberId`. There is **no `/en/`** locale segment.
> - This link carries **no auth token** — it opens the Coach App, which requires the coach to be signed in. `Expires` is set to ~30 days from issue but is informational only, since the link itself is not tokenised.
> - `LinkAlternative` is not returned for this endpoint.

---

## Get Client App token

Returns a tokenised link that **auto-signs the member into the Bodygee Client App**.

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member/{memberId}/token/client-app` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

**Precondition:** the member must have a login, i.e. an `Email` must have been set on the member. Otherwise the call fails (see errors).

### Success — `200 OK`

```json
{
  "BodygeeId": "A1B2C3",
  "ClubId": "AAA",
  "MemberId": "M039378",
  "Link": "https://client.bodygee.com/app?token=XYZ",
  "LinkAlternative": "bodygee://app/client.bodygee.com?token=XYZ",
  "Expires": "2026-07-03T08:45:00Z"
}
```

### Usage

Open `Link` from your app. On mobile, `LinkAlternative` (`bodygee://…`) opens the installed Client App directly. If the app is not installed, fall back to:

- iOS: `https://apps.apple.com/ch/app/bodygee/id1167474567`
- Android: `https://play.google.com/store/apps/details?id=com.bodygee.clientapp`
- Web fallback: `https://client.bodygee.com/`

---

## Get 3D Viewer token

Returns a tokenised link that **auto-authenticates the member in the Bodygee 3D Viewer**.

| | |
|---|---|
| **URL** | `<BASE-URL-API>/club/{clubId}/member/{memberId}/token/3dviewer` |
| **Method** | `GET` |
| **Header** | `Authorization: Bearer <ACCESS-TOKEN>` |

**Precondition:** the member must have a login (`Email` set), same as the Client App token.

### Success — `200 OK`

```json
{
  "BodygeeId": "A1B2C3",
  "ClubId": "AAA",
  "MemberId": "M039378",
  "Link": "https://view.bodygee.com/viewer?token=XYZ",
  "Expires": "2026-07-03T08:45:00Z"
}
```

`LinkAlternative` is not returned for this endpoint.

---

## Errors (Client App & 3D Viewer)

| Status / code | When |
|---|---|
| `401 Unauthorized` | Token missing / expired |
| `404 Not Found` | `ClubId` or `MemberId` not found |
| `422 IntApiMemberHasNoLogin` | Member has no login — add an `Email` to the member first |
| `422 IntApiMemberLoginLocked` | Member's login is locked — contact Bodygee support |

The `Expires` value reflects the underlying auto-login token's validity. Request a fresh link when it expires rather than storing it long-term.
