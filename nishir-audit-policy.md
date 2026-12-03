<!-- owner: Automata | zone: technical | purpose: nishir control-plane apiserver audit policy: why it exists, what it records, where logs land. -->
# Nishir apiserver Audit Policy

## Problem

RKE2 on nishir runs with `cisHardening`, which makes the nixpkgs rke2 module pass
`--profile=cis`. In CIS mode RKE2 defaults `--audit-policy-file` to
`/etc/rancher/rke2/audit-policy.yaml` and seeds that file **only if absent** with a
single `- level: None` rule. Since the 2026-07-06 seed,
`/var/lib/rancher/rke2/server/logs/audit.log` was 0 bytes on all three
control-plane nodes (manash, ashira, nalsha): zero audit visibility on the
control plane.

## Remedy

The nishir profile declares `services.knix.auditPolicy` (option from
[shikanime-labs/knix](https://github.com/shikanime-labs/knix) `modules/rke2.nix`),
which renders `/etc/rancher/rke2/audit-policy.yaml` from config and restarts
`rke2-server` when the policy changes. The seed is `writeIfNotExists`, so the
declared file survives — RKE2 never overwrites it.

Policy (`modules/nixos/profiles/nishir.nix`):

| Rule | Level |
| ---- | ----- |
| `get` / `list` / `watch` (all resources) | `None` — no log flood from read churn |
| `create` / `update` / `patch` / `delete` / `deletecollection` | `Metadata` |
| reads on `secrets`, `serviceaccounts/token`, and RBAC resources | `Metadata` |
| catch-all | `None` |

Server nodes render the file and arm the audit backend; agent nodes render
nothing.

## Deploy path

comin deploys the profile change on each control-plane node
(`nixos-rebuild switch` equivalent); the restart handler rolls `rke2-server`,
which re-reads the policy file. Verify with non-empty
`/var/lib/rancher/rke2/server/logs/audit.log` on manash, ashira and nalsha.

## References

- `shikanime-labs/machines#1850` — the audit blind spot
- `shikanime-labs/machines#1854` — the declared policy
- `shikanime-labs/knix#112` — the `auditPolicy` option
- rancher/rke2 `pkg/executor/staticpod/staticpod.go` — CIS-mode audit default and
  `WriteDefaultPolicyFile` seeding
