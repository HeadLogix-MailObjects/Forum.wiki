# Dispatch Process Documentation

## 📌 Overview & Assumptions
This documentation outlines the dispatch process for mailing agents. It is built on the following operational assumptions:
* A mailing agent may operate multiple **Sorting Facilities**.
* Within each facility, there are multiple printing and sorting machines.
* These machines vary in model, processing speed, and overall operational efficiency.

## 📦 What is a Dispatch?
A **Dispatch** is a batched list of mailings assigned and routed to a specific machine. 

Once assigned, the machine processes this batch—handling the printing, inserting, and sorting—until the mailings are properly organized into trays and containers, fully prepared for USPS delivery.

---

## ⏱️ Example Scenario: Consolidation & Cutoff Times

To better understand how dispatches work in a real-world environment, consider a facility operating **three different machines**:

1. We prepare and assign a unique dispatch list to each of the three machines.
2. **Machine 1** finishes its first dispatch quickly, so we immediately assign it a second dispatch.
3. As the day progresses, we reach our daily cutoff time (e.g., **4:00 PM**). By this time:
   * **Machine 1** has completed both of its assigned dispatches.
   * **Machine 2** has completed its single dispatch.
4. **Consolidation:** Because these three dispatches were completed *before* the 4:00 PM cutoff, the system allows us to **consolidate** them. They are merged into a single, unified electronic dispatch.
5. **Independent Dispatch:** Meanwhile, **Machine 3** experiences delays (due to slower hardware or a mechanical breakdown) and finishes its dispatch *after* 4:00 PM. Because it missed the cutoff window, this dispatch cannot be consolidated with the others and must be processed independently.

### ⚠️ Important Note on Cutoff Times: Electronic vs. Physical
It is critical to distinguish between electronic data and physical mail when referencing the daily cutoff time (e.g., 4:00 PM):
* **Electronic Submission:** The 4:00 PM cutoff time applies **strictly to the electronic data submission** (eDoc/manifests) sent to the USPS systems.
* **Physical Drop-off:** The actual, physical mailings and containers associated with these dispatches do not need to be at the post office by 4:00 PM. They can be physically delivered to the designated **USPS Hub or BMEU (Business Mail Entry Unit)** up until **10:00 AM the following day**.

---

## ⏳ Dispatch Process Timeline & Statuses

Below is the timeline of the dispatch process. It defines the specific status of a dispatch at each stage of its lifecycle and dictates which system functions are permitted at each point.

```mermaid
sequenceDiagram
    participant created as CREATE
    participant opened as Status: OPENED
    participant changing as Modify
    participant closed as Status: CLOSED
    participant processed as Status: PROCESSED
    participant canceled as Status: CANCELED
    participant dispatched as Status: DISPATCHED
    autonumber
    
    created ->> opened : Call 'CreateDispatch' by Client
    opened ->> changing : Call 'AddMailPiecestoDispatch' by Client
    opened ->> changing : Call 'RemoveMailPiecesfromDispatch' by Client
    changing ->> closed : Call 'CloseDispatch' by Client
    closed ->> processed : HeadLogix Processing
    processed ->> processed : Apply 'NCOA'
    processed ->> processed : Apply 'CASS'
    processed ->> processed : Apply 'Presorting Algo'
    processed ->> processed : Obtain 'Tray Labels'
    processed ->> processed : Obtain 'Container Labels'
    processed ->> processed : Obtain 'Presorting Report Instruction'
    processed ->> opened : Reopen Dispatch for New Modifications (If Needed Call 'ReopenDispatch' by Client)
    processed ->> canceled : Call 'CancelDispatch' by Client before 4:00 PM
    processed ->> dispatched : HeadLogix Processing at 4:00 PM
```
---

## 🛠️ Function Reference Table

The following table provides a comprehensive list of all system functions related to the dispatch process and their descriptions, including when they can be executed.

| Function Name | Description |
| :--- | :--- |
| `CreateDispatch` | Generates a new dispatch. Upon success, returns a unique ID and sets the initial status to `Opened`.|
| `AddMailPiecesToDispatch` | Appends a specified list of mailpieces to the dispatch. **Allowed Status:** `Opened`. |
| `RemoveMailPiecesFromDispatch`| Removes a specified list of mailpieces from the dispatch. **Allowed Status:** `Opened`. |
| `CloseDispatch` | Locks the dispatch list, marking it ready to be loaded into the machine for preparation. **Allowed Status:** `Opened`. |
| `ReopenDispatch` | Reopens a prepared dispatch, allowing the client to modify the batch (add/remove mailpieces). **Allowed Status:** `Processed`. |
| `CancelDispatch` | Cancels the dispatch. Must be called by the client prior to the 4:00 PM automated electronic submission by HeadLogix. **Allowed Status:** `Processed`. |
| `GetDispatchTrayLabels` | Retrieves the generated list of tray labels for the dispatch. **Allowed Status:** `Processed`. |
| `GetDispatchContainerLabels` | Retrieves the generated list of container labels for the dispatch. **Allowed Status:** `Processed`. |
| `GetDispatchPresortingReport` | Obtains a presorting instruction report to guide facility operators during preparation. **Allowed Status:** `Processed`. |
| `GetDispatchDetailsInfo` | Retrieves comprehensive data about a dispatch, including its associated mailpieces, trays, and containers. **Allowed Status:** `Processed` or `Dispatched`. |
| `GetDispatches` | Retrieves a summary list of dispatches within a specified date range (excludes granular tray, container, and mailpiece data). **Allowed Status:** Available at any time. |
| `ConsolidateDispatches` | Merges two dispatches and reapplies the presorting algorithm to generate updated tray labels, container labels, and operator instructions. **Allowed Status:** Each dispatch must be `Opened` or `Processed`. |