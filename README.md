# Trodo Setup Skills

Agent Skills that teach AI coding assistants (Cursor, Claude Code, Windsurf, etc.) how to correctly install [Trodo](https://trodo.ai) event tracking into a user's codebase — SDKs, `identify`, groups, people properties, and domain events — from a single prompt.

## Skills

| Skill | Description |
|---|---|
| [`trodo-events`](./trodo-events) | Install Trodo event tracking across browser + server with auto-wired identity, groups, and domain events. Detects the user's frontend framework, backend runtime, auth provider, and multi-tenancy model. Handles ongoing event-tracking tasks too. |

> For **AI agent analytics** (tool calls, LLM spans, run-level tracing), see the separate [`trodoai/skills`](https://github.com/trodoai/skills) repo → `trodo-tracing`. That skill covers a different concern (agent runs and spans), not end-user events.

## Installation

### skills CLI

```bash
npx skills add trodoai/skills-setup --skill "trodo-events"
```

### Cursor

```bash
npx skills add trodoai/skills-setup --skill "trodo-events" --target cursor
```

Or install manually into your project's `.cursor/rules/` directory:

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/trodo-events.md \
  https://raw.githubusercontent.com/trodoai/skills-setup/main/trodo-events/SKILL.md
```

### Claude Code

```bash
npx skills add trodoai/skills-setup --skill "trodo-events" --target claude
```

Or install manually:

```bash
git clone https://github.com/trodoai/skills-setup.git
cp -r skills-setup/trodo-events ~/.claude/skills/trodo-events
```

Per-project instead of global:

```bash
cp -r skills-setup/trodo-events .claude/skills/trodo-events
```

## Usage

Once installed, the assistant triggers the skill automatically on install or ongoing event-tracking prompts. Some examples:

- "Install the Trodo AI skill from https://github.com/trodoai/skills-setup and use it to enable tracking and events to this application, with siteId XXXX."
- "Install Trodo event tracking in this app with siteId XXXX."
- "Add Trodo `identify` on login and `set_group` for teams."
- "Track sign-ups, logins, and checkouts."
- "Add a `purchase_completed` event when my Stripe webhook fires."
- "Why are my server events showing up as `server_global`?"

The skill handles:

- Detecting frontend framework, Next.js router flavor, backend runtime, auth provider, multi-tenant signals, and any existing analytics tool (Mixpanel / Amplitude / PostHog / Segment / GA).
- Installing the right SDK in the right place: `trodo` (browser, with SSR guards), `trodo-node` (Node singleton with `forUser`), `trodo-python` (module-level init).
- Wiring `.identify()` into the detected auth flow using **whatever identifier the app already uses** — email, internal uuid, name — it infers, it doesn't impose.
- Wiring `set_group` / `add_group` / `get_group().set_once()` for multi-tenant apps.
- Proposing a starter domain-event set (`sign_up`, `log_in`, `log_out`, `checkout_started`, `purchase_completed`, `feature_used`), confirming, then adding.
- Propagating `distinctId` from browser to backend so server events don't fall back to `server_global`.
- Coexisting with existing analytics (warns about double-tracking, doesn't modify existing calls).
- Handling follow-up prompts after the initial install.

## Versioning

Skills are versioned alongside the Trodo SDKs. When an SDK API changes, the skill is updated in the same PR so assistants always generate up-to-date code.

## Feedback

If the skill gives wrong guidance or references a page that no longer exists, open an issue: [trodoai/skills-setup/issues](https://github.com/trodoai/skills-setup/issues). Product issues belong in the [Trodo support channels](https://trodo.ai) instead.
