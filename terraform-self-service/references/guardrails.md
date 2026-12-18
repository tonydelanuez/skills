---
description: "Risk criteria, destructive actions, policy examples, and confidence rules."
connections: [migration]
---

# Guardrails, Risk Criteria & Examples

## Risk Classification Factors

Use these instead of resource type alone. Higher tier if any strongly apply:

| Factor | T0 signals | T1 signals | T2+ signals |
|--------|------------|------------|-------------|
| Blast radius | Org/network foundations, production customer path, multi-team impact | Production app traffic or staging used as production-like | Limited to one team/service, easy to reverse |
| Data sensitivity | Production credentials, PII, payment, regulated data | Sensitive staging or limited production data | Non-sensitive or synthetic |
| Reversibility | Stateful replacement, operator lockout, long TTL | Moderate recovery time | Fast rollback or config-only |
| Compliance | Mandatory human review or audit | Change-window preferred | No special requirements |
| Dependencies | Sole path or access control for higher-tier | Supports higher-tier but not sole path | Isolated |

A change inherits the highest tier of resources or meaningful dependencies it affects (including data sources and cross-module references that alter higher-tier behavior).

In interactive sessions, prompt the user when a factor is unknown and would change the tier. In automated review, treat unknown material factors as escalate.

## Destructive Action Definitions

Treat as escalate (or block) on T0/T1 unless explicitly pre-approved:

- Resource deletion or replacement (`-` or `-/+` that forces new on stateful resources).
- Scale to zero or capacity changes that drop availability.
- IAM / identity changes that can lock out operators or broaden access (roles/owner, broad bindings, policy attachments).
- Network or firewall changes that can cut connectivity or open public access.
- Database / storage configuration that risks data loss or exposure (public IP, encryption removal, backup disable).
- DNS / certificate changes with long TTLs or that are sole path to production.
- Any `force_new` or replacement on resources in higher tiers.

Config-only, label, or non-sensitive attribute updates on lower-tier resources are usually not destructive.

## Example Controls (adapt to provider)

**Hard stops (org policy / SCP / equivalent)**:
- Restrict public IP on databases.
- Restrict open Kubernetes API or load-balancer exposure.
- Limit deletion of foundational clusters/networks.
- Restrict broad IAM roles.

**Static analysis patterns** (Checkov, tfsec, Semgrep, KICS):
- Public buckets or allUsers/allAuthenticatedUsers bindings.
- Databases with public IP enabled.
- Overly broad IAM (roles/owner, roles/editor, * permissions).
- Open security groups / firewall rules.
- Missing encryption or CMEK where required.
- Unrestricted egress or public endpoints.

Fail closed or escalate on matches. Allowlist exceptions must be time-bounded, justified, and audited. Do not treat allowlists as a new permanent approval queue.

## Agent Confidence Rules

High confidence (eligible for auto-approve when other criteria met):
- Plan is short and resources/types are clear.
- No heavy use of modules that obscure changes, dynamic blocks, or unexpected `for_each`.
- Dependencies and side effects are obvious.
- No cost spikes or ambiguous updates.
- Material risk factors are known (not guessed).

Low confidence → escalate (or prompt first if interactive):
- Long plans, opaque modules, moved blocks, or data sources whose impact is unclear.
- Any uncertainty about blast radius, data sensitivity, or destructiveness.
- Provider-specific behavior the agent does not fully understand.
- Missing facts that only a human knows and that would change the tier.

Prefer escalate over false-negative auto-approve. In interactive mode, a short clarifying question is better than an immediate escalate when the answer is likely quick.
