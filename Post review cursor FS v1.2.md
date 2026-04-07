# Functional Specification: Same Rate Vendor Change (R13 / R16)

| Field               | Value                                              |
|---------------------|----------------------------------------------------|
| **Program**         | ZLOG_CHNGE_TRUCK_VEND                              |
| **Module**          | Logistics / Transportation Management              |
| **Version**         | 1.2                                                |
| **Date**            | 23-Mar-2026                                        |
| **Status**          | Draft                                              |
| **Change Request**  | CD:8052615                                         |

> **Version 1.2 change**: Added traceability matrix and evidence-based acceptance gates to align review comments with implementation planning and sign-off criteria.

---

## 1. Purpose

This document describes the functional requirements for the **"Same Rate" Vendor Change** feature within the Shipment Truck Vendor Change program. The feature enables logistics operations to reassign a shipment from one carrier (vendor) to another while **retaining the original freight rate** attached to the shipment. This is required in two business scenarios:

- **Transport Failure** -- the original carrier is unable to fulfil the shipment due to operational issues (breakdown, unavailability, etc.).
- **Business Exigency** -- a business-driven need to switch carriers without renegotiating rates.

In both cases the commercial agreement (freight condition record) remains unchanged; only the performing carrier changes.

---

## 2. Scope

### 2.1 In Scope

- Enhancements to the **"Enhanced"** radio-button execution path of program ZLOG_CHNGE_TRUCK_VEND.
- **New**: Addition of a proper vendor selection capability (search help / value help) on Screen 9000 (Enhanced path ALV grid) so that users can search for and select a new vendor directly on screen.
- Modularisation of the rate-check logic for reason codes **R13** (Transport Failure -- Same Rate) and **R16** (Business Exigency -- Same Rate).
- Rate validation, interchange-vendor detection, error suppression, shipment header update, and shipment-flag logging for R13/R16.

### 2.2 Out of Scope

- Spot-rate / premium-rate vendor changes (R15 / R18).
- The "Standard" radio-button execution path (reassignment via function module ZSCM_GET_REASSIGN_DETAILS).
- Changes to freight-rate master data or condition-record maintenance.
- Delivery inclusion / exclusion and quantity-change workflows (existing functionality, unchanged).

---

## 3. Business Process Overview

### 3.1 Current State

The program ZLOG_CHNGE_TRUCK_VEND allows logistics users to change the vendor (carrier) and/or truck number assigned to a shipment. When the "Enhanced" path is selected, the system:

1. Retrieves shipment, delivery, and truck-assignment data.
2. Presents an ALV grid (Screen 9000) for the user to modify vendor and truck fields.
3. On save, validates the new vendor, performs rate checks, and updates the shipment via standard BAPI.

**Gap -- Vendor Change Input on Enhanced Screen**: Currently, the Vendor (Carrier) field on Screen 9000 is technically editable as a free-text field. However, there is **no search help (F4) or value help** associated with it when the rate-rectification configuration is not active. This means users must know the exact vendor code to enter it -- they cannot search, browse, or look up available vendors directly on screen. When the rate-rectification configuration **is** active, a restricted dropdown is shown, but it is limited only to carriers with active freight-rate contracts in the system, which may not cover all valid vendors.

Rate-check logic currently exists in-line within the program. This enhancement also **modularises** that logic for maintainability and isolates R13/R16-specific behaviour.

### 3.2 Target State

After the enhancement:

1. **Vendor change input on Screen 9000** will be fully functional with proper search help:
   - When the rate-rectification configuration is active for the shipment type, the vendor field will show a **dropdown** populated from active carrier contracts (existing behaviour, retained).
   - When the rate-rectification configuration is **not** active, the vendor field will provide a **standard F4 search help** against the vendor master (LFA1), allowing users to search by vendor code or name.
   - In both modes, once a different vendor is entered/selected and the user saves, the system detects the change and presents the vendor-change reason popup.

2. The rate-check logic is broken into discrete, reusable functional modules. The R13/R16 "Same Rate" path is clearly separated from the R15/R18 "Premium Rate" path, making future maintenance and debugging easier.

---

## 4. Business Process Flow -- Same Rate Vendor Change

The following end-to-end flow describes what happens when a user performs a vendor reassignment with reason code R13 or R16.

