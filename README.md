# Tailscale ACL Skill

A Claude Code skill for creating, auditing, explaining, and hardening Tailscale ACL (Access Control List) policy files.

## What it does

This skill gives Claude deep expertise in Tailscale network access control. It helps you:

- **Create ACLs from scratch** — describe your org structure and get a complete, production-ready policy file
- **Audit existing ACLs** — structured security review with severity levels, access matrix, anti-pattern detection, and a remediated policy
- **Explain ACLs** — plain-English breakdown of who can access what, with gap analysis
- **Add SSH rules** — layered hardening with global root deny, re-auth for prod, cross-environment deny tests
- **Update incrementally** — add teams, services, or rules without breaking existing config
- **Security best practices** — hardened baseline with posture checks, bastion patterns, Funnel control

## Key features the skill catches that vanilla Claude misses

| Feature | Without skill | With skill |
|---------|--------------|------------|
| **Self-grant risk detection** | Misses that a group owning a tag it consumes enables privilege escalation | Flags it as critical with fix |
| **SSH check vs accept** | Often suggests `accept` for prod SSH | Always uses `check` (re-auth) for sensitive targets |
| **Test src format** | Sometimes uses group names (invalid) | Always uses user emails as required by Tailscale |
| **Port 22 ACL alignment** | Omits port 22 ACL rules for SSH | Includes them — ACLs and SSH rules are evaluated independently |
| **sshTests** | Usually omitted | Always included when SSH rules exist |
| **Funnel control** | Not mentioned | Disabled by default via nodeAttrs |
| **Access matrix** | Rarely produced | Always included for audits and explanations |
| **Deny tests** | Sometimes omitted | Every segment boundary tested |

## Benchmark results

Tested across **3 iterations** with **7 eval cases** covering creation, audit, explanation, SSH, incremental updates, zero-config setup, and security hardening.

| Metric | Iteration 1 | Iteration 2 | Iteration 3 |
|--------|-------------|-------------|-------------|
| Assertion pass rate | 97.6% (41/42) | 100% (42/42) | 100% (42/42) |
| Baseline pass rate | 88.1% (37/42) | 88.1% (37/42) | 81.0% (34/42) |
| Blind comparison wins | 6/7 + 1 tie | 7/7 | 7/7 |

Each eval was run with and without the skill, graded against objective assertions, and judged by independent blind comparators that didn't know which output had the skill.

### Eval cases

1. **Team ACL creation** — engineering/sales/ops with environment segmentation
2. **Zero-config startup** — 20-person startup with AWS, dev/prod environments
3. **Security best practices** — hardened baseline config
4. **Audit flawed ACL** — deliberately insecure policy with wildcard rules, root SSH, loose tag ownership
5. **Explain complex ACL** — identify gaps in a moderately complex policy
6. **Add SSH rules** — ops with re-auth, devs non-root only, with sshTests
7. **Incremental update** — add a data team with PostgreSQL/Metabase access

## Install

```bash
claude install-skill tailscale-acl.skill
```

Or copy the `tailscale-acl/` directory into your Claude skills folder.

## Skill contents

```
tailscale-acl/
├── SKILL.md                    # Main skill instructions (270 lines)
└── references/
    └── acl-reference.md        # Full ACL syntax reference (290 lines)
```

## What it covers

- `groups`, `acls`, `grants`, `tagOwners`, `hosts`
- `autoApprovers`, `ssh`, `nodeAttrs`, `tests`, `sshTests`
- `postures`, `ipsets`, autogroups
- Tailscale API operations (GET/POST/validate/preview)
- HuJSON format with comments

## What it does NOT cover

This skill is specifically for ACL policy files. It does not cover:

- Tailscale installation or setup
- `tailscale serve` / `tailscale funnel` CLI usage
- Exit node or subnet router configuration
- Connection debugging or DERP relay issues
- General WireGuard configuration

## License

MIT
