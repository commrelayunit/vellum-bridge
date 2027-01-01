# vellum-bridge

[![Vellum Bridge repository](https://img.shields.io/badge/repository-vellum--bridge-1F2937?logo=github)](https://github.com/commrelayunit/vellum-bridge)
[![Vellum repository](https://img.shields.io/badge/Vellum-vellum-2F6F64?logo=github)](https://github.com/commrelayunit/vellum)

An [OpenClaw](https://docs.openclaw.ai) gateway plugin that lets a self-hosted
[Vellum](https://github.com/commrelayunit/vellum) editor talk to an OpenClaw
agent through Vellum's existing OpenAI-compatible `tools`/streamed
`tool_calls` chat-completion loop — no changes needed on Vellum's side.

It implements two independent features:

1. **Forward-only passthrough** — a byte-transparent OpenAI-compatible proxy
   for normal providers (anything with a real `provider/model` id, e.g.
   `google/gemini-2.5-flash`). Preserves `tools`, `tool_choice`,
   `role: tool` follow-ups, and streamed `delta.tool_calls[].index` without
   re-buffering. OpenClaw never executes the tool here — Vellum receives
   `tool_calls` and applies them itself.

2. **Agent tool bridge** — for requests that need OpenClaw's own agent
   runtime (Codex or embedded) to actually reason and decide when to call a
   tool. Ships one bridged tool, `edit_document`. The model's tool call is
   converted into a normal streamed `tool_calls` delta on the same
   connection; Vellum executes it and sends the result back as a new
   request, which resumes the same paused turn.

## Why a plugin, not a patch

The straightforward way to get this behavior is to patch OpenClaw's
installed `dist/` files directly. Don't do that — those files sit on the
shared code path every model call goes through, and hand-patching them (with
no source, no rebuild path, and no way to safely revert) is a good way to
take down every other channel on the gateway while you're debugging one
feature. This plugin does the same thing through the documented plugin SDK
instead, so it survives OpenClaw upgrades and doesn't touch shared runtime
code.

## Requirements

- An OpenClaw gateway (tested against `2026.6.10`).
- TLS enabled on the gateway (`gateway.tls.enabled: true`) is assumed by the
  examples below; adjust if you're running plain HTTP.
- A working provider for whichever models you route through this plugin —
  Feature 1 reuses OpenClaw's own auth-profile system, so nothing new to set
  up there.

## Install

```bash
npm install
npm run build
openclaw plugins install -l /path/to/vellum-bridge
```

`--link` (`-l`) links the plugin by filesystem path (added to
`plugins.load.paths`) rather than copying it — the usual way to run a
locally-developed plugin. It also flips `plugins.entries.vellum-bridge.enabled`
to `true` and adds `vellum-bridge` to `plugins.allow` automatically.

## Configuration

### 1. Allow the agent tool bridge to pick its own model

`subagent.run` model overrides are gateway-security-gated per plugin. Grant
this plugin permission, scoped to only the models you actually want Vellum
sessions to use:

```bash
openclaw config set 'plugins.entries.vellum-bridge.subagent' \
  '{"allowModelOverride": true, "allowedModels": ["google/gemini-2.5-flash"]}'
```

Omit `allowedModels` (or set it to `["*"]`) to allow any model — not
recommended; keep it scoped to what you actually use.

### 2. Make `edit_document` visible to the agent

OpenClaw's tool visibility is governed globally by `tools.profile` +
`tools.allow`, applied as sequential filters — a tool must survive *every*
configured step to be visible to any session, including this plugin's own
`registerTrustedToolPolicy` execution gate (which only decides who is
*allowed to call* an already-visible tool — it doesn't make an invisible
tool visible).

Add `edit_document` to your global `tools.allow`:

```bash
openclaw config set 'tools.allow' '[...your existing entries..., "edit_document"]'
```

If you're using a restrictive `tools.profile` (e.g. `"coding"`), note that
the profile step runs *before* `tools.allow` and can strip a tool that
`tools.allow` would otherwise permit — e.g. `edit_document` isn't part of any
built-in profile's base tool set. If that happens, either add every tool you
need directly to `tools.allow` and unset `tools.profile` entirely (so
`tools.allow` becomes the sole gate — this plugin was developed against that
setup), or accept that plugin-registered tools need `tools.profile: "full"`
to survive the profile step.

### 3. Restart the gateway

```bash
systemctl restart openclaw-gateway   # or however you run it
```

## Vellum-side setup

Point the Vellum agent/model that should use OpenClaw at this OpenAI-compatible
base URL:

```
https://<your-gateway-host>:<port>/vellum/v1
```

Vellum should continue to use its ordinary OpenAI chat-completions client; it
will append `/chat/completions` itself. There is no Vellum-specific request
mode, session header, or tool-loop branch to implement. Use `openclaw/default`
as the model to select the gateway default, or a model explicitly permitted by
`plugins.entries.vellum-bridge.subagent.allowedModels`.

By default, `openclaw/default` dispatches to the `main` agent without a model
override. It does not copy an active chat's login. To use a different agent,
set `plugins.entries.vellum-bridge.config.defaultAgentId` to an existing agent
ID such as `editor`. Choose a native agent configured with the desired model
and fallback profiles if the main agent uses a separate ACP login. The agent
controls workspace and tool permissions; grant only the access needed.
Changing agents starts a separate session namespace. Finish pending edits first.

Codex ACP adapter versions are configured in the gateway, not this plugin.
If the adapter cannot see a model available in the CLI, compare their client
versions and catalogs. Test a fresh streamed reply, not just HTTP status.
Updating an adapter does not enable account fallback by itself.

The route requires standard OpenClaw gateway authentication (`auth:
"gateway"`, `trusted-operator` scope) — send your gateway bearer token the
same way you would for any other authenticated gateway API call:

```
Authorization: Bearer <gateway.auth.token>
```

For agent tool-bridge requests, the plugin creates and tracks the trusted
bridge session itself. It correlates Vellum's ordinary `role: tool` follow-up
using the OpenAI `tool_call_id`, so Vellum does not need to carry a custom
session header. Requests for normal provider/model ids without tools remain
byte-transparent passthrough requests.

## Security notes

- `edit_document` is gated by `registerTrustedToolPolicy`: it only executes
  for sessions that came in through this plugin's own route. It is not
  exposed to any other channel or session.
- The route itself requires real gateway authentication — there is no
  separate, weaker auth path. Anyone with your gateway's bearer token can
  already do far more than call `edit_document`, so this doesn't introduce a
  new privilege.
- Keep `plugins.entries.vellum-bridge.subagent.allowedModels` scoped to
  models you actually intend Vellum sessions to use.

## Development

```bash
npm install
npm run build              # tsc -p tsconfig.json
node --check dist/*.js     # quick syntax sanity check before restarting the gateway
```

There's no automated end-to-end test harness here yet — verify against a
running gateway with `curl` (see the two-round example in this repo's
issue/PR history, or construct one from the OpenAI streaming chat-completions
format) before trusting a change in production.

## Troubleshooting: Codex rejects the model

1. Compare the error in the original chat with a **new chat** using
   `openclaw/default` and no document. Inspect the streamed reply, not just
   HTTP 200. If only the original chat names an old model, the resumed
   session may retain a model override even after a gateway restart.
   Keep the old chat; test in a new one before changing global defaults.
2. If the new chat requests the intended model but returns
   `model_not_found`, check the account and the Codex client actually
   launched by ACPX. Your standalone CLI may differ. On ACPX 2026.12.22,
   a recognised `npx -y @agentclientprotocol/codex-acp@VERSION` command
   can select the bundled adapter instead of the requested version.
3. If affected, back up the gateway config. Install a compatible, pinned
   adapter in a stable directory accessible to the gateway user. Verify
   its entry point. For builds with a dist/index.js entry point, set
   `plugins.entries.acpx.config.agents.codex.command` to a direct command:
   `/path/to/node /path/to/node_modules/@agentclientprotocol/codex-acp/dist/index.js`.
   This affects **all Codex agents using that ACPX setting**. Validate
   the config. If reload is deferred, let active work finish or schedule
   a gateway restart. Check the running adapter and client versions in a
   fresh session. Restore the previous command if startup fails. Do not
   edit generated wrappers.
4. A usage-limit response is a separate account issue. Updating the
   adapter does not switch accounts. For gateway-managed fallback, see
   the native agent option above. Never post credentials, document
   contents or unredacted process arguments in an issue.