### Step 1 -- User Initiates the Transaction

The user launches the program and selects the **"Enhanced"** radio button. They enter a shipment number and execute. The system retrieves all related data (shipment header, deliveries, truck assignment, line items) and displays them in an editable ALV grid.

### Step 2 -- User Changes the Vendor on Screen 9000

The user modifies the **Vendor (Carrier)** field directly on the ALV grid (Screen 9000). The field is always editable on the Enhanced path. The value-help behaviour depends on whether the rate-rectification feature is configured for the shipment type:

- **Mode A -- Rate Rectification Active**: The vendor field is presented as a **dropdown list** populated from the carrier rate contract table (`ZSCMLTCLANEVEN`) for the shipment's belt-route and material group. Only carriers with active, valid-dated contracts are shown. This ensures the new vendor is pre-qualified from a rate perspective.

- **Mode B -- Rate Rectification Not Active**: The vendor field provides a **standard F4 search help** against the vendor master (LFA1), allowing the user to search by vendor code, name, or other attributes. Any valid vendor master record can be selected.

In both modes, the user selects/enters the new vendor code. The system records the original vendor internally for comparison at save time.

### Step 3 -- User Selects Vendor Change Reason

On save, because the vendor has changed, the system presents a popup (Screen 9004) asking the user to select a **Vendor Change Reason**. The user selects one of the "Same Rate" reasons:

- **R13 -- TRANSPORT FAILURE (SAME RATE)**
- **R16 -- BUSINESS EXIGENCY (SAME RATE)**

If the user cancels, the vendor change is reverted and processing stops.

### Step 4 -- System Preserves the Original Vendor for Rate Lookup

Once R13 or R16 is selected, the system internally retains the **original vendor** for rate-validation purposes.

When `ZSCM_RATE_RECTIFICATION` is active for the shipment type (Mode A), this ensures the freight-rate calculation is performed against the original carrier's contract -- not the new carrier -- because the commercial intent is to keep the same rate.

When `ZSCM_RATE_RECTIFICATION` is inactive for the shipment type (Mode B), rate validation is skipped; therefore the same-rate flow does not perform a freight-rate calculation and does not update any `KNUMH`/condition-record description values.

This behaviour is distinct from R15/R18, where the system instead sets a "premium rate" flag and passes the old vendor as a reference for differential pricing.

### Step 5 -- Rate Validation

When `ZSCM_RATE_RECTIFICATION` is active for the shipment type (Mode A), the system performs rate validation (once per save cycle) by:

1. **Checking rate applicability** -- confirming the shipment type, route destination (India), and material group match the configuration for rate validation.
2. **Determining business parameters** -- deriving the business ID, sub-business, sub-format, product category, and service product from configuration.
3. **Determining contract type** -- calling the contract-type determination service.
4. **Calculating freight rate** -- invoking the freight-rate calculation service with:
   - The **original vendor** (not the new one).
   - The premium-rate flag set to **No** (unlike R15/R18).
   - The shipment number, truck number, quantity, and contract type.
5. **Logging the result** -- creating an application log entry with the rate-check outcome.

### Step 6 -- Interchange Vendor Detection

After the rate calculation, the system checks whether the shipment already has an existing condition record (freight rate reference) stored on the shipment header. If:

- A condition record exists on the shipment, **AND**
- The shipment's current vendor-change reason is R13 or R16, **AND**
- The interchange-order configuration is active,

then the system flags this as an **Interchange Vendor** scenario. This flag is critical because it:

- **Suppresses the "rate not maintained" error** even if the new freight calculation returns no amount (since the existing rate is being retained).
- **Instructs the system to preserve the old condition record and reason code** on the shipment header.

### Step 7 -- Error Handling

Error handling for rate validation (including the "Rate is not maintained, contact PNC team" message and PNC email) is applied only when rate validation is executed (Mode A).

If the freight-rate calculation returns no amount **AND** the interchange-vendor flag is not set (after rate validation in Mode A), the system:

1. Sends a notification email to the configured PNC (Pricing and Contracts) team with shipment details (shipment number, truck, route, material group, vendor).
2. Displays the error message: **"Rate is not maintained, contact PNC team"** and halts processing.

If either a valid rate is found or the interchange-vendor flag is active, processing continues normally.

### Step 8 -- Shipment Header Update

