# Agent Action Receipts

Agent action receipts are the first durable evidence artifact in Carapace.

An action receipt records what happened around an agent-facing API or tool action:

- who or what initiated the action
- what route or tool was touched
- which telemetry events were observed
- which rules fired
- what score, flags, and reasons were produced
- which policy action was applied

Receipts are designed for local debugging, issue reports, incident notes, and early audit trails.
They are not compliance attestations and they are not proof of malicious intent.

## Current Scope

The current receipt scope is Express/API traffic.

The playground exposes receipts through:

```text
GET /inspect/summary
GET /inspect/receipts
```

The schema package exports `agentActionReceiptSchema`, and `@carapacehq/express` generates receipts from the existing middleware and inspector loop.

## Example Shape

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

Receipts remain provisional until the model is tested against a semantic tool or MCP-style action.
The next receipt iteration should separate observation, finding, recommendation, applied action, and outcome more explicitly.
