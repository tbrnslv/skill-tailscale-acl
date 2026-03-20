# Tailscale ACL Policy File Reference

This is the complete reference for all fields in a Tailscale policy file. The policy file uses
HuJSON format (JSON with comments and trailing commas).

## Table of Contents

- [groups](#groups)
- [acls](#acls)
- [grants](#grants)
- [tagOwners](#tagowners)
- [hosts](#hosts)
- [autoApprovers](#autoapprovers)
- [ssh](#ssh)
- [nodeAttrs](#nodeattrs)
- [tests](#tests)
- [sshTests](#sshtests)
- [postures](#postures)
- [ipsets](#ipsets)
- [Autogroups](#autogroups)

---

## groups

Define named groups of users. Group names must start with `group:`.

```json
"groups": {
  "group:dev": ["alice@example.com", "bob@example.com"],
  "group:ops": ["carol@example.com"],
  "group:all-eng": ["group:dev", "group:ops"]
}
```

- Groups can contain individual emails or other groups (nesting)
- Used in `acls`, `grants`, `tagOwners`, and `autoApprovers`

## acls

Access control rules. Each rule has `action`, `src`, and `dst`. Default is deny-all.

```json
"acls": [
  {
    "action": "accept",
    "src": ["group:dev"],
    "dst": ["tag:dev:*"]
  },
  {
    "action": "accept",
    "src": ["autogroup:member"],
    "dst": ["tag:monitoring:80,443"]
  }
]
```

**Source (`src`) values:**
- `"*"` — all users and devices
- `"user@example.com"` — specific user
- `"group:name"` — a defined group
- `"tag:name"` — devices with this tag
- `"autogroup:member"` — all tailnet members
- `"autogroup:admin"` — tailnet admins
- `"autogroup:tagged"` — all tagged devices
- CIDR ranges like `"192.168.1.0/24"`

**Destination (`dst`) values:**
- `"*:*"` — all devices, all ports
- `"tag:name:*"` — tagged devices, all ports
- `"tag:name:22,80,443"` — tagged devices, specific ports
- `"host-name:port"` — a named host from the `hosts` section
- CIDR with ports like `"10.0.0.0/8:*"`

## grants

The newer, more expressive access control syntax. Supports posture checks and app connectors.

```json
"grants": [
  {
    "src": ["group:devs"],
    "dst": ["ipset:prod-infra"],
    "ip": ["*"],
    "via": ["tag:prod-connector"],
    "srcPosture": ["posture:strict-mac"]
  }
]
```

**Fields:**
- `src` — who is requesting access (same values as acls src)
- `dst` — destination (can use `ipset:` references)
- `ip` — IP protocols/ports to allow
- `via` — app connector tag to route traffic through
- `srcPosture` — device posture requirements (references a posture definition)
- `app` — application-level grants (for Tailscale app connectors)

## tagOwners

Define who can assign each tag to devices. Every tag used in the policy must have an owner.

```json
"tagOwners": {
  "tag:prod": ["autogroup:admin"],
  "tag:dev": ["group:dev", "autogroup:admin"],
  "tag:monitoring": ["group:ops"]
}
```

- Tag owners can be users, groups, or autogroups
- Owning a tag means you can assign it to devices you control
- Keep ownership tight — tag owners control what identity tagged devices have
- **Self-grant risk**: if a group both owns a tag and has ACL access to that tag, members
  can tag arbitrary devices to grant themselves access. Separate ownership from access:
  have `autogroup:admin` or a dedicated ops group own tags, not the groups that consume them

## hosts

Map IPs or CIDRs to human-readable names for use in ACL rules.

```json
"hosts": {
  "db-primary": "198.51.100.10",
  "office-network": "10.0.0.0/24"
}
```

- Names cannot contain `@`
- Referenced in `dst` fields of ACLs

## autoApprovers

Automatically approve subnet routes and exit nodes without admin intervention.

```json
"autoApprovers": {
  "routes": {
    "192.168.0.0/16": ["tag:router", "autogroup:admin"],
    "10.0.0.0/8": ["tag:vpc-connector"]
  },
  "exitNode": ["tag:exit-node"]
}
```

- `routes` — CIDR ranges mapped to tags/groups that can advertise them
- `exitNode` — tags/groups whose devices are auto-approved as exit nodes
- Be careful: auto-approved routes expand the network attack surface

## ssh

Tailscale SSH access rules. Controls who can SSH into what, as which user.

```json
"ssh": [
  {
    "action": "accept",
    "src": ["autogroup:member"],
    "dst": ["autogroup:self"],
    "users": ["autogroup:nonroot"]
  },
  {
    "action": "check",
    "src": ["group:ops"],
    "dst": ["tag:prod"],
    "users": ["root", "autogroup:nonroot"]
  }
]
```

**Actions:**
- `"accept"` — allow SSH access
- `"check"` — allow but require re-authentication (recommended for sensitive targets)
- `"deny"` — explicitly deny (processed before accept/check)

**Users field:**
- `"root"` — allow login as root
- `"autogroup:nonroot"` — any non-root user
- `["alice", "bob"]` — specific Unix usernames

## nodeAttrs

Assign attributes to nodes matching certain criteria. Used for feature flags like Funnel.

```json
"nodeAttrs": [
  {
    "target": ["autogroup:member"],
    "attr": ["funnel"]
  },
  {
    "target": ["tag:dns-server"],
    "attr": ["mullvad"]
  }
]
```

## tests

ACL tests verify that rules work as expected. Run automatically when the policy is saved.

```json
"tests": [
  {
    "src": "alice@example.com",
    "accept": ["tag:dev:80"],
    "deny": ["tag:prod:80"]
  },
  {
    "src": "tag:segment-a",
    "deny": ["tag:segment-b:443"]
  }
]
```

- `src` — the identity to test from. **Must be a user email or tag, never a group name.**
  Use `"src": "alice@example.com"` not `"src": "group:dev"` — groups are not valid test sources
- `accept` — list of `destination:port` that should be reachable
- `deny` — list of `destination:port` that should be blocked
- Always include deny tests to verify segmentation
- Test at least one member from each group, and test cross-segment isolation

## sshTests

Test SSH rules specifically.

```json
"sshTests": [
  {
    "src": "dave@example.com",
    "dst": ["example-host-1"],
    "accept": ["dave"],
    "check": ["admin"],
    "deny": ["root"],
    "srcPostureAttrs": {
      "node:os": "windows"
    }
  }
]
```

- `accept` — users that should be allowed
- `check` — users that should require re-auth
- `deny` — users that should be blocked
- `srcPostureAttrs` — simulate device posture for the test

## postures

Define device posture requirements for use in grants.

```json
"postures": {
  "posture:strict-mac": [
    "node:os == 'macos'",
    "node:tsVersion >= '1.56'"
  ],
  "posture:any-managed": [
    "node:os in ['macos', 'windows']"
  ]
}
```

- Referenced via `srcPosture` in grants
- Can check OS, Tailscale version, and other device attributes

## ipsets

Named sets of IP ranges for use in grants.

```json
"ipsets": {
  "ipset:prod-infra": ["198.51.100.0/24", "203.0.113.0/24"],
  "ipset:dev-infra": ["192.0.2.0/24"]
}
```

## Autogroups

Built-in groups that Tailscale provides automatically:

| Autogroup | Description |
|---|---|
| `autogroup:member` | All human users in the tailnet |
| `autogroup:admin` | Tailnet administrators |
| `autogroup:owner` | Tailnet owners |
| `autogroup:tagged` | All tagged devices |
| `autogroup:self` | The device owned by the same user (for SSH) |
| `autogroup:nonroot` | Any non-root Unix user (for SSH rules) |
| `autogroup:internet` | All internet destinations (for exit nodes) |
| `autogroup:danger-all` | All devices including shared — use with extreme caution |
