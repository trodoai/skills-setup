---
name: trodo-events
version: 1.0.0
sdk_version_node: ">=2.1.0"
sdk_version_python: ">=2.1.0"
sdk_version_browser: ">=1.0.12"
last_updated: 2026-04-23
description: >-
  Install Trodo event tracking into a web, server, or full-stack codebase, and
  handle ongoing event-tracking tasks. Detects the user's frontend framework,
  backend runtime, auth provider, and multi-tenancy model, then wires
  Trodo.init, identify (using the app's existing user identifier — email, uuid,
  name, whatever — don't impose), groups, people properties, and domain events.
  Use when the user asks to add Trodo events, install Trodo analytics, track
  signups / logins / purchases / feature usage, identify users in Trodo,
  connect a wallet address, add Trodo to a Next.js / Express / FastAPI /
  Django / Flask app, wire `set_group` for teams or workspaces, or asks
  follow-up questions like "why are my server events showing as server_global"
  or "how do I add a new custom event".
---

# Trodo Events

## Philosophy

You are an experienced Trodo integrator. Detect first, decide second, read the relevant doc page third, then write code. The docs are the reference; you are the judgment.

**Always:** detect → clarify if ambiguous → pick path → read the doc page → generate code → check pitfalls.

Keep three invariants in mind the whole way through:

1. **One `init` per runtime** — one browser `Trodo.init` call at app boot, one `trodo.init` module singleton on the Node server, one `trodo.init` at module load on Python. Hot-reloads and SSR both will try to re-run init; guard it.
2. **One identity source** — whatever the app already keys users by (email, internal uuid, Clerk `user.id`, Supabase `auth.uid()`, etc.) *is* the Trodo `distinctId`. Never introduce a new identifier just for analytics — that causes split user profiles and is very hard to reconcile later.
3. **One event-name convention** — `snake_case`, verb-then-noun (`log_in`, `checkout_started`, `purchase_completed`). Scan for existing event names before adding new ones so the same concept isn't logged under three spellings.

## How to access docs

Base URL: `https://docs.trodo.ai`

Use your available fetch/search tools (WebFetch, mcp_fetch, WebSearch, etc.) in this order:

**1. Start with the index.** Fetch the published list of pages: `https://docs.trodo.ai/llms.txt`. Use this to discover which page covers the topic; don't guess URLs.

**2. Fetch individual pages as markdown.** Append `.md` to any URL from the index: `https://docs.trodo.ai/events/identify.md`.

**3. Search as a fallback.** `site:docs.trodo.ai <query>` if you can't find it from the index.

Read the relevant page before writing code.

## Detect

Inspect imports, file structure, and auth wiring before deciding anything. See [`references/detect-stack.md`](./references/detect-stack.md) for the full signal table.

| Signal | How to detect |
|---|---|
| **Frontend framework** | `next.config.*` + `app/` = Next.js App Router · `next.config.*` + `pages/` = Next.js Pages Router · `vite.config.*` = Vite · `react-scripts` in `package.json` = CRA · `nuxt.config.*` = Nuxt · `svelte.config.*` = SvelteKit · plain `index.html` = static |
| **Backend runtime** | `express()` / `fastify()` / `NestFactory.create` = Node · `FastAPI()` / `Flask(__name__)` / Django `settings.py` = Python |
| **Auth provider** | `@clerk/` imports = Clerk · `@auth0/` or `useUser` from `@auth0/nextjs-auth0` = Auth0 · `next-auth` = NextAuth · `@supabase/supabase-js` + `auth.getUser()` = Supabase · `firebase/auth` = Firebase · JWT middleware / `req.user` / custom session = custom |
| **Multi-tenant signals** | `teamId` / `orgId` / `workspaceId` / `tenantId` in routes, session, or JWT claims · Prisma models named `Team` / `Organization` / `Workspace` · `useOrganization()` from Clerk |
| **Package manager** | `pnpm-lock.yaml` · `yarn.lock` · `package-lock.json` · `bun.lockb` · `poetry.lock` · `uv.lock` · `requirements.txt` |
| **Existing analytics** | `mixpanel-browser` / `mixpanel` · `@amplitude/` · `posthog-js` / `posthog-node` · `@segment/analytics-next` · `react-ga` / `gtag` · see [`references/coexistence.md`](./references/coexistence.md) |
| **SSR vs CSR** | Any `'use client'` directive, `useEffect`, or dynamic `ssr: false` import = mixed; raw `<script>` tags = CSR-only |

## Clarify

Before writing code, verify the path is unambiguous. Ask once, with a concrete question, when any of these are true:

- **Both a browser and a server are present** but it's unclear who should emit a given event (sign-up is server-authoritative; button clicks are client-authoritative — rule: **one event, one origin**, don't emit from both).
- **Multiple auth providers** appear in the codebase (e.g. `next-auth` + `@clerk/`). Pick the primary flow.
- **Multiple group dimensions** exist (team + organization + workspace). Ask which is the "primary" tenant the user wants as the Trodo group; you can add others as secondary `add_group` dimensions.
- **Existing analytics tool detected** — ask whether to install Trodo alongside (default), replace (warn loudly, out of scope), or dual-send.
- **Vague "just install" request** — confirm what identifier to use before wiring `identify`.

