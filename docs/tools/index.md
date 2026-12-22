---
sidebar_position: 1
title: Tools
description: Reference guide for all 29 Velocity Shipping MCP tools — what they do and when to use them.
---

# MCP Tools - Developer Reference

> A complete reference for all Velocity Shipping MCP tools available to developers and sellers integrating via AI/MCP

---

## Table of Contents
1. [Overview](#1-overview)
2. [Carriers](#2-carriers)
3. [Shipments](#3-shipments)
4. [Serviceability](#4-serviceability)
5. [Shipping Rules](#5-shipping-rules)
6. [Pricing & Rate Cards](#6-pricing--rate-cards)
7. [Reports](#7-reports)
8. [Warehouses](#8-warehouses)
9. [COD Settlements](#9-cod-settlements)
10. [Invoices](#10-invoices)
11. [Wallet Recharges](#11-wallet-recharges)
12. [Weight Discrepancies](#12-weight-discrepancies)
13. [VAS Subscriptions](#13-vas-subscriptions)
14. [Support Tickets](#14-support-tickets)
15. [Account](#15-account)

---

## 1. Overview

### Q: What are Velocity Shipping MCP tools?

**A:** Velocity Shipping exposes a set of tools through the Model Context Protocol (MCP) that lets AI assistants and developer integrations interact with your shipping account programmatically.

There are **29 tools** covering everything from checking carrier availability and managing shipments to pulling financial reports and raising support tickets.

**Use cases include:**
- Building AI-powered customer support bots that can look up shipment status
- Automating bulk manifest workflows
- Pulling settlement and invoice data into your accounting systems
- Letting internal tools query your shipping data in plain language

---

### Q: How are the tools organised?

**A:** The 29 tools are grouped into 15 categories:

| Category | Tools | What it covers |
|----------|-------|----------------|
| Carriers | 1 | View available carriers |
| Shipments | 9 | Create, update, and query shipments |
| Serviceability | 1 | Check delivery coverage and EDD |
| Shipping Rules | 2 | View your carrier selection rules |
| Pricing / Rate Cards | 1 | Look up contracted carrier rates |
| Reports | 2 | Generate and download reports |
| Warehouses | 1 | View warehouse details |
| COD Settlements | 2 | Track COD payouts |
| Invoices | 1 | View billing invoices |
| Wallet Recharges | 2 | Track wallet top-ups |
| Weight Discrepancies | 2 | Manage carrier weight disputes |
| VAS Subscriptions | 1 | View value-added service subscriptions |
| Support Tickets | 3 | Create and track support tickets |
| Account | 2 | View account details |

---

## 2. Carriers

### `list_carriers` — List available carriers

**What it does:** Returns all shipping carriers available to your account — both shared global carriers and any private carriers configured for you.

**What you get back:**
- Carrier name and code
- Service level (standard, express, etc.)
- COD support (yes/no)
- Return eligibility

**When to use it:**
- You want to know which carriers your account has access to before building a serviceability or rate query
- You're building a carrier selection UI and need to populate a dropdown
- You want to check if a specific carrier is active on your account

---

## 3. Shipments

### `get_shipment` — Fetch a single shipment

**What it does:** Returns complete details for one shipment, looked up by its internal Velocity ID or its AWB/tracking number.

**What you get back:** Full shipment record — customer details, addresses, weight/dimensions, carrier, current status, tracking events, charges, and more.

**When to use it:**
- A customer asks "where is my order?" — pass in the AWB to get the latest status
- You need to pull all details for a specific order before taking an action (reattempt, RTO, etc.)

---

### `list_shipments` — Search and filter shipments

**What it does:** Returns a paginated list of shipments matching your search criteria. You can filter by almost any field.

**Supported filters:**
- AWB number, order ID, customer name, phone number, SKU
- Shipment status (in-transit, delivered, RTO, NDR, etc.)
- Date range (created at, dispatched at, delivered at)
- Carrier, zone, payment mode (COD/prepaid)

**When to use it:**
- Pull all NDR shipments from last week to plan reattempts
- Find all COD orders going to a specific city
- Search by customer phone number to handle a support query

---

### `shipment_status_summary` — Status count breakdown

**What it does:** Returns a grouped count of your shipments by status — how many are booked, in-transit, out for delivery, delivered, RTO initiated, etc.

**When to use it:**
- Get a quick health snapshot of your shipment pipeline
- Monitor for unusual spikes in RTO or NDR counts
- Build a dashboard tile showing live shipment state distribution

---

### `ship_shipment` — Manifest / book a shipment

**What it does:** Books (manifests) a shipment with a carrier. This is the step that assigns an AWB number and locks in the carrier.

**When to use it:**
- You've created a shipment and are ready to hand it off to a carrier
- Building an automated manifest workflow that triggers when orders are packed

**Note:** Once manifested, the carrier is locked in. Use `check_serviceability` beforehand if you want to confirm coverage and pricing first.

---

### `reattempt_delivery` — Request a delivery reattempt

**What it does:** Submits a reattempt request for an NDR (non-delivery report) shipment. You can optionally provide an updated phone number or delivery address if the original details were wrong.

**When to use it:**
- Customer says they were unavailable — request another delivery attempt
- Customer provided a wrong address — submit the corrected address with the reattempt
- Handling NDR management in bulk for your operations team

---

### `return_to_origin` — Initiate RTO

**What it does:** Triggers a return-to-origin (RTO) for a shipment, telling the carrier to bring the package back to your warehouse.

**When to use it:**
- Customer has cancelled an order that's already in transit
- NDR shipment can't be delivered and you want it returned
- Building an automated RTO workflow for stale NDRs

---

### `get_shipment_charges` — Get charges for a shipment

**What it does:** Returns the carrier charges applied to a specific shipment, looked up by AWB or Velocity ID. Includes the breakdown (freight, COD charge, fuel surcharge, etc.).

**When to use it:**
- Reconciling billing — verify what was charged for a shipment
- Investigating weight discrepancy disputes by comparing billed weight vs. actual
- Pulling charge data for a custom invoicing or accounting integration

---

### `generate_shipping_label` — Get a printable label

**What it does:** Generates the shipping label for a manifested shipment and returns a PDF download link.

**When to use it:**
- Printing labels from a custom WMS or packing station UI
- Re-generating a label if the original was lost or damaged
- Automating label printing as part of a manifest workflow

---

## 4. Serviceability

### `check_serviceability` — Check if delivery is possible

**What it does:** Checks whether carriers can deliver between two pincodes, and returns expected delivery dates and pricing for each eligible carrier.

**What you need to provide:**
- Pickup pincode and delivery pincode
- Package weight and dimensions (length × width × height)
- Payment mode (COD or prepaid)

**What you get back:**
- List of serviceable carriers with their estimated delivery dates (EDD)
- Price per carrier (freight + applicable surcharges)
- Any carriers that cannot service the route, and why

**When to use it:**
- Before manifesting a shipment, verify coverage and get pricing
- Build a "which carrier is best for this order?" query into your checkout or WMS
- Let a support agent check EDD for a customer's location before promising a delivery date

---

## 5. Shipping Rules

### `list_shipping_rules` — View all rules

**What it does:** Returns a summary list of all shipping rules configured on your account — name, priority, carrier selection mode (cheapest/fastest/recommended/custom), and enabled/disabled status.

**When to use it:**
- Audit your current rule configuration
- Check whether a rule is enabled before troubleshooting a carrier selection issue
- Enumerate rules to show in a rules management UI

---

### `get_shipping_rule` — View a specific rule

**What it does:** Returns the full configuration of one shipping rule by its UUID — including all conditions (weight, order value, payment mode, pincode, zone) and the carrier priority order.

**When to use it:**
- Debug why a specific shipment used (or didn't use) a particular carrier
- Review the exact conditions on a rule before editing it
- Pull rule details to show in a detailed configuration view

---

## 6. Pricing & Rate Cards

### `get_rate_card` — Look up contracted rates

**What it does:** Returns your contracted carrier rates for a given combination of carrier, zone, service level, and weight slab.

**This is not a live quote** — it reflects your negotiated rate card, not a real-time pricing check for a specific shipment. For live pricing on a specific route, use `check_serviceability` instead.

**When to use it:**
- Answer "what does it cost to ship a 2kg parcel to Zone B with Carrier X?"
- Build a rate comparison table for internal planning
- Verify your rate card is set up correctly after a contract change

---

## 7. Reports

### `list_report_types` — See available report types

**What it does:** Returns a list of all report types you can generate — for example: shipment report, return report, weight discrepancy report, COD settlement report, invoice report, and more.

**When to use it:**
- Discover what downloadable data is available before calling `generate_report`
- Check the exact name/code of a report type to pass into the generate call

---

### `generate_report` — Create a downloadable report

**What it does:** Triggers report generation for the specified type and date range, and returns a download link (CSV or Excel) once the report is ready.

**Supported report types include:**
- Shipment report (all shipment details for a date range)
- Returns report
- Weight discrepancy report
- COD settlement report
- Invoice report

**When to use it:**
- Automate daily/weekly data exports to your data warehouse or BI tool
- Pull a COD settlement report to reconcile payments
- Download weight discrepancy data for carrier dispute management

---

## 8. Warehouses

### `list_warehouses` — View your warehouses

**What it does:** Returns all warehouses registered on your account, with their full address and contact details.

**When to use it:**
- Pull the pickup address to pre-fill a shipment creation form
- Verify warehouse details before raising a support ticket about a pickup issue
- Enumerate warehouses when building a multi-warehouse dispatch tool

---

## 9. COD Settlements

### `list_cod_settlements` — View COD payout transactions

**What it does:** Returns a paginated list of COD settlement transactions, filterable by date range. Each record shows the amount, settlement date, and associated shipments.

**When to use it:**
- Reconcile COD collections against your bank deposits
- Pull settlement data into your accounting system
- Investigate why a specific order's COD hasn't been settled yet

---

### `cod_settlement_metrics` — COD summary stats

**What it does:** Returns aggregate stats for your COD settlements — total amount collected, total amount settled, pending amount, and transaction counts.

**When to use it:**
- Get a quick view of outstanding vs. settled COD without paging through individual transactions
- Build a finance dashboard tile showing live COD liability

---

## 10. Invoices

### `list_invoices` — View billing invoices

**What it does:** Returns a paginated list of your Velocity Shipping billing invoices, filterable by date range and amount. Each record includes the invoice number, period, amount due, and payment status.

**When to use it:**
- Pull invoice data into your accounts payable system
- Find an invoice number for a finance team query
- Verify that an invoice has been paid

---

## 11. Wallet Recharges

### `list_wallet_recharges` — View wallet top-up transactions

**What it does:** Returns a list of wallet recharge transactions, filterable by status (success/pending/failed), payment gateway, and date range.

**When to use it:**
- Reconcile wallet balance with recharge history
- Investigate a recharge that shows as pending
- Pull recharge data for internal treasury reporting

---

### `get_wallet_recharge` — Get a specific recharge

**What it does:** Returns full details for one wallet recharge transaction by its ID — including amount, gateway, transaction reference, and status.

**When to use it:**
- Follow up on a specific recharge your finance team flagged
- Get the payment gateway reference for a chargeback or refund request

---

## 12. Weight Discrepancies

### `list_weight_discrepancies` — View carrier weight disputes

**What it does:** Returns weight discrepancy records raised by carriers — cases where the carrier's measured weight differs from the weight you declared. Filterable by status (open/accepted/disputed), search term, date range, and weight difference threshold.

**When to use it:**
- Review all open discrepancies before the dispute window closes
- Identify carriers that frequently raise discrepancies against your shipments
- Pull discrepancy data for bulk dispute processing

---

### `weight_discrepancy_summary` — Summary stats for discrepancies

**What it does:** Returns aggregate stats on your weight discrepancies — total count, total additional charge raised, counts by status (open/accepted/disputed).

**When to use it:**
- Get a quick view of your discrepancy exposure without paging through individual records
- Monitor whether the number of open discrepancies is growing
- Build a finance dashboard card showing pending carrier charges

---

## 13. VAS Subscriptions

### `list_vas_subscriptions` — View value-added service subscriptions

**What it does:** Returns a list of your active value-added service (VAS) subscriptions — for example, premium insurance, branded tracking pages, or other add-on services enabled on your account.

**When to use it:**
- Audit which VAS features are active on your account
- Verify a VAS subscription is enabled before building a feature that depends on it

---

## 14. Support Tickets

### `create_ticket` — Raise a support ticket

**What it does:** Creates a new support ticket with Velocity's shipping support team. You provide a subject and description; the ticket is filed under your account in Freshdesk.

**When to use it:**
- Raise a ticket for a shipment issue that can't be resolved through self-service
- Build an escalation flow in your internal ops tool that auto-files tickets for specific issue types
- Let a support bot raise a ticket on behalf of a customer who is unable to get through on chat

---

### `list_tickets` — View your support tickets

**What it does:** Returns a list of support tickets filed on your account, with status and summary.

**When to use it:**
- Check the status of a ticket you've already raised
- Pull open tickets into your ops dashboard to track pending issues
- Review ticket history before raising a duplicate

---

### `view_ticket` — Get full ticket details

**What it does:** Returns the complete details of a specific support ticket by its Freshdesk ticket ID — including all conversation threads, status, assignee, and resolution notes.

**When to use it:**
- Read the latest response from the support team on a ticket
- Pull the full thread to show a seller the status of their escalated issue

---

## 15. Account

### `get_client_details` — View your account details

**What it does:** Returns your full account profile, including:
- Brand name, contact email, phone number
- Current wallet balance
- GST number and TAN
- List of active carriers
- List of registered warehouses
- Terms & conditions acceptance status

**When to use it:**
- Pull your wallet balance to check before manifesting a large batch
- Verify your GST/TAN details before raising an invoice dispute
- Confirm which carriers are active on your account

---

### `get_callback_contact` — Get the callback contact number

**What it does:** Returns the stored callback phone number on your account — the number used for carrier and customer callbacks.

**When to use it:**
- Verify the callback number before raising an NDR reattempt
- Check the number is correct if customers are reporting they're not receiving carrier calls

---

## Quick Reference

### All 29 Tools at a Glance

| Tool | Category | What it does (one line) |
|------|----------|------------------------|
| `list_carriers` | Carriers | List all carriers available to your account |
| `get_shipment` | Shipments | Fetch full details of one shipment by ID or AWB |
| `list_shipments` | Shipments | Search and filter shipments by any field |
| `shipment_status_summary` | Shipments | Get shipment counts grouped by status |
| `ship_shipment` | Shipments | Manifest/book a shipment with a carrier |
| `reattempt_delivery` | Shipments | Request a reattempt for an NDR shipment |
| `return_to_origin` | Shipments | Initiate RTO for a shipment |
| `get_shipment_charges` | Shipments | Get carrier charges for a specific shipment |
| `generate_shipping_label` | Shipments | Get a PDF label download link |
| `check_serviceability` | Serviceability | Check coverage, EDD, and pricing between two pincodes |
| `list_shipping_rules` | Shipping Rules | List all configured shipping rules |
| `get_shipping_rule` | Shipping Rules | Get full details of one shipping rule |
| `get_rate_card` | Pricing | Look up contracted carrier rates by carrier/zone/weight |
| `list_report_types` | Reports | List all available downloadable report types |
| `generate_report` | Reports | Generate and download a report |
| `list_warehouses` | Warehouses | List registered warehouses with addresses |
| `list_cod_settlements` | COD Settlements | List COD settlement transactions |
| `cod_settlement_metrics` | COD Settlements | Get aggregate COD settlement stats |
| `list_invoices` | Invoices | List billing invoices |
| `list_wallet_recharges` | Wallet Recharges | List wallet top-up transactions |
| `get_wallet_recharge` | Wallet Recharges | Get details of a specific wallet recharge |
| `list_weight_discrepancies` | Weight Discrepancies | List carrier weight discrepancy records |
| `weight_discrepancy_summary` | Weight Discrepancies | Get summary stats for weight discrepancies |
| `list_vas_subscriptions` | VAS Subscriptions | List active value-added service subscriptions |
| `create_ticket` | Support Tickets | Raise a new support ticket |
| `list_tickets` | Support Tickets | List existing support tickets |
| `view_ticket` | Support Tickets | Get full details of a specific ticket |
| `get_client_details` | Account | Get account profile, wallet balance, carrier list |
| `get_callback_contact` | Account | Get the stored callback contact number |

---

## Need Help?

- **Email:** support.shipping@velocity.in
- **Vector chat:** Use Vector chat on your Velocity dashboard
- **Account Manager:** For advanced configurations

We're here to help you optimize your shipping!
