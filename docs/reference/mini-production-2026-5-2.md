# Mini Production Promotion: OpenClaw 2026.5.2

Date: 2026-05-03
Host: `Ais-Mac-mini`
Service user: `openclaw-agent`

## Result

The Mini was promoted to a stable packaged OpenClaw 2026.5.2 production install.

Final verifier:

```text
RESULT=OPENCLAW_5_2_PRODUCTION_PROMOTION_VERIFY_PASS
REPORT=/tmp/openclaw-5.2-production-promotion-verify-20260503T204227Z/report.txt
```

## Production Runtime

The active gateway LaunchDaemon runs the packaged global install:

```text
/opt/homebrew/bin/node /opt/homebrew/lib/node_modules/openclaw/dist/index.js gateway --port 18789
```

Package:

```text
OpenClaw 2026.5.2 (2841a43)
```

The previous source-checkout service entrypoint was replaced by the packaged global entrypoint.

## Verified Smoke Coverage

The final post-promotion smoke passed:

```text
RESULT=OPENCLAW_5_2_POST_UPGRADE_SMOKE_PASS
```

Verified lanes and checks:

- Gateway health and loopback listener.
- Package version and config validation.
- Wraith auth profile smoke.
- Kit auth profile smoke.
- WhatsApp final-only delivery path.
- Open Brain restart/config verification.
- Direct Open Brain reflection capture with verified receipt.
- Wraith to Open Brain delegation with verified receipt.
- Cron to Wraith to Open Brain delegation with verified receipt.
- Casey lane helper heartbeat.
- Context-pack presence for Wraith, Kit, Vega, and broker-execution-gate.
- Vega live auth smoke.
- Final doctor check with no state-integrity or gateway-service-config warning.

## WhatsApp

Final channel status reported WhatsApp as enabled, configured, linked, running, connected, and allowlisted.

## Open Brain Operator

The direct Open Brain capture smoke is intentionally receipt-based. During validation, the local Nemotron operator lane sometimes answered with the failure line before a retry succeeded. The smoke helper now retries fresh sessions and passes only when the receipt exists and contains the expected marker.

Final direct capture evidence:

```text
RESULT=OPEN_BRAIN_OPERATOR_CAPTURE_SMOKE_PASS
success_attempt=2
```

## Nemotron Cron Retarget

After promotion, Wraith reported cron failures for stale `ollama/qwen3.5:35b` payload model overrides. The model was no longer present in the OpenClaw model allowlist after production promotion.

Nemotron was verified live:

```text
NEMOTRON_CRON_TARGET_OK
```

All cron payload overrides that still referenced `ollama/qwen3.5:35b` were retargeted to:

```text
ollama-nemotron-3-nano-30b/nemotron-3-nano:30b
```

Retarget report:

```text
REPORT=/tmp/openclaw-cron-nemotron-retarget-20260503T224345Z
```

Post-retarget verification:

```text
qwen_payloads=0
nemotron_payloads=19
Weekly Task Review (Wraith) -> ollama-nemotron-3-nano-30b/nemotron-3-nano:30b
Wraith Crown Signal Escalation Gate -> ollama-nemotron-3-nano-30b/nemotron-3-nano:30b
```

## Follow-Up Policy

Do not run `doctor --fix` as a routine follow-up unless a specific actionable warning appears. At closeout, remaining doctor notes were informational: security audit suggestion and memory search explicitly disabled.
