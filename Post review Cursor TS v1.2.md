# Technical Specification: Same Rate Vendor Change (R13 / R16)

| Field               | Value                                              |
|---------------------|----------------------------------------------------|
| **Program**         | ZLOG_CHNGE_TRUCK_VEND                              |
| **Module**          | Logistics / Transportation Management              |
| **Version**         | 1.2                                                |
| **Date**            | 23-Mar-2026                                        |
| **Status**          | Draft                                              |
| **Change Request**  | CD:8052615                                         |
| **Author(s)**       | Ketan Bhor (original R13/R16 block)                |

> **Version 1.2 change**: Added mandatory FR-16 implementation step with insertion point, implementation-status ledger, and review-comment traceability matrix.

---

## 1. System Architecture

### 1.1 Program Structure

The program `ZLOG_CHNGE_TRUCK_VEND` is an ABAP report with 5 includes:

```
ZLOG_CHNGE_TRUCK_VEND          (Main Report)
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_TOP       (Global Types, Data declarations, Constants)
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_SEL       (Selection Screen definitions)
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_CLS       (Local Class definitions & implementations)
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_MOD       (Screen Modules & lcl_main class)
 â””â”€â”€ ZLOG_CHNGE_TRUCK_VEND_STATUO01  (Screen 9005/9006 status modules)
```

### 1.2 Class Hierarchy

Three local classes are defined (all inline, not in SE24):

- **`lcl_change_truck_vend`** (defined in `_CLS`) -- core business logic class
  - Instance methods: `select_data`, `refresh`, `exclude_delivery_uc`, `include_delv`, `exclude_delivery_display`, `exclude_delivery_process`, `fill_vendor_reason`, `validate_rate`
  - Static/event-handler methods: `create_button`, `handle_button`, `handle_hc`, `data_changed`

- **`lcl_event_reciever`** (defined in `_CLS`) -- ALV event handler
  - Static methods: `data_changed`, `data_changed_finished`

- **`lcl_main`** (defined in `_MOD`) -- enhanced path (radio button 2) logic
  - Static methods: `fetch_item_data`, `layout_item`, `validate_include`, `de_link_del`, `deactivate_del`, `remove_delivery_from_src_e`, `remove_delivery_from_src_i`, `add_del_to_dest`, `convert_qty_unit`, `update_db`, `exclude`, `display_alv`
  - Event handlers: `handle_toolbar`, `remove_delv`, `include_delv`, `display_log`, `data_changed_finished`, `update_qty`, `data_changed`, `free_ok_code`

### 1.3 Execution Paths

```
INITIALIZATION
  â””â”€â”€ CREATE OBJECT obj  (lcl_main)

START-OF-SELECTION
  â”œâ”€â”€ p_rb1 = 'X' (Enhanced Path) â—„â”€â”€ Same Rate logic is here
  â”‚     â”œâ”€â”€ CREATE OBJECT go_assign  (lcl_change_truck_vend)
  â”‚     â”œâ”€â”€ go_assign->select_data( )
  â”‚     â””â”€â”€ CALL SCREEN 9000
  â”‚           â””â”€â”€ MODULE user_command_9000  (SAVE command)
  â”‚                 â”œâ”€â”€ Vendor eligibility checks
  â”‚                 â”œâ”€â”€ Rate validation (validate_rate)  â—„â”€â”€ R13/R16 modularisation target
  â”‚                 â”œâ”€â”€ BAPI_SHIPMENT_CHANGE
  â”‚                 â””â”€â”€ Post-save updates
  â”‚
  â””â”€â”€ p_rb2 = 'X' (Standard Path)
        â”œâ”€â”€ ZSCM_GET_REASSIGN_DETAILS FM
        â””â”€â”€ CALL SCREEN 9005
```

---

## 2a. Screen 9000 -- Vendor Field Enhancement (Prerequisite)

Before the R13/R16 rate-check modularisation can work end-to-end, the vendor (TDLNR) field on Screen 9000 must have a proper value-help mechanism so that users can select a new vendor. This section covers the gap analysis and the required code changes.

### 2a.1 Current Gap -- FORM create_fcat (Main Program, Lines 3020-3022)

The field catalog for TDLNR is registered as follows:

```abap
*  'TDLNR' 'GT_FINAL' text-007 'X' '15' 'LIFNR'   'LFA1',           " Option 1 (commented out)
*  'TDLNR' 'GT_FINAL' text-007 'X' '15' 'CARRIER'  'ZSCMLTCLANEVEN', " Option 2 (commented out)
   'TDLNR' 'GT_FINAL' text-007 'X' '15' ' '        ' ',              " Current: editable, no ref table
```

The field is editable (`'X'`) but has **no reference table or field** for F4 / value-help. The two commented-out alternatives show that `LFA1` (vendor master) and `ZSCMLTCLANEVEN` (rate contract table) were previously considered. Neither was activated.

### 2a.2 Current Partial Behaviour -- FORM fill_fldcat (Main Program, Lines 181-186)

After `fill_fldcat` is called, an additional block gates the dropdown on the rate-rectification config:

```abap
IF gw_exec_var-active = abap_true.
  IF lp_fieldname = 'TDLNR'.
    gw_fcat-f4availabl = 'X'.
    gw_fcat-drdn_hndl = 1.   " Dropdown handle 1 --> gt_dropdown (from ZSCMLTCLANEVEN)
  ENDIF.
ENDIF.
```

When `gw_exec_var-active = abap_true` (rate rectification config active): TDLNR gets F4 + dropdown from the rate contract carrier list.  
When `gw_exec_var-active` is initial (config not active): TDLNR is editable as a plain free-text field -- **no search help, no F4**.

### 2a.3 Required Change -- Two-Mode Vendor Search Help

The `fill_fldcat` block must be extended to provide F4 search help in both modes:

```abap
" Proposed change in FORM fill_fldcat
IF lp_fieldname = 'TDLNR'.
  IF gw_exec_var-active = abap_true.
    " Mode A: Rate rectification active --> dropdown from rate contract carriers
    gw_fcat-f4availabl = 'X'.
    gw_fcat-drdn_hndl  = 1.          " Handle 1 links to gt_dropdown (ZSCMLTCLANEVEN)
  ELSE.
    " Mode B: Rate rectification not active --> standard vendor master F4
    gw_fcat-f4availabl = 'X'.
    gw_fcat-ref_field  = 'LIFNR'.    " Reference field on LFA1
    gw_fcat-ref_table  = 'LFA1'.     " Vendor master table
  ENDIF.
ENDIF.
```

Alternatively, FORM `create_fcat` can be changed to register TDLNR with `lp_reffield = 'LIFNR'` and `lp_reftable = 'LFA1'` (activating the commented-out Option 1 at Line 3020), and the `fill_fldcat` block overrides the dropdown handle conditionally when rate rectification is active. Either approach achieves the same result.

> **Note on Mode A dropdown population**: The dropdown (`gt_dropdown`) is populated by `go_assign->select_data()` from table `ZSCMLTCLANEVEN` filtered by belt-route, material group, active date range, and status = 'R'. This existing logic in `_CLS` Lines 386--437 is unchanged.

### 2a.4 Change Tracking -- How Vendor Change Is Captured

The `data_changed` event (`lcl_event_reciever=>data_changed`, CLS include Lines 3562-3574) captures user edits to `TDLNR` and updates the ALV working buffer.

However, the vendor-change trigger must be reliable across multiple ALV edit events within the same session. In particular:
- The "original vendor" snapshot used for save-time comparison must not be overwritten by subsequent edits to other fields (non-`TDLNR` edits).
- The vendor-change indicator required to trigger Screen `9004` must persist until save/cancel, even if the last edited cell is not `TDLNR`.

Therefore, the change-tracking design must ensure that the snapshot/TDLNR-change state is stable until the save decision is made:

