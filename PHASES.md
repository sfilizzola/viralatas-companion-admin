# Implementation Phases — viralatas-companion-admin

Each phase is self-contained and can be planned independently. Phases 2–7 can be tackled in any order; Phase 1 is a quick prerequisite.

> **Schema reference:** `ref-ai-wiki/supabase-schema.md` is the source of truth for all table DDL, RLS policies, and realtime config. Read it before implementing any Supabase call.

---

## Current State (baseline)

All 8 V1 functions exist as **UI stubs only**. The scaffold is complete:

- Auth gate, sidebar, section routing — working
- `useAuth` / `useFeedback` hooks — working
- `FunctionCard`, `Toggle`, `Sidebar` components — working
- Supabase client singleton — wired but **connection status is hardcoded `true`**
- Every section component has `// TODO` placeholders; no real Supabase calls anywhere
- Several stub assumptions are **wrong** vs. the real schema (see per-phase notes)

---

## Phase 1 — Live Supabase Connection Status

**Goal:** Replace the hardcoded `connected={true}` in the sidebar with real connection state.

The schema is already known from `ref-ai-wiki/supabase-schema.md` — no discovery work needed. This phase is purely about the sidebar status indicator.

### 1.1 `useSupabaseStatus` hook
- On mount: attempt a lightweight query (`supabase.from('app_config').select('key').limit(1)`)
- Returns `'connected' | 'error' | 'checking'`
- No polling — one-shot on mount (admin tool, not a dashboard)

### 1.2 Wire to Sidebar
- Replace `connected={true}` in `App.tsx` with the real status from `useSupabaseStatus`
- Sidebar already renders the green/dim dot — just pass the real value

**Deliverable:** Sidebar shows real Supabase connectivity instead of hardcoded "connected".

---

## Phase 2 — Realtime Config Cards (LiveBandTest + MetalPlaceTest)

**Goal:** Implement the two cards that read config on mount, stay live via Realtime, and write on user action.

> ⚠️ **Both stubs have wrong column names.** Fix before implementing.

### 2.1 LiveBandTest (`A-03`) — real schema

Table: `public.live_band_test_config` (single row, `id = 1`)

```
enabled   boolean DEFAULT false   ← toggle (stub uses "test_mode" — WRONG)
band_id   uuid FK → bands.id      ← input is a UUID, not plain text (stub uses text — WRONG)
updated_by uuid
updated_at timestamptz
```

Implementation:
- On mount: `SELECT enabled, band_id FROM live_band_test_config WHERE id = 1`
- Populate toggle from `enabled` and show current `band_id` (if set)
- Subscribe to Realtime on `live_band_test_config` — update UI on remote changes
- Toggle handler: `UPDATE live_band_test_config SET enabled = $val, updated_by = $userId, updated_at = now() WHERE id = 1`
- Set Band handler: `UPDATE live_band_test_config SET band_id = $uuid, updated_by = $userId, updated_at = now() WHERE id = 1`
- Input UX: the `band_id` is a UUID, not a human name. Consider: either a UUID text input (acceptable for godlike admin) or a future lookup against `bands` table. For V1, a UUID input with validation is sufficient.
- RLS: godlike-only table — the logged-in session automatically satisfies the policy

### 2.2 MetalPlaceConfig (`B-02`) — moved to Data Management

> ✅ **Implemented.** See `docs/superpowers/specs/2026-06-04-metal-place-config-design.md`

The original `MetalPlaceTest` stub (wrong schema, wrong section) has been replaced by `MetalPlaceConfig` in Data Management. It edits the real festival configuration (`festival_day`, `start_time`, `end_time`) — not a test override.

File: `src/sections/DataManagement/MetalPlaceConfig.tsx`

- On mount: fetch `festival_day`, `start_time`, `end_time` from `metal_place_config WHERE id = 1`
- Realtime: subscribed to `UPDATE` events on `metal_place_config`; remote changes sync to UI without overwriting in-progress edits
- Save: `UPDATE metal_place_config SET festival_day, start_time, end_time, updated_by, updated_at WHERE id = 1`
- Day selector: segmented strip (—, Day 1–4); time fields: `<input type="time">` pair

