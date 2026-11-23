<!-- owner: Automata | zone: technical | purpose: Summary of why the hermes user needs subid ranges for rootless Docker on automata. -->
# Rootless Docker on the Automata Guest

Canonical source: [docs/automata-rootless-docker.md](https://github.com/shikanime-labs/machines/blob/main/docs/automata-rootless-docker.md).

The automata containerdisk runs Docker rootless as the `hermes` user. Rootless Docker needs a subordinate UID/GID range in `/etc/subuid` and `/etc/subgid`.

## Failure mode

NixOS renders those files exclusively from `users.users.<name>.subUidRanges` / `subGidRanges`. The upstream hermes-agent module creates `hermes` without ranges, so the files were empty and the user unit failed with `No subuid ranges found for user 997 (hermes)`, then hit its start limit.

## Fix

`modules/nixos/users/hermes.nix` declares a 65536-wide range at 196608 for both UIDs and GIDs, imported by `mkAutomataContainerdisk` in `modules/flake/nixos.nix` and by the nixtar host:

```nix
users.users.hermes = {
  subUidRanges = [ { startUid = 196608; count = 65536; } ];
  subGidRanges = [ { startGid = 196608; count = 65536; } ];
};
```

Verify on a booted guest with `getent subuid hermes` and `systemctl --user -M hermes@ status docker`. Landed in PR #1766.
