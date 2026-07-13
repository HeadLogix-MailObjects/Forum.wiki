# 📋 USPS Mailing Requirements & Technical Notices

---

### 🏛️ 1. Essential Prerequisites

> [!IMPORTANT]
> **Permit Imprint Registration**
> Docufree or Headlogix must provide a **company permit imprint number** for an **MSP CRID** under their own USPS gateway account. This is a mandatory requirement for system integration.

---

### 📦 2. Processing Categories & Logistics

<details open>
<summary><b>2.1 USPS Container Type Matrix</b></summary>

| Mail Class | Processing Category | USPS Container Type |
| :--- | :--- | :--- |
| **First-Class Mail** | Letter-size | Letter tray (with sleeve) |
| | Flat-size | Flat tray (with green lid) |
| | Parcel | Sack (Green) |
| **Priority Mail** | All Categories | Sack (Orange) |
| **Periodicals** | Letter-size | Letter tray (with sleeve) |
| | Flats/Parcels | Sack (Brown) |
| **Standard Mail** | Letter-size | Letter tray (with sleeve) |
| | Flat/Parcel | Sack (White) |

</details>

#### **2.2 Minimum Volume Requirements**
To qualify for commercial permit imprint discounts, the entire mailing must meet the following piece counts:
* **First-Class Mail:** 500 pieces (200 for single-piece fallback).
* **USPS Marketing Mail™:** 200 pieces (or 50 lbs).
* **Bound Printed Matter:** 300 pieces.
* **Parcel Select:** 50 pieces.

---

### ⚙️ 3. Presort & Automation Standards

> [!NOTE]
> **Presort Logic:** Presort must be performed sequentially from the **finest level (5-Digit)** to the **highest level (Mixed ADC)**. Each level must be exhausted before moving to the next.

#### **3.1 Automation vs. Machinable**
* **Automation:** Requires 100% barcoding with an **Intelligent Mail barcode (IMb)** and correct delivery point routing.
* **Machinable:** Must meet specific USPS physical standards for automated sorting equipment.

#### **3.2 Presort Level Hierarchy**
1.  **5-Digit:** Pieces sharing the same 5-digit ZIP.
2.  **3-Digit:** Pieces sharing the first 3 digits of the ZIP.
3.  **ADC / AADC:** Pieces sharing an Area Distribution Center.
4.  **Mixed ADC:** The final catch-all level for residual mail.

---

### 🔄 4. Address Accuracy & Move-Update



<details>
<summary><b>4.1 ACS (Address Correction Service) - Preferred for Billing</b></summary>

* **OneCode ACS:** Efficient and low-cost; uses the IMb.
* **Full-Service ACS:** Lowest fees; requires full-service technical compliance.
* **Traditional ACS:** Highest fees; used for legacy manual processes.
* **Pros:** No license fees; no minimum volume; no special certification required.

</details>

<details>
<summary><b>4.2 NCOA (National Change of Address) - Preferred for Marketing</b></summary>

* **Mechanism:** Pre-mailing list cleansing against the USPS database.
* **Requirements:** * Minimum of 100 unique addresses.
    * Expensive license fees.
    * Requires proof of certification to the USPS.

</details>

#### **4.3 Ancillary Service Endorsements (ASE)**
* **Address Service Requested:** Forwarded (months 1-12); returned with new address (months 13-18).
* **Return Service Requested:** Piece returned immediately with the new address attached.
* **Change Service Requested:** Piece disposed of by USPS; electronic notice sent to sender.

---

### 🏁 5. Final Dispatch Standards

* **Face-All Rule:** All mailpieces must face the same direction in the tray.
* **Full Tray Rule:** Trays must be filled to capacity (approx. 500 letters for a 2ft tray) before an overflow tray is started.
* **Weight Limits:** First-class letters must not exceed **3.5 oz**.
* **Permit Maintenance:** Permit accounts must be verified every **2 years** to remain active.

---

### 6. **USPS Entity Requirements & Mailing Definitions**

| Category | Requirements / Technical Details |
| :--- | :--- |
| **Mailing Preparer (Agent)** | • One CRID per Location<br>• Multi MID9 for Containers and Handling Unit Barcodes<br>• One Permit for OB (Outbound Mailing) per Location<br>• One EPS Account per Permit |
| **Mailing Owner** | • One CRID per Location (for PO BOX or Headquarter Office Address)<br>• Multi MID9 for Mailpiece Barcodes<br>• One Permit for (Q)BRM (Business Reply Mail)<br>• One EPS Account per Permit<br>• One Permit for Outbound Mailing (Optional) |
| **USPS Mailing Definitions** | • **Automation:** Requires DeliveryPoint in IMb barcodes<br>• **Non-Automation:** IMb contains only 9-digit Zipcode<br>• **Full Services:** Requires Unique Serial Numbers in IMb barcodes<br>• **Basic Service:** Uses static Serial Number in IMb barcodes<br>• **Mixed Mailing:** Combination of Basic + Full Services<br>• **Special Note:** A MailPiece can be Non-Automation Presorted (or Non-Presorted) and still qualify for Full Services<br>• **Commingle Mailing:** Combination of different Mailing Owners<br>• **Combined Mailing:** Combination of different Mail Classes (First-Class, Standard/Marketing, Periodical, etc.)<br>• **Consolidated Mailing:** Copalletizing trays or bundles into different pallets |

<img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/d7d02798-05bd-4a14-a587-6f399b036024" />

---

### 7. **MailObjects Presorting accommodated to USPS Rules**

![Decision Tree](https://github.com/user-attachments/assets/ee3d24e3-5db0-40bb-9de3-fd6b3fe45228)

---

![alt](https://github.com/user-attachments/assets/ab218bd9-df8c-4841-b7dd-6435ebad4651)


