# skills

Agent skills. Currently focused on making Terraform self-service practical.

## Install

```bash
# single skill
npx skills add tonydelanuez/skills --skill terraform-self-service

# or all skills
npx skills add tonydelanuez/skills
```

Or clone and point your agent at the skill directory:

```bash
git clone https://github.com/tonydelanuez/skills.git
# then load terraform-self-service/SKILL.md
```

## Skills

| Skill | What it does |
|-------|--------------|
| [terraform-self-service](terraform-self-service/) | Risk-tier root modules, guardrails, and agent plan review so infra stops being the approval gate. Includes a path for teams that already have Spacelift + org policies and just want to decompose one root. |
