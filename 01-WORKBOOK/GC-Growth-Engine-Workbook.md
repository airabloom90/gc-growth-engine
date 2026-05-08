# GC Growth Engine — Master Business Workbook
### 17-Tab Spreadsheet Guide
**MattBeth Construction / BuildSmart Academy | FL CGC #1509042**

---

## Overview

This workbook is your single command center for running a general contracting business. It replaces scattered spreadsheets, memory, and text chains with one organized system. Designed for Google Sheets or Microsoft Excel.

**Setup:** Download the template, open in Google Sheets, go to the Settings tab first, fill in your company info — every other tab pulls from it.

---

## Tab 1 — SETTINGS
**Purpose:** Central business configuration. All other tabs reference this data automatically.

**Columns / Fields:**
- Company Name
- License Number (CGC/CBC)
- Owner Name
- Business Address
- Phone Number
- Email Address
- Website
- Default Overhead Rate (%)
- Default Profit Margin (%)
- Default Labor Rate ($/hr)
- Insurance Policy Number
- Insurance Expiry Date
- Bond Number (if applicable)
- State Registration Number
- Workers Comp Carrier
- General Liability Carrier
- Fiscal Year Start Month
- Logo URL (for letterhead exports)

**Usage:** Fill this tab once. Formulas across other tabs will auto-pull company info for reporting headers.

---

## Tab 2 — JOB PIPELINE
**Purpose:** Track every active lead and project from first contact through close.

**Columns:**
| Column | Description |
|---|---|
| Job ID | Auto-generated (J-001, J-002…) |
| Client Name | Primary contact |
| Property Address | Project location |
| Job Type | New build / Reno / Addition / Repair |
| Lead Source | Referral / Website / Frank AI / Social |
| Date Contacted | Initial outreach date |
| Estimated Value | Rough project value |
| Proposal Sent Date | When estimate was delivered |
| Follow-Up Date | Next scheduled contact |
| Stage | Lead / Quoted / Negotiating / Won / Lost |
| Win Probability (%) | Your gut feel, 0–100 |
| Notes | Any critical context |

**Key Formulas:**
- Weighted pipeline value: `=SUMPRODUCT(EstimatedValue * WinProbability)`
- Count by stage: `=COUNTIF(Stage_Range, "Won")`

**Color Coding:**
- 🟢 Green: Won
- 🟡 Yellow: Active negotiation
- 🔴 Red: Stalled >14 days
- ⚪ Gray: Lost

---

## Tab 3 — ESTIMATE TRACKER
**Purpose:** Track every estimate sent — status, value, follow-up cadence.

**Columns:**
| Column | Description |
|---|---|
| Estimate # | Linked to Job ID |
| Client Name | — |
| Project Address | — |
| Date Sent | — |
| Estimate Value | Total estimated contract |
| Markup % | Applied overhead + profit |
| Status | Pending / Approved / Rejected / Revised |
| Follow-Up 1 | Date + method |
| Follow-Up 2 | Date + method |
| Decision Date | When client decided |
| Win/Loss | — |
| Reason Lost | Competitor / Price / Scope / No response |

**Metrics auto-calculated at top:**
- Total estimates sent (month)
- Total value quoted
- Win rate (%)
- Average estimate value
- Average days to decision

---

## Tab 4 — JOB COST BUDGET
**Purpose:** Budget vs. actual tracking for every active job. Catch overruns early.

**Layout:** One row per cost category. Columns track Budget, Actual, Variance, and % over/under.

**Categories tracked:**
- Demolition
- Site Prep / Earthwork
- Concrete & Masonry
- Framing (Labor + Material)
- Roofing (Labor + Material)
- Windows & Doors
- Electrical (Labor + Material)
- Plumbing (Labor + Material)
- HVAC (Labor + Material)
- Insulation
- Drywall (Labor + Material)
- Flooring (Labor + Material)
- Cabinets & Millwork
- Painting (Labor + Material)
- Trim & Finish
- Landscaping
- Permits & Fees
- Subcontractor Costs (linked to Sub Log)
- Materials Overrun Buffer (5%)
- Contingency (10%)

**Summary Row:**
- Total Budget | Total Actual | Total Variance | Margin % Remaining

**Color alert:** Red row = >10% over budget on any line item.

---

## Tab 5 — LABOR TRACKER
**Purpose:** Track labor hours by worker, by job, by week. Catch scope bleed.

**Columns:**
| Column | Description |
|---|---|
| Worker Name | Employee or day labor |
| Role | Superintendent / Carpenter / Laborer / Foreman |
| Job ID | Which job |
| Week Start Date | Monday of work week |
| Mon–Sun Hours | Daily hours by day |
| Total Hours | Auto sum |
| Rate ($/hr) | From Settings or overridden |
| Total Labor Cost | Hours × Rate |
| Budgeted Hours | From Job Cost Budget |
| Variance | Actual vs. budget |

**Bottom summary:**
- Total labor spend by job
- Total labor hours by worker (month)
- Avg cost per hour by role

