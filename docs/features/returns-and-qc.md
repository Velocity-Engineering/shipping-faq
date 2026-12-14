---
sidebar_position: 7
title: Returns & QC
description: How to manage reverse shipments, quality checks, and return workflows in Velocity Shipping.
---

# Returns & QC - Frequently Asked Questions

> Managing return shipments, quality checks, and reverse logistics

---

## Table of Contents
1. [Types of Returns](#1-types-of-returns)
2. [Initiating a Return](#2-initiating-a-return)
3. [Quality Check (QC) on Returns](#3-quality-check-qc-on-returns)
4. [Tracking Returns](#4-tracking-returns)
5. [Common Issues](#5-common-issues)
6. [Receiving an RTO](#6-receiving-an-rto)
7. [Wrong or Missing Items in an RTO](#7-wrong-or-missing-items-in-an-rto)
8. [Revoking or Cancelling an RTO](#8-revoking-or-cancelling-an-rto)
9. [RTO Taking Too Long](#9-rto-taking-too-long)
10. [Reverse Pickup Not Done](#10-reverse-pickup-not-done)
11. [Reverse QC Disputes](#11-reverse-qc-disputes)

---

## 1. Types of Returns

### Q: What are the different types of returns?

| Return Type | What It Means | Who Initiates |
|-------------|--------------|--------------|
| **RTO (Return to Origin)** | Undelivered forward shipment sent back to seller | Carrier (auto) or seller (manual) |
| **Reverse Pickup** | Customer returns a delivered item | Seller initiates via Velocity |
| **QC Return** | Return with quality inspection before acceptance | Seller configures QC parameters |

---

### Q: What is the difference between RTO and Reverse Pickup?
**A:**
- **RTO** — The forward shipment was never delivered; the carrier sends it back automatically or on request
- **Reverse Pickup** — The customer received the item and wants to return it; you create a separate return shipment from the customer's location to your warehouse

---

## 2. Initiating a Return

### Q: How do I initiate a Reverse Pickup (customer return)?
**A:**
1. Go to **Orders** and find the delivered order
2. Click **Create Reverse Shipment** (or **Initiate Return**)
3. Select the pickup address (customer's address) and the return warehouse
4. Choose the carrier — only carriers supporting Reverse Pickup are shown
5. Manifest the return — a new AWB is generated

---

### Q: Which carriers support Reverse Pickup?

| Carrier | Reverse Pickup |
|---------|---------------|
| Delhivery | Yes |
| BlueDart | Yes |
| Xpressbees | Yes |
| Ekart | Yes |
| Shadowfax | Yes |
| Blitz | Yes |
| Urbanebolt | Yes |
| DTDC | No |
| Pikndel | No |

---

### Q: Why are some carriers shown as ineligible when creating a return shipment?
**A:** When you create a return/reverse pickup shipment, the dashboard now shows all carriers — including ineligible ones — along with the reason they cannot be used. This is the same behaviour as in forward shipment creation.

Common reasons a carrier may be ineligible for a return:
- The carrier does not support reverse pickup at the customer's pincode
- The carrier is not enabled for your account
- The carrier has a serviceability gap for the specific route
- Weight or dimension limits are exceeded

This visibility helps you understand *why* a carrier is unavailable rather than just seeing a shorter unexplained list.

### Q: What do I do if all carriers are showing as ineligible for a return?
**A:**
1. Check the reason shown next to each carrier
2. Verify the customer's pincode using **Tools → Serviceability**
3. If the pincode is serviceable but the carrier is still ineligible, ask in Vector chat on your Velocity dashboard with the order ID — there may be a configuration issue on your account

---

### Q: Can the return go to a different address than the original pickup warehouse?
**A:** Yes. When creating a reverse shipment, you can select any active warehouse as the return destination.

---

### Q: How do I manually initiate an RTO for a shipment still in transit?
**A:**
1. Open the shipment in **Orders** or **Shipments**
2. Click **Request RTO**
3. Confirm the action

Note: Not all carriers support mid-transit RTO requests. If the option isn't available, ask in Vector chat on your Velocity dashboard.

---

## 3. Quality Check (QC) on Returns

### Q: What is QC on returns?
**A:** QC allows the carrier's delivery agent to inspect the returned product at the customer's location before accepting it. This helps verify:
- The correct product is being returned
- Product condition meets your acceptance criteria
- Quantity matches what was ordered

If the return fails QC, the carrier rejects it at the customer's doorstep — preventing fraudulent or damaged returns from reaching your warehouse.

---

### Q: Which carriers support QC on returns?

| Carrier | QC Support | Notes |
|---------|------------|-------|
| **Delhivery** | Yes | Custom QC parameters + reference images |
| **Shadowfax** | Yes | QC rules with images |
| BlueDart | No | — |
| Ekart | No | Basic returns only |
| Xpressbees | No | — |
| DTDC | No | — |
| Others | No | — |

---

### Q: How do I set up QC parameters?
**A:**
1. Define QC questions per product category (e.g., "Is the box sealed?", "Are all items present?")
2. Attach reference images for the delivery agent
3. Set checks as required vs optional
4. Configure pass/fail thresholds

Contact your account manager to enable and configure QC on returns.

---

### Q: What happens if a return fails QC?
**A:** The carrier's agent:
1. Rejects the return at the customer's location
2. Marks it as "QC Failed" in the system
3. Notifies you with failure details and images (where supported)

The return shipment is cancelled and does not proceed to your warehouse.

---

### Q: Am I charged for a reverse shipment where QC fails?
**A:** Typically yes — the carrier has dispatched an agent for the pickup attempt. Exact charges vary by carrier. Check your rate card or contact your account manager.

---

## 4. Tracking Returns

### Q: How do I track a reverse shipment?
**A:** Reverse shipments have their own AWB number. Track them in **Shipments** exactly like forward shipments. The return status flow:

```
Reverse Pickup Scheduled
        ↓
Picked Up from Customer
        ↓
In Transit (returning to warehouse)
        ↓
RTO / Reverse Delivered to Your Warehouse ✓
```

---

### Q: What does "RTO Delivered" mean?
**A:** The returned package has been delivered to your warehouse. Update your inventory accordingly.

---

## 5. Common Issues

### Q: Can I track QC check results?
**A:** Yes. QC results (pass/fail, agent notes, images) are available in the shipment details drawer under the **QC** tab for carriers that support it (Delhivery, Shadowfax).

---

## 6. Receiving an RTO

### Q: What should I check when receiving an RTO?

**A:** Before opening an RTO, check the packaging, the AWB and the visible condition.

If something looks wrong, accept the parcel and write remarks on the POD. Then record a 360° opening video showing the full package, label and contents.

Never open a damaged or tampered RTO without recording it.

Courier exceptions at receipt:
- **Bluedart:** reject the shipment and write remarks on the POD.
- **Xpressbees:** if the packet is tampered or re-taped with Xpressbees tape, reject it and raise a ticket from Vector chat on your Velocity dashboard with images.
- **Shadowfax:** if the RTO delivery is OTP-based, record the issue on the delivery agent's device.

---

## 7. Wrong or Missing Items in an RTO

### Q: What do I do if wrong or missing items arrive in an RTO?

**A:** Raise the dispute from Vector chat on your Velocity dashboard within 48 hours of receiving the RTO.

Proof to share:
- 360° unboxing video showing all sides and the label
- Packaging and label images
- POD remarks
- Pre-packing video with label, if available

Share any extra proof the courier asks for within 48 hours.

Disputes raised more than 2 days after the RTO is delivered can still be raised, but may not be eligible, and the courier's decision is final.

Courier closure time: 7 to 10 days for most couriers. Bluedart 21 days; Amazon ATS, Blitz and Pikndel 14 to 20 days.

RTO liability is capped at ₹2,500 or 100% of order value, whichever is lower.

**For wrong or damaged items received in a forward delivery** (where the customer received the wrong item):
1. Create a **Reverse Pickup** shipment to collect the incorrect item
2. Once returned and inspected, ship the correct replacement as a new forward shipment
3. If the damage was caused during forward delivery, ask in Vector chat on your Velocity dashboard to raise a carrier claim

---

## 8. Revoking or Cancelling an RTO

### Q: Can I revoke or cancel an RTO?

**A:** An RTO can be revoked only if you request it within 5 hours of the shipment being marked RTO. Velocity then shares the request with the courier immediately.

After 5 hours, once the status is RTO In-Transit, a revoke isn't possible.

Couriers won't revoke prepaid shipments marked RTO, or OTP-verified cancellations.

RTO tickets are resolved within 7 days.

---

## 9. RTO Taking Too Long

### Q: What if an RTO is taking too long to reach me?

**A:** If an RTO is past its promised date, Velocity escalates to the courier and tracks it until it is delivered back to you. RTO tickets are resolved within 7 days.

For an RTO with no update for 5 or more days, raise a ticket from Vector chat on your Velocity dashboard for a "shipment stuck" issue. These are resolved within 10 days.

---

## 10. Reverse Pickup Not Done

### Q: What do I do if a reverse pickup hasn't happened?

**A:** First, check the following:
1. Confirm the carrier services the customer's pincode for reverse pickup — check Tools → Serviceability
2. Verify the customer's address and phone number in the shipment are correct
3. Ensure the pickup was scheduled (check shipment status)
4. If 24 hours have passed with no collection, raise a ticket from Vector chat on your Velocity dashboard with the AWB number

If a reverse pickup has still not happened, Velocity expedites it within 24 to 48 hours and escalates to the courier.

Return tickets are resolved within 4 days.

---

## 11. Reverse QC Disputes

### Q: How do I raise a reverse QC dispute?

**A:** Raise a reverse QC dispute from Vector chat on your Velocity dashboard within 48 hours.

Proof: a 360° opening video and POD remarks. Xpressbees also needs the flyer barcode.

Courier closure time: 7 to 10 days.

---

## Need Help?

- **Email:** support.shipping@velocity.in
- **Vector chat:** Use Vector chat on your Velocity dashboard
- **Account Manager:** To enable QC on returns or configure reverse logistics

Include the **AWB number** in all return-related support queries.