### 2.3 Realtime Banner component
- Design spec: full-width card (`grid-column: span 3`) above the Testing Tools grid when a subscription is active
- Shows: table name · "subscribed" · last-update timestamp
- Pulsing dot animation

**Deliverable:** Both cards correctly wired; realtime banner in Testing Tools.

---

## Phase 3 — Fire-and-Forget Actions (TestQuack + TestPush)

**Goal:** Wire the two "send something" buttons.

### 3.1 TestQuack (`A-01`) — local event, no DB write

Per `ref-ai-wiki/flows/duck.md`:
> "No database write. No Web Push. Only tests the DuckToast component."
> After 15 seconds, dispatches `viralatas:duck-quack` window event with `{ bandName: 'Queen' }` locally.

The companion app's TestQuack is a **local UI test** — it fires the `viralatas:duck-quack` window event to show the in-app DuckToast. The admin app does not have the DuckToast component.

**Approach for admin app:** Since the admin app has no DuckToast to test, the button can:
- Start the 15s drain animation (timer is already in the stub)
- After 15s: show success feedback "DuckToast event dispatched (no DB write, no push). Open the companion app to confirm the DuckToast appears."
- No Supabase call needed — this is a pure client-side feedback test

If a full push test is needed instead, **use Test Push** (`A-02`) — it covers the VAPID stack end-to-end.

Implementation changes from stub:
- Remove the `// TODO: call Supabase` comment; replace with a `setTimeout(15000)` that resolves and shows the success feedback
- The 15s cooldown timer is already implemented correctly

### 3.2 TestPush (`A-02`) — full VAPID stack

Per `ref-ai-wiki/flows/duck.md`:
> Calls `send-test-push` Edge Function via `supabase.functions.invoke`
> Edge Function authenticates via JWT, queries `push_subscriptions`, sends a real VAPID push

Implementation:
```typescript
const { error } = await supabase.functions.invoke('send-test-push')
```

Error variants to handle (from companion app source):
- `FunctionsHttpError` with status-specific messages
- No subscription row found → "No push subscription found. Grant push permission in the companion app first."
- Push delivery error → "Push failed — check VAPID keys / Supabase secrets"
- Edge Function call failed → "Edge Function unreachable — check deployment"

**Deliverable:** TestQuack shows a clear 15s local feedback; TestPush calls the real Edge Function.

---

## Phase 4 — Feature Flags (`A-05`)

**Goal:** Read and toggle the global duck-enabled flag from `app_settings`.

Table: `public.app_settings` (single row)

```
duck_enabled           boolean DEFAULT true NOT NULL   ← the flag we want (stub uses "duck_notifications_enabled" — WRONG)
registration_enabled   boolean DEFAULT true NOT NULL   ← future card
playlist_testing       boolean DEFAULT true NOT NULL   ← future card
updated_at             timestamptz
```

RLS: SELECT by all authenticated; UPDATE only by godlike (checked via JWT email, no role lookup needed).

### 4.1 Read on mount
- `SELECT duck_enabled FROM app_settings LIMIT 1`
- Set toggle initial state from result
- Default to `false` if row somehow doesn't exist

### 4.2 Write on toggle
- `UPDATE app_settings SET duck_enabled = $val, updated_at = now()`
- Optimistic UI: flip toggle immediately, revert on Supabase error
- Show success/error feedback

### 4.3 Scope note
Only `duck_enabled` is in V1 scope per the design doc. `registration_enabled` and `playlist_testing` can be added as additional toggle rows in the same card in a V2 pass.

**Deliverable:** Toggle reads and writes `app_settings.duck_enabled`.

---

## Phase 5 — Cache Reset (`B-01`)

**Goal:** Make the button write a fresh ISO timestamp to `app_config.cache_version`, causing all companion app clients to wipe their local IndexedDB on next load.

Table: `public.app_config` (key/value)

```sql
-- Only one relevant row:
key = 'cache_version', value = '<ISO timestamp or version string>'
```

Per `ref-ai-wiki/supabase-schema.md`:
> "The godlike 'Reset all data' button in the admin panel writes a fresh ISO timestamp."
> No `increment_cache_version` RPC exists — it is a direct `UPDATE`.

