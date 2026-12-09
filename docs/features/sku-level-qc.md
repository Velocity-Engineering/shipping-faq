---
sidebar_position: 10
title: SKU-Level QC Parameters
description: Configure per-product QC inspection parameters in Velocity ShipFast — override global settings for individual SKUs using toggles or bulk CSV.
---

# SKU-Level QC Parameters — FAQ

> Per-SKU QC lets you define different quality-check questions for each product instead of applying one global set across your entire catalogue.

---

## Table of Contents
1. [Overview](#1-overview)
2. [Enabling SKU-Level QC](#2-enabling-sku-level-qc)
3. [The 6 Configurable QC Parameters](#3-the-6-configurable-qc-parameters)
4. [Auto-Synced Attribute Parameters](#4-auto-synced-attribute-parameters)
5. [Configuring Parameters via UI](#5-configuring-parameters-via-ui)
6. [Configuring Parameters via Bulk CSV](#6-configuring-parameters-via-bulk-csv)
7. [Fallback Chain](#7-fallback-chain)
8. [Carrier Eligibility with SKU-Level Params](#8-carrier-eligibility-with-sku-level-params)
9. [Disabling SKU-Level QC](#9-disabling-sku-level-qc)

---

## 1. Overview

### Q: What is SKU-level QC?
**A:** By default, all QC-enabled products under a brand share the same set of QC questions (e.g. "Is the product damaged?", "Is the brand box present?"). SKU-level QC lets you override this on a per-product basis — a smartphone SKU can require a seal-tag check while a T-shirt SKU can skip it and require a brand-tag check instead.

---

### Q: When should I use SKU-level QC instead of global QC?
**A:** Use SKU-level QC when your catalogue has diverse product types that need different inspection criteria. For example:

| Scenario | Recommendation |
|---|---|
| All products are the same category (e.g. only apparel) | Global QC is simpler and sufficient |
| Mix of electronics, apparel, and footwear with different fraud patterns | SKU-level QC gives you precise control |
| Some SKUs are high-value and need stricter checks | Enable stricter params only for those SKUs |
| You want to test a new check on a subset of products | SKU-level QC lets you roll out gradually |

---

### Q: What is the relationship between SKU-level QC and the existing Returns & QC feature?
**A:** SKU-level QC is a configuration layer on top of the existing QC feature:

- The existing QC feature controls **whether QC happens** for a return (carrier eligibility, QC questions passed to the carrier).
- SKU-level QC controls **which questions** are asked for each individual product during the inspection.

You still need QC-enabled carriers (Delhivery, Shadowfax, Ekart, Xpressbees) and QC-enabled variants (`qc_enabled = Yes`). SKU-level QC only changes which parameters are sent.

---

## 2. Enabling SKU-Level QC

### Q: How do I enable SKU-level QC for my account?
**A:** SKU-level QC is controlled by the `sku_qc_enabled` client configuration flag. Contact your account manager or Velocity support to have it enabled for your ShipFast account.

Requirements:
- Your account must already have QC enabled (`qc_check_enabled = true`)
- Once `sku_qc_enabled` is set to true, the per-SKU QC parameter fields appear in the product add/edit drawer and the bulk upload CSV

---

### Q: Can I enable it myself from the dashboard?
**A:** No. The `sku_qc_enabled` flag is set by Velocity's internal team. Reach out to support with your brand name to request activation.

---

## 3. The 6 Configurable QC Parameters

When SKU-level QC is enabled, you can toggle the following six parameters on or off for each SKU:

| CSV Column Name | Parameter Key | What the carrier agent checks |
|---|---|---|
| **Used check** | `used_product` | Whether the product shows signs of prior use (worn, opened, etc.) |
| **Damaged check** | `damaged_product` | Whether there are visible scratches, dents, tears, or other damage |
| **Sealtag Check** | `seal_tag` | Whether the original seal tag is intact on the product |
| **Brand box check** | `brand_box` | Whether the product is being returned in its branded packaging box |
| **Brand Tag Check** | `brand_tag` | Whether the brand tag attached to the product (e.g. apparel label) matches |
| **Product name check** | `product_name` | Whether the product name on the tag/label matches the expected name |

**Note:** The expected pass/fail answer for each check is defined per carrier — for example, Delhivery expects `damaged_product = "no"` (the product should NOT be damaged), while `seal_tag = "yes"` (the seal should be intact).

---

### Q: Why are there only 6 configurable parameters when I see more options in the global QC settings?
**A:** The global QC settings include additional attribute-based parameters (`product_image`, `color`, `size`, `brand_name`) that are **auto-synced** from the variant's stored attributes rather than manually configured. See [Auto-Synced Attribute Parameters](#4-auto-synced-attribute-parameters) for details.

---

## 4. Auto-Synced Attribute Parameters

### Q: What are auto-synced parameters?
**A:** Four parameters are automatically added to or removed from a SKU's QC parameter list based on whether the variant has the corresponding attribute filled in:

| Parameter | Auto-added when... | Auto-removed when... |
|---|---|---|
| `product_image` | The variant has at least one QC image attached | The variant has no images |
| `brand_name` | The variant's Brand Name field is populated | The Brand Name field is blank |
| `color` | The variant's Color field is populated | The Color field is blank |
| `size` | The variant's Size field is populated | The Size field is blank |

This sync runs automatically whenever a variant is saved. You do not need to configure these manually.

---

### Q: If I remove the brand name from a variant, will `brand_name` be removed from its QC parameters automatically?
**A:** Yes. The next time the variant is saved (via UI or CSV update), the system removes `brand_name` from its `qc_parameters` array if the Brand Name field is blank, and re-adds it if the field is populated.

---

## 5. Configuring Parameters via UI

### Q: How do I set QC parameters for a single product from the dashboard?

**A:** When SKU-level QC is enabled on your account:

1. Go to **ShipFast → Settings → Quality Check → Products** tab
2. Click the product row to open the edit drawer (or click **+ Add Product** to create a new one)
3. Enable **QC** for the product using the QC toggle
4. Under **SKU QC Parameters**, you'll see six toggle switches — one for each configurable parameter
5. Toggle **On** the checks you want the carrier agent to perform for this specific SKU
6. Click **Save**

The active parameters are saved on the variant. Auto-synced parameters (`product_image`, `color`, `size`, `brand_name`) update automatically based on the variant's filled attributes.

> **NOTE:** Selected QC parameters may affect carrier eligibility. A carrier is only eligible if it supports at least one parameter from your SKU's configured set. See [Carrier Eligibility](#8-carrier-eligibility-with-sku-level-params).

---

### Q: What if I leave all 6 toggles off for a SKU?
**A:** The SKU will only have auto-synced parameters (`product_image`, `brand_name`, `color`, `size`) based on its filled attributes. If none of those attributes are filled either, the SKU falls back to the global client parameters when a return is created. See [Fallback Chain](#7-fallback-chain).

---

## 6. Configuring Parameters via Bulk CSV

### Q: How do I bulk-configure SKU QC parameters via CSV?

**A:** When SKU-level QC is enabled on your account, the bulk update CSV includes six additional columns:

| Column | Accepted values |
|---|---|
| `Used check` | `Yes` / `No` |
| `Damaged check` | `Yes` / `No` |
| `Sealtag Check` | `Yes` / `No` |
| `Brand box check` | `Yes` / `No` |
| `Brand Tag Check` | `Yes` / `No` |
| `Product name check` | `Yes` / `No` |

A value of `Yes` **includes** that parameter in the SKU's QC set. A value of `No` **excludes** it.

Steps:
1. Go to **ShipFast → Settings → Quality Check → Products** tab
2. Click **Bulk Update** and download the CSV template
3. Fill in the six parameter columns for each SKU row
4. Upload the completed file

---

### Q: What happens if I leave the QC parameter columns blank in the CSV?

| Scenario | Behaviour |
|---|---|
| `sku_qc_enabled` is **ON** and columns are blank | Upload fails with an error: `Yes/No required for <column(s)> when SKU-based QC is enabled` |
| `sku_qc_enabled` is **OFF** and columns are blank | The columns are ignored; no QC parameters are set from them |
| `sku_qc_enabled` is **OFF** and columns have values | Values are accepted and stored; they will take effect if `sku_qc_enabled` is turned on later |

---

### Q: Are the column names case-sensitive in the CSV?
**A:** No. The column header matching is case-insensitive. `Used Check`, `used check`, and `USED CHECK` are all accepted. The column value (`Yes`/`No`) is also case-insensitive.

---

### Q: Can I add new SKUs and configure their QC parameters in the same CSV upload?
**A:** The bulk **update** CSV is for existing SKUs only. For new SKUs, use the **QC product upload** CSV (the initial product onboarding flow) which also includes the same six parameter columns. The same `Yes`/`No` rules apply.

---

## 7. Fallback Chain

### Q: What QC parameters are used when a return is created?

The system resolves parameters in this order for each SKU:

```
1. Variant's own qc_parameters (if sku_qc_enabled AND the variant has params set)
         ↓ (if empty or sku_qc_enabled is off)
2. Client's global qc_parameters (set in Settings → Quality Check → Settings tab)
         ↓ (if also empty)
3. System default parameters from configuration
```

In practice:
- If `sku_qc_enabled` is **on** and a variant has QC parameters configured → those are used
- If `sku_qc_enabled` is **on** but the variant has **no** parameters saved → falls back to global client params
- If `sku_qc_enabled` is **off** → global client params are always used, regardless of what's stored on variants

---

### Q: Can I mix SKUs with per-SKU params and SKUs with global params in the same return shipment?
**A:** A return shipment that contains QC-enabled variants must have all variants either QC-enabled or all non-QC. Mixed returns (some variants QC-enabled, others not) are treated as non-QC — QC is disabled for the entire shipment. This prevents the carrier from receiving conflicting QC instructions.

---

## 8. Carrier Eligibility with SKU-Level Params

### Q: How does per-SKU QC affect which carriers are eligible for a return?
**A:** When SKU-level QC is active, carrier eligibility is evaluated against **every SKU's parameter set** individually.

A carrier passes the QC eligibility check if and only if:

> For **every** QC-enabled variant in the return, the carrier supports **at least one** of that variant's configured QC parameters.

If even a single SKU has a parameter set that the carrier does not support at all, that carrier is marked ineligible for QC.

**Example:**

| SKU | QC Parameters | Delhivery supports? | Shadowfax supports? |
|---|---|---|---|
| SKU-A | `seal_tag`, `brand_box` | ✓ supports `seal_tag` | ✓ supports both |
| SKU-B | `product_name` | ✗ Delhivery does not support `product_name` | ✓ supports `product_name` |

Result: Delhivery is **ineligible** (fails on SKU-B). Shadowfax is **eligible**.

---

### Q: Which QC parameters does each carrier support?

| Parameter | Delhivery | Shadowfax | Ekart | Xpressbees |
|---|---|---|---|---|
| `product_name` | No | Yes | No | Yes |
| `product_image` | Yes | Yes | Yes | Yes |
| `color` | Yes | Yes | Yes | Yes |
| `size` | Yes | Yes | Yes | Yes |
| `brand_name` | Yes | Yes | Yes | Yes |
| `brand_tag` | Yes | Yes | Yes | Yes |
| `brand_box` | No | Yes | Yes | Yes |
| `damaged_product` | Yes | Yes | Yes | Yes |
| `used_product` | Yes | Yes | Yes | Yes |
| `seal_tag` | Yes | Yes | Yes | Yes |

> This table reflects current configuration. Contact support if a carrier you expected to be eligible is showing as ineligible.

---

### Q: If a SKU has 4 configured parameters but the carrier only supports 2 of them, is the carrier eligible?
**A:** Yes. The check is "at least one supported" — if the carrier supports even one of the SKU's parameters, it passes for that SKU. Only the supported parameters will be sent to that carrier; the unsupported ones are filtered out.

---

## 9. Disabling SKU-Level QC

### Q: What happens if `sku_qc_enabled` is turned off after I've configured per-SKU params?
**A:**

- The system immediately stops using per-SKU parameters for new returns — it falls back to the global client QC parameters
- **The SKU-level params stored on each variant are preserved** — they are not deleted
- If `sku_qc_enabled` is re-enabled later, all previously configured per-SKU params are restored automatically

---

### Q: Do I need to reconfigure per-SKU params if the flag is re-enabled?
**A:** No. The parameters remain stored on the variants. Re-enabling the flag immediately restores per-SKU behaviour using the previously saved configuration.

---

## Need Help?

- **Email:** support.shipping@velocity.in
- **Live Chat:** Click the chat icon in your dashboard

For enabling `sku_qc_enabled` on your account, contact your Velocity account manager and provide your brand/client name.