```abap
" Step 1: Snapshot the pre-change state of gt_final
" Capture the original snapshot used for vendor comparison once (or only on the first TDLNR change),
" and keep it unchanged across subsequent non-TDLNR edit events.
REFRESH: gt_final_o[].
gt_final_o = gt_final.                          " Original state before the first relevant edit

" Step 2: Detect TDLNR change in the modified cells
READ TABLE er_data_changed->mt_mod_cells INTO lw_mod_cell
  WITH KEY fieldname = 'TDLNR'.
IF sy-subrc EQ 0.
  " Step 3: Apply new vendor to ALL rows in gt_final
  LOOP AT gt_final ASSIGNING <gfs_final>.
    <gfs_final>-tdlnr = lw_mod_cell-value.
  ENDLOOP.
  " Step 4: Register TDLNR in the change-tracking flag table
  gw_field_flag = lw_mod_cell-fieldname.       " = 'TDLNR'
  APPEND gw_field_flag TO gt_field_flag.
  CLEAR: gw_field_flag.
  UNASSIGN <gfs_final>.
ENDIF.
```

Key points:
- `gt_final_o` (global, TYPE TABLE OF gty_final) holds the pre-change snapshot. It is used in the save flow to retrieve the original vendor (`lw_final-tdlnr`).
- `gt_field_flag` (global, TYPE TABLE OF char20) accumulates the names of changed fields ('TDLNR', 'TRUCK_NO', 'LFIMG') during the ALV session.
- `gt_final_copy` (global, TYPE TABLE OF gty_final, populated at Line 251 during initial display) is used by `data_changed_finished` to compute old vs new values in `gt_change_field`.

### 2a.5 Vendor Change Detection at Save -- MODULE user_command_9000

At save time, Screen `9004` must be triggered when the vendor (`TDLNR`) differs from the original snapshot captured before the user made edits.

To make this robust, the popup decision must not depend solely on transient `gt_field_flag` state that can be affected by non-`TDLNR` edit events.

Concretely, the primary decision criterion is the snapshot comparison, and any field-flag tracking is supportive only (and must not block the popup):

```abap
" Original vendor comparison
READ TABLE lt_final_o INTO lw_final INDEX 1.
IF sy-subrc EQ 0.
  IF lw_final-tdlnr NE <gfs_final>-tdlnr.      " Vendor has changed (snapshot diff)
    CALL SCREEN 9004 STARTING AT 10 3.        " Vendor reason popup
    IF gw_vend_can EQ abap_true.                " User cancelled popup
      " Revert vendor in all rows and return
      LOOP AT gt_final ASSIGNING <lfs_final>.
        <lfs_final>-tdlnr = lw_final-tdlnr.
      ENDLOOP.
      CALL METHOD go_grid->refresh_table_display ...
      RETURN.
    ELSE.
      IF gw_reason IS NOT INITIAL.
        gw_header-zzres_des = gw_reason.        " Apply selected reason code
      ENDIF.
    ENDIF.
  ENDIF.
ENDIF.
```

`lt_final_o` is a local table within the SAVE block. It is populated from `gt_final_o` (the stable vendor snapshot) at the start of the save loop. The key comparison `lw_final-tdlnr NE <gfs_final>-tdlnr` detects the vendor change regardless of how the new vendor was entered, and remains correct even if the last ALV edit event was non-`TDLNR`.

### 2a.6 Screen 9004 -- Vendor Reason Popup

Screen 9004 is already implemented. It calls `go_assign->fill_vendor_reason()` (CLS include, defined at Line 3506 area) which populates a list of available reason codes (including R13 and R16) for the user to select from. No changes to Screen 9004 are required.

### 2a.7 Summary of Code Changes Required

| Location | Current State | Change Required |
|---|---|---|
| `FORM fill_fldcat` (Main, Lines 181-186) | TDLNR gets F4 + dropdown only when `gw_exec_var-active = abap_true` | Add ELSE branch: when config not active, set `gw_fcat-ref_field = 'LIFNR'` and `gw_fcat-ref_table = 'LFA1'` |
| `FORM create_fcat` (Main, Line 3022) | TDLNR registered with blank ref table/field | Optional: activate commented-out Option 1 (`'LIFNR'`, `'LFA1'`) so F4 is the default, and let `fill_fldcat` override the handle for Mode A |
| `lcl_event_reciever=>data_changed` (CLS, Lines 3562-3574) | Captures TDLNR edits, but snapshot/flag stability can be affected by subsequent non-TDLNR edits | Ensure the "original vendor snapshot" and vendor-change indicator persist across subsequent edit events until save/cancel |
| `MODULE user_command_9000` -- TDLNR detection (Main, Lines 2159-2164) | Popup decision uses snapshot comparison but may be blocked by transient flag logic | Make the Screen `9004` trigger depend primarily on snapshot diff; do not block popup due to transient field-flag state |
| Screen 9004 / `fill_vendor_reason` | Already populated with reason codes | **No change required** |

---

## 2. Proposed Modularisation Design

The existing inline R13/R16 logic within `MODULE user_command_9000` and `METHOD validate_rate` is to be refactored into **9 discrete modules**. The main loop becomes:

```abap
LOOP AT gt_final.
  " OO-style calls (METHOD blocks) to keep the design consistent
  CALL METHOD go_assign->get_reason_code.
  CALL METHOD go_assign->handle_same_rate_logic.
  CALL METHOD go_assign->perform_rate_validation.
  CALL METHOD go_assign->calculate_freight_rate.
  CALL METHOD go_assign->determine_interchange_vendor.
  CALL METHOD go_assign->handle_rate_error.
  CALL METHOD go_assign->update_shipment_header.
  CALL METHOD go_assign->apply_special_procedure.
  CALL METHOD go_assign->update_ship_flag_log.
ENDLOOP.
```

### Module 1 -- GET_REASON_CODE

**Purpose**: Extract the 3-character reason code from the vendor-change reason description.

**Current location**: Main program, Line 2191-2193.

```abap
METHOD get_reason_code.
  lw_vendres = gw_header-zzres_des.
  lv_reason = lw_vendres(3).
ENDMETHOD.
```

**Key variables**:
- `lw_vendres` (TYPE char80) -- full reason description from shipment header field `zzres_des`
- `lv_reason` -- first 3 characters (e.g., 'R13', 'R16', 'R15', 'R18')

**Memory export** (Line 2193):
```abap
EXPORT lw_vendres TO MEMORY ID 'ZZRES_DES'.
```
This makes the reason code available to user exit `ZXV56U11`.

---

### Module 2 -- HANDLE_SAME_RATE_LOGIC

**Purpose**: For R13/R16, reset the vendor in the working structure to the original vendor so that rate validation uses the original carrier's rates.

**Current location**: Main program, Lines 2197-2205.

```abap
METHOD handle_same_rate_logic.
  IF iv_reason = 'R13' OR iv_reason = 'R16'.
    ev_same_rate = abap_true.
    gw_final-tdlnr = lw_final-tdlnr.   " Reset to original vendor
  ENDIF.
ENDMETHOD.
```

**Key variables**:
- `gw_final-tdlnr` -- current working vendor (reset to original)
- `lw_final-tdlnr` -- original vendor read from `lt_final_o` (copy of gt_final before user changes)
- `gw_global_flag` -- **NOT set** for R13/R16 (only set for R15/R18)

**Contrast with R15/R18** (Lines 2202-2205):
```abap
IF lw_vendres(3) = 'R15' OR lw_vendres(3) = 'R18'.
  gw_global_flag = abap_true.
  gw_gbl_old_tdlnr = lw_final-tdlnr.
ENDIF.
```

---

### Module 3 -- RATE_VALIDATION

**Purpose**: Trigger the rate validation exactly once per save cycle when vendor or truck number is populated.