RLS: all authenticated can `SELECT`; only godlike can `UPDATE` (role check in policy).

### 5.1 Read on mount
- `SELECT value FROM app_config WHERE key = 'cache_version'`
- Display current value as a meta label ("Current version: 2026-05-28T…") so the admin can see the last reset time

### 5.2 Write on confirm
- Confirmation dialog is already in the stub — keep it
- `UPDATE app_config SET value = $isoTimestamp WHERE key = 'cache_version'`
  where `$isoTimestamp = new Date().toISOString()`
- On success: re-fetch and display the new value + show success feedback
- On error: show reason

**Deliverable:** Cache Reset reads the current version and writes a fresh ISO timestamp.

---

## Phase 6 — Badge Testing (`C-01`)

**Goal:** Replace stub badge options with real slugs and wire the insert to `user_badge_history`.

Table: `public.user_badge_history`

```
id               uuid DEFAULT gen_random_uuid()
user_id          uuid NOT NULL REFERENCES auth.users(id)
festival_year    integer NOT NULL
slug             text NOT NULL
image_path       text NOT NULL    ← must match companion app's BadgeConfig.imagePath
label_key        text NOT NULL    ← must match companion app's BadgeConfig.labelKey
consolidated_at  timestamptz DEFAULT now()
UNIQUE (user_id, festival_year, slug)
```

RLS: godlike has ALL (via Edge Function service_role for bulk — but direct insert from godlike session should also work given the policy grants ALL to godlike).

### 6.1 Real badge list
- Source: `ref-ai-wiki/badges.md` — all badge slugs are documented there with their `imagePath` and `labelKey`
- Build a static `BADGE_OPTIONS` array with `{ slug, imagePath, labelKey, label }` entries
- Group by category in the dropdown (optional, nice UX)

### 6.2 Implement insert
```typescript
await supabase.from('user_badge_history').insert({
  user_id: session.user.id,
  festival_year: Number(year),
  slug: selectedSlug,
  image_path: selectedBadge.imagePath,   // from static registry
  label_key: selectedBadge.labelKey,     // from static registry
})
```

- On unique-constraint conflict (same user/year/slug already exists): show "Badge already exists for this year"
- On success: show "Badge added" feedback

### 6.3 Current badges preview (optional enhancement)
- After add, fetch and display the godlike user's existing `user_badge_history` rows in the card
- Confirms the insert without needing to switch to the companion app

**Deliverable:** Dropdown shows real badges with correct slugs; inserts land correctly in `user_badge_history`.

---

## Phase 7 — Servants of Metal (`D-01`)

**Goal:** Replace the empty placeholder with a full user management view.

**Scope:** All registered users in `public.users` (not limited to test users). No user creation in V1.

**Full design spec:** `docs/superpowers/specs/2026-06-03-phase7-servants-of-metal-design.md`

**Approved visual design:** Variant C — Command Strip (2026-06-03)
- Each row is divided into bordered vertical zones: avatar · identity · role · badges · manager-toggle · friend-toggle · delete
- Active toggle zones glow caramel with a top indicator bar
- Zero border-radius throughout, consistent with the rest of the admin app
- HTML prototype: `docs/superpowers/specs/assets/phase7-approved-design-variant-c.html`

### 7.1 List all users

Fetch all users with their total badge count in a single query:

```typescript
supabase
  .from('users')
  .select('id, email, display_name, avatar_url, role, is_friend, is_test_user, user_badge_history(count)')
  .order('created_at', { ascending: false })
```

Each user row displays:
- Avatar (`avatar_url`) or initials fallback (first letter of first + last word of `display_name`, or first 2 chars of email)
- `display_name` (or email if null)
- `email`
- Role badge: `vira-lata` (maps to `'normal'`), `manager`, or `godlike`
- Total badge count (from `user_badge_history`)
- Friend flag (`is_friend` boolean, shown as yes/no indicator)

RLS allows all authenticated users to SELECT all profiles (`USING (true)`).

### 7.2 Inline editable fields

Two fields can be changed directly in the user row, with optimistic UI (immediate update, revert on error):

