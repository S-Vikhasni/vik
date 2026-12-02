# Task 1: Sensitive Data Audit and Rules Before Prompting AI

> **Documentation only.** The project instructions for Claude are in `CLAUDE.md`.
> This file contains no real data values, only field names and locations. Paths are relative to `training/`.

## 3 rules to follow before prompting AI

### Rule 1. Multi-Tenant Isolation: never share data from real tenants
- Do not paste real rows, query results or screenshots from any clinic. Use made-up records with made-up tenant IDs.
- Do not assume an export covers one tenant because it was filtered by tenant. Patient search can return other tenants' patients.
- To report a cross-tenant leak, share the code and a made-up example, not the leaked rows or the search keyword (it may be a patient's name).

*Why:* `classes/PatientManager.php:38` has no parentheses around its `OR` conditions. `logs/app.log:4` records a cross-tenant leak, along with the search keyword.

### Rule 2. PCI DSS & PII Protection: remove personal and card data first
- **Patient data:** replace every value with a placeholder such as `[NAME]` or `[NATIONAL_ID]`. This covers name, MRN, national ID, date of birth, gender, phone, email, address, insurance provider and policy number, and clinical notes. Internal IDs that point to a real patient or invoice count too.
- **Card data:** remove the whole value, even if it looks masked or like a test card. Never share a card number or CVV.
- Base64 is not redaction, because anyone can decode it. Do not share encoded notes either.
- If you can't tell whether a value is sensitive, remove it.

*Why:* `classes/PatientManager.php:105` logs the full patient form, and `classes/BillingManager.php:93` logs the card input. `includes/helpers.php:90-91` writes both without redaction.

### Rule 3. Database Access: never share raw logs, SQL with values, or credentials
- Do not paste, attach or `@`-mention raw logs or database dumps, or ask an AI tool to open them. **An AI tool that reads a file has received its contents, even if you paste nothing.** Make a redacted copy, check it yourself, and share only the lines needed.
- Replace all values in SQL with `?`, for example `UPDATE invoices SET amount_paid = ? WHERE id = ?`. Check error messages too: they can repeat data values.
- Never share passwords, encryption keys, `.env` files or connection details. Do not connect AI tools to a production database.

*Why:* when a query fails, `config/db.php:41` logs the full SQL. For a failed patient insert, that includes all the patient values in `classes/PatientManager.php:98-100`. `logs/app.log:5` already contains SQL with values.

## Audit evidence

### Confirmed findings: code

| Location | Sensitive data | What happens |
|---|---|---|
| `includes/helpers.php:88-92` | Anything passed in `$context` | Written to `LOG_FILE` as plain-text JSON, with no redaction. `$message` is not redacted either. |
| `classes/PatientManager.php:105` | All of `$data`; `public/patients.php:21` passes in the whole `$_POST` | Every submitted field is logged, including any the insert does not use. The insert fields include national ID, contact details, address and insurance policy number (`:79-89`). |
| `classes/BillingManager.php:89-94` | Card input, invoice ID, amount and payment method | All are logged. `public/billing.php:21` passes `$_POST['card_number']` through unmasked. |
| `config/db.php:41` (outside the four files; found by tracing their database calls) | Full SQL of a failed query | Sent to PHP's error log. The log destination depends on the PHP configuration. |

### Confirmed findings: `logs/app.log`

| Line | Contents |
|---|---|
| 1 | Invoice ID, amount, payment method and a non-empty card input. The value contains letters and digits and is not a full card number, but the code would log one if submitted. |
| 2 | Invoice ID, amount and payment method. The card input is empty. |
| 3 | Patient ID, MRN, first and last name, national ID and phone. None of the text fields use `*` masking. |
| 4 | Search keyword, tenant IDs and a message reporting a cross-tenant leak |
| 5 | Database error containing an `UPDATE invoices` query with values |

`logs/app.log` and `logs/php_errors.log` are both tracked by Git, so anyone with repository access can read them. Deleting a file in a new commit does not remove it from Git history.

### Related risks (not log writes)
- `classes/PatientManager.php:32-49` returns patient PII and can return other tenants' rows. `:52` keeps the SQL, including the search keyword, in memory. `:69` selects every patient column.
- `classes/BillingManager.php:25` returns patient names and MRNs with invoice data.
- `includes/helpers.php:80` falls back to Base64, not encryption, if `mcrypt` is unavailable.

### Hypotheses (not confirmed)
- The values in `app.log` may be made-up training data. Treat them as real until the project owner confirms.
- The source of log lines 4 and 5 was not traced. The three audited PHP files do not contain the message on line 4. Line 5 matches the `config/db.php:41` format, but that does not prove where it came from.

### Missing requirements
- Which AI tools are approved, and what data may be shared with them?
- Who approves redacted samples, and who should be told if sensitive data is shared by mistake?
- How long should logs be kept, who may access them, and should they be removed from Git and its history?

**How this was checked:** The code was reviewed without running it. `app.log` was viewed with its values masked, along with limited checks of field length and format. No application code or logs were changed.

---

# Task 2: Project Rules for the PHP 8.3 Migration

> **Documentation only.** This section records the rules; it does not change any code, database or Claude settings.
> The only project references used are `docs/architecture.md` and `docs/coding-standards.md`.
> **Task brief** marks a requirement given in the task that those two documents do not state.

## 1. Legacy baseline and target

| Item | Legacy baseline | Target | Source |
|---|---|---|---|
| PHP version | PHP 5.6 | PHP 8.3 | `docs/architecture.md:4`; `docs/coding-standards.md:3` |
| Database name | `medcare_legacy_XX` | `medcare_php8_XX` | Task brief |
| Database access | `mysql_*` functions | PDO with parameterised queries | `docs/architecture.md:16`; `docs/coding-standards.md:4` |

- **Database account:** use `traineeXX`. **Never use `root`.** (Task brief)
- **Strict types:** add `declare(strict_types=1);` to newly extracted or refactored classes. (`docs/coding-standards.md:3`)
- **PDO settings:** use `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` and `PDO::ATTR_EMULATE_PREPARES => false`. Never put variables directly into SQL. (`docs/coding-standards.md:4`)

## 2. Multi-tenant data isolation

**Rule that must always hold: every query is limited to the logged-in user's `tenant_id`.** (Task brief)

- **Tables:** this includes every query on `patients`, `appointments`, `invoices`, `payments` and `audit_logs`. (`docs/architecture.md:23`)
- **Source of the tenant ID:** use the `tenant_id` stored in the session at login. (`docs/architecture.md:5`, `:23`)
- **Repository methods:** each one must accept an explicit `int $tenantId` and enforce `tenant_id = :tenant_id`. (`docs/coding-standards.md:5`)
- **`OR` conditions:** always put parentheses around them. (`docs/coding-standards.md:5`) Without parentheses, rows that match the `OR` can bypass the tenant check.

Example only (not project code):

```sql
-- Unsafe: a phone match can return another tenant's patient
WHERE tenant_id = :tenant_id AND name = :name OR phone = :phone

-- Safe: the tenant check applies to both conditions
WHERE tenant_id = :tenant_id AND (name = :name OR phone = :phone)
```

## 3. PCI DSS and PII redaction

**Never include raw card numbers or `national_id` in logs or prompts.** (Task brief)

| Data | Rule | Source |
|---|---|---|
| `national_id` and payment card details | Redact before logging. Never log in plain text or paste into external AI prompts, embeddings or chat logs. | `docs/architecture.md:24`; `docs/coding-standards.md:10` |
| Date of birth and clinical notes | Never log in plain text or paste into external AI prompts, embeddings or chat logs. | `docs/architecture.md:24` |
| Email and phone | Redact before logging. | `docs/coding-standards.md:10` |

## 4. Verification rules for Claude

1. **Cite the exact `file:line`** for every finding. (Task brief)
2. **Separate confirmed findings from hypotheses.** Label anything not yet proven as a hypothesis. (Task brief)
3. **Never claim tests passed without running them.** There must be actual command-line output to support the claim. (`docs/coding-standards.md:13`) If tests were not run, say so.

## Confirmed findings, hypotheses and missing requirements

**Confirmed findings**
- The cited rules are in the two reference documents. This confirms what the documents require, not that the code follows it.
- Neither document mentions the database names, `traineeXX`, the ban on `root`, or verification rules 1 and 2. These come from the task brief.

**Hypotheses:** none. The application code was not reviewed for Task 2.

**Missing requirements**
- **Tenant scope:** the task brief says all queries, but `docs/architecture.md:23` names five tables. How should the rule apply to queries that run before login, when there is no session `tenant_id`, and to tables without a `tenant_id` column, if any exist?
- **Redaction format:** should values be removed, replaced with a placeholder or partly masked? Neither document says.
- **Email and phone in prompts:** `docs/coding-standards.md:10` covers logging only. Until this is clarified, follow Task 1, Rule 2 and remove them from prompts too.

**How this was checked:** The citations were compared with the two reference documents. No code or SQL was run, no tests were run, and no database was accessed.
