# carapace-docs

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="site/assets/carapace-logo-v2-reverse.png">
    <img src="site/assets/carapace-logo-v2.png" alt="Carapace" width="520">
  </picture>
</p>

Public documentation source for the Carapace ecosystem.

Support Carapace on Patreon: <https://www.patreon.com/carapacehq>

## What Carapace Is

Carapace helps developers and operators detect suspicious or abusive agent behavior before it becomes a production incident.

The first slice is intentionally narrow:

- shared event schemas for AI-facing API telemetry
- JavaScript middleware that emits normalized events
- transparent starter rules that flag suspicious behavior
- agent action receipts that explain detections and policy actions
- a local-first demo loop that shows receipts for normal and suspicious traffic

## First Package

The first package is `@carapacehq/express`.

That package captures request and auth telemetry from an Express app, aligns it with the shared schemas, hands it to local scoring and policy hooks, and produces agent action receipts.

## Repo Map

- [`carapace-schemas`](https://github.com/CarapaceHQ/carapace-schemas): canonical event schemas and telemetry contracts
- [`carapace-js`](https://github.com/CarapaceHQ/carapace-js): JavaScript packages and middleware, starting with `@carapacehq/express`
- [`carapace-detection-rules`](https://github.com/CarapaceHQ/carapace-detection-rules): maintained starter rules and scoring semantics
- [`carapace-playground`](https://github.com/CarapaceHQ/carapace-playground): local demo app and suspicious-vs-normal traffic examples
- [`carapace-docs`](https://github.com/CarapaceHQ/carapace-docs): public docs, quick starts, and architecture overviews

## Quick Start

This quick start uses the December 12, 2026 demo. The three checkouts below pin compatible versions of the middleware, rules and playground. Git will report a detached HEAD in each directory. That is expected when checking out a specific revision.

Use Git, Node.js 24.x, npm 11.x and an available local port 4421. Check versions with `git --version`, `node --version` and `npm --version`.

From an empty working directory:

```bash
git clone https://github.com/CarapaceHQ/carapace-js.git
git -C carapace-js checkout --detach 85096207fcd1d302309a653dd170551dabfdc55b
git clone https://github.com/CarapaceHQ/carapace-detection-rules.git
git -C carapace-detection-rules checkout --detach 016b346858495a8f6c4f96948bbe66c31605809a
git clone https://github.com/CarapaceHQ/carapace-playground.git
git -C carapace-playground checkout --detach d449c1c52da82b6e5f7fa47ccc47a76f200cd8b2
cd carapace-playground
npm install
npm run dev
```

Keep the resulting directories as siblings:

```text
workspace/
  carapace-js/
  carapace-detection-rules/
  carapace-playground/
```

Leave the terminal running. Open [Action receipts](http://127.0.0.1:4421/inspect/receipts) and choose **Run normal**, then **Run suspicious**. Inspect the HTTP response beside the policy action and expand any rule for the evidence behind its score. Run one scenario at a time. Each run resets shared demo data, including velocity counters. See the [playground guide for this revision](https://github.com/CarapaceHQ/carapace-playground/blob/d449c1c52da82b6e5f7fa47ccc47a76f200cd8b2/README.md#development) for the inspection endpoints and demo limits.

Alternatively, run these commands in a second terminal in the `carapace-playground` directory:

```bash
npm run scenario:normal
npm run scenario:suspicious
```

Normal traffic returns HTTP 200 with score 0, policy `allow` and no rule matches. The suspicious chat returns HTTP 429 with policy `block`. The three rules contribute 120 points, capped at 100. The terminal prints a concise explanation. Append `-- --json` to either command for the original JSON fields, including the response payload and headers.

Read [events](http://127.0.0.1:4421/inspect/events), [summary](http://127.0.0.1:4421/inspect/summary) or [receipts](http://127.0.0.1:4421/inspect/receipts?format=json) as JSON. Inspection leaves the captured evidence unchanged. Stop the server with Ctrl+C.

The local demo proves the first loop:

- an API receives traffic
- `@carapacehq/express` emits first-slice telemetry
- `carapace-detection-rules` evaluates that telemetry locally
- Carapace returns score, flags, reasons, action, and an agent action receipt

## First-Slice Architecture

`carapace-schemas` -> `carapace-js` -> `carapace-detection-rules` -> `carapace-playground` -> `carapace-docs`

Operationally, the first policy path is:

1. request enters the protected API
2. middleware emits normalized events
3. the starter rule pack scores the event sequence
4. policy headers and `policy_action` are emitted
5. an `agent_action_receipt` records the observed events, rule hits, score, reasons, and policy action
6. the playground inspection endpoints explain the result

## Agent Action Receipts

Receipts are the copyable evidence artifact for the current Carapace loop.
See [`site/agent-action-receipts.md`](site/agent-action-receipts.md).

This legacy demo enforces a pre-dispatch `block` with HTTP 429; it has no shadow-mode option. A `rate_limit` label does not itself throttle requests. Receipts are retained in process memory, up to 200 records by default, and disappear on restart or reset. Their legacy `policy.applied` field is always `true`; it is not independent host confirmation or an execution outcome. Request-supplied network attributes are not authenticated identity, and a rule match is not proof of malicious intent.

## Current State

The first local demo loop is implemented. The current work is release readiness and outside developer validation of setup and comprehension. New observation contracts, receipt lifecycle semantics, and semantic tool integrations remain future work; the existing receipt is not the revised `carapace.receipt.v0.1` profile.

## License

Apache-2.0