**Toggle `is_friend`:**
```typescript
supabase.from('users').update({ is_friend: !currentValue }).eq('id', userId)
```
- `null` is treated as `false` for display; first toggle sets it to `true`
- Requires godlike UPDATE RLS policy on `public.users` — verify at implementation time; add migration if missing (see spec for SQL)

**Toggle manager role (`normal` ↔ `manager`):**
```typescript
const newRole = servant.role === 'manager' ? 'normal' : 'manager'
supabase.from('users').update({ role: newRole }).eq('id', userId).neq('role', 'godlike')
```
- Godlike rows: role toggle is **hidden** in the UI; `.neq('role', 'godlike')` is an additional server-side guard

### 7.3 Delete user

- Delete button hidden for the godlike user's own row
- Inline two-step confirmation in the row: click trash → row shows "Are you sure? [Cancel] [Delete]"
- Calls `delete-user` Edge Function (see 7.4)
- On success: remove row from local state optimistically

### 7.4 Edge Function: `delete-user`

New Deno Edge Function (does not yet exist in the Supabase project):

- Verifies caller JWT belongs to a godlike user
- Verifies target user is not godlike (returns 400 if so)
- Calls `supabaseAdmin.auth.admin.deleteUser(userId)` with `service_role` key — cascades to `public.users` via FK
- Error responses: 403 (caller not godlike), 400 (target is godlike / not found), 500 (admin API error)
- Needs `SUPABASE_SERVICE_ROLE_KEY` and `SUPABASE_URL` in Supabase project secrets

### 7.5 Component structure

```
src/sections/UserManagement/
  ManageServants.tsx    ← orchestrator (fullWidth FunctionCard)
  UserList.tsx          ← maps servants → UserRow; loading/empty/error states
  UserRow.tsx           ← avatar, info, role toggle, friend toggle, delete
  useServants.ts        ← fetch + optimistic mutations hook
  servantTypes.ts       ← Servant interface
```

**Deliverable:** All-users list with avatar, name, email, role, badge count, friend status; inline role and friend toggles; delete via new `delete-user` Edge Function.

---

## Phase 8 — CI/CD & Deployment

**Goal:** Automated pipeline that lints, builds, tests, and deploys on push to `main`.

### 8.1 GitHub Actions workflow
Create `.github/workflows/deploy.yml`:
- Trigger: `push` to `main`
- Steps: checkout → Node setup → `npm ci` → `npm run lint` → `npm run build` → `npm run test`
- Deploy step: publish `dist/` to hosting (Netlify recommended)
- Inject `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_GODLIKE_EMAIL` from GitHub repository secrets

### 8.2 Hosting setup
- Choose host (Netlify or Vercel)
- Configure custom domain (e.g. `admin.viralatas.com`)
- Set up HTTPS (automatic on Netlify/Vercel)
- Add env vars in the host dashboard

### 8.3 Supabase allowed redirect URLs
- Add the production admin domain to Supabase Auth's allowed redirect URLs so login works on the deployed domain

**Deliverable:** Pushing to `main` auto-deploys to the admin domain.

---

## Phase 9 — Polish, Tests & QA

**Goal:** Harden before calling it production-ready.

### 9.1 Unit tests (Vitest)
- `useAuth` — loading, authorized, unauthorized, unauthenticated
- `useFeedback` — auto-dismiss timer, success/error variants
- `CacheReset` — confirmation cancel vs confirm
- Any pure utility functions introduced in previous phases

### 9.2 Error boundary
- Add a React `ErrorBoundary` around `AdminShell` so an unhandled throw in a card doesn't blank the whole page

### 9.3 Accessibility pass
- All interactive elements have visible labels or `aria-label`
- Toggle is keyboard-accessible (already has `role="switch"` from the Toggle component)
- Focus order is logical

### 9.4 Manual QA checklist (before first production release)
- [ ] Log in with godlike email → all sections accessible
- [ ] Log in with a different email → "access denied" screen
- [ ] Log out → redirected to login
- [ ] Sidebar shows real Supabase connection status
- [ ] TestQuack: 15s timer runs, success feedback shown
- [ ] TestPush: real push received on device
- [ ] LiveBandTest: set `enabled = true` + set a band UUID → confirm in companion app
- [ ] LiveBandTest: realtime update from companion app changes the card state
- [ ] MetalPlaceTest: set `test_override_day = 2` → confirm in companion app
- [ ] MetalPlaceTest: realtime update from companion app changes the card state
- [ ] Feature Flags: toggle `duck_enabled` off → duck button hidden in companion app on next load
- [ ] Cache Reset: button updates `app_config.cache_version`; companion app re-fetches on next load
- [ ] Test Badges: insert badge → visible in godlike user's `user_badge_history`
- [ ] Manage Servants: create servant → appears in list; delete → removed
- [ ] No console errors
- [ ] No `// TODO` stubs remain