**Current location**: Main program, Lines 2207-2212.

```abap
METHOD perform_rate_validation.
  IF lw_rate_chk_done IS INITIAL.
    IF gw_final-tdlnr IS NOT INITIAL
    OR gw_final-truck_no IS NOT INITIAL.
      go_assign->validate_rate( ).
      lw_rate_chk_done = abap_true.
    ENDIF.
  ENDIF.
ENDMETHOD.
```

**Key variables**:
- `lw_rate_chk_done` (TYPE char1) -- flag preventing multiple rate-check calls in the same save cycle
- `go_assign` -- instance of `lcl_change_truck_vend`

**Guard condition**: `gw_exec_var-active = abap_true` (rate rectification must be active for the shipment type).

In Mode B (`gw_exec_var-active = abap_false`), `perform_rate_validation` must not call `go_assign->validate_rate`, and `gw_knumh` must remain initial (no condition-record/`KNUMH` update by the same-rate flow).

---

### Module 4 -- CALCULATE_FREIGHT_RATE

**Purpose**: Call the freight calculation FM to determine the rate. For R13/R16, the original vendor and no-premium flag are passed.

**Current location**: CLS include (`validate_rate` method), Lines 1016-1032.

```abap
METHOD calculate_freight_rate.
  CALL FUNCTION 'Z_SCE_SHIP_FREIGHT_CAL_QWIK'
    EXPORTING
      i_tknum         = gw_final-tknum
      i_contract_type = lw_contract_type
      i_tdlnr         = gw_final-tdlnr       " Original vendor for R13/R16
      i_truck_no      = gw_final-truck_no
      i_quan          = lw_lfimg              " Quantity in MT
      i_confirm       = abap_true
      i_global_flag   = gw_global_flag        " abap_false for R13/R16
      i_sub_format    = lw_sub_format1
      i_old_tdlnr     = gw_gbl_old_tdlnr     " blank for R13/R16
    IMPORTING
      e_freight_amt   = lw_freight_amt
      et_return       = lt_ret
      e_catype        = lw_catype
      e_add03         = lw_add03
      e_knumh         = gw_knumh.             " Condition record number
ENDMETHOD.
```

**FM interface -- Z_SCE_SHIP_FREIGHT_CAL_QWIK**:

| Parameter         | Direction | Type           | R13/R16 Value             | Description                     |
|-------------------|-----------|----------------|---------------------------|---------------------------------|
| `i_tknum`         | Import    | TKNUM          | Shipment number           | Shipment being changed          |
| `i_contract_type` | Import    | ZSCM_CONT_TYP  | Derived from config       | Contract type                   |
| `i_tdlnr`         | Import    | TDLNR          | **Original** vendor       | Carrier for rate lookup         |
| `i_truck_no`      | Import    | YTRUCK_NO      | User-entered truck        | Truck number                    |
| `i_quan`          | Import    | LFIMG          | Quantity in MT            | Shipment quantity               |
| `i_confirm`       | Import    | FLAG           | abap_true                 | Confirmation mode               |
| `i_global_flag`   | Import    | CHAR1          | **abap_false**            | Premium flag (false for R13/R16)|
| `i_sub_format`    | Import    | ZZSUBFORMAT    | Derived from config       | Sub-format ID                   |
| `i_old_tdlnr`     | Import    | TDLNR          | **blank**                 | Old vendor (only for R15/R18)   |
| `e_freight_amt`   | Export    | ZFRT_REC_AMT   | --                        | Calculated freight amount       |
| `et_return`       | Export    | BAPIRET2_T     | --                        | Return messages                 |
| `e_catype`        | Export    | CATYP          | --                        | Condition access type           |
| `e_add03`         | Export    | VTTK_ADD03     | --                        | Additional field 03 (PTPK etc.) |
| `e_knumh`         | Export    | KNUMH          | --                        | Condition record number         |

**Pre-processing** (Lines 950-972): Quantity is converted from KG to MT if `gw_final-meins = 'KG'` using `UNIT_CONVERSION_SIMPLE`.

**Contract type derivation** (Line 938-946):
```abap
CALL FUNCTION 'Z_SCE_CONTRACT_TYPE'
  EXPORTING
    i_business        = lw_business
    i_sub_business    = lw_sub_business
    i_sub_format      = lw_sub_format
    i_prod_category   = lw_prod_category
    i_service_product = lw_ser_prod
  IMPORTING
    e_contract_type   = lw_contract_type.
```

---

### Module 5 -- DETERMINE_INTERCHANGE_VENDOR

**Purpose**: Check if the shipment already has a condition record with an R13/R16 reason, enabling interchange-vendor mode.

**Current location**: CLS include (`validate_rate` method), Lines 1060-1076.

```abap
METHOD determine_interchange_vendor.
  CLEAR: gw_intr_cng_vend, gw_vttk_cond.

  SELECT SINGLE tknum tpbez tdlnr zzres_des
    FROM vttk INTO gw_vttk_cond
    WHERE tknum = s_tknum-low.

  IF sy-subrc = 0.
    READ TABLE lt_zlog_exec_var INTO lw_zlog_exec_var1
      WITH KEY name = gc_zscm_intchng_ord.
    IF lw_zlog_exec_var1-remarks = gw_vend_res.
      IF gw_vttk_cond-tpbez IS NOT INITIAL AND
         ( gw_vttk_cond-zzres_des = gc_r13 OR
           gw_vttk_cond-zzres_des = gc_r16 ).
        gw_intr_cng_vend = 'X'.
      ENDIF.
    ENDIF.
  ENDIF.
ENDMETHOD.
```

**Key constants** (CLS include, Lines 571-572):
```abap
gc_r13 TYPE rvari_vnam VALUE 'TRANSPORT FAILURE (SAME RATE)'.
gc_r16 TYPE rvari_vnam VALUE 'BUSINESS EXIGENCY (SAME RATE)'.
gc_zscm_intchng_ord TYPE rvari_vnam VALUE 'ZSCM_INTCHNG_ORD'.
```

**Key variables**:
- `gw_intr_cng_vend` (TYPE c LENGTH 1) -- interchange vendor flag ('X' = active)
- `gw_vttk_cond` (TYPE gty_vttk_cond) -- shipment header data from VTTK
- `gw_vend_res` (TYPE char80) -- current vendor-change context

**Structure gty_vttk_cond** (TOP include, Lines 378-383):
```abap
TYPES: BEGIN OF gty_vttk_cond,
         tknum     TYPE vttk-tknum,
         tpbez     TYPE vttk-tpbez,    " Condition record (freight reference)
         tdlnr     TYPE tdlnr,
         zzres_des TYPE vttk-zzres_des, " Vendor change reason
       END OF gty_vttk_cond.
```

---

### Module 6 -- HANDLE_RATE_ERROR

**Purpose**: Raise or suppress the rate-not-found error based on interchange-vendor status.

**Current location**: CLS include (`validate_rate` method), Lines 1078-1095.

```abap
METHOD handle_rate_error.
  IF lw_freight_amt IS INITIAL AND gw_intr_cng_vend = ''.
    " Send email to PNC team
    IF lt_mail_id IS NOT INITIAL.
      CALL FUNCTION 'Z_SCE_SEND_MAIL'
        EXPORTING
          im_tknum  = gw_final-tknum
          im_signi  = lw_signi
          im_route  = lw_vttk-route
          im_mfrgr  = lw_lips-mfrgr
          it_mailid = lt_mail_id
          im_tdlnr  = gw_final-tdlnr
        IMPORTING
          et_return = lt_ret.
    ENDIF.
    MESSAGE 'Rate is not maintained,contact PNC team'(077) TYPE 'E'.
  ELSE.
    gw_add03 = lw_add03.
  ENDIF.
ENDMETHOD.
```

