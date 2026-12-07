---
sidebar_position: 18
---

# Weight Discrepancies API

When a carrier's billed weight for a shipment differs from the weight you declared at the time of booking, Velocity raises it as a **weight discrepancy**. These APIs let you list, review, and act on those discrepancies programmatically — without logging into the dashboard.

**Base URL:** `https://shazam.velocity.in`

:::note[Authentication]
All endpoints require a valid API key in the `Authorization` header. See [Authentication](/api-docs/authentication) for how to generate one.
:::

---

## Status Lifecycle

A discrepancy moves through the following states:

```
raised
  ├── approve    →  approved
  └── challenge  →  challenged   (once only)
                      ├── [carrier approves]  →  challenge_approved
                      └── [carrier rejects]   →  rejected
                                └── escalate  →  escalated   (once only)
                                      ├── [Velocity approves]  →  escalation_approved
                                      └── [Velocity rejects]   →  escalation_rejected
```

The API surface maps internal states to simpler **UI statuses**:

| UI Status | Covers |
|-----------|--------|
| `raised` | raised |
| `approved` | approved, auto_approved |
| `courier_approved` | challenge_approved, escalation_approved |
| `rejected` | rejected, escalation_rejected, rejected_closed |
| `pending` | challenged, escalated |
| `auto_challenged` | auto_challenged |

:::caution[One challenge and one escalation per discrepancy]
You can only challenge a discrepancy once, and escalate it once. Attempting a second challenge or escalation returns `422 Unprocessable Entity`.
:::

---

## List Weight Discrepancies

Returns a paginated list of weight discrepancies for your account, sorted by most recently raised by default.

**Method:** `GET`
**Endpoint:** `/custom/api/v1/weight-discrepancies`

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status[]` | array | No | Filter by UI status. Accepted values: `raised`, `approved`, `courier_approved`, `rejected`, `pending`, `auto_challenged` |
| `search` | string | No | Search by shipment tracking number or order display ID |
| `weight_difference_min` | number | No | Minimum weight difference in grams |
| `weight_difference_max` | number | No | Maximum weight difference in grams |
| `start_time` | datetime | No | Show discrepancies raised after this time (ISO 8601) |
| `end_time` | datetime | No | Show discrepancies raised before this time (ISO 8601) |
| `excess_weight` | boolean | No | Filter for excess weight discrepancies only |
| `ageing_filter` | string | No | Filter by how long the discrepancy has been open |
| `sku` | string | No | Filter by product SKU |
| `sku_count` | integer | No | Filter by number of SKUs in the shipment |
| `disputed_with_3pl` | boolean | No | Filter by whether the discrepancy has been disputed with the carrier |
| `warehouse_id[]` | array | No | Filter by warehouse IDs |
| `sort_order` | string | No | Sort direction — `asc` or `desc` (default: `desc`) |
| `page` | integer | No | Page number (default: 1) |
| `per_page` | integer | No | Results per page |

### Sample Request

```bash
curl --location 'https://shazam.velocity.in/custom/api/v1/weight-discrepancies?status[]=raised&sort_order=desc' \
  --header 'Authorization: YOUR_API_KEY'
