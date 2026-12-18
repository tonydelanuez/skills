---
description: "Incremental migration sequence and state-move guidance."
connections: [guardrails]
---

# Incremental Migration & State Moves

## Decompose an Existing Root (platform already present)

When Spacelift (or equivalent) and org policies already exist, skip setup and follow this narrower sequence:

1. Inventory only the target root’s resources, modules, and cross-references.
2. Classify resources by the risk criteria (blast radius, sensitivity, reversibility, compliance, dependencies).
3. Propose new roots or workspaces grouped by tier and owner. Prompt for ownership and unclear sensitivity facts if interactive.
4. Move state with locking (`terraform state mv` or platform tool). Update references in the same change. Keep dual-root period short. Test first.
5. Set per-root review/apply policy: escalate on higher tiers, auto-approve + auto-apply on stable lower tiers.
6. Leave tightly coupled or not-yet-owned resources in the original root and force escalation on them until a later split.

## General incremental sequence (when foundation is incomplete)

1. **Guardrails on existing roots** — Add org policies and static analysis. Start in warn or fail-open mode if enforcement would block too much legitimate work. Tighten later.

2. **Agent review (escalate-only)** — Wire agent plan review that only escalates; do not auto-approve yet. Use it to learn what the agent gets wrong.

3. **Isolate highest risk first** — Move or mark T0 resources so changes to them always escalate. This can be a separate root, workspace, or simply a forced-escalation rule inside the current root.

4. **State moves** (when splitting):
   - Use locking (`terraform state` operations or platform equivalent).
   - Prefer `terraform state mv` or import in a controlled window.
   - Update cross-module references and data sources in the same change set when possible.
   - Test the move in non-production or with a dry-run first.
   - Keep the dual-root period short; remove the old resource from the source root promptly.
   - Document the mapping so later audits can reconstruct history.

5. **Enable auto-apply on lowest risk** — Once a root or workspace is isolated, low-tier, owned, and has clean guardrails, turn on auto-apply. Expand upward only after the process is stable.

6. **Partial apply recovery**:
   - Prefer small, reversible changes.
   - Document whether to continue, rollback, or manually reconcile on failure.
   - State corruption or partial applies require human intervention; do not auto-retry blindly.

## Constraints and alternatives

- Cannot run self-hosted runners → use managed runners with OIDC/scoped roles.
- Locked into Terraform Cloud / GitHub Actions → use those with the same risk and review rules.
- Teams will not own on-call → keep central apply for those roots; still use agent review and guardrails.
- Compliance requires human review → encode as T0/T1 escalation regardless of technical tier.
- Existing workspaces or separate repos → treat them as the isolation boundary instead of forcing root-module splits.

Ownership gaps and bootstrap identity (the identity that can create OIDC bindings and roles) remain high-value risks; document and minimize them.

In interactive migration planning, prompt the user for ownership willingness, compliance constraints, and platform limitations before recommending a path.