**Error suppression logic**:
- Error raised when: `lw_freight_amt IS INITIAL` **AND** `gw_intr_cng_vend = ''`
- Error suppressed when: `gw_intr_cng_vend = 'X'` (R13/R16 interchange scenario)

**Email notification FM -- Z_SCE_SEND_MAIL**:

| Parameter   | Direction | Type              | Description                    |
|-------------|-----------|-------------------|--------------------------------|
| `im_tknum`  | Import    | TKNUM             | Shipment number                |
| `im_signi`  | Import    | SIGNI             | Truck number (vehicle ID)      |
| `im_route`  | Import    | ROUTR             | Route                          |
| `im_mfrgr`  | Import    | MFRGR             | Material freight group         |
| `it_mailid` | Import    | ZEHS_EMAIL_RECIPIENTS_TT | Email recipient list   |
| `im_tdlnr`  | Import    | TDLNR             | Vendor (carrier)               |
| `et_return` | Export    | BAPIRET2_T        | Return messages                |

Mail recipients are configured in `ZLOG_EXEC_VAR` under name `ZSCE_QWIK_RESTRICT_EXEC_MAILID`.

---

### Module 7 -- UPDATE_SHIPMENT_HEADER

**Purpose**: Apply the condition record number to the shipment header description field.

This module assumes the per-save-cycle global reset has already occurred; therefore `gw_knumh` (and any dependent state) corresponds to the current save decision only.

**Current location**: Main program, Lines 2232-2256.

```abap
METHOD update_shipment_header.
  " Standard condition record update
  IF gw_knumh IS NOT INITIAL.
    gw_header-description  = gw_knumh.
    gw_headerx-description = 'C'.
  ENDIF.

  " Interchange vendor override
  IF gw_intr_cng_vend = 'X'.
    gw_header-service_agent_id = gw_final-tdlnr.     " New vendor
    gw_header-description      = gw_vttk_cond-tpbez. " OLD condition record
    gw_header-zzres_des        = gw_vttk_cond-zzres_des. " OLD reason code
  ENDIF.
ENDMETHOD.
```

**BAPI_SHIPMENT_CHANGE field mapping** (for R13/R16):

| BAPI Header Field          | BAPI Action Field                 | Value (R13/R16)                      |
|----------------------------|-----------------------------------|--------------------------------------|
| `service_agent_id`         | `service_agent_id` = 'C'          | New vendor (user-selected)           |
| `description`              | `description` = 'C'              | KNUMH (condition record) or old TPBEZ|
| `zzres_des`                | (set directly)                    | Selected reason or old reason        |
| `special_procedure_id`     | **Not set**                       | Skipped for R13/R16                  |
| `container_id`             | `container_id` = 'C' (if truck changed) | Truck number                  |
| `shipment_num`             | (key field)                       | Shipment number                      |

**BAPI call** (Main program, Lines 2259-2264):
```abap
CALL FUNCTION 'BAPI_SHIPMENT_CHANGE'
  EXPORTING
    headerdata       = gw_header
    headerdataaction = gw_headerx
  TABLES
    return           = lt_return.
```

**Post-BAPI commit** (Lines 2270-2282):
```abap
READ TABLE lt_return TRANSPORTING NO FIELDS WITH KEY type = 'E'.
IF sy-subrc NE 0.
  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
    EXPORTING wait = 'X'.
  " Wait loop: verify vendor update in VTTK (up to 60 seconds)
  DO 60 TIMES.
    SELECT SINGLE tdlnr FROM vttk INTO gw_tdlnr WHERE tknum = <gfs_final>-tknum.
    IF sy-subrc = 0 AND ( <gfs_final>-tdlnr = gw_tdlnr ).
      WAIT UP TO 1 SECONDS.
      EXIT.
    ELSE.
      WAIT UP TO 1 SECONDS.
    ENDIF.
  ENDDO.
ELSE.
  CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
  MESSAGE e040(zlog) WITH text-052.
  RETURN.
ENDIF.
```

---

### Module 8 -- APPLY_SPECIAL_PROCEDURE

**Purpose**: Set the special procedure on the shipment header. **This is intentionally skipped for R13/R16.**

This module assumes the per-save-cycle global reset has already occurred; therefore `gw_global_flag`, `gw_rate_app`, and `gw_add03` reflect only the current transaction (and in Mode B, where rate validation is skipped, special procedure assignment is not triggered).

**Current location**: Main program, Lines 2241-2249.

```abap
METHOD apply_special_procedure.
  IF gw_global_flag = abap_true AND gw_rate_app = abap_true.
    IF gw_add03 = 'PTPK'.
      gw_header-special_procedure_id  = 'PTPK'.
      gw_headerx-special_procedure_id = 'C'.
    ELSE.
      gw_header-special_procedure_id  = 'PREM'.
      gw_headerx-special_procedure_id = 'C'.
    ENDIF.
  ENDIF.
ENDMETHOD.
```

**R13/R16 behaviour**: `gw_global_flag` is `abap_false` (never set for R13/R16 -- see Module 2). Therefore the entire IF block is bypassed and no special procedure is assigned.

---

### Module 9 -- UPDATE_SHIP_FLAG_LOG

**Purpose**: Update the shipment flag change log with status 'TFN' for applicable reason codes.

**Current location**: Main program, Lines 2883-2888.

```abap
METHOD update_ship_flag_log.
  IF lw_vendres(3) = 'R01' OR lw_vendres(3) = 'R13' OR
     lw_vendres(3) = 'R14' OR lw_vendres(3) = 'R15'.
    CALL FUNCTION 'Z_LOG_SHIPFLLOG_UPDATE'
      EXPORTING
        i_shnumber = gw_final-tknum
        i_status   = 'TFN'.
  ENDIF.
ENDMETHOD.
```

**R13**: Included in the IF condition --> TFN status is written.
**R16**: **Not included** --> TFN status is NOT written.

**FM interface -- Z_LOG_SHIPFLLOG_UPDATE**:

| Parameter    | Direction | Type       | Description                 |
|--------------|-----------|------------|-----------------------------|
| `i_shnumber` | Import    | OIG_SHNUM  | Shipment number             |
| `i_status`   | Import    | CHAR7      | New status code (e.g. 'TFN')|

This FM inserts a record into table `ZLOG_SHIPFLLOG` with old status, new status, timestamp, and user.

---

## 3. Key Global Variables

| Variable             | Type         | Declared In | Purpose                                                  |
|----------------------|--------------|-------------|----------------------------------------------------------|
| `gw_global_flag`     | CHAR1        | TOP         | Premium rate flag (abap_true for R15/R18 only)           |
| `gw_gbl_old_tdlnr`  | TDLNR        | TOP         | Old vendor for premium rate lookup (R15/R18 only)        |
| `gw_rate_app`        | CHAR1        | TOP         | Rate applicability flag (set in validate_rate)           |
| `gw_rate_chk_done`   | CHAR1        | TOP         | Rate check done flag (prevents re-execution)             |
| `gw_knumh`           | KNUMH        | TOP         | Condition record number returned by freight FM           |
| `gw_add03`           | VTTK_ADD03   | TOP         | Additional field 03 (PTPK/PREM indicator)                |
| `gw_intr_cng_vend`   | CHAR1        | TOP         | Interchange vendor flag ('X' = active)                   |
| `gw_vttk_cond`       | GTY_VTTK_COND| TOP        | Shipment header condition data (for interchange)         |
| `gw_vend_res`        | CHAR80       | TOP         | Current vendor-change reason context                     |
| `gw_exec_var`        | GTY_EXEC_VAR | TOP         | Rate rectification config (name, shtyp, active)          |
| `gw_final`           | GTY_FINAL    | TOP         | Current working record in the ALV loop                   |
| `gt_final`           | TABLE OF GTY_FINAL | TOP    | ALV output table (shipment line items)                   |
| `lw_vendres`         | CHAR80       | Main (local)| Full vendor-change reason description                    |
| `lw_rate_chk_done`   | CHAR1        | Main (local)| Local rate-check-done flag per save cycle                |

