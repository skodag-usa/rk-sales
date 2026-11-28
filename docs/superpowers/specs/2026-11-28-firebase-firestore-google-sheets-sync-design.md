# Architecture Design: Firebase Firestore with 5-Minute Google Sheets Reporting Sync

**Date:** 2026-11-28  
**Status:** Approved  
**System:** RK Sales Web App (`Code.gs`, `Index.html`)  

---

## 1. Executive Summary

RK Sales currently operates as a Google Apps Script web app bound to a Google Spreadsheet. While Google Sheets reliably handles 300 entries/month, remote spreadsheet cell read/write RPCs introduce 500ms–1500ms latencies and script lock contention during peak concurrent entries.

This design introduces a **dual-layer architecture**:
1. **Operational Layer (Firebase Firestore):** Acts as the ultra-fast operational database for the web app, delivering **sub-30ms** reads and writes, real-time updates across devices, and built-in offline synchronization.
2. **Reporting Layer (Google Sheets / Excel):** Retains 100% of the existing Google Spreadsheet format (month-partitioned tabs `MMM-YYYY`, 32 columns, Excel formulas, and live `TOTAL` summary rows) for management reporting, pivot tables, and automated monthly emails.
3. **Synchronization Engine (5-Minute Background Trigger):** A time-driven Apps Script trigger batches and mirrors pending Firestore changes into the Google Sheet every 5 minutes, eliminating user-facing wait times while keeping spreadsheets fully up to date.

---

## 2. Goals & Non-Goals

### Goals
- **Instantaneous Web App UX:** Save and update response times under 30ms for sales representatives.
- **Zero-Wait Dashboard & Transactions:** Instant page transitions with zero cold-start delay.
- **Zero Compromise on Excel Reporting:** The Google Sheet remains 100% populated with month tabs, formulas (`=ROW()-1`, `=ROUND(...)`), and formatting for Excel downloads and email reports.
- **100% Free Tier Operation:** Operates cleanly within the **Firebase Spark (Free) plan** (50,000 reads/day, 20,000 writes/day) and Google Apps Script quotas.
- **Resilient & Idempotent Sync:** Network glitches or Sheet temporary lock errors will not lose data; pending records automatically retry on the next cycle.

### Non-Goals
- Replacing the Google Sheet entirely (Google Sheets remains the definitive record for reporting and accounting).
- Synchronous write-blocking to Google Sheets during order creation.
- Requiring paid cloud servers or Linux VPS hosting.

---

## 3. Architecture Overview

```mermaid
flowchart TD
    subgraph Client["Web Browser (Mobile & Desktop)"]
        UI["Index.html UI\n(Tailwind + Chart.js)"]
        FSDK["Firebase SDK\n(Client-side Persistence)"]
        UI <--> FSDK
    end

    subgraph Firebase["Cloud Firestore (Google Cloud)"]
        FS[("Firestore Database\nCollections: 'entries', 'users', 'lookups'\n(15-30ms Read/Write)")]
        FSDK <-->|"1. Instant Reads & Writes (20ms)"| FS
    end

    subgraph GoogleSheets["Google Sheets & Apps Script"]
        Trigger["Apps Script 5-Minute Trigger\n(syncPendingFirestoreEntries)"]
        Sheet[("Master Google Spreadsheet\n• Month Tabs (e.g. NOV-2026)\n• 32 Columns & Dynamic Formulas\n• Summary TOTAL Rows")]
        
        Trigger -->|"2. Query syncStatus == 'PENDING_SHEET_SYNC'"| FS
        Trigger -->|"3. Batch write rows & dynamic formulas"| Sheet
        Trigger -->|"4. Mark syncStatus = 'SYNCED'"| FS
    end

    subgraph Output["Reporting Output"]
        Sheet --> Reports["Excel Workbook, Pivot Tables & Email Reports"]
    end
```

---

## 4. Data Models & Firestore Collections

### 4.1 Collection: `entries`
Document ID is the client-generated `responseId` (e.g. `RK-1732750000000-4829`), guaranteeing idempotency.