---

## Tab 6 — MATERIALS LOG
**Purpose:** Track every material order from PO to delivery to cost.

**Columns:**
| Column | Description |
|---|---|
| PO Number | Internal purchase order |
| Job ID | Which project |
| Vendor | Supplier name |
| Item Description | What was ordered |
| Quantity | Units ordered |
| Unit | Each / LF / SF / CY / Ton |
| Unit Cost | Price per unit |
| Total Cost | Auto-calculated |
| Order Date | When ordered |
| Expected Delivery | — |
| Actual Delivery | — |
| Received By | Who signed |
| Invoice # | Vendor invoice reference |
| Paid? | Yes / No |
| Notes | Damage, short delivery, substitutions |

**Summary:** Total materials spend by job, by vendor, by month.

---

## Tab 7 — SUBCONTRACTOR LOG
**Purpose:** Master directory of all subs — who you've used, their rates, insurance status, and performance.

**Columns:**
| Column | Description |
|---|---|
| Company Name | — |
| Contact Name | Primary person |
| Phone | — |
| Email | — |
| Trade | Electrical / Plumbing / Roofing / etc. |
| License # | Their state license |
| Insurance COI on File? | Yes / No |
| COI Expiry Date | — |
| W9 on File? | Yes / No |
| Default Rate | $/hr or lump sum note |
| Jobs Worked | Count (linked) |
| Avg Quality Rating | 1–5 stars (your notes) |
| Would Re-Hire? | Yes / No / Conditional |
| Notes | Issues, specialties, preferences |

---

## Tab 8 — CHANGE ORDERS
**Purpose:** Document every scope change with a paper trail. No verbal COs.

**Columns:**
| Column | Description |
|---|---|
| CO Number | CO-001, CO-002… |
| Job ID | — |
| Date Issued | — |
| Description | What changed and why |
| Requested By | Client / Architect / GC |
| Labor Cost | Added labor |
| Material Cost | Added materials |
| Sub Cost | Added subcontractor cost |
| Overhead & Profit | Auto-calculated at set % |
| Total CO Value | Sum |
| Client Approved Date | Signed approval date |
| Method of Approval | Wet signature / DocuSign / Email |
| Status | Pending / Approved / Disputed / Rejected |
| Running Contract Total | Original + all approved COs |

---

## Tab 9 — DRAW SCHEDULE
**Purpose:** Track payment milestones for every job. Know what's owed, what's collected, and what's at risk.

**Columns:**
| Column | Description |
|---|---|
| Job ID | — |
| Client Name | — |
| Contract Value | Original |
| Draw # | 1 through N |
| Milestone Description | "Foundation complete" / "Rough-in" / etc. |
| Draw Amount | $ |
| % of Contract | Auto-calculated |
| Scheduled Date | When draw is due |
| Invoice Sent Date | — |
| Payment Received Date | — |
| Days Outstanding | Auto-calculated |
| Balance Remaining | Auto-calculated |

**Alerts:**
- 🔴 Red: Payment >14 days past scheduled date
- 🟡 Yellow: 7–14 days out

---

## Tab 10 — CASH FLOW
**Purpose:** Monthly money in vs. money out. This is your financial heartbeat.

**Layout:** One column per month (Jan–Dec). Two sections: Inflows and Outflows.

**Inflows:**
- Draw payments received (by job)
- Retainage released
- Other income

**Outflows:**
- Subcontractor payments
- Materials purchases
- Labor payroll
- Equipment rentals
- Permits & fees
- Insurance premiums
- Overhead (rent, utilities, software)
- Loan payments
- Owner's draw

**Summary rows:**
- Net Cash (Inflows − Outflows)
- Cumulative Cash Position
- Target Cash Reserve (3 months overhead)
- Cash Position vs. Target

---

## Tab 11 — P&L SUMMARY
**Purpose:** Profit and loss by month and year-to-date. Know your numbers.

**Sections:**

**Revenue:**
- Gross Revenue (all billings)
- Less: Retainage Held
- Net Revenue Recognized

**Cost of Goods Sold (COGS):**
- Direct Labor
- Materials
- Subcontractors
- Equipment
- Permits
- Total COGS

**Gross Profit:**
- = Net Revenue − COGS
- Gross Margin %

**Operating Expenses:**
- Insurance
- Marketing
- Software & Tools
- Office / Administrative
- Professional Fees (legal, accounting)
- Vehicle & Travel
- Education & Training
- Total OpEx

**Net Profit:**
- = Gross Profit − OpEx
- Net Margin %
- Owner's Compensation (separate line)
- True Profit After Owner Pay

---

## Tab 12 — CLIENT CONTACT LIST
**Purpose:** CRM-lite for every client relationship.

