# Standard Operating Procedure (SOP)
## Mailing Preparation and Processing

| Field | Details |
| :--- | :--- |
| **Document Type** | 🛠️ Operator SOP |
| **Applies To** | Mailobject Preparing System & Quadient Inserting/Sorting Operations |
| **Effective Date** | **12/29/2025** |
| **Written by** | Ali Sabzali |
| **Revision** | `1.2` |

---

## 🟢 1. Purpose
This SOP defines the standardized process for preparing, processing, and dispatching mailings using the **Mailobject system** and the **Quadient inserting/sorting system**. It ensures consistent operations, accurate mail piece identification, proper container preparation, and strict compliance with **USPS mailing requirements**.

---

## 🔍 2. Scope
This procedure applies to all mailing preparation and processing activities performed on the Mailobject and Quadient systems, including:
* Job loading and batch management.
* Container handling and physical capacity verification.
* Presorting verification and final mailing closure.

---

## 📘 3. Definitions

<details>
<summary><b>Click to expand Terminology (Mailing, Batch, Job)</b></summary>

### 3.1 Mailing
A complete shipment consisting of all mail pieces prepared for dispatch as a single unit (completed and in-progress). **A mailing must remain open until all processing is complete.**

### 3.2 Batch
A grouping of jobs scheduled for processing on the Quadient system that share the same mail classification. A batch may include jobs from different mail owners.

### 3.3 Job
A defined set of mail pieces processed as a unit. Each job belongs to a specific **Mail Owner** (the client/entity).

### 3.4 Job Status
* ⚪ **Pending** – Job not yet loaded to the machine.
* 🔵 **Processing** – Job actively being processed.
* 🟢 **Completed** – Job processing finished.

### 3.5 Mail-ID (Unique Identifier)
Each mail piece has a unique **9-digit MID – 6-digit Serial Number**. 
* **Usage:** Printed above the barcode. Used to identify, search, and verify individual pieces.

</details>

---

## ⚙️ 4. Mailing Control Rules

> [!IMPORTANT]
> **CRITICAL RULE:** Mailing closure is permitted **ONLY** after all jobs are **Completed**. A Mailing must **NOT** be closed while any job is in "Processing" status.

1. Mailing includes all completed and in-progress jobs.
2. Ensure all containers are correctly marked before closure.

---

## 🗂️ 5. Batch & Job List Management

### 5.1 Composition
* Single classification per batch.
* Jobs may belong to different mail owners.

### 5.2 List Review
* **Frequency:** The list refreshes every **10 minutes**.
* **Pending Jobs:** These may be carried forward to the next mailing if not loaded.

---

## 📦 6. Container Capacity Rules (USPS)

<details>
<summary><b>View Tray Specifications & Weight Limits</b></summary>

### 6.1 General Handling
* Governed by physical size, mail thickness, and weight.
* **No overfilling.**
* One open container per classification; others must be marked **Full**.

### 6.2 Letter Tray Handling (1ft, 2ft, EMM)
| Type | Max Linear Footage | Typical Piece Range | Key Use / Constraint |
| :--- | :--- | :--- | :--- |
| **Tray 1FT** | 1 Foot | 350 – 500 | Finish out a presort level. **Max 70 lbs** |
| **Tray 2FT** | 2 Feet | 700 – 1,000 | Maximize volume per tray. **Max 70 lbs** |
| **Tray EMM** | 2 Feet | 700 – 1,000 | For EMM letters (up to 6-1/8"). **Max 70 lbs** |

### 6.3 Flats, Parcels, and Sacks
* **Flat Trays (Tubs):** Large envelopes/catalogs. Filled to capacity or 50 pieces. Max 70 lbs.
* **Sacks (Bags):** Parcels and residual mail. **PMOD sacks require labels.** Max 70 lbs.

</details>

---

## 📋 7. Procedure: Splitting a Full Container
When a container reaches capacity, follow these steps to split:
1.  **Open** the container in the system.
2.  Mark it as **Full**.
3.  **Search** for specific pieces using the **Mail-ID**.
4.  **Select** the pieces to be moved.
5.  Select the **Destination** container.
6.  Click **Move**.

---

## 🚀 8. Mailing Closure & Dispatch

<details>
<summary><b>View Final Checklist & Rate Requirements Matrix</b></summary>

### 8.1 Pre-Closure Checklist
- [ ] All jobs are **Completed**.
- [ ] No jobs are in **Processing** status.
- [ ] Containers are correctly marked.
- [ ] Presorting Checklist reviewed and printed.
- [ ] No **Pending** jobs remain that should have been loaded.

### 8.2 Mail Rate & Overflow Matrix
| Mail Type | Automated | Rate Name | Tray Requirement | Min Volume | Overflow Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LETTER** | ✅ Y | 5D | Optional | 150 | One less than full tray permitted |
| **LETTER** | ✅ Y | AADC | Optional | 150 | One less than full tray permitted |
| **LETTER** | ✅ Y | MIXED AADC | **Required** | N/A | One less than full tray permitted |
| **LETTER** | ❌ N | AADC ORIGIN | **Required** | N/A | One less than full tray permitted |
| **LETTER** | ❌ N | AADC | **Required** | Full Tray | **NOT permitted** |
| **LETTER** | ❌ N | MIXED AADC | **Required** | N/A | One less than full tray permitted |
| **FLAT** | ✅ Y | 5D | Optional | 50 | One less than full tray permitted |
| **FLAT** | ✅ Y | 3D | Optional | 50 | One less than full tray permitted |
| **FLAT** | ✅ Y | ADC | Optional | 50 | One less than full tray permitted |
| **FLAT** | ✅ Y | MIXED ADC | **Required** | N/A | One less than full tray permitted |
| **FLAT** | ❌ N | 5D | Optional | 50 | **NOT permitted** |
| **FLAT** | ❌ N | 3D | Optional | 50 | **NOT permitted** |
| **FLAT** | ❌ N | ADC | Optional | 50 | **NOT permitted** |
| **FLAT** | ❌ N | MIXED ADC | **Required** | N/A | One less than full tray permitted |

</details>

### 8.3 Final Submission Steps
1. **Verify** checklist accuracy.
2. **Finalize and Submit** mailing in the system.
3. **Release** for physical dispatch.

---
### Screen Shot Sample
<img width="1050" height="662" alt="image" src="https://github.com/user-attachments/assets/4952c9a1-5c2f-45fa-8385-acf20a04c914" />