| Field | Type | Description |
|---|---|---|
| `responseId` | string | Unique primary key (e.g. `RK-1732750000000-4829`) |
| `srNo` | number | Autoincremented serial number |
| `monthYear` | string | Normalized month-year tab (e.g. `NOV-2026`) |
| `month` | string | 3-letter month (e.g. `NOV`) |
| `year` | string | 4-digit year (e.g. `2026`) |
| `quarter` | string | Fiscal quarter (e.g. `Q3`) |
| `fy` | string | Fiscal year (e.g. `FY 26-27`) |
| `salesPerson` | string | Sales rep user code (e.g. `TK`, `RK`) |
| `partyName` | string | Customer / Party name |
| `region` | string | Region (e.g. `R - Pune`) |
| `poNo` | string | Purchase Order number |
| `poDate` | string | ISO date (`YYYY-MM-DD`) |
| `piNo` | string | Proforma Invoice number |
| `piDate` | string | ISO date (`YYYY-MM-DD`) |
| `invoiceNo` | string | Tax Invoice number |
| `invoiceDate` | string | ISO date (`YYYY-MM-DD`) |
| `productKeyword` | string | Product classification keyword |
| `productName` | string | Full product description |
| `poValue` | number | Total PO value |
| `productValue` | number | Net product sales value |
| `freightCharges` | number | Freight charge amount |
| `gstValue` | number | 18% GST value |
| `totalValue` | number | Total gross value (`productValue + freight + gst`) |
| `commissionType` | string | Type: `P`, `F`, `P + F`, `P + P`, or multi-part combo |
| `commissionPct` | number | Primary commission percentage rate (e.g. `0.05`) |
| `commissionFixed` | number | Fixed commission amount |
| `commissionVal` | number | Percentage-based commission amount |
| `totalCommission` | number | Total commission payable |
| `commissionParts` | array | Detailed multi-commission part allocation array |
| `paymentTerms` | string | Payment terms (e.g. `30 Days`) |
| `paymentStatus` | string | `PENDING`, `RCD`, or custom status |
| `wbBilling` | string | WB billing reference |
| `remark` | string | General remarks (contains `[DELETED]` on soft delete) |
| `accountsRemark` | string | Accounts department remarks |
| `revisit` | boolean | Follow-up revisit flag |
| `isDeleted` | boolean | Soft delete indicator |
| `syncStatus` | string | `"PENDING_SHEET_SYNC"` or `"SYNCED"` |
| `sheetSyncedAt` | timestamp | Timestamp when synced to Google Sheet |
| `createdAt` | timestamp | Creation timestamp |
| `updatedAt` | timestamp | Last update timestamp |

### 4.2 Collection: `users`
Document ID is the user code (`TK`, `RK`, `ADMIN`, etc.).
- `code`: string (uppercase)
- `name`: string
- `role`: string (`ADMIN` or `SALES`)
- `pinHash`: string (SHA-256 salted hash)
- `email`: string
- `active`: boolean

### 4.3 Collection: `lookups`
- Document `regions`: `{ items: ["R - Pune", "N - Pune", "MP", "WB"] }`
- Document `parties`: `{ items: ["Acme Corp", "Tata Steel", ...] }`

### 4.4 Firestore Composite Indexes
1. `entries`: `syncStatus` ASC + `updatedAt` ASC (for 5-min sync engine)
2. `entries`: `monthYear` ASC + `isDeleted` ASC + `createdAt` DESC (for Transactions view)
3. `entries`: `fy` ASC + `isDeleted` ASC (for Dashboard KPI aggregation)

---

## 5. The 5-Minute Sync Engine (`Code.gs`)

### 5.1 Trigger Configuration
Google Apps Script time-driven trigger configured via `setupFirestoreSyncTrigger()`:
```javascript
ScriptApp.newTrigger('syncPendingFirestoreEntries')
  .timeBased()
  .everyMinutes(5)
  .create();
```

