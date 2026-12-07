# WFM UI — Org Login Creation Fixes

**Verified with a real `npm run build` — exit 0, zero new warnings.**

## 1. "scopes is required" validation error — FIXED

Your Auth Service rejects user creation for any WFM-granting role without at
least one row-level scope. `handleCreateLogin`'s payload never included one.

**Fixed**: added `scopes: [{ scopeType: 'ALL' }]` to the `authApi.createUser()`
payload. `ALL` (not a specific ZONE/CIRCLE/etc grant) is the correct choice
here — a manufacturer/store/contractor's actual data access is already
restricted by their **own org assignment** (`mfg_id`/`store_id`/
`contractor_id` on every WFM record, enforced server-side), not by
geographic hierarchy, so there's nothing more specific to scope them to.

## 2. Order of operations — auth user now created FIRST, validated, THEN the org

Per your explicit requirement: admin creates the org → the auth-service
login must succeed **first** → only then is the `wfm_org` record created.
The previous flow did the opposite (org first, login best-effort after),
which could leave an org with no working login and no clear error.

**Rewritten**: `handleCreateLogin` no longer touches `orgApi` at all — it
just creates the auth-service user from the form data and **throws** on any
failure (missing role, API rejection, etc.). `handleSave` now:
1. If "create login" is checked, calls `handleCreateLogin` first and
   **stops immediately** (never calls `orgApi.create`) if it fails.
2. Only creates the `WfmOrg` after that succeeds.
3. If the org creation somehow fails *after* the login was already created
   (rare, but no cross-service transaction exists to roll back), the toast
   says so explicitly — "Login 'X' was created, but the org failed to
   save" — rather than silently leaving an orphaned account with no
   explanation.

## 3. Browser auto-filling the login username — FIXED properly

`autoComplete="off"`/`"new-password"` alone often isn't enough — Chrome
frequently ignores it and fills the admin's *own* saved credentials into a
brand-new org's login fields anyway, keying partly off the `name`
attribute matching common patterns like "username"/"password".

**Fixed**: added `name` prop passthrough to `TextInput` (additive, doesn't
affect its ~30 other usages), and gave the two login fields deliberately
unusual names (`wfm-org-login-user-field` / `wfm-org-login-pass-field`)
alongside the existing `autoComplete` values — the combination is the
standard, more reliable defeat for this browser behavior.

## 4. Password validation — 8-12 characters, alphanumeric only

`PASSWORD_PATTERN` was `/^[A-Za-z0-9!@#$%^&*()_+\-=]{8,12}$/` (still
allowed special characters) — **tightened to
`/^[A-Za-z0-9]{8,12}$/`** per your exact requirement, with the helper text
and placeholder updated to match (`"8-12 letters/numbers, e.g.
Work12345"`).

## 5. "Admin User List" showing the wrong content when navigating between User Management sub-sections — root cause found and fixed

Confirmed the exact bug: all 5 User Management URLs
(`/wfm/users/contractors`, `/wfm/users/stores`, `/wfm/users/admin`, etc.)
render the **same** `<UserManagement>` component with a different
`defaultSection` prop. Since they're sibling routes at the same position in
the tree, React Router keeps the component **mounted** across navigation
between them rather than remounting it — and
`useState(defaultSection)` only reads that prop on the very first mount.
Clicking a different sidebar sub-item changed the URL and the prop, but
`activeSection` state silently never followed, so whichever section loaded
first just kept showing.

**Fixed**: added `useEffect(() => setActiveSection(defaultSection),
[defaultSection])` so every navigation between sub-sections — not just the
first one — actually switches the visible section.

(Separately, `/wfm/users/admin` already correctly routes to a real
`admin-users` section backed by `authApi.getUsers()` — a genuine read-only
list of your tenant's Auth Service accounts, added in an earlier pass. That
part was already right; the state-sync bug above was hiding it.)

## Files changed (3)

- `components/WfmModal.js` — `name` + `autoComplete` prop passthrough on `TextInput` (additive only)
- `pages/user-management/UserManagement.js` — scopes fix, auth-first ordering, anti-autofill, tightened password validation, `defaultSection` sync fix
- `WfmApp.js` — unchanged this round (route was already correct from an earlier pass — included here for completeness, not because it changed)
