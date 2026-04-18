# TitaniumLien REST API Reference

**Version:** 2.3.1
**Base URL:** `https://api.titaniumlien.io/v2`
**Last updated:** 2026-03-29 (still need to document the new `/batch` endpoints — see TITA-1142)

---

> **Note from Reza:** OAuth scope table below was rewritten after the Lockheed integration blew up in staging. If something still looks wrong ping me, I haven't slept.

---

## Authentication

All requests require a Bearer token obtained via OAuth2 client credentials flow. Tokens expire after 3600 seconds. Do not cache longer than that — Nadia found out the hard way during the Raytheon demo.

```
POST https://auth.titaniumlien.io/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
&scope=liens:read liens:write webhooks:manage
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "liens:read liens:write"
}
```

---

## OAuth2 Scopes

| Scope | Description |
|-------|-------------|
| `liens:read` | Read lien records, deadlines, and status |
| `liens:write` | Create and update lien records |
| `liens:file` | Submit lien to county recorder (irreversible — see below) |
| `liens:release` | Release or waive a filed lien |
| `contractors:read` | Read subcontractor and GC records |
| `contractors:write` | Create/update contractor profiles |
| `projects:read` | Access project and job site data |
| `projects:write` | Manage project records |
| `deadlines:read` | Read computed lien deadline windows |
| `documents:read` | Download lien documents and PDFs |
| `documents:write` | Upload supporting docs (invoices, NOCs, etc.) |
| `webhooks:manage` | Register and manage webhook endpoints |
| `admin` | Full access — internal use only, not issued to third parties |

<!-- TODO: есть ли у нас scope для audit log? проверить с Javier -->

---

## Lien Lifecycle Endpoints

### Create a Preliminary Notice

`POST /notices/preliminary`

Must be called within 20 days of first furnishing labor/materials. TitaniumLien will compute the exact deadline based on `first_furnish_date` and state jurisdiction — do not try to compute this yourself, there are edge cases in Texas and Nevada that will ruin your month.

**Required scope:** `liens:write`

**Request body:**
```json
{
  "project_id": "proj_8Bx92mKqL",
  "subcontractor_id": "sub_4Rm7nPwQz",
  "first_furnish_date": "2026-01-14",
  "contract_amount": 285000.00,
  "description_of_work": "Titanium structural fasteners and installation, Bldg C",
  "gc_contact": {
    "name": "Haruto Shimizu",
    "email": "hshimizu@primecontractor.example.com"
  },
  "owner_contact": {
    "name": "Northrop Site LLC",
    "address": "1234 Defense Pkwy, Palmdale, CA 93550"
  }
}
```

**Response `201`:**
```json
{
  "notice_id": "not_XkP3mL9qR",
  "status": "pending_review",
  "deadline": "2026-02-03",
  "days_remaining": 12,
  "jurisdiction": "CA",
  "created_at": "2026-01-22T03:14:09Z"
}
```

**Response `422`:**
```json
{
  "error": "deadline_passed",
  "message": "First furnish date places filing deadline in the past for CA jurisdiction.",
  "deadline_was": "2026-01-13"
}
```

---

### List Liens

`GET /liens`

**Required scope:** `liens:read`

**Query parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `project_id` | string | Filter by project |
| `status` | string | `draft`, `filed`, `released`, `expired`, `disputed` |
| `jurisdiction` | string | Two-letter state code |
| `deadline_before` | date | ISO 8601 |
| `deadline_after` | date | ISO 8601 |
| `page` | int | Default 1 |
| `per_page` | int | Default 50, max 200 |

**Response `200`:**
```json
{
  "data": [
    {
      "lien_id": "lien_7Vn2pQkBm",
      "project_id": "proj_8Bx92mKqL",
      "amount": 285000.00,
      "status": "filed",
      "jurisdiction": "CA",
      "filed_at": "2026-02-01T18:44:00Z",
      "deadline": "2026-08-01",
      "recording_number": "2026-0041832"
    }
  ],
  "meta": {
    "total": 1,
    "page": 1,
    "per_page": 50
  }
}
```

---

### Get Lien

`GET /liens/{lien_id}`

**Required scope:** `liens:read`

Nothing surprising here. Returns the full lien object including document references.

---

### Create Lien (Draft)

`POST /liens`

**Required scope:** `liens:write`

Creates a lien in `draft` status. Does NOT file it. Use `/liens/{lien_id}/file` to actually record the lien — that action triggers county submission and **cannot be undone**. Bernardo asked me to put this in bold three times after the QA incident in February.

**Request body:**
```json
{
  "project_id": "proj_8Bx92mKqL",
  "notice_id": "not_XkP3mL9qR",
  "claimant_id": "sub_4Rm7nPwQz",
  "amount": 285000.00,
  "through_date": "2026-01-31",
  "description": "Unpaid balance for titanium fasteners and structural install per PO #TF-8812"
}
```

**Response `201`:** Full lien object with `status: "draft"`.

---

### File a Lien

`POST /liens/{lien_id}/file`

**Required scope:** `liens:file`

**⚠️ IRREVERSIBLE.** Submits the lien to the county recorder's e-filing system. Once submitted, it is a public record. You will need to file a release (`liens:release`) if you want to undo this.

TitaniumLien validates against the deadline window before submitting. If you're outside the window you'll get a `422` — we won't let you file a bad lien, but we also won't save you from a **good** lien you didn't mean to file.

**Request body:** none required (uses lien data already on record)