The system updates the shipment header via the standard BAPI with the following logic:

| Field                    | R13 / R16 Behaviour                                     |
|--------------------------|----------------------------------------------------------|
| Service Agent (Vendor)   | Set to the **new** vendor selected by the user           |
| Description (Cond. Rec.) | Set to the condition record number returned by rate calc (Mode A). In Mode B, no `KNUMH`/condition-record description update is performed for R13/R16. |
| Special Procedure        | **Not set** (PTPK/PREM is only for R15/R18)             |
| Vendor Change Reason     | Set to the selected reason (R13 or R16)                  |

**Interchange Vendor Override**: If the interchange-vendor flag is active, the system overrides:

- Service Agent = new vendor
- Description = **old** condition record (from the existing shipment header)
- Vendor Change Reason = **old** reason code (from the existing shipment header)

This ensures the "same rate" semantic: the freight condition record is **not replaced**, only the carrying vendor changes.

### Step 9 -- Post-Save Updates

After a successful BAPI commit:

1. **Vehicle number update** -- if the truck number was also changed, the vehicle master is updated.
2. **Truck assignment tables** -- YTTS assignment records (header and item) are updated with the new vendor and truck.
3. **TAA (Truck Assignment and Allocation)** -- the ZLOG_TAA table is updated with the new carrier and vehicle.
4. **Audit log** -- the YTTSA audit table is updated.
5. **Vendor sync API** -- the TRF (Transport Request Fulfilment) synchronisation API is called.
6. **Shipment flag log** -- For **R13 only**, the shipment flag log is updated with status **'TFN'** (Transport Failure Notification). R16 does **not** trigger this status update.

---

## 5. Functional Requirements

### FR-01: Reason Code Extraction

The system shall extract the first three characters of the vendor-change reason description to identify the reason code (e.g., 'R13', 'R16').

### FR-02: Original Vendor Retention for Rate Lookup

