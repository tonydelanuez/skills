# Changelog

## 2026-12-18
- Initial skill creation from the principles in https://x.com/tdoot_/status/2130487337251430566
- Encoded the 8-step self-service Terraform model as a procedural workflow
- Added risk-tier definitions, review decision logic, and common failure modes

## 2026-12-18 (revision)
- Made risk classification criteria explicit (blast radius, data sensitivity, reversibility, compliance, dependencies)
- Defined destructive actions and agent confidence / uncertainty path
- Added incremental migration and state-move guidance
- Relaxed tooling and auto-apply mandates
- Distinguished interactive prompting vs automated escalate-on-uncertainty: prompt the user for missing material facts when interactive; never guess downward in automated review
