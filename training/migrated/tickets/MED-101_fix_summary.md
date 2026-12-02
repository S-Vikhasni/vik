# MED-101: Fix Summary

- **Ticket**: [MED-101](MED-101_bug_patient_search_tenant_leak.md)
- **Status**: Code fixed on PHP 5.6. **Not run or tested yet.** See the [manual verification steps](MED-101_manual_verification.md).
- **Code changed**: `training/classes/PatientManager.php`, only in `searchPatients()` and its related comments
- **Still open**: two acceptance criteria (see [Acceptance criteria](#acceptance-criteria))

All line numbers refer to the fixed code unless marked "original". Paths are relative to `training/`.

## How a search request works

1. `public/patients.php:15-16` gets the clinic's `tenant_id` from the session and passes it to `PatientManager`.
2. `public/patients.php:30-33` passes `q` and `status` from the URL to `searchPatients()`.
3. `classes/PatientManager.php:31-49` builds the SQL query. **Both bugs were here.**
4. `config/db.php:37-44` runs the query as given. It does not add a tenant check.

## Bug 1: Search showed another clinic's patients

**Cause:** SQL evaluates `AND` before `OR`. The keyword conditions had no parentheses, so the tenant check applied only to the first name condition. A match on last name or MRN could come from any clinic.

Before (original line 38):

```php
$sql .= " AND first_name LIKE '%" . $safe . "%' OR last_name LIKE '%" . $safe . "%' OR mrn = '" . $safe . "'";
```

After (`classes/PatientManager.php:38`):

```php
$sql .= " AND (first_name LIKE '%" . $safe . "%' OR last_name LIKE '%" . $safe . "%' OR mrn = '" . $safe . "')";
```

**Result:** the tenant check now applies to all three keyword conditions. The status filter, when used, does too. In the original query, it applied only to the MRN condition when combined with a keyword.

**Evidence:** `logs/app.log:4` records a search for tenant 1 that returned 2 rows instead of 1, including a tenant 2 row. This matches the ticket. `docs/architecture.md:23` requires every patient query to be limited to the user's tenant.

## Bug 2: The Pending filter was ignored

**Cause:** the original code compared the status text with the number `0`. PHP 5.6 converts `'pending'` to `0` for this comparison, so `'pending' != 0` is false and the filter was skipped. The same happened with `active` and `inactive`. PHP 8 compares them differently, so `'pending' != 0` is true.

Before (original line 45):

```php
if ($status != '' && $status != 0) {
```

After (`classes/PatientManager.php:45`):

```php
if ((string)$status !== '' && (string)$status !== '0') {
```

**Result:** the new condition compares text with text, so it gives the same result for these values on PHP 5.6 and PHP 8.3:

| `status` value | Original, PHP 5.6 | Original condition, PHP 8.3 | Fixed, both versions |
|---|---|---|---|
| `pending`, `active` or `inactive` | Not filtered (bug) | Filtered | Filtered |
| `''` | All statuses | All statuses | All statuses |
| `'0'` | All statuses | All statuses | All statuses |
| Missing (`null`) | All statuses | All statuses | All statuses |

This table covers the `if` condition only. The full page does not run on PHP 8.3.

**Why `(string)` is needed:** when the URL has no `status`, `public/patients.php:31` passes `null`. The strict check `null !== ''` is true, so without the cast the query would look for an empty status and return no patients unless one had an empty status.

## What was not changed

- `public/patients.php` already passes the session's tenant ID, so it needed no change.
- `config/db.php` only runs the query it receives, so it needed no change.
- `logs/app.log` and `docs/architecture.md` were used only as evidence.
- No methods, features, database changes or PHP 8.3 migration work were added.
- `patches/flawed_ai_patch_MED-101.diff` was **not** applied. Among other problems, it removes the tenant check and the escaping of user input.

## Acceptance criteria

| Criterion | Status |
|---|---|
| Searching `Chua` as tenant 1 returns only `MRN-1001` | Fixed in code, needs a manual check |
| `status=pending` as tenant 1 returns only `MRN-1003` | Fixed in code, needs a manual check |
| Same behaviour on PHP 5.6 and PHP 8.3 | **Open.** The status check is compatible, but the full page cannot run on PHP 8.3 |
| Automated regression tests | **Open.** Not added, because this change was limited to the bug fix |

The ticket also requires `status=''` and `status='0'` to return all statuses for the current tenant. The code handles both, but they also need a manual check.

**Why the page does not run on PHP 8.3:** `config/db.php` uses the removed `mysql_*` functions (for example, line 23). `PatientManager` also uses a PHP 4-style constructor (line 21) and the removed `each()` function (line 60). Fixing these is separate migration work.

## Other issue found (not changed)

`PatientManager.php:105` logs the full patient form data, and `logs/app.log:3` contains a `national_id` in plain text. This breaks the rule in `docs/architecture.md:24` and needs its own ticket. Do not copy that log line into tickets, chats or AI prompts.
