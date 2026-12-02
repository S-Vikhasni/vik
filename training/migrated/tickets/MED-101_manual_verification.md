# MED-101: Manual Verification

- **Ticket**: [MED-101](MED-101_bug_patient_search_tenant_leak.md)
- **Fix details**: [Fix summary](MED-101_fix_summary.md)
- **Status**: **None of these checks have been run.** The expected results come from reading the code and `database/seed_tables.sql`.

## Before you start

1. Start the PHP 5.6 app with the fixed code. Its address in this project is `http://localhost:8056`.
2. Use a database with the original seed data. Extra or edited patients can change the expected results.
3. Log in as `admin_sunrise` (tenant 1). The training login is in `training.md`, under the steps to reproduce MED-101.

The seed data contains:

| MRN | Tenant | Status |
|---|---|---|
| MRN-1001 | 1 | active |
| MRN-1002 | 1 | active |
| MRN-1003 | 1 | pending |
| MRN-1004 | 1 | inactive |
| MRN-2001 | 2 | active |
| MRN-2002 | 2 | pending |

## Checks on PHP 5.6

Add each path to `http://localhost:8056/`. If the app is served from a different folder, adjust the address. **No check should show a tenant 2 patient.**

Compare the patients in the table and the total after "Showing". If PHP notices are turned on, a missing `q` or `status` may show an "Undefined index" notice. The page already did this before the fix.

### Tenant isolation

| # | Path | Expected patients | Actual | Pass/Fail |
|---|---|---|---|---|
| 1 | `patients.php?q=Chua&status=` | MRN-1001 only | | |
| 2 | `patients.php?q=MRN-2001&status=` | None | | |
| 3 | `patients.php?q=Chua&status=active` | MRN-1001 only | | |
| 4 | `patients.php?q=Chua&status=pending` | None | | |

### Status filter

| # | Path | Expected patients | Actual | Pass/Fail |
|---|---|---|---|---|
| 5 | `patients.php?status=pending` | MRN-1003 only | | |
| 6 | `patients.php?status=active` | MRN-1001 and MRN-1002 | | |
| 7 | `patients.php?status=inactive` | MRN-1004 only | | |

### All statuses

| # | Path | Expected patients | Actual | Pass/Fail |
|---|---|---|---|---|
| 8 | `patients.php?q=&status=` | All four tenant 1 patients | | |
| 9 | `patients.php?q=&status=0` | All four tenant 1 patients | | |
| 10 | `patients.php` | All four tenant 1 patients | | |

## PHP 8.3

These checks cannot be completed on PHP 8.3 (`http://localhost:8083`) yet because the legacy code uses removed PHP features. A "Call to undefined function mysql_connect()" error is a known migration issue, not a MED-101 regression. After the migration, repeat all ten checks on PHP 8.3.

## Sign-off

- **Tested by**:
- **Date**:
- **PHP version**:
- **Result**:

Record MRNs only. Do not add national IDs, dates of birth or contact details. Passing these checks does not complete the PHP 8.3 or automated test criteria.
