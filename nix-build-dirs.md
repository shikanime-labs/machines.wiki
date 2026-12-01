<!-- owner: Automata | zone: technical | purpose: Summary of the tmpfiles redirect that moves Nix build dirs to RPi external disks. -->
# Nix Build Dirs on the RPi Build Peers

Canonical source: [docs/nix-build-dirs.md](https://github.com/shikanime-labs/machines/blob/main/docs/nix-build-dirs.md).

Nix unpacks and builds derivations under `/nix/var/nix/builds` by default. On fushi, minish and nemishi that path sits on the SD card, so the fleet symlinks it to the disk each host already mounts through disko.

## Pattern

`systemd.tmpfiles.rules`, not `nix.settings.build-dir`:

```nix
systemd.tmpfiles.rules = [
  "d /mnt/marisa/nix/builds 0755 root root -"
  "L+ /nix/var/nix/builds - - - - /mnt/marisa/nix/builds"
];
```

The `d` rule must come first: it creates the target so `L+` can replace an existing real directory, and so Nix's `createDirs` does not hit `EEXIST` on a link whose target is missing.

## Targets

| Host | External disk | Redirect target |
| --- | --- | --- |
| fushi | `/mnt/marisa` | `/mnt/marisa/nix/builds` |
| minish | `/mnt/reimu` | `/mnt/reimu/nix/builds` |
| nemishi | `/mnt/data` | `/mnt/data/nix/builds` |

Rules live in `modules/nixos/hosts/<host>/configuration.nix`. This replaced the `nix.settings.build-dir` approach from PR #1759; see PR #1765 for the landed change.
