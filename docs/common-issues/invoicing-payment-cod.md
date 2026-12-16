---
sidebar_position: 4
title: Invoicing / Payment / COD Remittance
description: Common issues with invoices, wallet payments not reflecting, and COD settlements — causes and fixes.
---

# Invoicing / Payment / COD Remittance

> Common questions about invoices, payments, and COD settlement issues

For a full reference on how billing works in Velocity, see the [Billing & Payments](/billing) guide and the [COD Remittance](/features/cod-remittance) guide. This page focuses on the most common issues sellers encounter.

---

## Table of Contents
1. [Invoice issues](#1-invoice-issues)
2. [Payment / wallet issues](#2-payment--wallet-issues)
3. [COD remittance issues](#3-cod-remittance-issues)
4. [Shipping blocked due to billing](#4-shipping-blocked-due-to-billing)
5. [Payments, COD Remittance or Rate Card section not visible](#5-payments-cod-remittance-or-rate-card-section-not-visible)
6. [COD settlement missing or late](#6-cod-settlement-missing-or-late)

---

## 1. Invoice Issues

### Q: My invoice amount seems higher than expected. What should I check?

**A:** The most common reasons for an unexpected invoice amount:

| Cause | Explanation |
|-------|-------------|
| **RTO charges** | RTO charges appear in the invoice for the period when the RTO happened, not when the order was originally placed — a shipment placed in January that RTOs in February shows up in the February invoice |
| **Weight discrepancy charges** | If a carrier reported higher actual weight than what you declared, the difference is billed |
| **VAS charges** | WhatsApp message and AI call charges from automations are included in your invoice |
| **Early COD fee** | If you opted into Early COD, the fee appears in billing |

**How to investigate:**
1. Go to **Payments → Ledger** for a line-by-line view of all debits and credits
2. Each entry shows the charge type, amount, and associated shipment or order
3. If a charge still seems incorrect after reviewing, ask in Vector chat on your Velocity dashboard with the ledger entry reference

---

### Q: I haven't received my invoice. When should invoices arrive?

**A:**

| Billing Cycle | Invoice Date |
|---------------|--------------|
| Monthly | 1st of each month |
| Fortnightly | 1st and 16th of each month |

Invoices are available in **Payments → Invoices**. You can download them as PDF. If your invoice date has passed and you can't find it, ask in Vector chat on your Velocity dashboard.

---

### Q: A shipment was picked up last month but I don't see it in that month's invoice. Why?

**A:** Shipments are invoiced only if they were **picked up within the invoice cycle**. If a shipment was placed before the cycle but picked up after the cycle closed, it will appear in the next invoice.

---

### Q: I was charged for a shipment that I cancelled. Is that correct?

**A:**

| When Cancelled | Charge Applied? |
|----------------|----------------|
| Before carrier pickup | No charge |
| After carrier pickup / in transit | Forward shipping charge applies (carrier already collected it) |
| After RTO | RTO charge applies 72 hours after the RTO event |

If you believe a charge was applied incorrectly, ask in Vector chat on your Velocity dashboard with the AWB number.

---

### Q: Why does an RTO charge appear days after the shipment actually returned?

**A:** RTO charges are only invoiced **72 hours after the RTO event** (when the carrier marks the shipment as returned). This buffer exists to account for cases where a carrier incorrectly marks a shipment as RTO — if the status is corrected within 72 hours, no charge is applied.

---

## 2. Payment / Wallet Issues

### Q: I can't see the Payments section or any financial data in my dashboard. It seems to be missing.

**A:** This is a permissions issue, not a bug. The _Financial Data Access_ setting for your user account is likely set to _Not Allowed_.

**Fix (requires account admin):**
1. Go to **Settings → Users**
2. Find the affected user and click **Edit**
3. Set **Financial Data Access** to **Allowed**
4. Save the changes — the section will appear immediately on next page load

If you are the account admin and can't locate this setting, contact your Account Manager.

---

### Q: I added money to my wallet but the balance hasn't updated. What should I do?

**A:** Expected update timelines:

| Payment Method | Expected Update |
|----------------|----------------|
| Online (Razorpay / Cashfree) | Instant — if not updated within 5 minutes, ask in Vector chat on your Velocity dashboard |
| NEFT / Bank Transfer | 1–2 business days — share your UTR number with support to expedite |
| Credit Note | Instant — ask in Vector chat on your Velocity dashboard if not reflecting |

If payment is confirmed by your bank but not reflected after the above timeline, email support.shipping@velocity.in with: payment screenshot, amount, date, and UTR/transaction reference.

---

### Q: My online payment failed but money was deducted from my bank account.

**A:**
1. Wait 30 minutes — most failed transactions are auto-refunded by the payment gateway
2. Check your bank app for a pending refund
3. If no refund after 3 business days, ask in Vector chat on your Velocity dashboard with:
   - Transaction ID (from the payment page or bank statement)
   - Amount and date
   - Bank account / UPI / card used

---

### Q: An unexpected amount was deducted from my wallet. How do I investigate?

**A:**
1. Go to **Payments → Ledger** for a line-by-line history of all wallet movements
2. Common unexpected debits:
   - **Weight discrepancy** — carrier reported higher actual weight than declared
   - **RTO charge** — applied 72 hours after an RTO event, may appear days after the original delivery failed
   - **VAS charges** — WhatsApp / AI call charges from Automations
3. If a deduction still seems wrong, ask in Vector chat on your Velocity dashboard with the ledger entry reference

---

## 3. COD Remittance Issues

### Q: When will I receive my COD money?

**A:** COD remittance happens as per your settlement cycle — typically **T+1 to T+7**, where T is the date the shipment was delivered. The exact cycle depends on your account configuration.

To check your configuration:
1. Go to **Payments → COD Remittance**
2. Your settlement cycle (e.g., T+3, weekly on Monday/Wednesday/Friday) is shown at the top of the page
3. The **Next Cycle COD** card shows the scheduled amount and expected settlement date

---

### Q: My shipment was delivered but the COD amount isn't showing in my remittance dashboard.

**A:**

| Possible Cause | What to Do |
|----------------|-----------|
| Within settlement window | Wait for the T+X days to pass as per your configuration |
| Shipment not yet marked Delivered in the system | Check shipment status in Orders — carrier update may be delayed |
| External carrier (not integrated) | COD remittance is only available for Velocity-integrated carriers |

---

### Q: My COD settlement amount is lower than expected. What could have been deducted?

**A:** Deductions are applied in this order:

1. Shipping charges for delivered shipments
2. Wallet balance recovery (if wallet went negative)
3. Outstanding invoice settlement
4. Buyer refunds (if any were approved)
5. Early COD fee (if Early COD is enabled)

**To see the exact breakdown:**
1. Go to **Payments → COD Remittance**
2. Click on the settlement in question
3. Download the **Settlement Report (CSV)** — it has shipment-level detail including all deductions

---

### Q: My COD settlement failed and shows as "Failed" status.

**A:** Common causes:
- Bank account is not verified or inactive
- Bank details are incorrect

**Fix:** Go to **Settings → Bank Accounts**, verify your primary bank account is correct and marked as active/approved. If details need updating, ask in Vector chat on your Velocity dashboard — bank account changes typically require verification.

---

### Q: I haven't received a settlement notification.

**A:**
1. Check your registered phone number is correct
2. Verify WhatsApp notifications are enabled (if you use VAS)
3. Check spam/promotional folders for email notifications
4. You can always view settlements directly in **Payments → COD Remittance**

---

## 4. Shipping Blocked Due to Billing

### Q: I have wallet balance but can't create shipments. Why?

**A:** Balance alone isn't always enough. Check these:

| Cause | How to Fix |
|-------|-----------|
| Overdue invoice > Rs. 100 | Pay the outstanding invoice in **Payments → Invoices** |
| Credit limit exhausted (postpaid) | Make a payment to restore credit headroom |
| Account verification pending | Contact your KAM |
| COD offset balance insufficient | Wait for COD settlement or recharge wallet manually |

---

### Q: How do I avoid shipments being blocked due to low balance?

**A:** Go to **Settings → Notifications** and configure a low-balance alert threshold. You'll receive an email/SMS when your wallet drops below that amount, giving you time to top up before shipping is disrupted.

---

---

## 5. Payments, COD Remittance or Rate Card Section Not Visible

### Q: Payments, COD Remittance or Rate Card section is not visible. What should I do?

**A:** Most likely cause: your user does not have Financial Data Access. Without it, Payments, COD Remittance, Rate Card, shipping charges and remittance reports are hidden.

How to fix:
1. Ask your account admin to enable it: Settings > User Management > find your user > Edit > turn on Financial Data Access.
2. Log out and log back in after the permission is changed.

If you are the account owner and the section is still missing:
- Do a hard refresh: Ctrl + Shift + R (Cmd + Shift + R on Mac).
- Try a different browser.
- If you have sub-accounts, check that you are on the right account.
- If it is still missing, ask in Vector chat on your Velocity dashboard and say which section is missing.

---

## 6. COD Settlement Missing or Late

### Q: My COD settlement is missing or late. What should I do?

**A:** A missing or late COD settlement is a finance query. Raise a ticket from Vector chat on your Velocity dashboard; Velocity checks the payout cycle and ledger with the Finance team.

COD, credit note and ledger queries are resolved within 4 days.

---

## Need Help?

- **Email:** support.shipping@velocity.in
- **Vector chat:** Use Vector chat on your Velocity dashboard
- **Account Manager:** For billing-specific queries and credit limit requests

For payment and billing issues, always include the **invoice number**, **UTR/transaction reference**, or **settlement ID** to help our team locate the record quickly.