**Response `200`:**
```json
{
  "lien_id": "lien_7Vn2pQkBm",
  "status": "filed",
  "filed_at": "2026-02-01T18:44:00Z",
  "recording_number": "2026-0041832",
  "county": "Los Angeles",
  "jurisdiction": "CA"
}
```

**Response `409`:**
```json
{
  "error": "already_filed",
  "message": "This lien has already been recorded.",
  "recording_number": "2026-0041832"
}
```

---

### Release a Lien

`POST /liens/{lien_id}/release`

**Required scope:** `liens:release`

**Request body:**
```json
{
  "release_type": "full",
  "reason": "Payment received in full",
  "released_by": "Fatima Al-Rashidi",
  "release_date": "2026-03-10"
}
```

`release_type` options: `full`, `partial`, `conditional`

For `partial` and `conditional` releases, include `release_amount` field. See schema in Appendix A. <!-- Appendix A is not written yet, TITA-1198 -->

---

### Get Deadline Window

`GET /deadlines/{project_id}`

**Required scope:** `deadlines:read`

Returns computed deadline windows for all active lien rights on a project. Accounts for jurisdiction, notice service dates, notice type (personal vs. certified mail — there's a 2-day difference in CA that nobody ever remembers).

**Response `200`:**
```json
{
  "project_id": "proj_8Bx92mKqL",
  "jurisdiction": "CA",
  "deadlines": [
    {
      "type": "preliminary_notice",
      "first_furnish_date": "2026-01-14",
      "deadline": "2026-02-03",
      "status": "met",
      "notice_id": "not_XkP3mL9qR"
    },
    {
      "type": "mechanics_lien",
      "completion_date": "2026-03-01",
      "deadline": "2026-08-01",
      "days_remaining": 105,
      "status": "open"
    }
  ]
}
```

---

## Webhook Events

Register a webhook via `POST /webhooks`. You'll receive `POST` requests to your URL with the following structure:

```json
{
  "event_id": "evt_3Kp8nQvWm",
  "event_type": "lien.filed",
  "api_version": "2.3.1",
  "created_at": "2026-02-01T18:44:03Z",
  "data": { ... }
}
```

Verify authenticity using the `X-TitaniumLien-Signature` header — HMAC-SHA256 of the raw request body using your webhook secret. **Do not skip verification.** Viktor skipped verification and we spent three hours debugging phantom state transitions in the Textron integration. Never again.

### Supported Event Types

| Event | Trigger |
|-------|---------|
| `notice.created` | Preliminary notice created |
| `notice.served` | Notice confirmed delivered |
| `lien.drafted` | Lien created in draft |
| `lien.filed` | Lien recorded with county |
| `lien.released` | Lien released or waived |
| `lien.disputed` | Dispute flag raised |
| `deadline.approaching` | 14-day warning (configurable) |
| `deadline.missed` | Filing window has closed — informational only, we can't help you now |
| `document.ready` | PDF generated and available for download |
| `payment.received` | Payment logged (if using TL payment tracking) |

### Webhook Payload: `lien.filed`

```json
{
  "event_type": "lien.filed",
  "data": {
    "lien_id": "lien_7Vn2pQkBm",
    "project_id": "proj_8Bx92mKqL",
    "amount": 285000.00,
    "jurisdiction": "CA",
    "recording_number": "2026-0041832",
    "filed_at": "2026-02-01T18:44:00Z",
    "claimant": {
      "id": "sub_4Rm7nPwQz",
      "name": "Pacific Aero Fasteners Inc."
    }
  }
}
```

### Webhook Payload: `deadline.approaching`

```json
{
  "event_type": "deadline.approaching",
  "data": {
    "project_id": "proj_8Bx92mKqL",
    "deadline_type": "mechanics_lien",
    "deadline": "2026-08-01",
    "days_remaining": 14,
    "jurisdiction": "CA",
    "lien_id": null,
    "notice_id": "not_XkP3mL9qR"
  }
}
```

---

## ERP Integration Notes

### SAP / Oracle Field Mapping

The most common integration pattern is polling `GET /liens?project_id=X` on job close. If you're doing real-time, use webhooks — do not poll more than once per minute or you'll hit rate limits (429) and Bernardo will email you.

Known ERP field mismatches we've hit in the field:

- SAP `Purchasing Document` ≠ our `po_number` — SAP sometimes pads with leading zeros. Strip them before sending.
- Oracle Projects calls it "project number" but sends a GUID. Map to our `erp_project_ref` field, not `project_id`.
- Deltek Costpoint users: your `charge_code` maps to our `cost_code`. Yes, it's annoying. Nadia has a Postman collection for this, ask her.

<!-- 별도로 Workday 연동 섹션 써야 함 — 요청은 계속 들어오는데 아직 테스트 못 함 -->

---

## Rate Limits

| Tier | Requests/min | Burst |
|------|-------------|-------|
| Standard | 60 | 100 |
| Pro | 300 | 500 |
| Enterprise | custom | custom |

Rate limit headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

---

## Error Codes

| Code | Meaning |
|------|---------|
| `deadline_passed` | Filing window has closed for jurisdiction |
| `already_filed` | Lien already recorded |
| `invalid_jurisdiction` | State not supported yet (see TITA-1077 for NV rollout) |
| `notice_required` | Preliminary notice not on file — required before lien in this state |
| `amount_exceeds_contract` | Lien amount > original contract value |
| `document_missing` | Required attachment not uploaded |
| `duplicate_notice` | Preliminary notice already exists for this project/sub combo |

---

*Questions: api-support@titaniumlien.io or drop something in #integrations on Slack. Do not DM me directly unless it's on fire.*