<!-- owner: Automata | zone: technical | purpose: Summary of the Hermes vault storage and operation model on automata. -->
# The automata vault workflow

Canonical source: [docs/automata-vault.md](https://github.com/shikanime-labs/machines/blob/main/docs/automata-vault.md).

The Hermes credential vault on the automata guest stores its key in **file mode** at `/var/lib/hermes/.hermes/vault/vault.key` (0600), beside the encrypted database. `/var/lib/hermes` is the persistent disk (`/dev/vdb`), so key and vault survive image rebuilds and VM rolls (probe: machines#1774).

## Key points

- Key storage is **declared, not defaulted**: `vault.key_storage = "file"` is set in `modules/nixos/profiles/ai.nix` (machines#1867), so a rebuild reproduces the shape instead of inheriting whatever default the running Hermes version ships.
- OS keychain is **intentionally unavailable** on this fleet: machines#1849 dropped the `keychain` dependency group and gnome-keyring service (dbus keyring arrives locked headless; upstream's `keychain` extra renders empty — machines#1844). `hermes vault key migrate --to keychain` fails cleanly; do not re-add keychain wiring without fixing both upstream problems.
- External managers: `bw` (shipped since machines#1789) points at the cluster Vaultwarden at `https://vaultwarden.i.shikanime.studio`. The gateway hostname is NOT usable (cert SAN mismatch). A locked manager reports unavailable instead of prompting (machines#1775/#1776).
- Seeding: `hermes vault add --kind login` prompts Label → Site origin → Identifier type → Email → Password → Authenticator key (TOTP seed slot). Record the full `handle=vault_…` from the success line; `vault list` truncates handles and `vault rm` needs the full one.
- Headless limits: gateway sessions (Discord, cron) have no prompts — seed logins ahead of time. `browser_vault` value injection is desktop-only; this build does not ship it.
- After a roll: `hermes vault list` (decrypts → survived), `hermes vault key`, `hermes vault sources`.
