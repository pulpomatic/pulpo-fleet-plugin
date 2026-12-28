---
name: vehicles
description: Find, inspect and change vehicles in Pulpo. Lookup by plate, name, economic number or Pulpo ID (V-0012), vehicle details, status and status history, insurance policies, renting/leasing/purchase contract data, ITV or technical inspection date, odometer readings, change history, creating vehicles, changing status, archiving or deleting. Use for any question about one vehicle or a group of vehicles and for any vehicle edit.
---

# Pulpo vehicles: lookup and changes

## Find the vehicle

1. Use `pulpo_list_vehicles`. By full plate, one or many: every plate in `plates`, in a single call. It ignores spaces, hyphens and case, includes archived vehicles, and lists in `notFound` the plates no vehicle the user can access has. Never look up a full plate with `searchText` or a `registrationNumber` filter: they compare the plate as stored and miss `1234 ABC` when the user writes `1234ABC`. By name, economic number or part of a plate: `searchText`. By Pulpo ID (`V-0012`, `v12`, "el V 12"): the `pulpoId` field alone; `searchText` does not match it. The tool normalizes the format.
2. A Pulpo ID is the platform's permanent code (`platformCode`) for a vehicle, unique per account, never reused, and the only handle for a vehicle created with no plate. Never invent one and never send `platformCode` on create or update; it cannot be edited. It can be `null` on very old vehicles: identify those by plate, name or economic number.
3. Check the returned plate or `platformCode` really is what the user asked for. If the list is empty, say you found no vehicle with that plate or Pulpo ID among the vehicles the user can access (it may not exist or sit in a segment outside their access). Never fall back to a similar vehicle.
4. Archived vehicles are left out of lists unless `filters` has the condition `{"parent":"archived","archived":{"is":true}}` (`pulpoId` and `plates` lookups include them). Lists only ever cover the segments the user can access, and no filter widens that; to not narrow by segment add `{"parent":"segments","segments":{"all":null}}` inside `AND` (`all` is an operator of `segments`, never a field or a key next to `AND`), e.g. `{"AND":[{"parent":"segments","segments":{"all":null}},{"parent":"archived","archived":{"is":true}}]}`.
5. For the whole record use `pulpo_get_vehicle_details` with the numeric `vehicleId` from the list. Plate lists alone: `pulpo_get_vehicles_registration_numbers`.

## What details tell you

`pulpo_get_vehicle_details` returns technical data, the assigned driver, status, insurance, segments, tags, custom fields, and:

- `vehicleProperties` (contract data): `status` is `active`, `expiring`, `expired` or `missing`; `daysUntilExpiration` is negative when already expired; `completeness.missingFields` says exactly what is not filled in. Types: purchase, leasing, renting, rental.
- `compliance.itv`: `status` and `daysUntilExpiration` for the inspection (ITV, verificacion vehicular, revision tecnica, controle technique). Report in plain words: overdue by N days, due in N days, no date registered.
- An empty value (`null`, `""`, or `"-"` for year) means not filled in, not that Pulpo does not track it.

More reads: `pulpo_get_vehicle_status_history`, `pulpo_get_vehicle_change_history` (who changed what), `pulpo_list_vehicle_insurance` and `pulpo_get_vehicle_insurance_detail`, `pulpo_get_vehicle_assignments` and `pulpo_get_vehicle_latest_assignment` (driver history, see `drivers-assignments`), `pulpo_get_odometers_latest`, `pulpo_get_odometers_history` and `pulpo_list_odometers`, `pulpo_get_vehicle_upcoming_maintenances`, `pulpo_get_vehicle_alerts`, `pulpo_get_vehicle_score`. One reading: `pulpo_get_odometer` (read it before `pulpo_update_odometer`) and `pulpo_get_odometer_transaction` (the reading tied to a fuel load). Pickers and catalogs: `pulpo_get_vehicles_catalog` (id, name and plate only), `pulpo_get_vehicles_types`, `pulpo_get_vehicles_brands`, `pulpo_get_vehicle_statuses_catalog`, `pulpo_get_vehicle_properties_catalog`. `pulpo_export_vehicle_change_history` returns a file, not data to answer from.

## Before any write

The connector's write rules apply (it sends them with its instructions; summary in `getting-started`). What follows adds only this area's own rules.

## Changing a vehicle

