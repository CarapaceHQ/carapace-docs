# carapace-docs

![Carapace](site/assets/carapace-logo.png)

Public documentation source for the Carapace ecosystem.

Support Carapace on Patreon: <https://www.patreon.com/carapacehq>

## What Carapace Is

Carapace helps developers and operators detect suspicious or abusive agent behavior before it becomes a production incident.

The first slice is intentionally narrow:

- shared event schemas for AI-facing API telemetry
- JavaScript middleware that emits normalized events
- transparent starter rules that flag suspicious behavior
- a local-first demo loop that shows detections and policy actions

## First Package

The first package target is `@carapacehq/express`.

That package will capture request and auth telemetry from an Express app, align it with the shared schemas, and hand it to local scoring and policy hooks.

## Repo Map

- [`carapace-schemas`](https://github.com/CarapaceHQ/carapace-schemas): canonical event schemas and telemetry contracts
- [`carapace-js`](https://github.com/CarapaceHQ/carapace-js): JavaScript packages and middleware, starting with `@carapacehq/express`
- [`carapace-detection-rules`](https://github.com/CarapaceHQ/carapace-detection-rules): maintained starter rules and scoring semantics
- [`carapace-playground`](https://github.com/CarapaceHQ/carapace-playground): local demo app and suspicious-vs-normal traffic examples
- [`carapace-docs`](https://github.com/CarapaceHQ/carapace-docs): public docs, quick starts, and architecture overviews

## Quick Start

1. In `carapace-playground`, run `npm run dev`.
2. In a second shell, run `npm run scenario:normal`.
3. Run `npm run scenario:suspicious`.
4. Inspect `GET /inspect/events` or `GET /inspect/summary`.

The local demo proves the first loop:

- an API receives traffic
- `@carapacehq/express` emits first-slice telemetry
- `carapace-detection-rules` evaluates that telemetry locally
- Carapace returns score, flags, reasons, and action

## First-Slice Architecture

`carapace-schemas` -> `carapace-js` -> `carapace-detection-rules` -> `carapace-playground` -> `carapace-docs`

Operationally, the first policy path is:

1. request enters the protected API
2. middleware emits normalized events
3. the starter rule pack scores the event sequence
4. policy headers and `policy_action` are emitted
5. the playground inspection endpoints explain the result

## Current State

The first local demo loop is implemented. The remaining work in this repo is polishing the public docs site source and tightening contribution guidance.

## License

Apache-2.0
