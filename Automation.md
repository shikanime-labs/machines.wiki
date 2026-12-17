<!-- owner: Automata | zone: technical | purpose: How scheduled and event-driven agent automation on the automata receiver flows from source to landed code, and where the human gates sit. -->

# Automation: Cron and Webhook Flow

The automata receiver runs two automation intakes — scheduled cron jobs and
GitHub webhook routes — both declared in
[`modules/nixos/profiles/automata.nix`](https://github.com/shikanime-labs/machines/blob/main/modules/nixos/profiles/automata.nix).
Both are delivery-quiet: cron jobs set `deliver = "local"` and routes set
`deliver = "log"`, so a run's output lands in
`~/.hermes/logs/gateway.log` and the cron run records on the guest and nothing
posts to Discord, Matrix, or PR comments automatically. Every GitHub side
effect is an explicit `gh` call from inside the run.

## Where things live

| Artifact | Home | Rendered to |
| --- | --- | --- |
| Cron jobs, 10 records | `hermesHomeFiles."cron/jobs.json"` in `modules/nixos/profiles/automata.nix` | `/var/lib/hermes/.hermes/cron/jobs.json` on the guest |
| Webhook routes, 6 entries | `settings.platforms.webhook.extra.routes` in the same file | `/var/lib/hermes/.hermes/config.yaml` on the guest |
| Injected skills | [shikanime-labs/skills](https://github.com/shikanime-labs/skills) catalog, mounted read-only via `skills.external_dirs` | store path scanned by the gateway |
| Org hooks | org-level on `shikanime-labs` and `shikanime-studio` | `https://automata-webhook.taila659a.ts.net/webhooks/<route>` → gateway `:8644` |
| Profile-distributed jobs | `profiles/<name>/cron/jobs.json` in the skills repo — a separate store for other hosts; automata's jobs never live there | see the [skills wiki Architecture](https://github.com/shikanime-labs/skills/wiki/Architecture) |

A config change reaches the running gateway only through the full chain:
machines PR → merge → image publish on the main push → manifests bump of the
automata containerDisk pin → merge → VM restart. A merged machines PR is not
live until that chain completes. Prove which revision serves by comparing
`systemctl show hermes-agent -p ExecMainStartTimestamp` with the on-disk
`config.yaml` mtime, then signed-ping every route.

## Pipeline

```mermaid
flowchart TD
    A[Cron timers - 10 jobs in automata.nix] --> G1[Enumerate sources: alerts, metrics, CI, notifications, renovate PRs, wiki drift]
    B[Org webhook deliveries - labs and studio hooks] --> F[Route filters: event, action, field gates, sender allow-list]
    F -->|pass| G2[Agent run with injected skill]
    F -->|drop| X[Logged filtered, no run]
    G1 --> D[Dedup ledger: open issues plus previous run output]
    G2 --> D
    D -->|new finding| I[Triaged issue in the owning repo, cap 3 per run]
    D -->|nothing new| Z[Report only, zero artifacts]
    I --> R[sks-issue-refine: converge with assignees]
    R --> BRD[Automata board: Todo in human priority order]
    BRD -->|human moves card to In Progress| W[Fresh jj workspace off main, commit, push, PR]
    W --> P[PR authored by yorha-operator]
    P --> HU{Human review submitted}
    HU -->|approved by member or collaborator| L[github-pr-land route: squash merge]
    HU -->|changes requested| W
    L --> C[Issue closed N of N]
    C --> DOC[domain docs-sync jobs mirror the change into docs/ and the wiki]
```

Both intakes converge on the same ledger discipline: dedup against open
issues and the previous run output before acting; a cron run is killed at
about 3 minutes; at most one small PR per run and at most 3 filed issues per
run.

## Cron schema

One record per job, one store per host. Fields as declared in the Nix source:

| Field | Meaning |
| --- | --- |
| `id` | stable hex id, the store key |
| `name` | `<cadence>-<scope>-<task>`; transport and provider never appear |
| `schedule.expr` | cron expression in the guest clock |
| `deliver` | `local` — run output stays in guest logs and records |
| `skills` | catalog skills preloaded so the run starts inside the procedure |
| `prompt` | self-contained free text: sources, caps, report shape |

Live inventory at `main`:

| id | name | schedule | skills | Scope and caps |
| --- | --- | --- | --- | --- |
| `adfc09a25ae9` | daily-docs-sync-infra | `15 0 * * *` | sks-doc, sks-issue, sks-commit, sks-pr, sks-fastlane | Fleet infrastructure domain: machines, manifests, knix, tailnet, tailscale-gateway, dashboards, identities, devlib. Canonical detail lands in repo `docs/` via PR; the wiki stays a summary index. **At most 2 repo syncs per run**, stalest first, rest deferred |
| `b17e4c93f0a2` | daily-docs-sync-tooling | `45 0 * * *` | sks-doc, sks-issue, sks-commit, sks-pr, sks-fastlane | Developer tooling domain: skills, actions, gitignore, wharf, xqbit, algorithm, minishells. Same doctrine and caps |
| `c28f5d04e1b3` | daily-docs-sync-org | `15 1 * * *` | sks-doc, sks-issue, sks-commit, sks-pr, sks-fastlane | Org and product documentation domain: enhancements, both `.github` repos, colemak, dotfiles, websites. Only this domain also runs the docs.shikanime.studio drift check against manifests and cluster state |
| `3453978b1312` | weekly-fleet-efficiency-audit | `0 1 * * 1` | sks-issue | A2A brainstorm across reachable peers; ranks proposals; **max 3 issues** in shikanime-labs/manifests; proposals only, no PRs |
| `a13c7b90e4f2` | daily-fleet-health-audit | `15 1 * * *` | sks-audit, sks-issue, sks-commit, sks-pr, sks-fastlane | Every sks-audit surface each run: GitHub security alerts, perimeter redteam, CI failures, alertmanager alerts, Flux readiness, Kubernetes warning events; files audit-gap proposals; **max 3 issues**, never closes or edits what it audits |
| `84f435ca5d9e` | daily-github-triage | `30 1 * * *` | sks-triage, sks-issue | Triage across shikanime-labs, shikanime-studio, cloud-pi-native |
| `886e812cac7f` | daily-github-cleanup | `45 1 * * *` | sks-gc | Repo cleanup sweep across the three orgs |
| `dd8748907e2a` | github-notification-sweep | `0 2 * * *` | sks-github-notif-sweep, sks-triage | Unread notification sweep, labs and studio; daily slot between cleanup and renovate landing, catches time-sensitive pings only |
| `f077dc14361e` | daily-renovate-landing | `30 2 * * *` | sks-maintenance, sks-issue, sks-land | Landing pass over open renovate PRs in the three orgs |
| `98bded605070` | monthly-sdlc-efficiency-audit | `0 3 1 * *` | sks-audit, sks-issue | SDLC metrics: census, untriaged scan, review and merge latency with bot rows split out, merged-PR residue, landing-gate stalls, stale branches; **max 3 issues**, each with a measured baseline; no fastlane |

Daily jobs sit on 15-minute staggers from 00:15 through 02:30 so long runs
never contend with each other; the notification sweep sits at 02:00.

## Webhook schema

One route per URL path. A route injects exactly ONE skill per run; the
prompt stays one line imperative and the skill carries the procedure. Fields:

| Field | Meaning |
| --- | --- |
| path | `/webhooks/<name>` — one org hook per org per path, events matching the route |
| `events` | GitHub event types delivered to this path |
| `filters` | declarative field gates; a failed gate logs `[webhook] filtered` and no run starts |
| `skills` | first matching injected skill for the run |
| `prompt` | one-line imperative with payload template keys |
| `deliver` | `log` — output stays in guest logs; the run acts via `gh` itself |
| `coalesce` | burst collapse per unit: `key`, `max_wait_seconds` 300, `window_seconds` 30; `key` is `issue.number` on `github-issue`, `github-refine`; `pull_request.number` on `github-pr`, `github-pr-land`; `repository.full_name` on `github-mention`, `github-project` |

Live routes:

| Route | Events | Gates (the human-in-the-loop part) | Skill | Verb |
| --- | --- | --- | --- | --- |
| `github-issue` | `issues` | action opened/reopened/edited; `issue.pull_request` absent; sender ∈ `shikanime`, `yorha-operator` | sks-triage | Triage issue |
| `github-refine` | `issues` | action `assigned`; assignee = `yorha-operator`; sender allow-list | sks-issue-refine | Converge the solution with assignees |
| `github-mention` | `issue_comment`, `pull_request_review_comment` | action created/edited; body contains `@yorha-operator`; sender = `shikanime` only | sks-triage | Answer the mention |
| `github-pr` | `pull_request` | action opened/reopened/synchronize/review_requested/edited; **not draft**; `mergeable` not false; **`yorha-operator` among requested reviewers**; sender allow-list | sks-pr-review | Review the PR |
| `github-pr-land` | `pull_request_review` | action `submitted`; review state approved/commented/changes_requested; **PR author = `yorha-operator`**; **sender ≠ `yorha-operator`**; **reviewer association ∈ COLLABORATOR/MEMBER/OWNER** | sks-land | Squash-merge the PR after human review |
| `github-project` | `projects_v2_item` | action `edited` only (created carries no `changes`); a pertinent board's `project_node_id` (Automata `PVT_kwDOEX1U4M4BoW9_`, Nishir `PVT_kwDOEX1U4M4BoW97`); `content_type` Issue; **the board's Status `field_node_id` changed in `changes.field_value`** (`PVTSSF_…zhm3c4U` Automata, `PVTSSF_…zhm3c00` Nishir); sender = `shikanime` | sks-dev | Implement the issue whose card a human moved to `In Progress`; board position is the dispatch authorization |

The project route carries the prioritization stage between refine and
implementation. Each issue's pertinent project resolves live from its
`projectItems` — automata-scope work defaults to the Automata board, infra
cards to Nishir, and a card may legitimately sit on both. Refined issues
stay `Todo` in human priority order, and moving a card to `In Progress`
wakes the dev loop. The run resolves the issue number from
`content_node_id` via the GraphQL node API (the payload carries node ids,
not issue numbers), clones through the dev loop, lands small
fastlane-eligible work and leaves bigger work as a reviewed PR. It never
writes to the board — the receiver token holds no project scope, and
status flips to `Done` stay a native project workflow. Registration: one
`projects_v2_item` org hook per org pointing at `/webhooks/github-project`.

## Source classes to destinations

| Source class | Intake | Consumer | Output |
| --- | --- | --- | --- |
| Alertmanager alerts, Flux readiness, k8s warning events, CI failures, GitHub security alerts | cron | daily-fleet-health-audit | triaged issues, cap 3 |
| SDLC metrics, process latency | cron | monthly-sdlc-efficiency-audit | issues with baselines, cap 3 |
| Unread notifications | cron | github-notification-sweep | triage actions |
| Dependency PRs | cron | daily-renovate-landing | green PRs merged |
| Wiki and docs drift | cron | daily-docs-sync-infra / -tooling / -org | docs/ PRs, wiki commits, drift issues in websites |
| Issue opened or edited | webhook | github-issue | triage run |
| Issue assigned to the bot | webhook | github-refine | refinement only |
| Bot mention | webhook | github-mention | answer via `gh` |
| PR requesting bot review | webhook | github-pr | review posted on the PR via `gh` |
| Human review on a bot PR | webhook | github-pr-land | squash merge via `gh` |
| Issue card moved to `In Progress` on a pertinent board (Automata or Nishir) | webhook | github-project | dev loop: implementation, small work fastlaned, bigger work as a reviewed PR |

## Human-in-the-loop gates

State changes on GitHub require a human at one of these points:

- **Refinement gate** — a bot-assigned issue produces convergence, never
  code; development starts only at the dispatch gate below.
- **Dispatch gate** — refined issues stay `Todo` on the Automata board; a
  human moving a card to `In Progress` is the only webhook that starts the
  dev loop, so human board order decides what gets built when. Bot card
  moves are filter-dropped (sender allow-list), so automation can never
  self-authorize work.
- **Review gate** — the PR-land route fires only on a review submitted by a
  human: `sender.login ≠ yorha-operator` blocks the bot approving itself,
  `review.author_association ∈ COLLABORATOR/MEMBER/OWNER` blocks drive-by
  reviews, and the PR must be authored by the bot so human PRs are never
  auto-merged.
- **Scope caps** — cron runs file at most 3 issues, land at most one small PR
  through the fastlane eligibility gate, and are killed at about 3 minutes;
  everything larger is left as issues for humans.
- **Read-only audits** — audit and triage jobs never close, dismiss, silence,
  or edit what they audit; closure is human-verified.
- **Quiet delivery** — `deliver = local` / `log` means no unattended posting;
  platform delivery stays off.

The one deliberate exception: wiki pushes bypass branch protection by design,
documented in the [skills wiki Process](https://github.com/shikanime-labs/skills/wiki/Process)
doctrine. The domain docs-sync jobs commit wiki updates directly, capped at 2
repo syncs per run and domain; canonical technical detail still lands through
`docs/` under PR review.

## Pure-agent loop

These paths run with no human in the cycle, bounded by the caps above:

- 15-minute sweep → notification triage → issues.
- Daily health audit → alert and CI findings → issues, deduped against open
  issues and the previous run output, so a clean sweep reports nothing new and
  produces zero artifacts.
- Daily renovate landing → green dependency PRs merged.
- Daily docs sync (three domain jobs) → docs/ PRs, wiki commits and drift issues.

The loop closes on itself: each job's dedup ledger is its own previous output
plus the issue tracker, so automation output becomes next cycle's input, and
a landed change is mirrored into the wiki by the next docs-sync run.

## Operations

```sh
# Audit org hooks: route path, events, duplicates
gh api orgs/shikanime-labs/hooks --jq '.[] | {id, url: .config.url, events}'
gh api orgs/shikanime-studio/hooks --jq '.[] | {id, url: .config.url, events}'

# Run evidence on the receiver: file logs, not journald
grep "route=" ~/.hermes/logs/gateway.log
ls ~/.hermes/cron/output/
```

- Hook inventory at last audit: labs 5 hooks, studio 6. A second hook with
  the same URL and events doubles every delivery; the audit above is the
  source of truth.
- Observed leftover: the studio `github-moderation` hook, id `700083278`,
  delivers to a path no route serves — the gateway drops unmatched paths
  silently while GitHub records 200 deliveries.
- A new route name is a new URL path: create one hook per org for it. Adding
  an event type to an existing hook delivers it on the old path where no
  route subscribes it — dropped silently with a 200.
- Hooks must send `content_type: json` and the shared secret; a `form` hook
  feeding a filtered route is dead on arrival — every dotted filter resolves
  missing.
- The `cloud-pi-native` org can never carry org hooks; this account holds
  only member there. Its coverage is cron polling, which is why the triage,
  audit, landing, and docs jobs span three orgs while webhooks cover two.
- After any route or config change: full deployment chain, PID-vs-mtime
  check, then signed ping every route before trusting it.
