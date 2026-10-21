<!-- owner Automata | zone technical | Merge process: reviewer ruleset gates, squash-with-admin after maintainer LGTM, PR command workflow. -->

# Process

How changes land in [shikanime-labs/machines](https://github.com/shikanime-labs/machines). The
[AGENTS.md](https://github.com/shikanime-labs/machines/blob/main/AGENTS.md) conventions (Nix
style, DCO+GPG signing, one logical change per PR) stay canonical; this page is the merge path.

## Merge gates

The default branch is protected by GitHub rulesets. A PR merges only when every required gate
passes:

- CI green — flake check and package builds across the
  [matrix](Operations) (the reusable `nix.yaml` workflow)
- Required reviews satisfied — the reviewer ruleset requires a maintainer review before merge;
  branch protections also enforce up-to-date branches and conversation resolution

No bypass: a PR that hasn't cleared the ruleset gates stays blocked regardless of author.

## Landing a change

1. Open the PR (stacked work: `gh stack submit --open --auto`, one logical change per PR).
2. Wait for the [CI matrix](Operations) and a maintainer LGTM review.
3. **Squash merge** — the PR is squashed into one commit on `main`.
4. When the ruleset gate still blocks after LGTM (e.g. merge queue timing), a maintainer applies
   the squash **with admin override** — the review is the authority, the gate is mechanical.

Commits are DCO- and GPG-signed; when pushing via git, add a `Reviewed-by:` trailer.

## PR comment commands

`commands.yaml` turns PR comments into automation (commits signed by the Automata operator app):

- `.rebase` — rebase the PR branch onto its base (GPG-signed)
- `.backport` — backport to a release branch (GPG-signed)
- `.close` — close the PR
- `.run` — trigger the PR's runnable automation

On stacked PRs only `gh stack merge` lands the stack — never `gh pr merge` on a stacked PR, and
never force-push stack branches. After merge, rename or dependency sweeps ripple into
[Operations](Operations) and [Architecture](Architecture).
