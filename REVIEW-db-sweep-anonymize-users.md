# Review: db-sweep anonymize users disabled > 2 years

Commit: a93ad5fa7 (bump deploy → 439daf2, `roles/db-sweep-service/templates/leihs-db-sweep`, step 5)

## NULLed columns – OK

- Delegations excluded via `delegator_user_id IS NULL` → `check_delegations_name_is_not_null_t` can't fire.
- Unique idx `email`/`login` fine with NULL; check constraints pass on NULL.
- `searchable` recomputed by trigger → cleaned too.
- `account_enabled` untouched → `account_disabled_at` trigger no-op.

## Problems

### 1. Audit trigger defeats anonymization (critical)

`audited_change_on_users` writes `jsonb_changed(old, new)` into `audited_changes`.
The sweep UPDATE thus copies all PII (old values) into a fresh audit row, kept another 2 years by step 2.
Older `users` audit rows (INSERT/UPDATE) also still hold PII.

Fix: after the UPDATE delete `audited_changes` where `table_name = 'users' AND pkey = users.id::text`
for anonymized users, or bypass the trigger for this statement
(`SET LOCAL session_replication_role = replica` / disable trigger).

### 2. `org_id` kept

Personal identifier (staff/student no.); also re-added to `searchable` by the trigger →
user still findable by `org_id`.

Trade-off: leihs-sync matches on `org_id`. If kept and person still in source, sync may refill PII.
If NULLed and person returns, sync creates a duplicate user. Needs decision.

### 3. Other PII not covered

- `emails` (`to_address`, `body` with names)
- `authentication_systems_users.data`
- `user_password_resets`, `api_tokens`
- possibly free text: `contracts.note`, `orders.purpose`

Kept on users (low risk): `organization`, `settings`, `language_locale`.

## Open-contracts condition – not enough

- Delegation loans: `contracts.user_id` = delegation, person is in `reservations.delegated_user_id`
  → disabled person with handed-over delegation items passes the check.
- Pending orders (`submitted` / `approved`, not yet handed over) not covered.
- Open `procurement_requests` not covered (depends on `order_status`).

Suggested condition instead:

```sql
AND NOT EXISTS (
  SELECT 1 FROM reservations r
  WHERE (r.user_id = users.id OR r.delegated_user_id = users.id)
    AND r.status IN ('unsubmitted', 'submitted', 'approved', 'signed')
)
```

(`signed` ⊇ open contracts.)

Practically rare (disabled 2+ years with open loans), but the delegation gap is real.

## Minor

- Re-enable + disable resets `account_disabled_at` → clock restarts. OK.
- `'{{db_sweep_anonymize_users_after}}'` interpolated into SQL; config-controlled; typo fails loudly with `ON_ERROR_STOP`. OK.