---

## 3a. Global State Reset Per Save Cycle

At the beginning of each save cycle (when processing the `SAVE` action for Screen `9000`), all working variables that drive the R13/R16 same-rate flow must be reset to their default/initial values. This prevents cross-save contamination and ensures that subsequent logic (rate validation, special-procedure assignment, and header updates) reflects only the current transaction.

In particular, these globals must be re-initialized for each save cycle:
- `gw_global_flag` (premium/global-rate flag)
- `gw_rate_app` (rate applicability flag)
- `gw_knumh` (condition record number returned by rate validation)
- `gw_add03` (additional field 03 used for special-procedure determination)

Modules `7` and `8` below assume this reset has happened; e.g., in Mode B where rate validation is skipped, `gw_knumh` remains initial and therefore the shipment header description is not updated by the same-rate flow.

## 4. Data Model

### 4.1 Custom Tables

| Table           | Description                              | Access  | Key Fields                         |
|-----------------|------------------------------------------|---------|------------------------------------|
| `ZLOG_EXEC_VAR` | Configuration/Feature-flag table         | Read    | MANDT, NAME, NUMB, SHTYP          |
| `ZLOG_TAA`      | Truck Assignment and Allocation          | R/W     | MANDT, SHNUMBER, VBTYP            |
| `ZYTTSPARA`     | YTTS Parameter table                     | Read    | MANDT, (keys vary)                 |
| `ZSCE_VEHI_BYPAS`| Vehicle bypass log                      | Write   | MANDT, (keys vary)                 |
| `ZLOG_SHIPFLLOG`| Shipment flag change log                 | R/W     | MANDT, TKNUM, SEQNO               |
| `ZLOG_SHIP_FLAG`| Shipment executable flag                 | R/W     | MANDT, TKNUM, CARRIER             |
| `ZLOG_BELT_ROUTE`| Belt-Route mapping                      | Read    | MANDT, BELT, ROUTE                |
| `ZSCMLTCLANEVEN`| Contract/rate table for carriers         | Read    | BELT, MFRGR, CARRIER, COUNTER     |
| `YTTSTX0001`    | YTTS truck assignment header             | R/W     | MANDT, AREA, REPORT_NO            |
| `YTTSTX0002`    | YTTS truck assignment item               | R/W     | MANDT, AREA, REPORT_NO, ITEM_NO   |
| `YTTSTM0001`    | YTTS truck master data                   | Read    | MANDT, TRUCK_NO                    |
| `YTTSA`         | YTTS audit log                           | Write   | MANDT, (keys vary)                 |

### 4.2 SAP Standard Tables Used

| Table    | Description                 | Access |
|----------|-----------------------------|--------|
| `VTTK`   | Shipment Header             | Read   |
| `VTTP`   | Shipment Item               | Read   |
| `LIKP`   | Delivery Header             | Read   |
| `LIPS`   | Delivery Item               | Read   |
| `MAKT`   | Material Descriptions       | Read   |
| `MARC`   | Plant Data for Material     | Read   |
| `VEKP`   | Handling Unit Header        | Read   |
| `TVRAB`  | Route-Zone Mapping          | Read   |
| `TZONE`  | Zone-Country Mapping        | Read   |
| `LFA1`   | Vendor Master (General)     | Read   |
| `VBAP`   | Sales Order Item            | Read   |

### 4.3 Key Custom Structures and Types

```abap
" Shipment header condition data (for interchange detection)
TYPES: BEGIN OF gty_vttk_cond,
         tknum     TYPE vttk-tknum,
         tpbez     TYPE vttk-tpbez,       " Condition record ref
         tdlnr     TYPE tdlnr,
         zzres_des TYPE vttk-zzres_des,   " Vendor change reason
       END OF gty_vttk_cond.

" ALV output structure
TYPES: BEGIN OF gty_final,
         chkbx    TYPE char1,
         tknum    TYPE tknum,
         tpnum    TYPE pnum,
         area     TYPE yarea,
         report_no TYPE yreport_no,
         item_no  TYPE posnr_vl,
         vbeln    TYPE vbeln_vl,
         tdlnr    TYPE zscm_carrier,      " Vendor / Carrier
         truck_no TYPE ytruck_no,
         truck_no_t TYPE ytruck_no,
         function TYPE ystats,
         posnr    TYPE posnr_vl,
         matnr    TYPE matnr,
         name1_k  TYPE name1,
         lfimg    TYPE lfimg,              " Quantity
         meins    TYPE meins,              " Unit of measure
         vgbel    TYPE vgbel,
         vgpos    TYPE vgpos,
         werks    TYPE werks_d,
         route    TYPE route,
         vtweg    TYPE vtweg,
         mfrgr    TYPE mfrgr,             " Material freight group
         shtyp    TYPE shtyp,
         row_edit TYPE lvc_t_styl,
         mna_flg  TYPE char1,
       END OF gty_final.

" Rate lookup structure
TYPES: BEGIN OF gty_rate,
         belt    TYPE zbelt_de,
         mfrgr   TYPE mfrgr,
         carrier TYPE zscm_carrier,
         counter TYPE counter,
         date_from TYPE zdate_from,
         date_to   TYPE zdate_to,
         status    TYPE zscm_status,
       END OF gty_rate.

" Execution variable config structure
TYPES: BEGIN OF gty_exec_var,
         name   TYPE rvari_vnam,
         shtyp  TYPE shtyp,
         active TYPE zactive_flag,
       END OF gty_exec_var.
```

---

## 5. Full Call Graph

