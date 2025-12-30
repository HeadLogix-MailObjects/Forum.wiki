# Standard Operating Procedure (SOP)
## Mailing Preparation and Processing

**Document Type:** Operator SOP  
**Applies To:** Mailobject Preparing system & Quadient Inserting, Sorting Operations  
**Effective Date:** 12/29/2025  
**Revision:** 1.2

---

## 1. Purpose

This SOP defines the standardized process for preparing, processing, and dispatching mailings using Mailobject system and the Quadient inserting and sorting system. It ensures consistent operations, accurate mail piece identification, proper container preparation, and compliance with USPS mailing requirements.

---

## 2. Scope

This procedure applies to all mailing preparation and processing activities performed on the Mailobject & the Quadient system, including job loading, container handling, presorting verification, and mailing closure.

---

## 3. Definitions

### 3.1 Mailing
A **Mailing** is a complete shipment consisting of all mail pieces prepared for dispatch as a single unit, including both completed and in-progress pieces. A mailing must remain open until all processing is complete.

### 3.2 Batch
A **Batch** is a grouping of jobs scheduled for processing on the Quadient system that share the same mail classification. A batch may include jobs from different mail owners.

### 3.3 Job
A **Job** represents a defined set of mail pieces processed as a unit. Each job belongs to one specific mail owner.

### 3.4 Mail Owner
A **Mail Owner** is the client or entity that owns the mail pieces contained within a job.

### 3.5 Job Status
- **Pending** – Job not yet loaded to the machine
- **Processing** – Job actively being processed
- **Completed** – Job processing finished

### 3.6 Mail Piece ID (Mail-ID)
Each mail piece has a unique Mail-ID: **9-digit MID – 6-digit Serial Number**. MID is the same for all pieces of the same classification and mail owner. Serial numbers are sequential within the job.

### 3.7 Mail-ID Usage
Printed above the barcode and recipient info, Mail-ID is used to identify, search, and verify individual pieces during processing.

---

## 4. Mailing Control Rules

1. Mailing includes all completed and in-progress jobs.
2. Mailing must not be closed while any job is in Processing status.
3. Mailing closure permitted only after all jobs are Completed.

---

## 5. Batch & Job List Management

### 5.1 Batch Composition Rules
- Single classification per batch
- Jobs may belong to different mail owners

### 5.2 Batch & Job List Review
- Incoming jobs waiting to be loaded
- Jobs part of the active mailing
- List refreshes every 10 minutes

### 5.3 Job Status Handling
- Processing/Completed: part of active mailing
- Pending: may or may not be included; carry forward to next mailing if not loaded

---

## 6. Container Capacity Rules (USPS)
1. Governed by physical size, mail thickness, and weight
2. No overfilling

---

## 7. Default Container Assignment
- Single-piece containers by default
- Consolidation/splitting requires operator action
- One open container per classification; others marked Full

---

## 8. Letter Tray Handling (1 ft, 2 ft, EMM)
- Fill to physical capacity once minimum sort volume is met
- Do not overfill

---

## 9. Flats, Parcels, and Working Containers

### 9.1 Flat Trays (Tubs)
- Large envelopes, catalogs, magazines
- Filled to capacity or 50 pieces (where applicable)
- Max weight 70 lbs

### 9.2 Sacks (Bags)
- Parcels, non-machinable, residual mail
- PMOD sacks require labels
- Max weight 70 lbs

| Type      | Max Linear Footage | Typical Piece Range (Max) | Key Use |
|-----------|------------------|---------------------------|---------|
| Tray 1FT  | 1 foot (approx.) | 350 – 500 pieces         | Used to finish out a presort level when a 2-foot tray isn't full. **Must not exceed 70 pounds** |
| Tray 2FT  | 2 foot (approx.) | 700 – 1,000 pieces       | Must be used when there is enough mail to fill it to minimize the total tray count. **Must not exceed 70 pounds** |
| Tray EMM  | 2 foot (approx.) | 700 – 1,000 pieces       | Used for **EMM (Extended Mail Machineable)** letters, which are taller than standard letters (e.g., up to 6-1/8 inches high). **Must not exceed 70 pounds** |

---

## 10. Presorting Checklist Review
- Open when job enters Processing
- Review after each job
- Reprint if changes detected

---

## 11. Procedure: Splitting a Full Container
1. Open container
2. Mark Full
3. Search pieces (Mail-ID)
4. Select pieces
5. Select destination container
6. Click Move

---

## 12. Mailing Closure Checklist
- All jobs Completed
- No jobs in Processing
- Containers correct and marked
- Presorting Checklist reviewed and printed
- No Item remained in Presorting Checklist
- No Pending jobs remain
---

## 13. Mailing Closure and Dispatch
1. Verify checklist
2. Finalize and Submit Mailing in system
3. Release for dispatch

| Mail Type | Is Automated? | Rate Name     | Using Tray | Minimum | Overflow Rule                                |
|-----------|---------------|---------------|------------|---------|---------------------------------------------|
| LETTER    | Y             | 5D            | Optional   | 150     | One less than Full Tray is Permitted        |
| LETTER    | Y             | AADC          | Optional   | 150     | One less than Full Tray is Permitted        |
| LETTER    | Y             | MIXED ADDC    | **Required** | N/A   | One less than Full Tray is Permitted        |
| LETTER    | N             | AADC ORIGIN   | **Required** | N/A   | One less than Full Tray is Permitted        |
| LETTER    | N             | AADC          | **Required** | Full Tray | **Less than Full Tray is NOT Permitted** |
| LETTER    | N             | MIXED AAADC   | **Required** | N/A   | One less than Full Tray is Permitted        |
| FLAT      | Y             | 5D            | Optional   | 50      | One less than Full Tray is Permitted        |
| FLAT      | Y             | 3D            | Optional   | 50      | One less than Full Tray is Permitted        |
| FLAT      | Y             | ADC           | Optional   | 50      | One less than Full Tray is Permitted        |
| FLAT      | Y             | MIXED ADC     | **Required** | N/A   | One less than Full Tray is Permitted        |
| FLAT      | N             | 5D            | Optional   | 50      | **Less than Full Tray is NOT Permitted**    |
| FLAT      | N             | 3D            | Optional   | 50      | **Less than Full Tray is NOT Permitted**    |
| FLAT      | N             | ADC           | Optional   | 50      | One less than Full Tray is Permitted        |