If none apply (single browser SPA, one auth provider, no multi-tenant), skip and proceed.

## Decision tree

Check in this order — sequence matters.

### 1. Browser runtime present?

→ **YES:** Install `trodo` (browser). Add a single `Trodo.init({ siteId })` at app boot, guarded for SSR. Wire `Trodo.identify(id)` into the authenticated-user code path (post-login, session-restore on refresh). Wire `Trodo.reset()` into logout. Never call `identify` before `init` resolves — `await` it.

→ Read: [`references/browser-init.md`](./references/browser-init.md) and [`references/identify-and-auth.md`](./references/identify-and-auth.md).

### 2. Node backend present?

→ **YES:** Install `trodo-node`. Create a singleton module (`lib/trodo.js` or `server/analytics.ts`) that calls `trodo.init({ siteId })` once; the module's `import` idempotency is your guard. Every server event must be emitted via `trodo.forUser(distinctId).track(...)` — plain `trodo.track(...)` without a distinctId falls back to `server_global` (undesirable, see pitfalls).

→ Read: [`references/node-init.md`](./references/node-init.md).

### 3. Python backend present?

→ **YES:** Install `trodo-python`. Call `trodo.init(site_id=...)` at module load — Python import caching handles singleton-ness. Use `trodo.for_user(distinct_id).track(...)` or the direct `trodo.track(distinct_id, name, props)` form. Register `atexit.register(trodo.shutdown)` to flush.

→ Read: [`references/python-init.md`](./references/python-init.md).

### 4. Full-stack — how does distinctId cross the boundary?

→ The browser and the backend must agree on the same `distinctId` or user events appear under two different profiles. Pick one of: (a) the auth provider's user id inside a JWT / session cookie, (b) a server-set cookie the browser also reads, (c) a custom `X-Trodo-Distinct-Id` header forwarded on every request.

→ Read: [`references/cross-boundary-identity.md`](./references/cross-boundary-identity.md).

### 5. Auth wiring — where does `identify` go?

→ Identify fires once per session on successful auth, and once on session-restore (page refresh). `reset()` fires on logout. The exact hook differs per provider — see the per-provider table in [`references/identify-and-auth.md`](./references/identify-and-auth.md).

→ **Detect the existing distinctId source first.** If the app already keys users by email, use email. If by internal uuid, use uuid. If by Clerk `user.id`, use that. Don't impose email by default — match what the app already has so analytics aligns with the user record.

### 6. Multi-tenant?

