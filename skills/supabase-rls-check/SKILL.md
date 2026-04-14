---
name: supabase-rls-check
description: Use when creating or modifying Supabase tables, migrations, or queries. Verifies that RLS is enabled, tenant scoping via org_id is enforced, and no cross-module writes exist.
---

# Supabase RLS Check

## When to use
Any work that touches Supabase schema, migrations, or `.from('<table>')` calls.

## Checklist
1. **RLS enabled** on every new table: `ALTER TABLE <t> ENABLE ROW LEVEL SECURITY;`
2. **Policies exist** for select/insert/update/delete — never leave a table RLS-on with no policies (silently blocks everything).
3. **org_id column** exists and is NOT NULL on every tenant-scoped table.
4. **Queries scope by org_id** in application code, even though RLS enforces it.
5. **Module boundary:** confirm the code only writes to tables its module owns (see CLAUDE.md module table).
6. **Migration filename** follows `YYYYMMDD_HHMM_description.sql` format.

## Red flags — stop and flag to user
- Table created without RLS
- Policy using `USING (true)` — always false positive for "done"
- Write to a table owned by another module
- Query without `.eq('org_id', ...)`

## Output
State explicitly: "RLS verified: ✅" or list exact gaps.