```
ZLOG_CHNGE_TRUCK_VEND  [PROGRAM - main entry]
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_TOP            [INCLUDE - Global data/types]
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_SEL            [INCLUDE - Selection screen]
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_CLS            [INCLUDE - Local classes]
 â”‚     â”œâ”€â”€ lcl_change_truck_vend=>select_data
 â”‚     â”‚     â””â”€â”€ ZSCMLTCLANEVEN            [TABLE - rate/carrier for Mode A dropdown]
 â”‚     â”œâ”€â”€ lcl_event_reciever=>data_changed  [ALV event - captures TDLNR/TRUCK_NO/LFIMG changes]
 â”‚     â”‚     â””â”€â”€ gt_field_flag             [FLAG TABLE - marks which fields changed]
 â”‚     â”œâ”€â”€ lcl_event_reciever=>data_changed_finished [ALV event - builds gt_change_field]
 â”‚     â”‚     â””â”€â”€ gt_final_copy             [SNAPSHOT - original display state for old/new comparison]
 â”‚     â”œâ”€â”€ lcl_change_truck_vend=>validate_rate
 â”‚     â”‚     â”œâ”€â”€ Z_EFR_PROD_CAT            [FM - product category]
 â”‚     â”‚     â”œâ”€â”€ Z_SCM_GET_BUSINESS        [FM - business ID]
 â”‚     â”‚     â”œâ”€â”€ Z_SCM_EFR_CHECK           [FM - EFR contract check]
 â”‚     â”‚     â”œâ”€â”€ Z_SCE_CONTRACT_TYPE       [FM - contract type]
 â”‚     â”‚     â”œâ”€â”€ Z_SCE_SHIP_FREIGHT_CAL_QWIK [FM - freight rate calc]
 â”‚     â”‚     â”œâ”€â”€ Z_APPLICATION_LOG_CREATE  [FM - application log]
 â”‚     â”‚     â””â”€â”€ Z_SCE_SEND_MAIL           [FM - email notification]
 â”‚     â””â”€â”€ lcl_change_truck_vend=>include_delv
 â”‚           â””â”€â”€ ZSCM_GET_OPENORDQTY       [FM - open order qty]
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_MOD            [INCLUDE - Screen modules / lcl_main]
 â”‚     â”œâ”€â”€ lcl_main=>fetch_item_data
 â”‚     â”‚     â””â”€â”€ ZSCM_GET_OPENORDQTY       [FM]
 â”‚     â”œâ”€â”€ lcl_main=>validate_include
 â”‚     â”œâ”€â”€ lcl_main=>de_link_del           [BAPI_SHIPMENT_CHANGE]
 â”‚     â”œâ”€â”€ lcl_main=>deactivate_del        [BAPI_OUTB_DELIVERY_CHANGE]
 â”‚     â””â”€â”€ lcl_main=>remove_delivery_from_src_i
 â”‚           â””â”€â”€ Z_SCE_TRUCK_WEIGHT_VALIDATION [FM]
 â”œâ”€â”€ ZLOG_CHNGE_TRUCK_VEND_STATUO01       [INCLUDE - Screen 9005/9006 status]
 â”œâ”€â”€ AT SELECTION-SCREEN
 â”‚     â””â”€â”€ obj->validate_include
 â”œâ”€â”€ START-OF-SELECTION (p_rb1 = Enhanced)
 â”‚     â”œâ”€â”€ go_assign->select_data
 â”‚     â””â”€â”€ CALL SCREEN 9000
 â”œâ”€â”€ START-OF-SELECTION (p_rb2 = Standard)
 â”‚     â””â”€â”€ ZSCM_GET_REASSIGN_DETAILS      [FM]
 â””â”€â”€ MODULE user_command_9000 [SAVE]
       â”œâ”€â”€ gt_field_flag check             [DETECT vendor change: 'TDLNR' in flag table]
       â”œâ”€â”€ CALL SCREEN 9004                [POPUP - vendor reason selection (R13/R16/etc)]
       â”‚     â””â”€â”€ go_assign->fill_vendor_reason [METHOD - populate reason code list]
       â”œâ”€â”€ Z_SCM_FCM_VEND_ELGBTY_CHK      [FM - vendor eligibility]
       â”œâ”€â”€ Z_SCM_VENDOR_COMPANY_VALIDATE   [FM - vendor company code]
       â”œâ”€â”€ Z_SCE_SO_GSTN_VALIDATION        [FM - GSTN check]
       â”œâ”€â”€ Z_SCE_GET_PLANT_MFRGR_SHP       [FM - plant/material group]
       â”œâ”€â”€ Z_SCE_TRUCK_WEIGHT_VALIDATION   [FM - weight check]
       â”œâ”€â”€ go_assign->validate_rate        [METHOD - rate validation]
       â”œâ”€â”€ BAPI_SHIPMENT_CHANGE            [Standard BAPI]
       â”œâ”€â”€ BAPI_TRANSACTION_COMMIT / ROLLBACK
       â”œâ”€â”€ Z_UPDATE_VEHICLE_NO             [FM - vehicle number update]
       â”œâ”€â”€ Z_YTTS_UPDATE_T                 [FM - YTTS status update]
       â”œâ”€â”€ Z_UPDATE_YTTS2                  [FM - YTTS item update]
       â”œâ”€â”€ Z_SCM_SHP_VEND_SYNCTRF_API      [FM - TRF sync]
       â”œâ”€â”€ Z_LOG_SHIPFLLOG_UPDATE          [FM - ship flag log]
       â””â”€â”€ Z_PTC_EWM_BOE_DETAIL            [FM - BOE check]
```

---

## 6. Configuration Table Entries Required

All entries are in table `ZLOG_EXEC_VAR`:

| NAME                             | SHTYP | PURPOSE                                              |
|----------------------------------|-------|------------------------------------------------------|
| `ZSCM_RATE_RECTIFICATION`        | (per shipment type) | Master switch for rate rectification logic |
| `ZSCE_QWIK_RATE_VALIDATE`        | --    | Material freight groups requiring rate validation     |
| `ZSCE_QWIK_RATE_VALIDATE_SHTYP`  | (per shipment type) | Shipment types requiring rate validation |
| `ZSCM_INTCHNG_ORD`               | --    | Interchange vendor detection (remarks must match vendor-change context) |
| `ZSHIP_FLAG_UPDATE`              | --    | Enable ship-flag table updates                       |
| `ZSCM_SHP_VEND_TRF_UPD`         | --    | Enable TRF synchronisation API                       |
| `ZSCE_QWIK_RESTRICT_EXEC_MAILID` | --   | Email recipients for rate-not-found alerts           |
| `SCME_PF_BUSINESS`               | --    | Business ID mapping                                  |
| `SCME_PF_BUSINESSID`             | --    | Business ID lookup                                   |
| `SCME_PRODUCTCATEG_EXP`          | (per shipment type) | Product category mapping             |
| `SCME_PF_TMS_SERVCAT`            | (per shipment type) | Service product mapping              |
| `SCME_SUBFORMATID`               | --    | Sub-format ID mapping                                |
| `SCME_POLM_SUBFORMATID`          | --    | POLM sub-format mapping                              |
| `ZSCM_SHP_VEND_CHANGE_REST_CDR`  | --    | Vendor-change condition record restriction           |
| `SCME_CHK_MFG_MARC_SUBFORMATID`  | --    | MARC-based sub-format check                          |
| `ZSCE_VENDOR_ZLOG_REASSIGNCHECK` | (per shipment type) | Vendor existence check on shipment   |
| `ZSCM_EFR_CHECK_REASSIGN`        | (per shipment type) | EFR contract check toggle            |

---

## 7. Locking Strategy

The program uses SAP standard enqueue/dequeue for database consistency:

| Table          | Lock Object            | Mode | When                              |
|----------------|------------------------|------|-----------------------------------|
| `YTTSTX0001`   | `E_TABLE` (generic)    | 'E'  | Before MODIFY yttstx0001         |
| `YTTSTX0002`   | `EZ_YTTSTX0002`        | 'E'  | Per-row before MODIFY yttstx0002 |
| `ZLOG_TAA`     | `E_TABLE` (generic)    | 'E'  | Before MODIFY zlog_taa           |
| `YTTSA`        | `E_TABLE` (generic)    | 'E'  | Before MODIFY yttsa              |

Pattern (example for YTTSTX0001):
```abap
CALL FUNCTION 'ENQUEUE_E_TABLE'
  EXPORTING mode_rstable = 'E'  tabname = 'YTTSTX0001'
  EXCEPTIONS foreign_lock = 1  system_failure = 2  OTHERS = 3.

IF sy-subrc EQ 0.
  MODIFY yttstx0001 FROM TABLE gt_yttstx0001.
  IF sy-subrc = 0.
    lw_commit = abap_true.
  ENDIF.

  CALL FUNCTION 'DEQUEUE_E_TABLE'
    EXPORTING mode_rstable = 'E'  tabname = 'YTTSTX0001'.
ENDIF.
```

Final commit:
```abap
IF lw_commit = abap_true.
  COMMIT WORK AND WAIT.
ENDIF.
```

---

## 8. Application Logging

Rate-check results are logged via FM `Z_APPLICATION_LOG_CREATE`:

```abap
CONCATENATE gw_final-tknum lw_sub_format1 lw_contract_type
            gw_global_flag lv_freight_amt
  INTO lw_objectkey SEPARATED BY '/'.

CALL FUNCTION 'Z_APPLICATION_LOG_CREATE'
  EXPORTING
    i_objectkey = lw_objectkey      " e.g. '0000054272/POYY/FTL/ /125.50'
    i_object    = 'ZSCE'
    i_subobject = 'SHP_REASSIGN'
    it_return   = lt_return_log.    " Contains S or E type message
```