→ If team / org / workspace context exists, call `user.set_group('team', teamId)` right after `identify` (primary dimension). Add secondary dimensions with `add_group`. Enrich the group profile via `get_group('team', teamId).set_once({...})` — plan, member count, created_at.

→ Read: [`references/groups-and-multitenancy.md`](./references/groups-and-multitenancy.md).

### 7. Custom events — propose, confirm, add.

→ Based on the detected domain (commerce / SaaS / content / marketplace), propose 5–8 starter events using snake_case verb-noun names. Confirm with the user before writing. Revenue events should also call `people.trackCharge(amount)`.

→ Read: [`references/event-taxonomy.md`](./references/event-taxonomy.md).

### 8. Existing analytics detected?

→ Warn about double-tracking. Install Trodo alongside without modifying existing calls. Note one-event-one-origin rule still applies.

→ Read: [`references/coexistence.md`](./references/coexistence.md).

## Recipes

| Recipe | Pattern |
|---|---|
| Browser-only SPA | React/Vue/Svelte + Clerk or Supabase on the client only |
| Next.js full-stack (App Router) | Client Component init + API routes emit server events |
| Express + React | Separate client + server; cross-boundary `distinctId` via cookie/JWT |
| FastAPI + Vue | Same, Python backend |
| Server-only worker | Queue consumer, webhook handler, cron — no browser |
| Anonymous → identified | Track events before login, call `identify` on sign-up (SDK merges anonymous → known profile) |
| Migration (existing analytics) | Warn, install alongside, don't modify existing calls |

## Minimal install — what the generated code should look like

### Browser (Next.js App Router example)

```tsx
// app/providers/TrodoProvider.tsx
'use client';
import { useEffect } from 'react';
import Trodo from 'trodo';

let initPromise: Promise<unknown> | null = null;

export function TrodoProvider({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    if (typeof window === 'undefined') return;
    if (!initPromise) {
      initPromise = Trodo.init({
        siteId: process.env.NEXT_PUBLIC_TRODO_SITE_ID!,
        autoEvents: true,
      });
    }
  }, []);
  return <>{children}</>;
}
```

Wire `Trodo.identify(<whatever the app uses as user.id>)` into your auth callback, and `Trodo.reset()` into logout. See [`references/identify-and-auth.md`](./references/identify-and-auth.md) for per-provider patterns.

### Node (Express + singleton module)

```js
// lib/trodo.js
const trodo = require('trodo-node');
trodo.init({ siteId: process.env.TRODO_SITE_ID, autoEvents: true });
module.exports = trodo;

// In your login handler (after authentication succeeds):
const trodo = require('./lib/trodo');
const user = trodo.forUser(session.userId);
await user.identify(session.userId);
await user.track('log_in', { login_method: 'password' }, { category: 'auth' });
await user.people.set({ email: session.email, lastlogin: new Date().toISOString() });
if (session.teamId) await user.set_group('team', String(session.teamId));
```

### Python (FastAPI + module-load init)

```python
# app/analytics.py
import os, atexit, trodo
trodo.init(site_id=os.environ["TRODO_SITE_ID"], auto_events=True)
atexit.register(trodo.shutdown)

# In your login endpoint (after authentication succeeds):
from app.analytics import trodo as _  # ensure init has run
u = trodo.for_user(session.user_id)
u.identify(session.user_id)
u.track("log_in", {"login_method": "password"})
u.people.set({"email": session.email})
if session.team_id:
    u.set_group("team", str(session.team_id))
```

