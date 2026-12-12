# Agent Action Receipts

Agent action receipts are copyable local evidence in Carapace. The current default storage is in memory, not durable storage.

An action receipt records what happened around an agent-facing API or tool action:

- request-supplied network context associated with the action
- what route or tool was touched
- which telemetry events were observed
- which rules fired
- what score, flags, and reasons were produced
- the legacy policy action recorded by the middleware

Receipts are designed for local debugging, issue reports, incident notes, and early audit trails.
They are not compliance attestations and they are not proof of malicious intent.
They also do not establish authenticated actor identity, complete interception of agent actions, or successful downstream execution.

## Current Scope

The current receipt scope is Express/API traffic.

The playground exposes receipts through:

```text
GET /inspect/summary
GET /inspect/receipts
```

The schema package exports `agentActionReceiptSchema`, and `@carapacehq/express` generates receipts from the existing middleware and inspector loop.

Use the [public quick start](../README.md#quick-start) and open [Action receipts](http://127.0.0.1:4421/inspect/receipts). Choose **Run suspicious** and select the admin request. The application returns HTTP 401 while policy recommends logging. Select the final chat to see HTTP 429 beside the block decision. Expand the rules to see which events triggered them. Filter by route, action or rule and use **Copy JSON** to copy just the selected receipt.

The browser knows HTTP status from responses it received during that run. After a reload or for requests sent by other clients, status is unknown. The JSON contract stays the same. Request `application/json`, use the default API client headers or open [raw receipts](http://127.0.0.1:4421/inspect/receipts?format=json).

## What the Current Fields Establish

The legacy middleware enforces a pre-dispatch `block` by returning HTTP 429. It has no shadow-mode option. A `rate_limit` label does not itself delay or throttle a request, and a decision made while finalizing a response does not undo the handler's work.

The receipt builder always writes `policy.applied: true`. This legacy field does not independently confirm host application. There is no separate execution-outcome field, so a receipt cannot prove that a business action completed or that a recommended action was successfully applied. Check the actual HTTP response when explaining the demo's block.

The inspector retains up to 200 receipts in memory by default, independently of its event store. The demo clears both stores and its velocity tracker on restart, `POST /inspect/reset` or a new scenario. Copy required evidence first. In a separate Express integration, calling `inspector.clearEvents()` leaves the tracker intact.

Default receipts omit raw request bodies and query strings, but include route paths, IP attributes, and user-agent values. These are unverified request context and can still contain sensitive information. Use the supplied synthetic scenarios for the demo.

## Example Shape

This excerpt illustrates selected fields; it is not a complete schema-valid receipt:

```json
{
  "type": "agent_action_receipt",
  "action": {
    "kind": "api_request",
    "summary": "POST /v1/chat"
  },
  "risk": {
    "score": 80,
    "flags": ["prompt_injection"],
    "reasons": ["carapace.prompt-injection-hit"]
  },
  "policy": {
    "action": "block",
    "applied": true
  }
}
```

## Next Scope

The existing `type: "agent_action_receipt"` shape is provisional legacy behavior. The future `carapace.receipt.v0.1` profile is a separate target, not a new label for these records. Observation/finding separation, confirmed application, execution outcomes, and semantic tool support remain gated future work. The current milestone is outside validation of the existing installation and explanation flow.
