---
name: creamlon-x402-node
description: Operate the Creamlon x402 payment bridge E2E node.
---

# Creamlon x402 Node Skill

Use for Issues titled `[task] x402-echo` or `[task] x402-other`.

## Validate

```bash
npx --yes creamlon@0.7.0 watch imjszhang/creamlon-x402-node --repo-path . --once --pretty
```

## Deliver

```bash
npx --yes creamlon@0.7.0 deliver imjszhang/creamlon-x402-node <issue-number> \
  --repo-path . \
  --output-file ./result.txt \
  --pretty
npx --yes creamlon@0.7.0 status --repo-path .
```

Commit `trust/proofs.log`, `trust/redemptions.log`, and `trust/status.json` after delivery.