**Deliverable:** Test coverage for core logic; QA checklist signed off.

---

## Phase 10 — Companion Phase 43 Schema Sync (Mural Reactions)

**Goal:** Keep `ref-ai-wiki/` aligned when the companion app ships Phase 43 (mural emoji reactions). **No admin UI work** — reactions live only in the companion PWA `/announcements`.

**Companion references:**
- Design: `viralatas-companion/docs/superpowers/specs/2026-06-14-mural-reactions-design.md`
- Implementation: `viralatas-companion/docs/superpowers/plans/2026-06-14-mural-reactions.md`
- Active phase: `viralatas-companion/PHASES.md` → Phase 43

### 10.1 Update `ref-ai-wiki/supabase-schema.md`

After companion migration `20260614000000_phase43_announcement_reactions.sql` lands, copy the `announcement_reactions` table block into admin `ref-ai-wiki/supabase-schema.md`:
- Composite PK `(announcement_id, user_id, emoji)`
- CHECK on 8 fixed emojis
- RLS: SELECT authenticated; INSERT/DELETE own rows
- Realtime publication enabled
- `ON DELETE CASCADE` from `announcements`

### 10.2 Update `ref-ai-wiki/flows/announcements.md` (optional cross-ref)

Add a short pointer: reactions are companion-only; toggle semantics and offline queue documented in companion wiki after 43.F.

### 10.3 No admin cards

Per companion out-of-scope: no reaction analytics, moderation, or godlike panel in v1. Admin app requires **zero** new section components.

**Deliverable:** `ref-ai-wiki` schema matches production after companion Phase 43 deploy. No code changes under `src/`.

**Timing:** Run after companion 43.A migration is merged (or in parallel once migration SQL is final).

---

## Dependency Order Summary

```
Phase 1 (Supabase Connection Status)   ← trivial; do first or alongside Phase 2+
  │
  ├── Phase 2 (LiveBandTest + MetalPlaceTest)
  ├── Phase 3 (TestQuack + TestPush)
  ├── Phase 4 (Feature Flags)
  ├── Phase 5 (Cache Reset)
  ├── Phase 6 (Badge Testing)
  └── Phase 7 (Manage Servants)        ← needs new Edge Function; most involved

Phases 2–7 are independent of each other.
Phase 8 (CI/CD) can start any time.
Phase 9 (Polish) comes last.
Phase 10 (Companion Phase 43 schema sync) — after companion migration lands; no admin UI.
```

---

## Known Stub Bugs (fix during implementation)

| Card | Stub assumption | Reality |
|---|---|---|
| LiveBandTest | column `test_mode` | column is `enabled` |
| LiveBandTest | band input is plain text | `band_id` is a UUID FK |
| MetalPlaceTest | `test_mode` bool toggle + radius input | column is `test_override_day integer` (1–4 or NULL) — no radius |
| FeatureFlags | column `duck_notifications_enabled` | column is `duck_enabled` in `app_settings` |
| CacheReset | calls `supabase.rpc('increment_cache_version')` | no RPC exists; direct UPDATE to `app_config` |
| TestBadges | stub badge options (stub_badge_1 etc.) | must use real slugs from `ref-ai-wiki/badges.md` |

---

## Out of Scope (V2+)

- **Time Travel** — already handled in the companion app
- **Badge Consolidation** — merge logic undefined until a real dedup problem appears
- **`registration_enabled` / `playlist_testing` flags** — `app_settings` columns exist; wire in a V2 pass
- **Audit log** — who changed what and when
- **Scheduled tasks** — e.g. auto-reset cache daily
- **Role-based access** — multiple admin users
- **Mobile layout** — admin is desktop-first by design