**Columns:**
| Column | Description |
|---|---|
| Client Name | — |
| Company (if any) | — |
| Phone | — |
| Email | — |
| Property Address | — |
| Job Type | — |
| Project Status | Active / Complete / Lead |
| Contract Value | — |
| Referral Source | How they found you |
| Last Contact Date | — |
| Next Follow-Up | — |
| Satisfaction Rating | 1–5 |
| Referrals Given | Count |
| Notes | Personal details, preferences, flags |
| Do Not Contact | Yes / No |

---

## Tab 13 — VENDOR / SUPPLIER LIST
**Purpose:** Preferred vendor directory with pricing, account numbers, and contact info.

**Columns:**
| Column | Description |
|---|---|
| Vendor Name | — |
| Category | Lumber / Concrete / Electrical / Plumbing / etc. |
| Account # | Your account number with them |
| Primary Contact | Name |
| Phone | — |
| Email | — |
| Address | Warehouse/branch location |
| Credit Limit | If applicable |
| Payment Terms | Net 30 / COD / etc. |
| Avg Lead Time | Days from order to delivery |
| Quality Rating | 1–5 |
| Preferred? | Yes / No |
| Notes | Pricing quirks, delivery windows, contacts |

---

## Tab 14 — PERMIT TRACKER
**Purpose:** Never lose track of a permit again.

**Columns:**
| Column | Description |
|---|---|
| Permit # | Issued number |
| Job ID | — |
| Project Address | — |
| Municipality | City / County |
| Permit Type | Building / Electrical / Plumbing / Mechanical / Roofing |
| Date Applied | — |
| Date Issued | — |
| Expiration Date | — |
| Inspector Name | Assigned inspector (if known) |
| Inspection Stages | Rough / Framing / Final |
| Next Inspection Date | — |
| Pass / Fail | Each stage |
| Notes | Comments, re-inspection requirements |
| CO Issued? | Certificate of Occupancy |

**Alert:** 🔴 Red = permit expires within 30 days, not yet renewed.

---

## Tab 15 — INSURANCE & LICENSE TRACKER
**Purpose:** Never let coverage or your license lapse.

**Columns:**
| Column | Description |
|---|---|
| Document Type | GL / Workers Comp / CGC License / Bond / Auto / Umbrella |
| Carrier / Issuing Body | — |
| Policy / License # | — |
| Coverage Amount | — |
| Effective Date | — |
| Expiration Date | — |
| Premium Amount | Annual cost |
| Agent Name | — |
| Agent Phone | — |
| Renewal Lead Time | Days before expiry to start renewal |
| Alert Date | Auto: Expiry − Lead Time |
| Status | Active / Expiring / Lapsed |

**Critical:** Set calendar reminders from the Alert Date column. Do not rely on the carrier to notify you.

---

## Tab 16 — EQUIPMENT LOG
**Purpose:** Track everything you own, its condition, and maintenance schedule.

**Columns:**
| Column | Description |
|---|---|
| Equipment Name | — |
| Type | Vehicle / Power Tool / Heavy Equipment / Trailer |
| Make / Model | — |
| Year | — |
| Serial / VIN | — |
| Purchase Date | — |
| Purchase Price | — |
| Current Value | Estimated |
| Location | Shop / Job site / Storage |
| Assigned To | — |
| Last Service Date | — |
| Next Service Due | Miles or date |
| Service Type | Oil change / Inspection / Calibration |
| Repair History | Running notes |
| Insurance / Reg Expiry | — |

---

## Tab 17 — KPI DASHBOARD
**Purpose:** At-a-glance health check. Your weekly 5-minute review.

**Auto-calculated metrics (pulled from other tabs):**

**Revenue:**
- Revenue This Month (actual vs. target)
- Revenue YTD
- Avg Job Value
- Pipeline Value (weighted)

**Profitability:**
- Gross Margin % (this month)
- Net Margin % (this month)
- Best-performing job type by margin

**Operations:**
- Active jobs (count)
- Jobs in permit stage
- Open change orders (count + value)
- Estimates pending decision

**Collections:**
- AR aging: 0–30 / 31–60 / 61–90 / 90+ days
- Total outstanding receivables
- Longest outstanding invoice (days)

**People:**
- Active subcontractors (count)
- Subs with expired COI (alert)
- Total labor hours this month

**Win Rate:**
- Estimates sent (month)
- Win rate % (rolling 90 days)
- Avg days from quote to decision

---

## Setup Instructions

1. Make a copy of the Google Sheet (or download as .xlsx)
2. Start on Tab 1 (Settings) — fill in all company info
3. Tabs 2–4: Enter your current active jobs and estimates
4. Tabs 5–9: Use for your next new job from day one
5. Tab 10–11: Update monthly after reconciling with your bookkeeper/QuickBooks
6. Tabs 12–16: Batch-enter existing data over your first two weeks
7. Tab 17 (KPI Dashboard): Review every Monday morning. 5 minutes. Don't skip it.

**Pro tip:** Color-code each job a unique color across all tabs. Makes cross-referencing instant.

---

*Part of the GC Growth Engine | BuildSmart Academy | FL CGC #1509042*
*Questions? Text Matthias: +1 (954) 303-4363*