- **`pulpo_update_vehicle` patches.** Send only what changes. `segments`, `tags` and `customFieldsData` replace the stored value when sent: call `pulpo_get_vehicle_details` first and send the full current value plus your change. Tags go by name and module (`{"tag": "...", "module": "vehicles"}`), not by id.
- **Plate, VIN, brand, model and year of an existing vehicle** go only through `pulpo_update_vehicle_basic_data`; `pulpo_update_vehicle` does not take them. Its preview is Pulpo's own evaluation, current and new value per field, with the fields to look at flagged: `CONFLICT` and `INVALID` fields are never written, and `BRAND_APPROXIMATE` needs the user to pick one of the listed brands (propose again with that exact brand). After the apply, report the per-field result. If instead the result says nothing was written and asks for `confirmed: true` (an older connector), show that table and call again with it only after the user's yes.
- **Catalog values** (status, type, ownership type, fuel type, brand): resolve each with `pulpo_resolve_catalog_id` using `className` `vehicles-status`, `vehicles-types`, `properties-types`, `fuel-types`, `vehicles-brands`. Exact match only. When it returns suggestions instead, write nothing: show the candidates by name and let the user choose, even when there is only one. For a brand with no match, retry with a shorter fragment ("Nis"), then look in `pulpo_get_vehicle_catalog_items` (`vehicles-brands`); if it is truly absent say you did not find it in the catalog (not that it does not exist) and ask whether to create it with `pulpo_create_catalog_item`.
- **Status:** `pulpo_update_vehicle_status` for one vehicle, with a reason when the user gives one (`statusChangeReason`); `pulpo_bulk_update_vehicle_status` for many (list the vehicles by plate in the confirmation).
- **Contract data** (renting, leasing, purchase): send `propertyTypeId` and `vehicleProperties` together, and always resend every current contract value plus the change (the backend replaces the record). Read `pulpo_get_vehicle_details` first, and `pulpo_read_vehicle_ownership_documents` for what the stored lease contracts, purchase invoices and titles say (document kind, issuer, validity, how the vehicle is held) before asking the user for values. Required: purchase needs `purchaseDate`; leasing and renting need `supplierId`, `referenceCode`, `endDate`, `odometerContracted`; rental needs `supplierId`, `referenceCode`, `endDate`. Carry over what the vehicle already has, ask only for what `completeness.missingFields` still lacks, and summarize before sending. Suppliers: `pulpo_get_suppliers_catalog`.
- **ITV:** `verificationDate` is the NEXT due date, not when the last inspection happened. If the user says it was done today, ask for the next due date before writing.
- **Creating:** `pulpo_create_vehicle` has no mandatory field. Ask what the user wants to fill in, create with what they give, resolve catalog values as above, and the plate must be unique (check it first with `plates` in `pulpo_list_vehicles`). Report the new vehicle's Pulpo ID from the response.
- **Odometer:** `pulpo_validate_odometer` before `pulpo_create_odometer` when the reading might conflict with earlier ones; exactly one unit (`km`, `mi` or `hrs`). `pulpo_update_odometer` replaces the reading: read it first. To request a new reading from the driver, resolve the vehicle and use `pulpo_request_odometer`. It goes to every driver assigned to the vehicle; say so when you show the preview, and wait for approval before sending the request.
- **Driver evidence:** `pulpo_request_driver_evidence` asks one or more drivers (up to 500 targets) in the driver app for a closed-catalog evidence type (`VEHICLE_REGISTRATION_CARD`, `INSURANCE_POLICY`, `DRIVER_LICENSE`, `LICENSE_PLATE`, `VEHICLE_PHOTOS`, `TIRES`; never use it for odometers — use `pulpo_request_odometer`). Pass `driverId`/`driverIds` for `DRIVER_LICENSE`, and `vehicleId`/`vehicleIds` for all other types (the assigned driver receives the push notification). Show the preview and wait for approval before sending; sent requests cannot be undone.
- **Insurance:** `pulpo_create_vehicle_insurance`, `pulpo_update_vehicle_insurance`; `pulpo_delete_vehicle_insurance` is irreversible.
- **Assignments** belong to `drivers-assignments`.

## Undo in this area

Status, the fields of `pulpo_update_vehicle` and basic data can be undone with `pulpo_undo_change` (the previous values are written back) as long as nobody changed them since and each had a value before; changing the status back does not reopen assignments or maintenances the status closed. A vehicle created here is undone by archiving it. Archives and deletes have no undo: the preview says so.

## Deleting and archiving

- `pulpo_archive_vehicles` hides vehicles from operational lists, they can no longer be edited, and they cannot be unarchived from Pulpo or from here. Only Pulpo Support can unarchive on request. Say exactly that in the question. Never offer an unarchive; if asked, refuse and send the user to Pulpo Support.
- `pulpo_delete_vehicle` and `pulpo_delete_vehicles_multiple` are permanent and can fail with a conflict while the vehicle has active maintenance, expenses or assignments. Offer archiving or inactive status first when the user's goal is only to stop using a vehicle.
- Confirm with plates or Pulpo IDs, never ids, and one action per yes.