```

### Success Response

```json
{
  "weight_discrepancies": {
    "data": [
      {
        "id": 1234,
        "status": "raised",
        "courier_weight": 1500,
        "courier_dimensions": "20x15x10",
        "applied_weight": 800,
        "applied_dimensions": "20x15x10",
        "final_weight": null,
        "weight_difference": 700,
        "additional_charges": 48.00,
        "applied_weight_slab": "500-1000g",
        "courier_weight_slab": "1500-2000g",
        "charged_weight_slab": "1500-2000g",
        "excess_weight_slab": "500-1000g",
        "charges_updated": false,
        "challenge_details": null,
        "escalation_details": {},
        "created_at": "2026-11-28T10:30:00.000Z",
        "updated_at": "2026-11-28T10:30:00.000Z",
        "resolved_at": null,
        "shipment": {
          "id": 56789,
          "tracking_number": "DTDC123456789",
          "order_display_id": "ORD-20261128-001",
          "items": [
            {
              "id": 101,
              "order_item_id": 202,
              "quantity": 1,
              "price": "499.0",
              "name": "Blue Tee - Medium",
              "sku": "TEE-BL-M",
              "weight": 0.3
            }
          ]
        },
        "carrier": {
          "id": 3,
          "name": "DTDC",
          "code": "dtdc"
        },
        "dispute_images_count": 0
      }
    ],
    "meta": {
      "total_count": 42,
      "page": 1,
      "per_page": 25
    }
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Unique discrepancy ID |
| `status` | string | Current status (see Status Lifecycle above) |
| `courier_weight` | integer | Weight claimed by the carrier, in grams |
| `applied_weight` | integer | Weight you declared at booking, in grams |
| `weight_difference` | integer | Difference between courier and applied weight, in grams |
| `additional_charges` | float | Extra charges billed for the weight difference (₹) |
| `applied_weight_slab` / `courier_weight_slab` | string | Human-readable weight slab labels |
| `charges_updated` | boolean | Whether charges were recalculated after the discrepancy was resolved |
| `challenge_details` | object \| null | Present after a challenge is raised; includes `reason` |
| `created_at` | datetime | When the discrepancy was raised |
| `resolved_at` | datetime \| null | When the discrepancy was resolved |
| `shipment` | object | Shipment details — tracking number, order ID, and line items |
| `carrier` | object | Carrier ID, name, and code |
| `dispute_images_count` | integer | Number of images attached to this discrepancy |

---

## Get Discrepancy Details

Returns full details for a single discrepancy, including the complete activity history and any attached images.

**Method:** `GET`
**Endpoint:** `/custom/api/v1/weight-discrepancies/:id`

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | The discrepancy ID |

### Sample Request

```bash
curl --location 'https://shazam.velocity.in/custom/api/v1/weight-discrepancies/1234' \
  --header 'Authorization: YOUR_API_KEY'
```

### Success Response

Same fields as a list item, plus:

```json
{
  "activities": [
    {
      "id": 10,
      "comment": "Weight discrepancy raised by carrier",
      "action": "raise",
      "metadata": {},
      "user_name": "Shipfast",
      "images": [],
      "created_at": "2026-11-28T10:30:00.000Z",
      "title": "raised"
    },
    {
      "id": 11,
      "comment": "Package weighed 800g on our scale",
      "action": "challenge",
      "metadata": {},
      "user_name": "Your Name",
      "images": [
        { "id": 7, "url": "https://cdn.example.com/weighing-scale.jpg" }
      ],
      "created_at": "2026-11-29T09:15:00.000Z",
      "title": "challenged"
    }
  ],
  "dispute_images": [
    { "id": 7, "url": "https://cdn.example.com/weighing-scale.jpg" }
  ],
  "reference_shipment": {
    "id": 99000,
    "tracking_number": "DTDC_REF_AWB",
    "sorter_images": [
      { "id": 55, "url": "https://cdn.example.com/sorter-scan.jpg", "created_at": "2026-11-27T14:00:00.000Z" }
    ]
  }
}
```

| Field | Description |
|-------|-------------|
| `activities` | Chronological list of state changes and comments on this discrepancy |
| `dispute_images` | Images attached when the discrepancy was challenged or escalated |
| `reference_shipment` | Sorter scan images from the carrier's warehouse (when available) |

---

## Summary

Returns counts of discrepancies grouped by UI status, plus the total additional charges outstanding for all `raised` discrepancies. Accepts the same filter parameters as the list endpoint (except `status[]`).

**Method:** `GET`
**Endpoint:** `/custom/api/v1/weight-discrepancies/summary`

### Sample Request

```bash
curl --location 'https://shazam.velocity.in/custom/api/v1/weight-discrepancies/summary?start_time=2026-11-01T00:00:00Z&end_time=2026-11-30T23:59:59Z' \
  --header 'Authorization: YOUR_API_KEY'
```

### Success Response

```json
{
  "data": {
    "raised": 12,
    "approved": 8,
    "courier_approved": 3,
    "rejected": 5,
    "pending": 2,
    "auto_challenged": 1,
    "additional_charges_for_raised": 1240.50
  }
}
```

| Field | Description |
|-------|-------------|
| `raised` | Discrepancies awaiting your action |
| `approved` | Discrepancies you have accepted |
| `courier_approved` | Challenges/escalations resolved in your favour by the carrier or Velocity |
| `rejected` | Discrepancies the carrier did not accept |
| `pending` | Discrepancies currently under challenge or escalation review |
| `auto_challenged` | Discrepancies auto-challenged on your behalf by Velocity |
| `additional_charges_for_raised` | Total extra charges (₹) across all `raised` discrepancies |

---

## Challenge a Discrepancy

Dispute a raised discrepancy by providing your reason and optionally attaching supporting images (e.g. a photo of your weighing scale reading).

**Method:** `POST`
**Endpoint:** `/custom/api/v1/weight-discrepancies/:id/challenge`

:::caution[One challenge per discrepancy]
You can only challenge a discrepancy once. A second attempt returns `422 Unprocessable Entity`.
:::

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | The discrepancy ID |

### Request Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `challenge_reason` | string | No | Your reason for disputing the carrier's weight. Defaults to `"Weight discrepancy challenged"` if omitted. |
| `dispute_images[]` | files | No | Supporting image files (multipart upload) |

### Sample Request

```bash
curl --location --request POST \
  'https://shazam.velocity.in/custom/api/v1/weight-discrepancies/1234/challenge' \
  --header 'Authorization: YOUR_API_KEY' \
  --form 'challenge_reason="Package weighed 800g on our certified scale — attaching photo"' \
  --form 'dispute_images[]=@/path/to/scale-photo.jpg'
```

### Success Response (`200 OK`)

Returns the full discrepancy detail object (same as `GET /:id`), with status updated to `challenged`.

### Error Responses

| HTTP | Message | Cause |
|------|---------|-------|
| 422 | `This weight discrepancy has already been challenged. Only one challenge is allowed per discrepancy.` | Second challenge attempt |
| 422 | `Cannot challenge this weight discrepancy` | Discrepancy is not in `raised` state |

---

## Approve a Discrepancy

Accept the carrier's weight measurement. This closes the discrepancy and confirms the additional charge.

**Method:** `POST`
**Endpoint:** `/custom/api/v1/weight-discrepancies/:id/approve`

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | The discrepancy ID |

### Request Fields

No request body required.

### Sample Request

```bash
curl --location --request POST \
  'https://shazam.velocity.in/custom/api/v1/weight-discrepancies/1234/approve' \
  --header 'Authorization: YOUR_API_KEY'
```

### Success Response (`200 OK`)

Returns the discrepancy object with status updated to `approved`.

### Error Responses

| HTTP | Message | Cause |
|------|---------|-------|
| 422 | `This weight discrepancy has already been approved` | Already approved |
| 422 | `Cannot approve this weight discrepancy` | Invalid state for approval |

---

## Escalate a Discrepancy

If your challenge was rejected by the carrier and you still disagree, escalate to Velocity's internal team for a final review.

**Method:** `POST`
**Endpoint:** `/custom/api/v1/weight-discrepancies/:id/escalate`

:::caution[One escalation per discrepancy]
You can only escalate a discrepancy once. A second attempt returns `422 Unprocessable Entity`.
:::

:::info[Prerequisite]
Escalation is only available after a challenge has been **rejected** by the carrier. The discrepancy must be in `rejected` state.
:::

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | The discrepancy ID |

### Request Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `escalation_reason` | string | **Yes** | Reason for escalation. Returns `422` if blank or missing. |
| `dispute_images[]` | files | No | Additional supporting images (multipart upload) |

### Sample Request

```bash
curl --location --request POST \
  'https://shazam.velocity.in/custom/api/v1/weight-discrepancies/1234/escalate' \
  --header 'Authorization: YOUR_API_KEY' \
  --form 'escalation_reason="Carrier rejected our challenge despite photographic evidence. Requesting Velocity review."' \
  --form 'dispute_images[]=@/path/to/additional-evidence.jpg'
```

### Success Response (`200 OK`)

Returns the full discrepancy detail object with status updated to `escalated`.

### Error Responses

| HTTP | Message | Cause |
|------|---------|-------|
| 422 | `This weight discrepancy has already been escalated. Only one escalation is allowed per discrepancy.` | Second escalation attempt |
| 422 | `Remarks missing` | `escalation_reason` is blank or not provided |
| 422 | `Cannot escalate this weight discrepancy` | Discrepancy is not in `rejected` state |

---

## Common Error Responses

| HTTP | Scenario |
|------|----------|
| 401 | Missing or invalid API key |
| 404 | Discrepancy ID not found, or belongs to a different account |
| 422 | Invalid state transition, duplicate action, or missing required field |