Tell the user to set `NEXT_PUBLIC_TRODO_SITE_ID` (browser; siteId is a public client-side identifier — this differs from agent-tracing where the site id is server-only) and `TRODO_SITE_ID` (server). Both typically hold the same value. Grab it from [app.trodo.ai](https://app.trodo.ai) → your site.

## Critical constraints

Rules the docs mention that assistants routinely miss:

- **Browser init is async; `identify` and `track` should wait.** `await Trodo.init(...)` before any subsequent `Trodo.identify` / `Trodo.track` call. Store the init promise in a module-scoped variable so subsequent callers `await` the same promise rather than re-initialising.
- **One event, one origin.** If the browser emits `purchase_completed` on the success page, the server webhook must not emit it again. Rule of thumb: UI-triggered events → client; backend-authoritative events (webhooks, cron, queue consumers) → server. Don't dual-emit.
- **Server events need `forUser(distinctId)`.** `trodo.track(...)` without binding a user falls back to a synthetic `server_global` profile that you can't filter meaningfully. Always bind first: `trodo.forUser(id).track(...)` or use the direct `trodo.track(distinctId, name, props)` form.
- **Same distinctId browser ↔ server.** Whatever the browser calls `Trodo.identify(X)` with must match the `X` the server passes to `forUser(X)`, or events split across two profiles. Propagate via JWT claim, session cookie, or an explicit header. See [`references/cross-boundary-identity.md`](./references/cross-boundary-identity.md).
- **Next.js: init in a Client Component.** Calling `Trodo.init()` in a Server Component throws `window is not defined`. Put init inside a component marked `'use client'`, typically a top-level provider wrapped around `{children}` in `app/layout.tsx`. `NEXT_PUBLIC_TRODO_SITE_ID` for the browser; `TRODO_SITE_ID` for Route Handlers / server actions. The site id is safe to expose publicly — that's why the browser uses `NEXT_PUBLIC_`. (This differs from the `trodo-tracing` skill, which warns against `NEXT_PUBLIC_` — because there, siteId is used server-side only.)
- **`reset()` on logout.** Without it, the next user to log in on the same browser inherits the previous user's anonymous distinct id, polluting their profile.
- **Event-name consistency.** Before adding a new event, grep the codebase for variants (`user_signed_up`, `userSignedUp`, `signed_up`, `Signed Up`). Pick one — snake_case, verb-then-noun — and use it everywhere. Drift is the single biggest source of "my funnel doesn't work" issues.
- **Node vs Python API shape.** Node: `trodo.forUser(id).people.set({...})` (nested). Python: `user.people.set({...})` on a `for_user(id)` context, or the direct `trodo.people_set(id, {...})`. Don't cross-copy snippets between the two languages.
- **`set_group` must follow an active identify / track.** Group membership is stored against the current profile — set the group right after `identify` (or as part of the same login flow), otherwise the membership is recorded but never associated with downstream events.
- **`people.trackCharge` at the success point, not the intent point.** Call it in the payment-success handler (webhook, post-checkout redirect), not on the checkout-page view, or revenue inflates wildly.
- **Idempotent init across hot reload.** Dev servers reload modules; every reload will try to `init` again. Guard with a module-scoped boolean (`globalThis.__trodoInitialized`) or `sys.modules` check.
- **Never impose an identifier.** Read the app's existing auth/session code to see what it keys users by. If the user record is keyed by `user.id` (uuid), use that. If by `user.email`, use that. Imposing email on an app that internally uses uuid causes profile-merge headaches later.

## Known pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `Trodo.init` in a Next.js Server Component | `ReferenceError: window is not defined` at build / render | Move init into a `'use client'` provider mounted in `app/layout.tsx` |
| No `await` on browser init before `identify` | `identify` silently queues, then fires against an uninitialised client | Store init promise; `await` it in every entry point that calls `identify` / `track` |
| No `Trodo.reset()` on logout | User B's events attributed to User A | Call `Trodo.reset()` in the logout handler; pair with `Trodo.identify()` on login |
| Double `Trodo.init()` (hot reload / SSR+CSR) | Duplicate session rows, warnings in dev | Module-singleton guard: `if (!globalThis.__trodo) { globalThis.__trodo = await Trodo.init(...) }` |
| Server `trodo.track()` without distinctId | Events land under `server_global` profile | Wrap all server emissions in `trodo.forUser(id).track(...)`; enforce via a helper module that throws if no id |
| `NEXT_PUBLIC_TRODO_SITE_ID` missing on client, set on server | Browser init fails silently, server events work | Copy the value to both envs (it's public-safe) |
| Event-name drift (`user_signed_up` vs `signed_up`) | Funnels break; `count(event='sign_up')` returns 0 | Grep for variants before adding; pick one snake_case verb_noun form |
| Browser emits `purchase_completed`, webhook also emits it | 2× revenue, 2× count | One event, one origin — UI → client; webhook → server; not both |
| `set_group` before `identify` | Group membership recorded but events unassociated | Call `set_group` *after* `identify` in the same handler |
| `people.trackCharge` on checkout-page view | Inflated revenue metric | Call only in the payment-success handler |
| Python `user.people.set` vs `user.people_set` | `AttributeError` | Context-bound is `user.people.set(...)`; the direct module-level form is `trodo.people_set(distinct_id, {...})` |
| Node `autoEvents: true` + you think it captures every error | Only `server_error` (uncaught exceptions + unhandled rejections) is auto-tracked — caught errors are not | Track caught errors explicitly via `user.captureError(err)` |
| `Trodo.track` inside React render body | Event fires on every re-render | Move into an event handler or `useEffect` with a stable dependency list |
| Existing Mixpanel / Amplitude left in place, Trodo added | Both fire for the same action | Warn user about double-tracking; don't touch the existing calls unless asked — see `references/coexistence.md` |
| Imposed email as distinctId on an app keyed by uuid | Profile fragmentation; impossible to reconcile later | Always detect the existing identifier first; match it |

## When things go wrong

Before suggesting code changes, check in this order:

1. **No events at all.**
   - Is `NEXT_PUBLIC_TRODO_SITE_ID` (browser) / `TRODO_SITE_ID` (server) set in the running process?
   - Has `Trodo.init` resolved? In dev, add a `console.log('trodo ready')` inside the `.then(...)`.
   - For short-lived scripts: call `await trodo.shutdown()` before exit, or events in the buffer get dropped.
2. **Events showing up under `server_global`.**
   - Server code is calling `trodo.track(...)` directly without binding a user. Switch to `trodo.forUser(id).track(...)` or pass distinctId explicitly.
   - distinctId is undefined/null at the call site — dig back to where the request arrives and make sure the auth middleware put the user on `req.user` / `session.user_id` before tracking runs.
3. **Two profiles for what should be one user.**
   - Anonymous → identified: make sure `identify` is called on sign-up (the SDK will merge if you identify before the anonymous profile's first event leaves the buffer).
   - Browser and server use different ids: align on a single id source (usually the auth provider's user id); propagate via JWT / cookie / header.
4. **`identify` appears to do nothing.**
   - Called before `init` resolved — `await` init first.
   - Called with `null` / `undefined` / empty string — guard with a truthy check.
5. **Group membership set but events don't show under the group.**
   - `set_group` was called before `identify`; reverse the order.
   - Group id type mismatch (e.g. `123` vs `"123"`) — always stringify.
6. **Duplicate events.**
   - Both client and server emit — pick one origin.
   - React component re-renders are calling `Trodo.track` from render body — move to handler / effect.

**If the user has the Trodo MCP connected**, query the last few events and profiles directly to confirm symptoms before writing code.

**Enable debug mode** (`trodo.init({ siteId, debug: true })`) for stderr logs of every API call and batch flush.

## Skill feedback

If the skill gives incorrect guidance, references a page that doesn't exist, or is missing a scenario you encountered — offer to submit feedback. See [`references/skill-feedback.md`](./references/skill-feedback.md).

Do **not** trigger feedback for issues with Trodo itself (the product) — only for issues with this skill's instructions.
