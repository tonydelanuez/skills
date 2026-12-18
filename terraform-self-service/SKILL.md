---
name: terraform-self-service
description: "Reduce Terraform approval toil with risk-tiered modules, guardrails, and agent plan reviews. Use for Terraform reviews, monorepo migration, decomposing an existing root module by risk, automation setup, or cutting infra team queues."
type: workflow
lifecycle: active
---

# Terraform Self-Service — Get Out of the Way

Reduce hand-reviewing and applying Terraform. Infra/security teams provide safe defaults, guardrails, and automation so product teams can own more of their changes. This skill encodes a practical, incremental workflow an agent can follow or guide.

**When to use**: Terraform/OpenTofu reviews, monorepo restructuring, decomposing a mixed-risk root module, IaC CI, org policies, agent plan review, auto-apply decisions, or reducing review queues. Especially useful when a team says “make our terraform for X more manageable” or “split this root by risk.”

## Core Principles

1. Prefer Terraform for durable changes. Clickops is acceptable for true breakglass, short-lived debugging, or console-only features that would create rarely-used modules.
2. Use an automation platform with least-privilege identity (OIDC preferred). Per-stack or per-environment IAM. IdP-backed plan/apply for owning teams where possible.
3. Org policies and equivalent controls enforce hard stops (no unrestricted public databases, no open API servers, restricted deletions of foundational resources).
4. Static analysis for patterns controls cannot catch. Treat matches as escalate-or-allowlist, not automatic permanent blocks.
5. Prefer risk-tiered root modules or equivalent isolation (workspaces, separate roots, Terragrunt) with clear owners. A change inherits the highest risk of any resource or dependency it meaningfully affects.
6. Agents review plans and can auto-approve low-risk changes when criteria are met and confidence is high. Escalate on uncertainty, destructive actions, or higher-tier impact.
7. Shared modules encode sane defaults so people and agents write less raw Terraform.
8. Auto-apply is the goal for lower tiers once guardrails and ownership are in place. Intermediate states (plan-and-wait, owning-team apply) are valid during migration or for specific constraints.

## When Unsure: Prompt vs Decide

Distinguish the operating mode:

- **Interactive (user is present and asking for assessment, design, or joint review)**: Prompt the user for missing facts that only they know and that change the risk tier or decision. Examples: “Does this staging database hold production-like or regulated data?”, “Is this DNS record the sole path to a production service?”, “Can the owning team absorb on-call for this root?”, “Are there compliance requirements that mandate human review?”. Do not guess these facts. After the user answers, proceed with the decision.
- **Automated plan review (CI comment, bot on a PR, no interactive user)**: Cannot prompt. Decide from the plan and available context only. When confidence is low or a material fact is unknown, **escalate** (do not auto-approve). Never assume a lower tier or non-destructive outcome to enable auto-approve.

In both modes, prefer escalate over a false-negative auto-approve.

## Risk Classification Criteria

Assign tiers using these factors, not resource type alone. A resource or change is higher tier if any apply:

- **Blast radius**: Affects production customer traffic, authentication, networking foundations, or multiple teams/services.
- **Data sensitivity**: Holds or grants access to production PII, credentials, payment data, or regulated data (even if labeled "staging").
- **Reversibility / destructiveness**: Difficult or slow to reverse; can lock out operators; forces replacement of stateful resources; long DNS/certificate TTLs.
- **Compliance / audit**: Subject to mandatory human review or change windows regardless of technical risk.
- **Dependency surface**: Is the sole path, critical data source, or controls access for higher-tier resources.

**Tiers** (starting point; adapt to org):
- **T0**: Org/account IAM, network foundations, production clusters/control planes, critical databases or KMS, identity. Human or privileged review. Auto-apply off or tightly gated.
- **T1**: Production app infrastructure that can impact customers, staging that holds sensitive data or is used for production-like traffic. Agent review with escalation on destructive or IAM changes.
- **T2+**: DNS for non-critical services, low-sensitivity staging, pure config, non-shared resources with limited blast radius. Candidate for auto-approve + auto-apply once criteria met.

Overlapping or dependent high-risk resources force the higher tier. See `references/guardrails.md` for examples and destructive-action definitions.

## Workflow: Decompose an Existing Root Module

Use this path when the team already has an automation platform (Spacelift, Atlantis, Terraform Cloud, etc.) and org policies / static analysis in place, and the goal is to make one specific root module more manageable by risk.

1. Confirm existing foundation (do not re-propose setup):
   - Automation platform and how stacks are defined.
   - Org policies and static analysis already enforced.
   - Current owners and CODEOWNERS / review routing for this root.
   - State backend and locking.

2. Inventory the target root only:
   - List resources, modules, and data sources it manages.
   - Note cross-references to other roots.
   - Identify which resources are high-blast-radius, sensitive, hard to reverse, or compliance-relevant (use criteria in Risk Classification).

3. Propose isolation boundaries:
   - Group resources into proposed new roots (or workspaces) by risk tier and owner.
   - Prefer one clear owner per new root. Overlapping high-risk resources force the higher tier.
   - Call out resources that should stay together because of tight coupling.
   - In interactive mode, prompt for ownership willingness and any sensitivity facts that are unclear.

4. Plan the state move:
   - Sequence: isolate highest-risk resources first (or mark them for forced escalation inside the current root if a full split is too costly right now).
   - Use `terraform state mv` (or platform equivalent) with locking.
   - Update cross-module references and data sources in the same change set when possible.
   - Keep the dual-root window short; test in non-prod or with a dry-run first.
   - Document the resource-to-root mapping.