**Log key format**: `<TKNUM>/<SUB_FORMAT>/<CONTRACT_TYPE>/<GLOBAL_FLAG>/<FREIGHT_AMT>`

---

## 9. Message Classes

| Class   | Number | Text                                               | Type | Usage                              |
|---------|--------|-----------------------------------------------------|------|------------------------------------|
| `ZLOG`  | 077    | Rate is not maintained, contact PNC team            | E    | Rate validation failure            |
| `ZLOG`  | 040    | (Generic with text parameter)                       | S/E  | Various messages                   |
| `ZLOG`  | 995    | (Success message after BAPI commit)                 | S    | Shipment changed successfully      |
| `ZLOG`  | 000    | (Generic with message variable)                     | S/E  | Parametric messages                |
| `ZLOGE` | --     | (Error message class)                               | E    | Error scenarios                    |

---

## 10. Rate Applicability Check -- Detailed Flow

Before the freight calculation FM is called, the `validate_rate` method performs a chain of checks to determine if rate validation is applicable. This chain is in CLS include Lines 740-755:

```
1. Read VTTK for the shipment --> get shtyp, route
2. Check ZLOG_EXEC_VAR for ZSCE_QWIK_RATE_VALIDATE_SHTYP matching the shtyp
3. Read TVRAB for route --> get destination zone (knend)
4. Read TZONE for zone --> get country (land1)
5. Check country = 'IN' (India)
6. Read VTTP --> get first delivery
7. Read LIPS --> get material freight group (mfrgr)
8. Check ZLOG_EXEC_VAR for ZSCE_QWIK_RATE_VALIDATE matching the mfrgr
9. If all pass --> gw_rate_app = abap_true
```

Only when `gw_rate_app = abap_true` does the system proceed to determine business parameters and calculate freight.

---

## 11. Vendor Field Value-Help -- Both Modes

### 11.1 Mode A -- Dropdown from Rate Contracts (rate rectification active)

When `gw_exec_var-active = abap_true`, the vendor field in the ALV is presented as a dropdown (CLS include `select_data`, Lines 386-437):

```
1. Loop through gt_final to collect belt-route-material group combinations
2. Read ZLOG_BELT_ROUTE for belt matching each route
3. Query ZSCMLTCLANEVEN for active carriers:
      WHERE belt = <belt>
        AND mfrgr = <material freight group>
        AND date_from <= sy-datum
        AND date_to   >= sy-datum
4. Filter: DELETE where status NE 'R'   (only rank-R carriers)
5. Deduplicate by carrier
6. Populate gt_dropdown (TYPE lvc_t_drop) with each carrier as a value
7. CALL go_grid->set_drop_down_table EXPORTING it_drop_down = gt_dropdown
8. Field catalog TDLNR: f4availabl = 'X', drdn_hndl = 1  (handle 1 = gt_dropdown)
```

### 11.2 Mode B -- F4 Search Help Against Vendor Master (rate rectification not active)

When `gw_exec_var-active` is initial (config not active for this shipment type):

```
1. No dropdown is populated (gt_dropdown remains empty, set_drop_down_table is not called)
2. Field catalog TDLNR: f4availabl = 'X', ref_field = 'LIFNR', ref_table = 'LFA1'
3. When user presses F4 on the TDLNR cell, standard SAP search help for LFA1-LIFNR fires
4. User searches/browses by vendor code, name, or other LFA1 attributes
5. Selected LIFNR is written into the TDLNR cell
6. data_changed event fires, captures the change (see Section 2a.4)
```

> The field format for TDLNR is `ZSCM_CARRIER` (custom data element). Its reference to `LIFNR`/`LFA1` provides the standard vendor search help automatically through the ABAP Data Dictionary search-help inheritance.

---

## 12. Selection Screen Definition

From `ZLOG_CHNGE_TRUCK_VEND_SEL`:

```abap
SELECTION-SCREEN: BEGIN OF BLOCK b1 WITH FRAME TITLE text-098.
  PARAMETERS: p_rb1 RADIOBUTTON GROUP g1 DEFAULT 'X'.  " Enhanced
  PARAMETERS: p_rb2 RADIOBUTTON GROUP g1.               " Standard
SELECTION-SCREEN: END OF BLOCK b1.

SELECTION-SCREEN BEGIN OF BLOCK b2 WITH FRAME TITLE text-001.
  SELECT-OPTIONS: s_tknum FOR vttk-tknum NO INTERVALS NO-EXTENSION OBLIGATORY.
SELECTION-SCREEN END OF BLOCK b2.

SELECTION-SCREEN BEGIN OF SCREEN 100 AS SUBSCREEN.
  SELECT-OPTIONS: s_shipno FOR vttk-tknum NO INTERVALS NO-EXTENSION,
                  s_delno  FOR likp-vbeln NO INTERVALS MODIF ID del.
SELECTION-SCREEN END OF SCREEN 100.
```

---

## 13. Testing Scenarios

### 13.1 R13 -- Transport Failure (Same Rate)

| # | Scenario                                                    | Expected Result                                                                |
|---|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1 | Change vendor with R13, rate exists for original vendor     | BAPI success, KNUMH written to header description, TFN status logged           |
| 2 | Change vendor with R13, no rate but existing condition record on shipment | Interchange vendor active, old condition record retained, no error |
| 3 | Change vendor with R13, no rate and no existing condition record | Error "Rate is not maintained", email sent to PNC team                  |
| 4 | Change vendor with R13, verify special procedure NOT set    | PTPK/PREM fields remain blank                                                 |
| 5 | Change vendor with R13, verify gw_global_flag remains false | i_global_flag passed as abap_false to freight FM                               |

### 13.2 R16 -- Business Exigency (Same Rate)

| # | Scenario                                                    | Expected Result                                                                |
|---|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1 | Change vendor with R16, rate exists for original vendor     | BAPI success, KNUMH written to header description, TFN status **NOT** logged   |
| 2 | Change vendor with R16, no rate but existing condition record | Interchange vendor active, old condition record retained, no error           |
| 3 | Change vendor with R16, no rate and no existing condition record | Error "Rate is not maintained", email sent                              |
| 4 | Verify R16 is NOT in TFN status update condition            | Z_LOG_SHIPFLLOG_UPDATE NOT called with 'TFN' for R16                          |

### 13.3 Comparison with R15/R18

| # | Scenario                                                    | Expected Result                                                                |
|---|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1 | Change vendor with R15, verify gw_global_flag = abap_true   | i_global_flag = abap_true to freight FM, special procedure set                 |
| 2 | R15 with rate found, verify PTPK or PREM assigned           | Special procedure ID set based on e_add03 value                                |
| 3 | R15 does NOT set interchange vendor flag                     | gw_intr_cng_vend remains blank                                                 |

### 13.4 Vendor Field Input -- Mode A (Rate Rectification Active)

| # | Scenario                                                                     | Expected Result                                                                                      |
|---|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| 1 | Execute Enhanced path with rate rectification config active for shipment type | TDLNR cell shows dropdown button; dropdown list populated from ZSCMLTCLANEVEN with carriers having status='R' and valid dates |
| 2 | Dropdown shows carriers, user selects a different carrier from list           | `data_changed` fires, new TDLNR written to all rows in `gt_final`, 'TDLNR' added to `gt_field_flag` |
| 3 | User opens dropdown but re-selects the same carrier                           | No change detected in save; reason popup NOT triggered; `lw_final-tdlnr = <gfs_final>-tdlnr`         |
| 4 | Dropdown list is empty (no carriers in ZSCMLTCLANEVEN for belt/mfrgr)         | Empty dropdown shown; user cannot select; should handle gracefully (no crash)                        |
| 5 | F4 key pressed on TDLNR cell in Mode A                                       | Dropdown appears (drdn_hndl=1 takes priority over ref_table); not an LFA1 F4 search                 |