### 5.2 Synchronization Algorithm
1. **Query Pending Records:** The sync engine queries Firestore via REST API:
   `GET /v1/projects/{projectId}/databases/(default)/documents:runQuery`
   `where: syncStatus == "PENDING_SHEET_SYNC"`
2. **Short-Circuit on Zero Entries:** If no records are pending, exit in <200ms with zero spreadsheet RPCs.
3. **Partition by Month Sheet:** Group pending records by `monthYear` (e.g. `NOV-2026`, `DEC-2026`).
4. **Targeted Sheet Batch Write:**
   - Retrieve or create month tab via `getMonthSheet_(ss, monthYear)`.
   - Remove live summary row before writing.
   - For each entry:
     - Check if row exists (`findRow_(sheet, responseId)`).
     - If existing: update row in-place via `upsert_`.
     - If new: append row via `upsert_`.
     - Set dynamic Excel formulas:
       - Col 1: `=ROW()-1`
       - Col 17: `=ROUND((O{r}+P{r})*0.18, 2)`
       - Col 18: `=ROUND(O{r}+P{r}+Q{r}, 2)`
       - Col 22 & 23: Commission formulas matching `commissionType`
     - If `isDeleted == true`: append `[DELETED]` to Remark (Col 27), set line-through formatting, and mute text color.
   - Recompute live summary `TOTAL` row (`updateMonthSheetSummaryRow_`).
5. **Mark Synced in Firestore:**
   Send batch update to Firestore marking all successfully processed documents:
   `{ syncStatus: "SYNCED", sheetSyncedAt: new Date().toISOString() }`
6. **Error Handling & Retry:**
   If any sheet write fails, affected records retain `PENDING_SHEET_SYNC` and retry on the next 5-minute cycle without losing data.

---

## 6. Frontend Integration (`Index.html`)

### 6.1 SDK Loading & Offline Persistence
```html
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore-compat.js"></script>
```
Client persistence enabled on startup:
```javascript
firebase.initializeApp(FIREBASE_CONFIG);
const db = firebase.firestore();
db.enablePersistence({ synchronizeTabs: true }).catch(console.warn);
```

### 6.2 Instant Write Flow
When a user clicks **Save Entry**:
1. Form values are validated client-side (including allocation checks).
2. Document payload is constructed with `syncStatus: "PENDING_SHEET_SYNC"` and `updatedAt: firebase.firestore.FieldValue.serverTimestamp()`.
3. `db.collection('entries').doc(id).set(payload, { merge: true })` executes in **~20ms**.
4. Toast notification immediately confirms **"Order saved successfully!"**.
5. Form resets and local UI updates instantly without blocking.

### 6.3 Real-Time Dashboard & Transactions
- When viewing the Dashboard, Firestore queries return instantly from memory/cache.
- Real-time snapshots (`onSnapshot`) can optionally be attached to notify admins immediately when a new entry is submitted from the field.

---

## 7. Migration & Rollout Plan

1. **Phase 1: Firebase Project Provisioning (No-Code Setup)**
   - Create free Firebase project ("RK Sales").
   - Enable Cloud Firestore in Production Mode.
   - Configure Security Rules for sales vs admin roles.
2. **Phase 2: Initial Historical Data Seed**
   - Run one-off script `migrateSheetsToFirestore(ss)` in `Code.gs` to read all existing monthly tabs and bulk-upload them into Firestore with `syncStatus: "SYNCED"`.
3. **Phase 3: Deploy 5-Minute Sync Engine in `Code.gs`**
   - Add Firestore REST credentials to `PropertiesService`.
   - Deploy `syncPendingFirestoreEntries` and activate 5-minute trigger.
4. **Phase 4: Activate Firestore in `Index.html`**
   - Add Firebase config and toggle `USE_FIRESTORE = true`.
   - Verify instant save, dashboard rendering, and 5-minute sheet synchronization.
5. **Phase 5: Verification & Audit**
   - Verify all existing Excel formulas, summary rows, and email reports continue running identically.