5. Adjust review and apply policy per new root:
   - Higher-tier roots: agent review + escalate on destructive / IAM / unclear changes; auto-apply off or gated.
   - Lower-tier roots: candidate for agent auto-approve + auto-apply once the split is stable.
   - Preserve existing Spacelift (or equivalent) stack settings; only change what the new tier requires.

6. Output a concrete plan:
   - Proposed new roots, their tiers, owners, and resource lists.
   - Ordered migration steps (PRs or Spacelift stack changes).
   - Risks and rollback notes.
   - What can be left in the original root for now.

Do not restart from “set up Spacelift” or “write org policies” when those already exist. See `references/migration.md` for state-move details.

## Workflow: Assess & Recommend (general / greenfield)

1. Inventory current state: root modules/stacks/workspaces, resources managed, clickops leftovers, mixed-risk modules, current review/apply process, existing constraints (platform, identity model, compliance).

2. Assign or propose risk tiers using the criteria above. Prefer one clear owner per isolation boundary. Note where ownership is unclear or teams cannot absorb on-call. In interactive mode, prompt for missing ownership or sensitivity facts.

3. Guardrails first (or in parallel):
   - Draft org policies / SCPs / Azure Policy for hard stops.
   - Draft static analysis rules (Checkov, tfsec, Semgrep, KICS) for common bad patterns.
   - Define allowlist process for exceptions (time-bounded, audited).
   - See `references/guardrails.md`.

4. Automation platform (flexible):
   - Prefer platforms that support plan/apply separation, OIDC/workload identity, and per-stack least privilege (Spacelift, Atlantis, Terraform Cloud, env0, GitHub Actions + OIDC, etc.).
   - If self-hosted runners are constrained, use managed runners with scoped identities.
   - Wire IdP groups for team plan/apply where group hygiene supports it. Document bootstrap identity risk.

5. Review routing and agent decision:
   - CODEOWNERS or equivalent routes to owning team first.
   - Agent reviews plan output. **Auto-approve only when all are true**:
     - Change stays within the module/workspace's assigned tier or lower (including meaningful dependencies).
     - No static-analysis or policy failures (or only pre-approved allowlisted exceptions).
     - No destructive actions on T0/T1 resources (see definitions in references).
     - Agent confidence is high (plan is clear, no ambiguous modules/dynamic blocks, no unexpected side effects).
   - **Escalate** (with risk summary) on any uncertainty, destructive action, higher-tier impact, compliance flag, or cost concern. In interactive mode, prompt first if a short clarification would resolve the uncertainty.
   - Block only on clear policy violations or irreversible high-risk actions without approval.

6. Modules: Extract repeated error-prone patterns into versioned modules with defaults. Composition is usually better than monolithic modules; larger modules are acceptable when well-tested and owned.

7. Apply policy:
   - Goal is auto-apply for T2+ (and selected T1) after successful plan + agent approval + guardrails.
   - Document modules that still require human or owning-team apply (compliance, high blast radius, migration period).
   - Intermediate "plan and wait" is acceptable and should be explicit.

## Incremental Migration & State Moves

Do not require big-bang splits. Sequence:
1. Add guardrails and static analysis on existing roots (fail open or warn initially if needed).
2. Introduce agent review on plans (escalate-only at first).
3. Identify and isolate highest-risk resources into their own root/workspace (or mark them T0 within the current root and force escalation).
4. For splits: use `terraform state mv` or equivalent with locking; plan for cross-references and data sources; keep dual roots only briefly; test imports in non-prod first.
5. Enable auto-apply on lowest-risk isolated roots first.
6. Handle partial applies: document rollback or continue procedures; prefer small changes.

See `references/migration.md` for more detail.

## Output Formats

- **Risk assessment**: Proposed tier, criteria that drove it, owner, blast-radius notes. Note any facts that were prompted or assumed.
- **Required guardrails**: Policies + static analysis + allowlist process.
- **Review decision**: Auto-approve / Escalate / Block, with concrete reasons and confidence. If interactive and unsure, list the clarifying questions first.
- **Migration steps**: Next incremental PRs or actions (not only big-bang).

## References

- `references/guardrails.md` — criteria details, destructive definitions, policy/static analysis examples, confidence rules.
- `references/migration.md` — incremental adoption and state-move guidance.
- Prefer automation and clear ownership; relax mandates when org constraints make them impractical.

## Common Failure Modes

| Symptom | Cause | Fix |
|---------|-------|-----|
| Still reviewing every plan | Tiers not enforced, agent too aggressive, or uncertainty not escalated | Start with escalate-only agent; tighten criteria; isolate high-risk resources |
| Drift | Auto-apply disabled without alternative ownership | Enable auto-apply on isolated low-tier roots; owning team applies the rest |
| Mixed-risk modules | High- and low-risk co-located | Incremental isolation; force higher tier + escalation until split |
| Overly broad runner IAM | Shared admin credentials | Per-stack/environment OIDC or scoped roles; document bootstrap risk |
| False-negative auto-approve | Agent confidence too high on ambiguous plans or guessed facts | Require high confidence; escalate on modules/dynamic blocks or unclear deps; prompt in interactive mode |
| Ownership gaps | Teams cannot or will not own lifecycle | Keep central apply for those roots; do not force ownership |