### 13.5 Vendor Field Input -- Mode B (Rate Rectification Not Active)

| # | Scenario                                                                     | Expected Result                                                                                      |
|---|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| 1 | Execute Enhanced path with rate rectification config NOT active for shipment type | TDLNR cell is editable; F4 key triggers standard SAP LFA1/LIFNR search help                  |
| 2 | User presses F4 on TDLNR cell; searches by name "ABC Logistics"; selects result | Selected LIFNR populated in TDLNR cell; `data_changed` fires; change captured in `gt_field_flag`  |
| 3 | User types a vendor code directly without using F4                            | Value accepted; on tab/enter `data_changed` fires; 'TDLNR' added to `gt_field_flag`                 |
| 4 | User types an invalid/non-existent vendor code                               | No LFA1 validation at cell level (free-text); validation occurs at save (vendor eligibility FM)      |
| 5 | Verify `gw_fcat-ref_field = 'LIFNR'` and `gw_fcat-ref_table = 'LFA1'` set correctly | F4 search help for LFA1-LIFNR fires; not an empty or wrong search help                      |
| 6 | User enters vendor via Mode B F4, saves with reason R13                      | Same R13 flow applies: original vendor used for rate check, TFN logged                              |

### 13.6 Edge Cases

| # | Scenario                                                    | Expected Result                                                                |
|---|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1 | Rate rectification config inactive for shipment type        | Mode B active; vendor changeable via F4; rate validation skipped (no freight-rate FM call; `gw_knumh` remains initial / no `KNUMH` update)               |
| 2 | Vendor not changed (same vendor re-selected or re-entered)  | `lw_final-tdlnr = <gfs_final>-tdlnr`; no reason popup; no rate check; standard save |
| 3 | User cancels on reason popup (Screen 9004)                  | Vendor reverted to original in all rows; grid refreshed; processing halted     |
| 4 | Multiple line items in ALV; user changes TDLNR on one row   | `data_changed` applies new vendor to ALL rows (current design); reason popup on save |
| 5 | User changes TDLNR first, then edits a non-TDLNR field (e.g., `TRUCK_NO`) before SAVE | Vendor-change reason popup (Screen `9004`) still triggers on save; non-`TDLNR` edits must not suppress the popup; cancel reverts TDLNR to the original snapshot |
| 6 | Quantity in KG                                              | Converted to MT before freight FM call                                         |
| 7 | Vendor changed in Mode B (no rate config); rate R13 selected | Rate validation skipped (config not active); BAPI called with new vendor; no KNUMH written (`gw_knumh` remains initial) |
| 8 | Transition: config was inactive (Mode B session), then activated | New session required; `select_data` re-executed to rebuild dropdown for Mode A |

---

## 14. Enhancements / User Exits

| Exit/Enhancement | Type        | Usage                                                        |
|------------------|-------------|--------------------------------------------------------------|
| `ZXV56U11`       | User Exit   | Receives vendor-change reason via `IMPORT lw_vendres FROM MEMORY ID 'ZZRES_DES'`. Not directly called but data is exported for it. |

---

## 15. Authorization

```abap
AUTHORITY-CHECK OBJECT 'ZLOG_AVAPS'
  ID 'ZACTN' FIELD '01'.
```

Authorization object `ZLOG_AVAPS` with action field value '01' is checked at selection screen. Failure results in message `e000(zlog)`.

---

*End of Technical Specification (base v1.1 content)*


---

## 16. Implementation Governance Addendum (v1.2)

### 16.1 Mandatory FR-16 Code Change (Not Optional)

To satisfy FR-16, the save flow must explicitly reset cross-save globals before row processing begins.

**Implementation location**: `MODULE user_command_9000` in main report include, immediately before the loop:

```abap
" Existing context
CLEAR: lw_flag_dy, lw_vres_c, lw_rate_chk_done.

" FR-16 mandatory reset block (insert here)
CLEAR: gw_global_flag,
       gw_rate_app,
       gw_knumh,
       gw_add03.

LOOP AT gt_final ASSIGNING <gfs_final> WHERE chkbx = abap_true.
```

**Insertion point reference**: around the `CLEAR: lw_flag_dy,lw_vres_c,lw_rate_chk_done.` block in `ZLOG_CHNGE_TRUCK_VEND` save processing.

### 16.2 Implementation Status Ledger

| Change ID | Scope | Primary Location | Status | Exit Criteria |
|---|---|---|---|---|
| CH-01 | Mode B F4 help for vendor field (`LFA1/LIFNR`) | `FORM fill_fldcat` and optional `FORM create_fcat` | Planned | F4 in Mode B resolves to vendor master help; test case 13.5-1/2/5 pass |
| CH-02 | Robust vendor-change popup trigger independent of transient field flags | `lcl_event_reciever=>data_changed`, `MODULE user_command_9000` | Planned | Popup triggers on snapshot diff even after non-TDLNR edits; test case 13.6-5 pass |
| CH-03 | FR-16 per-save global reset | `MODULE user_command_9000` | Planned | No stale values of `gw_global_flag`, `gw_rate_app`, `gw_knumh`, `gw_add03` across saves |
| CH-04 | 9-module modularization of inline R13/R16 flow | `user_command_9000` + `validate_rate` decomposition | Planned | Inline blocks replaced by named methods/modules with equivalent behavior |
| CH-05 | Evidence-linked acceptance sign-off | Section 13 + project test evidence pack | Planned | Every FR has executed test and artifact link |

### 16.3 Review Comment Traceability Matrix

| Review ID | Review Comment Summary | TS Coverage | Status | Additional Action |
|---|---|---|---|---|
| RC-01 | Mode B vendor F4 help missing | Section 2a.3 + change table row for `fill_fldcat`/`create_fcat` | Handled in design | Implement CH-01 and validate via 13.5 tests |
| RC-02 | Vendor popup can be skipped after non-TDLNR edits | Section 2a.4/2a.5 + change table rows for `data_changed` and `user_command_9000` | Handled in design | Implement CH-02 and validate via 13.6-5 |
| RC-03 | Globals not reset per save | Section 3 + assumptions in modules 7/8 | Partially handled | Mandatory FR-16 insertion (Section 16.1) required |
| RC-04 | Modularization objective not delivered | Section 2 proposed 9-module design | Handled as target | Execute CH-04 with implementation sign-off |
| RC-05 | Acceptance criteria not test-evidence based | Section 13 scenarios | Partially handled | Link each scenario to execution artifact and FR ID |
| RC-06 | TS reads as proposal, not tracked execution plan | Section 2a + design narrative | Partially handled | Use status ledger (Section 16.2) during delivery |

### 16.4 Execution Sequence

| Order | Change ID | Dependency |
|---|---|---|
| 1 | CH-03 | None; must be first to avoid test false positives from stale globals |
| 2 | CH-01 | Independent; enables Mode B user flow correctness |
| 3 | CH-02 | Depends on stable snapshot behavior and save-flow alignment |
| 4 | CH-04 | Should be done after CH-01/CH-02/CH-03 are behavior-stable |
| 5 | CH-05 | Final validation/sign-off step |

---

## 17. Evidence Requirements for Sign-Off

| Evidence ID | Requirement Coverage | Artifact Type |
|---|---|---|
| EV-01 | FR-14 | Screen capture + field catalog runtime values |
| EV-02 | FR-15 | Scenario replay showing popup trigger robustness |
| EV-03 | FR-16 | Debug/log proof of reset at save entry |
| EV-04 | FR-02/FR-03 | Freight FM input trace |
| EV-05 | FR-09/FR-10 | Ship flag log DB extract for R13 vs R16 |
| EV-06 | FR-07 | Shipment header before/after record comparison |
| EV-07 | FR-11 | Email trigger + application log |

---

*End of Technical Specification (v1.2)*

