# WFM — Survey Data Section Fix, Inventory Rebuild, Username Everywhere

**Backend verified**: full-codebase brace/paren balance across all 153 Java
files (same sandbox limitation as every round — no Maven Central access, so
this is static analysis, not a real `mvn compile`; please build locally).
**Frontend verified with a real `npm run build`** — exit 0, zero new
warnings (only the same 3 pre-existing warnings in files I never touched).

## 1. Survey Data section — actually fixed this time

Diagnosed first: your uploaded `WfmSidebar.js` had reverted to an older
version (still merging Survey pages into Utility Data, plus several old mock
nav items) even though `UtilityDataPage.js`/`SurveyDataPage.js`/`WfmApp.js`
already had the split from a previous round. Only the sidebar needed fixing.
**Survey Data is now its own section, positioned right after Utility Data**,
with all 5 survey tabs + its own Audit Logs — Utility Data's children list no
longer has any survey entries.

## 2. Inventory (was "Meter Management") — rebuilt on real data

**"Meter Management" renamed to "Inventory"**, both tabs now backed live by
`ProductionMeterController` instead of static mock data:

- **Issue Meter** — queries `meterStatus=IN_STORE` only (nothing else shows
  here). Checkbox-select one or many meters (built on `WfmDataTable`'s
  existing selection mechanism — added a small, purely-additive
  `onSelectionChange` prop rather than a parallel table implementation), pick
  a contractor from a **username** dropdown, click **Assign to Contractor**
  → one call to the new bulk-assign endpoint. Per-meter failures (wrong
  tenant, no longer IN_STORE, etc.) are reported individually without
  failing the whole batch.
- **Store** — queries `meterStatus=PENDING` only. Each row gets **Accept**
  (→ IN_STORE) and a new **Reject** action (→ `REJECTED`, reason required) —
  reject didn't exist before this round.

## 3. Backend: username-based org resolution, tenant-validated

Added `requireOrgByUsernameOrId()` to `ProductionMeterService` — resolves a
manufacturer/store/contractor by **username**, always scoped to
`tenant_code` + `org_type`. This scoping **is** the tenant validation, not a
separate check bolted on after: a username from another tenant, or the
right tenant but wrong org type, simply isn't found → 404. Same guarantee
you already had for numeric ids, now available for usernames too.

- `create()` / `storeAccept()` / `assignContractor()` all accept a username
  (preferred) or fall back to the numeric id (for any existing integrations).
- **New**: `reject()` (mirrors `storeAccept()`'s shape) and
  `assignContractorBulk()` (the "select many, pick one contractor" flow).
- **New**: `ProductionMeterResponse` now includes `mfgUsername`/
  `storeUsername`/`contractorUsername` — batch-resolved in one query
  (`resolveUsernames()`), not N+1 lookups per row.
- **New migration** `V4__production_meter_reject_workflow.sql` — adds
  `rejected_by`/`rejected_at`/`rejection_reason` to `production_meter`
  (additive, matches the pattern from earlier rounds — nothing existing
  touched).

### New/changed endpoints
```
POST /api/wfm/meters/production/reject                -> store rejects a PENDING meter
POST /api/wfm/meters/production/assign-contractor-bulk -> assign many meters to one contractor by username
```

## 4. "Everywhere use username, not id" — Production page

- Meter table: **Mfg ID / Store ID / Contractor ID** columns → **Manufacturer
  / Store / Contractor**, showing the resolved username (falls back to the
  raw id only if the org has no username set, so nothing silently
  disappears).
- Accept/Assign action modals: raw numeric "Store Org ID"/"Contractor Org
  ID" text inputs → real dropdowns populated from `orgApi`, listing
  `orgName (username)`.
- Filter row: Store ID / Contractor ID number inputs → dropdowns with the
  same org-name display (still send the numeric id to the query endpoint
  under the hood — no backend query-endpoint changes needed for this part).

## Scope note — what I did NOT touch

`UtilityConsumerData`'s contractor assignment already showed
`assignedContractorName` (not an id) before this round, so it was left
as-is. I focused the username work specifically on Production/Inventory
since that's what you called out explicitly. Say the word if you want the
same username-based *assignment* flow (not just display) added there too.

## Files changed

**Backend** (8): `V4__production_meter_reject_workflow.sql` (new),
`WfmOrgRepository.java`, `entity/ProductionMeter.java`,
`dto/response/ProductionMeterResponse.java`,
`dto/request/{StoreAcceptMeterRequest,AssignContractorRequest,
ProductionMeterRequest,BulkAssignContractorRequest(new),
RejectMeterRequest(new)}.java`, `service/ProductionMeterService.java`,
`controller/ProductionMeterController.java`

**Frontend** (6): `components/WfmSidebar.js`, `components/WfmDataTable.js`
(additive `onSelectionChange` prop only), `api/productionMeterApi.js`,
`pages/production/Production.js`, `pages/inventory/InventoryPage.js` (new),
`WfmApp.js`
