# creamlon-x402-node

Creamlon **x402 payment bridge** E2E node — credential-gated `x402-echo` with manifest payment hints.

**Repository:** `imjszhang/creamlon-x402-node`  
**CLI:** `creamlon@0.7.0`  
**E2E:** UX-7 / AP-X402* scenarios in `creamlon-e2e`

This node is **isolated** from the official `creamlon-echo-node` used by 0.6.0 protocol tests.

## Capabilities

| ID | Access | Description |
| --- | --- | --- |
| `x402-echo` | One-time credential | Echo after x402 payment bridge issues `crv1_...` |
| `x402-other` | One-time credential | Negative-test capability for binding checks |

Payment is **off-protocol**. The x402 resource server issues credentials after mock or real facilitator settlement.

## Setup (operator)

```bash
npx --yes creamlon@0.7.0 keygen --out .creamlon
```

1. Put `public.b64url` in `creamlon.yaml` at `identity.public_key`.
2. Public repo, Issues enabled, Topic **`creamlon-node`**.

See `creamlon-e2e` [UX-7](../../experience/tasks/pay-with-x402.md) for the full E2E path.