When the reason code is R13 or R16, the system shall use the **original vendor** (before the user's change) for freight-rate calculation, not the newly selected vendor.

### FR-03: Premium Rate Flag Exclusion

When the reason code is R13 or R16, the system shall **not** set the premium/global rate flag. This flag shall only be set for R15/R18.

### FR-04: Single Rate Validation per Save

The rate validation shall be performed **exactly once** per save cycle, regardless of how many line items exist in the ALV grid.

### FR-16: Per-Save-Cycle Global State Initialization

At the start of each save cycle (processing the `SAVE` command for Screen `9000`), the system shall initialize/reset all working variables and flags that are used to drive the R13/R16 flow and rate-update behavior.

In particular, the following globals must be reset to their default values to prevent cross-save contamination:
- `gw_global_flag`
- `gw_rate_app`
- `gw_knumh`
- `gw_add03`

This requirement ensures that R13/R16 special-procedure exclusion, premium/global-rate flag behavior, and rate-validation outcomes are determined only by the current transactionâ€™s inputs and configuration.

### FR-05: Interchange Vendor Detection

The system shall detect an interchange-vendor scenario when all three conditions are met:

1. The shipment header already has a non-empty condition record (TPBEZ field).
2. The shipment's stored vendor-change reason matches R13 or R16.
3. The interchange-order configuration entry is active and matches the current vendor-change context.

### FR-06: Rate Error Suppression

The "Rate is not maintained" error shall be suppressed when the interchange-vendor flag is active, even if the freight calculation returns zero or no amount.

### FR-07: Condition Record Preservation

When the interchange-vendor flag is active, the system shall retain the **existing** condition record and reason code on the shipment header, rather than replacing them with new values.

### FR-08: Special Procedure Exclusion

The system shall **not** assign a special procedure (PTPK or PREM) to the shipment header when the reason code is R13 or R16. Special procedures are reserved for R15/R18.

### FR-09: Ship Flag Log -- R13

For reason code R13, the system shall update the shipment flag log with status 'TFN' (Transport Failure Notification).

### FR-10: Ship Flag Log -- R16

For reason code R16, the system shall **not** update the shipment flag log with status 'TFN'. R16 is excluded from this particular status update.

### FR-11: Email Notification on Rate Failure

When the freight rate is not found and the interchange-vendor scenario does not apply, the system shall send a notification email to the PNC team with shipment, truck, route, material group, and vendor details.

### FR-12: Vendor Field Always Editable on Enhanced Path

The Vendor (Carrier) field on Screen 9000 (Enhanced path ALV) shall be editable for all shipment types, regardless of whether the rate-rectification configuration is active. The Enhanced path is specifically designed for vendor reassignment; the field must accept user input in all cases.

### FR-13: Vendor Search Help -- Rate Rectification Active (Mode A)

When the rate-rectification configuration is active for the shipment type, the vendor field shall present a **dropdown list** of carriers derived from the active rate contracts in `ZSCMLTCLANEVEN`, filtered by the shipment's belt-route and material group, with a valid date range covering today's date. The list shall only include carriers with a status of 'R' (active). This is the existing behaviour and shall be retained.

### FR-14: Vendor Search Help -- Rate Rectification Not Active (Mode B)

When the rate-rectification configuration is **not** active for the shipment type, the vendor field shall provide a **standard SAP F4 search help** linked to the vendor master (LFA1 / LIFNR field). The user shall be able to search vendors by code, name, or other standard attributes. The field reference shall be set to `LIFNR` on table `LFA1` so the standard search help is invoked automatically.

### FR-15: Vendor Change Detection at Save

Regardless of how the new vendor was entered (dropdown or F4), the system shall detect at save time whether the vendor has changed by comparing the current ALV vendor value against the original vendor captured before the user made changes.

The decision to present the vendor-change reason popup (Screen `9004`) must be robust against subsequent non-TDLNR edits within the same ALV session (i.e., it must not depend only on the most recent ALV `data_changed` event or on transient field-flag state). If a vendor change is detected at save time, the popup shall be presented; if the user cancels, the vendor shall be reverted to the original snapshot.

---

## 6. Behaviour Comparison Matrix

| Behaviour                                      | R13 (Transport Failure, Same Rate) | R16 (Business Exigency, Same Rate) | R15 / R18 (Premium Rate) |
|-------------------------------------------------|------------------------------------|-------------------------------------|--------------------------|
| Original vendor used for rate lookup            | Yes                                | Yes                                 | No                       |
| Premium/Global rate flag set                    | No                                 | No                                  | Yes                      |
| Rate validation triggered                       | Yes                                | Yes                                 | Yes                      |
| Interchange vendor detection (when cond exists) | Yes                                | Yes                                 | No                       |
| Rate-not-found error suppressed                 | Yes (if interchange active)        | Yes (if interchange active)         | No                       |
| Old condition record preserved on shipment      | Yes (if interchange active)        | Yes (if interchange active)         | No                       |
| PTPK / PREM special procedure assigned          | No                                 | No                                  | Yes                      |
| TFN status update in shipment flag log          | Yes                                | No                                  | Yes (R15 only)           |

---

## 7. User Interface

### 7.1 Selection Screen

| Parameter         | Description                         | Mandatory | Notes                        |
|-------------------|-------------------------------------|-----------|------------------------------|
| Enhanced (RB1)    | Radio button -- Enhanced path       | Default   | Triggers the same-rate flow  |
| Standard (RB2)    | Radio button -- Standard path       | --        | Out of scope                 |
| Shipment Number   | SELECT-OPTIONS, single value, no intervals | Yes | Shipment to be reassigned    |

### 7.2 ALV Grid (Screen 9000)

Displays shipment line items with the following editable fields:

| Field              | Edit Mode          | Value Help                                                                 |
|--------------------|--------------------|----------------------------------------------------------------------------|
| Vendor (TDLNR)     | Always editable    | **Mode A** (rate rectification active): Dropdown from carrier rate contracts (`ZSCMLTCLANEVEN`) filtered by belt-route and material group. **Mode B** (rate rectification not active): Standard F4 search help against vendor master (LFA1 / LIFNR). |
| Truck Number (TRUCK_NO) | Always editable | Standard F4 search help against truck master (YTTSTM0001 / TRUCK_NO)       |
| Delivery Quantity (LFIMG) | Editable (unless FTL order) | Numeric entry, no search help                                |
| Checkbox (CHKBX)   | Checkable          | Row selection for save processing                                          |

Non-editable display fields include: Shipment Number (with drill-down hotspot), Delivery Number (with drill-down hotspot), Material, Plant, Route, Unit of Measure, Function, MNA Flag, etc.

**Vendor change detection**: When the user modifies the TDLNR field and moves off the cell, the ALV `data_changed` event updates `gt_final` and captures enough state to determine the "original vs current" vendor at save time.

On save, the vendor-change reason popup (Screen `9004`) shall be triggered based on whether the current TDLNR differs from the original vendor snapshot (captured before the user made edits), and this trigger must remain correct even if the user later edits other fields (non-TDLNR) before saving.

If the user cancels the popup, the TDLNR values in the ALV are reverted to the original snapshot and the grid is refreshed.

### 7.3 Vendor Change Reason Popup (Screen 9004)

Presented when the user saves and the vendor has changed. Displays a dropdown/list of available reason codes. The user must select one to proceed. Selecting cancel reverts the vendor change.

---

## 8. Validations

The following validations are performed during the save process (in order):

1. **Vendor Eligibility Check** -- verifies the new vendor is eligible for the shipment.
2. **Vendor Company Code Validation** -- ensures the vendor belongs to the correct company code.
3. **GSTN Validation** -- validates GST registration for the source-destination combination.
4. **Plant Material Group Check** -- retrieves plant and material freight group for the shipment.
5. **Truck Weight Validation** -- validates the truck's weight capacity against the shipment tonnage.
6. **Rate Validation** -- the same-rate check flow described in Section 4, Steps 5-7.
7. **EFR Contract Check** -- validates Electronic Freight Rate contract applicability (when configured for the shipment type and vendor has changed).

---

## 9. Configuration Dependencies

The following configuration entries in the feature-flag table must be active for the same-rate flow to function:

| Configuration Entry              | Purpose                                                        |
|----------------------------------|----------------------------------------------------------------|
| ZSCM_RATE_RECTIFICATION          | Enables the rate-rectification feature for the shipment type   |
| ZSCE_QWIK_RATE_VALIDATE          | Controls which material groups require rate validation          |
| ZSCE_QWIK_RATE_VALIDATE_SHTYP    | Controls which shipment types require rate validation           |
| ZSCM_INTCHNG_ORD                 | Enables interchange-vendor detection logic                     |
| ZSHIP_FLAG_UPDATE                | Enables shipment flag table updates (incl. TFN for R13)        |
| ZSCM_SHP_VEND_TRF_UPD           | Enables TRF synchronisation API call after vendor change       |
| ZSCE_QWIK_RESTRICT_EXEC_MAILID  | Email recipients for rate-not-found notifications              |

---

## 10. Error Messages

| Message                                        | Type  | Trigger Condition                                                   |
|------------------------------------------------|-------|---------------------------------------------------------------------|
| Rate is not maintained, contact PNC team       | Error | Freight rate not found and interchange vendor not applicable        |
| Shipment change not possible                   | Error | Shipment not found or status prevents change                       |
| Vehicle already rejected but not MGXed         | Error | Truck linked to shipment was rejected but not marked MGX            |
| (Vendor eligibility failure)                   | Error | New vendor fails eligibility check                                  |
| (GSTN validation failure)                      | Error | GST registration mismatch                                          |
| (EFR contract check failure)                   | Error | Electronic Freight Rate contract validation fails                   |
| Data saved                                     | Success | All updates committed successfully                                |

---

## 11. Assumptions and Constraints

1. The Vendor (TDLNR) field on Screen 9000 is editable for all Enhanced path executions. The **mode of value help** (dropdown vs F4) depends on whether `ZSCM_RATE_RECTIFICATION` is active for the shipment type.
2. The rate-rectification feature flag (`ZSCM_RATE_RECTIFICATION`) must be active for the shipment type for the full R13/R16 rate-validation logic to execute. If inactive (Mode B), a vendor change can still be made (using F4 Mode B) but rate validation is skipped and no `KNUMH`/condition-record description update is performed for R13/R16.
3. The interchange-vendor logic relies on the shipment header already having a condition record (`TPBEZ` field) and a matching reason code. First-time assignments without an existing condition record will follow the standard rate-check path.
4. Reason codes are identified by the first 3 characters of the reason description field. The full descriptions must match the configured constants exactly:
   - R13 = "TRANSPORT FAILURE (SAME RATE)"
   - R16 = "BUSINESS EXIGENCY (SAME RATE)"
5. The freight-rate calculation service (`Z_SCE_SHIP_FREIGHT_CAL_QWIK`) must be available and properly configured with condition records for the relevant belt-route-material group combinations.
6. Quantities are converted to Metric Tons (MT) before being passed to the freight calculation, if the source unit is KG.
7. The F4 search help (Mode B) relies on the standard SAP vendor master (LFA1). Vendors selected via F4 are not pre-filtered by rate contract -- the full rate validation at save time will determine if a valid rate exists.

---

## 12. Benefits of Modularisation

1. **Readability** -- the rate-check logic is broken into discrete, named steps, making the business flow self-documenting.
2. **Reusability** -- individual modules (e.g., freight calculation, interchange detection) can be reused in other programs.
3. **Debuggability** -- issues can be isolated to a specific module rather than tracing through monolithic inline code.
4. **Isolation** -- R13/R16 logic is cleanly separated from R15/R18, reducing risk of cross-impact during future changes.
5. **Extensibility** -- new reason codes or rate-check variations can be added as new modules without modifying existing ones.

---

*End of Functional Specification (base v1.1 content)*


---

## 13. Review Comment Traceability Matrix

| Review ID | Review Comment Summary | FS Coverage | Status | Notes |
|---|---|---|---|---|
| RC-01 | Mode B vendor F4 help (LFA1/LIFNR) must be available | FR-14, Sections 3.2/4 Step 2/7.2/11 | Handled in FS | Explicitly requires `LFA1-LIFNR` search help when rectification is inactive. |
| RC-02 | Vendor-change popup must not be suppressed by non-TDLNR edits | FR-15, Section 7.2 | Handled in FS | Save-time decision is defined as snapshot comparison, not transient event state. |
| RC-03 | Per-save reset of globals (`gw_global_flag`, `gw_rate_app`, `gw_knumh`, `gw_add03`) | FR-16 | Handled in FS | Explicitly mandates per-save initialization/reset to avoid cross-save contamination. |
| RC-04 | DOI modularization objective must be reflected in design intent | Sections 2.1, 12 | Handled in FS | Functional intent states modularized R13/R16 flow and maintainability goals. |
| RC-05 | Acceptance must be testable and auditable | Section 6, 8, 10 (extended by Section 14 below) | Partially handled in base FS; completed by Section 14 | Evidence gates added below for sign-off quality. |
| RC-06 | Plan clarity/executability | Section 5 (FR set) + traceability additions | Strengthened | FS now maps review-to-requirement for easier governance. |

## 14. Evidence-Based Acceptance Gates (Sign-Off Criteria)

Each gate is mandatory for release approval. Test execution must capture objective evidence artifacts.

| Gate ID | Requirement | Test Scenario | Expected Outcome | Mandatory Evidence |
|---|---|---|---|---|
| AG-01 | FR-14 | Rate-rectification inactive; press F4 on `TDLNR` in Screen 9000 | Standard vendor search help opens for `LFA1/LIFNR` | Screen recording or screenshots + technical field catalog dump showing `ref_table=LFA1`, `ref_field=LIFNR` |
| AG-02 | FR-15 | Change `TDLNR`, then edit `TRUCK_NO`, then SAVE | Screen 9004 still opens; cancel reverts vendor to original snapshot | End-to-end test video + before/after ALV state capture |
| AG-03 | FR-16 | Two consecutive SAVE actions with different reasons/modes | No stale global-state effects across saves | Debug/log capture proving reset of `gw_global_flag`, `gw_rate_app`, `gw_knumh`, `gw_add03` at save start |
| AG-04 | FR-02/FR-03 | R13 or R16 save flow | Rate check uses original vendor; premium/global flag remains false | FM input trace for `Z_SCE_SHIP_FREIGHT_CAL_QWIK` |
| AG-05 | FR-09/FR-10 | R13 and R16 separate saves | TFN update only for R13, not R16 | `ZLOG_SHIPFLLOG` change log extract |
| AG-06 | FR-07 | Interchange-vendor scenario with existing condition record | Old condition record/reason preserved while service agent changes | Before/after shipment header extract |
| AG-07 | FR-11 | Rate-not-found without interchange | PNC email triggered and error shown | Email log + application/message log |

---

*End of Functional Specification (v1.2)*
