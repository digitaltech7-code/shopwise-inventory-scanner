# Implementation status — Beta 2

## Confirmed source-derived facts
- Staff login in the supplied Perfex Authentication_model queries the staff table by email, checks the password with `app_hasher()->CheckPassword`, and rejects inactive staff.
- The same method uses the normal browser session and handles 2FA by returning a two-factor challenge instead of establishing a logged-in staff session.
- Staff individual permissions are stored in the unprefixed `staff_permissions` table with `staff_id`, `feature`, and `capability` columns (confirmed in the supplied Staff_model).
- Inventory item view/edit checks in the supplied Inventory controller use the `warehouse_item` feature and `view` / `edit` capabilities.

## Beta 2 design decisions
- The mobile API does not call `Authentication_model::login()` because that method creates a browser session and is not a mobile token API.
- Password verification uses the same Perfex hasher helper; inactive accounts are denied.
- Accounts with either Perfex 2FA mode enabled are denied pending a dedicated mobile 2FA flow. This is intentionally fail-closed.
- API token is a 256-bit random opaque value; only SHA-256 hash is stored.
- Tokens expire in 12 hours, can be revoked at sign-out, and are invalidated if the staff account becomes inactive or its password is changed after token issuance.
- Item lookup uses the exact barcode or item code and requires `warehouse_item` view permission. Duplicate matches are rejected.
- This increment reads item master data only; it does not update stock, price, or receiving vouchers.

## Not yet verified
- Staging Perfex routing and CSRF configuration.
- Whether the installed Inventory database has all referenced item master columns in the live schema.
- End-to-end login, permission checks, rate limiting and token revocation against a staging ERP.
- On-hand calculation and warehouse-specific visibility.
- Receiving Voucher list/detail/scan/submit integration.
- Android compilation and TC21/DataWedge hardware validation.
