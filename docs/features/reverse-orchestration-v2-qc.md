---
sidebar_position: 8
title: Reverse Orchestration v2 & QC
description: How to use the v2 reverse order orchestration endpoint with per-return QC reference images, and how QC eligibility works in v2.
---

# Reverse Orchestration v2 & QC — FAQ

> The v2 reverse orchestration endpoint gives you precise control over QC reference images per return, without side effects on your product variant configuration.

---

## Table of Contents
1. [What is Reverse Orchestration v2?](#1-what-is-reverse-orchestration-v2)
2. [QC Eligibility in v2](#2-qc-eligibility-in-v2)
3. [Per-Return Reference Images](#3-per-return-reference-images)
4. [How Images Are Used in QC](#4-how-images-are-used-in-qc)
5. [Setting Up QC for a SKU](#5-setting-up-qc-for-a-sku)
6. [v1 vs v2 Comparison](#6-v1-vs-v2-comparison)
7. [Edge Cases & Gotchas](#7-edge-cases--gotchas)
8. [Quick Reference](#8-quick-reference)

---

## 1. What is Reverse Orchestration v2?

### Q: What does the v2 endpoint do?
**A:** `POST /api/v2/reverse-order-orchestration` creates and manifests a reverse (return) pickup shipment — same as v1 — but with a fundamentally different model for QC:

- **QC on/off is controlled by the variant**, not the API request. You enable or disable QC for a SKU using the Variant API, and the reverse orchestration call respects that setting without changing it.
- **Reference images travel with the return order**, not with the product. Images you pass in `metadata.qc_product_image` are stored on the specific `ReturnItem`, not saved back to the product variant.

### Q: Why was v2 introduced?
**A:** In v1, every reverse orchestration call could unintentionally mutate the product variant's QC configuration as a side effect (e.g. toggling `qc_enabled` or overwriting the global product images). This caused problems for merchants who:
- Manage QC settings centrally via the Variant API
- Want to pass a customer-facing photo specific to this return (e.g. a photo taken at the time of return request), without overwriting the product's permanent images

v2 fixes both issues.

### Q: Is v2 backwards-compatible with v1 request bodies?
**A:** Mostly yes — the top-level request fields (addresses, dimensions, payment) are identical. The only difference is where you put QC reference images:

- **v1:** `order_items[].qc_product_image` (top-level field on each item)
- **v2:** `order_items[].metadata.qc_product_image` (nested inside `metadata`)

If you omit `metadata` entirely in v2, the return will still be created; QC will trigger if the variant has `qc_enabled: true`, and the carrier will use the variant's existing product images as reference.

---

## 2. QC Eligibility in v2

### Q: How does the system decide whether to do QC on a return?
**A:** Entirely from the variant. When a return is created via v2:

1. For each item in the order, the system looks up the product variant by SKU
2. If `variant.qc_enabled == true`, that item is eligible for QC
3. If `variant.qc_enabled == false` (or the variant doesn't exist yet), QC is skipped for that item

The API request payload has no say in turning QC on or off.

### Q: Can I enable QC via the v2 API request?
**A:** No. v2 intentionally ignores `qc_enable` in the payload for the purpose of updating the variant. To enable QC for a SKU, use the Variant API first.

### Q: What happens if I call v2 for a SKU that has never been seen before?
**A:** A new variant will be created with `qc_enabled: false`. QC will not trigger. To have QC on first-time SKUs:
1. Register the variant with `qc_enabled: true` via the Variant API before the first return
2. Or call v1 on first use to set up the QC config, then switch to v2 for subsequent returns

### Q: What if some items in an order have `qc_enabled: true` and others don't?
**A:** Mixed QC states within a single return are not supported. If items have different QC eligibility, the entire shipment is created as non-QC. The system logs a warning in this case.

---

## 3. Per-Return Reference Images

### Q: What are per-return reference images?
**A:** These are product images you pass specifically for a single return order. They are stored on the `ReturnItem` record and used only for QC questions sent to the carrier for this return. They do not affect the variant's global product images.

Use case: a customer wants to return a blue shirt, but your variant has a white shirt as the reference photo. You can pass a photo of the blue shirt in `metadata.qc_product_image` and that photo will be shown to the pickup agent at the time of QC.

### Q: How do I pass per-return reference images?
**A:** Inside each item's `metadata` object:

```json
"order_items": [
  {
    "name": "Blue Shirt",
    "sku": "SHIRT-BLUE-M",
    "units": 1,
    "selling_price": 500,
    "discount": 0,
    "metadata": {
      "qc_product_image": "https://cdn.example.com/return-photo-1.jpg",
      "qc_product_image_2": "https://cdn.example.com/return-photo-2.jpg",
      "qc_product_image_3": "https://cdn.example.com/return-photo-3.jpg"
    }
  }
]
```

You can pass up to 3 URLs. Only `qc_product_image` is used if you pass just one; the others are optional.

### Q: What URL formats are accepted for reference images?
**A:** Standard `https://` URLs. The system downloads and stores the images at the time the return is created. Requirements:
- Must be publicly accessible (no authentication, no signed URLs that expire in seconds)
- Must return a valid image content type (`image/jpeg`, `image/png`, etc.)
- Must respond within 5 seconds (connect) / 10 seconds (read)

### Q: What happens if an image URL fails to download?
**A:** The return is still created. The failed image is silently skipped (the error is logged). If all images fail to download and the variant also has no images, QC questions will be sent without reference photos.

### Q: Does passing the same image URL twice attach it twice?
**A:** No. Duplicate images (same URL or same file content) are deduplicated before being stored.

### Q: What if I omit `metadata` entirely?
**A:** The return is created without per-return reference images. If the variant has images, those will be used for QC. If the variant has no images either, QC proceeds without reference photos (depending on the carrier's configuration).

---

## 4. How Images Are Used in QC

### Q: When the carrier shows QC questions to the pickup agent, which image do they see?
**A:** Priority order:
1. **Per-return images** (`metadata.qc_product_image` from this v2 call) — used if present
2. **Variant images** — used as fallback if no per-return images were provided

### Q: At what point are the images attached to the return?
**A:** At return creation time (when you call `/api/v2/reverse-order-orchestration`). The images are downloaded and stored immediately. Changes to the variant's images after return creation do not affect this return's QC.

### Q: Do per-return images affect all QC questions or just the image-type question?
**A:** The images are set as `ques_images` on each QC question for the item. This is used by the carrier to present a visual reference for all question types, not just image-type questions.

---

## 5. Setting Up QC for a SKU

### Q: What's the full setup process for a SKU to have QC on v2 returns?

1. **Enable QC in settings:** Go to Velocity Shipping → **Settings → Return Quality Check** and enable it
2. **Configure QC parameters:** Select which attributes to check (brand name, color, size) and set up QC questions per carrier. You can do this via the Velocity Shipping UI (**Settings → Return Quality Check**) or via the Variants custom API.
3. **Enable QC on the SKU:** Call the Variant API to set `qc_enabled: true` for the SKU
4. **Create the return:** Call `POST /api/v2/reverse-order-orchestration`. Optionally pass `metadata.qc_product_image` if you have a return-specific reference photo

### Q: Which carriers support QC returns?
**A:** Currently **Delhivery** and **Shadowfax**. The carrier must also have QC questions configured in Velocity Shipping.

### Q: What QC parameters can be checked?
**A:** Configurable per client in Velocity Shipping. Common parameters:
- `brand_name` — verified against `variant.brand_name`
- `color` — verified against `variant.color`
- `size` — verified against `variant.size`

The carrier defines which question types it supports. Parameters that the carrier doesn't support are excluded automatically.

### Q: What happens if the variant has `qc_enabled: true` but QC parameters aren't configured?
**A:** The return is created as non-QC. The system cannot build valid QC questions without configured parameters, so it marks the return as `qc_status: not_eligible`.

---

## 6. v1 vs v2 Comparison

| Behaviour | v1 | v2 |
|-----------|----|----|
| **Endpoint** | `/api/v1/reverse-order-orchestration` | `/api/v2/reverse-order-orchestration` |
| **QC on/off** | Payload `qc_enable` controls the variant | Variant's `qc_enabled` flag controls QC; payload ignored for this |
| **Reference image location** | `order_items[].qc_product_image` (top-level) | `order_items[].metadata.qc_product_image` (inside metadata) |
| **Image storage** | Images saved to the variant (global) | Images attached to the return order only (per-return) |
| **Variant mutation** | May update `qc_enabled` and variant images as a side effect | Never mutates the variant |
| **New SKU behaviour** | Variant created with `qc_enabled` from payload | Variant created with `qc_enabled: false`; use Variant API to set it |
| **Request body fields** | Same as v2 otherwise | Same as v1 otherwise |

---

## 7. Edge Cases & Gotchas

### Q: What if the same order already has an active return?
**A:** The existing return record is reused. The images from your new v2 call are **not** attached to the reused return — the return already has its own images (or none). If you need new reference images, cancel the existing return first and create a fresh one.

### Q: I called v2 but QC is not triggering. What should I check?
**A:**
1. Is `variant.qc_enabled` set to `true`? (Check via Variant API — the v2 call will not set this)
2. Is Return QC enabled in Velocity Shipping settings?
3. Is the selected carrier (Delhivery or Shadowfax) assigned to this return?
4. Are QC questions configured for the carrier in settings?
5. If multiple items are in the return, do **all** items have `qc_enabled: true`? Mixed states disable QC for the whole shipment.

### Q: Can I mix v1 and v2 calls for the same SKU?
**A:** Yes, but be careful. If you call v1 after v2 (or vice versa), the v1 call may update the variant's `qc_enabled` flag and overwrite variant images. If you're migrating to v2, switch all calls for a client/SKU at once.

### Q: Does v2 affect exchange orders?
**A:** No. Exchange orders use a separate endpoint (`/api/v1/exchange-order-orchestration`) and are unaffected by this change.

---

## 8. Quick Reference

### Minimal v2 request (no QC images)

```bash
curl -X POST 'https://shazam.velocity.in/custom/api/v2/reverse-order-orchestration' \
  -H 'Authorization: YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
    "order_id": "RET-001",
    "order_date": "2024-01-15 10:00",
    "pickup_customer_name": "Jane",
    "pickup_address": "123 Main St",
    "pickup_city": "Mumbai",
    "pickup_state": "Maharashtra",
    "pickup_country": "India",
    "pickup_pincode": "400001",
    "pickup_phone": "9999999999",
    "shipping_customer_name": "Warehouse",
    "shipping_address": "456 WH Road",
    "shipping_city": "Delhi",
    "shipping_state": "New Delhi",
    "shipping_country": "India",
    "shipping_pincode": "110001",
    "shipping_phone": "8888888888",
    "warehouse_id": "WHYYB5",
    "order_items": [{"name": "Shirt", "sku": "SHIRT-M", "units": 1, "selling_price": 500, "discount": 0}],
    "payment_method": "PREPAID",
    "sub_total": 500,
    "length": 5, "breadth": 3, "height": 2, "weight": 0.4
  }'
```

### v2 request with per-return QC reference images

```bash
curl -X POST 'https://shazam.velocity.in/custom/api/v2/reverse-order-orchestration' \
  -H 'Authorization: YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
    "order_id": "RET-001",
    "order_date": "2024-01-15 10:00",
    "pickup_customer_name": "Jane",
    "pickup_address": "123 Main St",
    "pickup_city": "Mumbai",
    "pickup_state": "Maharashtra",
    "pickup_country": "India",
    "pickup_pincode": "400001",
    "pickup_phone": "9999999999",
    "shipping_customer_name": "Warehouse",
    "shipping_address": "456 WH Road",
    "shipping_city": "Delhi",
    "shipping_state": "New Delhi",
    "shipping_country": "India",
    "shipping_pincode": "110001",
    "shipping_phone": "8888888888",
    "warehouse_id": "WHYYB5",
    "order_items": [
      {
        "name": "Shirt",
        "sku": "SHIRT-M",
        "units": 1,
        "selling_price": 500,
        "discount": 0,
        "metadata": {
          "qc_product_image": "https://cdn.example.com/return-ref-1.jpg",
          "qc_product_image_2": "https://cdn.example.com/return-ref-2.jpg"
        }
      }
    ],
    "payment_method": "PREPAID",
    "sub_total": 500,
    "length": 5, "breadth": 3, "height": 2, "weight": 0.4
  }'
```

> **Remember:** QC triggers based on `variant.qc_enabled`, not on the presence of images. Set `qc_enabled: true` via the Variant API before expecting QC on this return.
