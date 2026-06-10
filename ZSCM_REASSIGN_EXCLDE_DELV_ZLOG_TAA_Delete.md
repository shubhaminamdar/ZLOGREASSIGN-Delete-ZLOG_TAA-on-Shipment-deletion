# ZLOG_TAA Delete on Delivery Exclude — ZSCM_REASSIGN_EXCLDE_DELV

**Program:** `ZLOG_CHNGE_TRUCK_VEND`  
**Function Module:** `ZSCM_REASSIGN_EXCLDE_DELV`  
**Include:** `LZSCM_GET_OPENORDQTYTOP`  
**Function Group:** `ZSCM_GET_OPENORDQTY`  
**System:** RD2  
**Requirement:** Pass `gv_ship_org` as `SHNUMBER` in `ZLOG_TAA`, check if entry exists, and if found delete the row where `SHNUMBER = gv_ship_org` and `VBTYP = '8'`.

---

## Logic

When all deliveries are excluded (`gv_lines = gv_count`) and the shipment is removed successfully:

1. Use `gv_ship_org` as `SHNUMBER` in `ZLOG_TAA`.
2. Check for an entry with `SHNUMBER = gv_ship_org` and `VBTYP = '8'`.
3. If found, delete that row and commit.

**Note:** Delete runs only on full shipment removal (all deliveries excluded). Partial excludes continue to use `update_db` for tonnage adjustment.

---

## 1. `LZSCM_GET_OPENORDQTYTOP` — Class `cl_cal_qty` DEFINITION

Add new public method after `remove_delivery_from_src_e`:

```abap
            remove_delivery_from_src_e
            EXCEPTIONS error_ship_delete,
            delete_zlog_taa_entry.
```

---

## 2. `LZSCM_GET_OPENORDQTYTOP` — Class `cl_cal_qty` IMPLEMENTATION

Add new method before `ENDCLASS` (after `remove_delivery_from_src_e`):

```abap
  METHOD delete_zlog_taa_entry.
    CHECK gv_ship_org IS NOT INITIAL.
    CLEAR gw_log_taa.
    SELECT shnumber
           vbtyp
           tonnage
      FROM zlog_taa INTO gw_log_taa UP TO 1 ROWS
      WHERE shnumber = gv_ship_org
        AND vbtyp    = '8'.
    ENDSELECT.
    IF sy-subrc = 0.
      DELETE FROM zlog_taa
        WHERE shnumber = gv_ship_org
          AND vbtyp    = '8'.
      IF sy-subrc = 0.
        COMMIT WORK AND WAIT.
      ELSE.
        ROLLBACK WORK.
      ENDIF.
    ENDIF.
  ENDMETHOD.                    "delete_zlog_taa_entry
```

---

## 3. `ZSCM_REASSIGN_EXCLDE_DELV` — After successful shipment delete

In the `IF gv_lines = gv_count` block, after `remove_delivery_from_src_e` returns `sy-subrc = 0`, add:

```abap
  IF gv_lines = gv_count.
    CALL METHOD obj->remove_delivery_from_src_e(
      EXCEPTIONS
        error_ship_delete = 5 ).
    CASE sy-subrc.
      WHEN 0.
        et_msg[] = gt_msg[].
* Delete ZLOG_TAA entry for shipment (VBTYP = 8) if exists
        CALL METHOD obj->delete_zlog_taa_entry.
        et_msg[] = gt_msg[].
      WHEN 5.
        et_msg[] = gt_msg[].
        MESSAGE s000(zlog) WITH text-035 RAISING error_ship_delete.
    ENDCASE.
  ENDIF.
```

---

## Apply in SAP

1. **SE80** → Function Group `ZSCM_GET_OPENORDQTY` → Include `LZSCM_GET_OPENORDQTYTOP` → apply changes from sections 1 and 2.
2. **SE37** → `ZSCM_REASSIGN_EXCLDE_DELV` → apply change from section 3.
3. Activate function group and function module.
