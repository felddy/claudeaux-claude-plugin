---
name: pr-shepherding
description: The PR dances for felddy's repos — review, approve, merge bot PRs; cut release-please releases past signed-commit rulesets; roll reusable-workflows releases out to consumers; handle unfixable-vulnerability gates. Use when asked to shepherd PRs, cut a release, or roll a release to consumers.
---

# PR shepherding #

Mark pre-approves the actions below when he asks for shepherding; anything
in **Mark's calls** stays his. Narrate findings as you go; verify, never
assume.

## Repo families ##

| Family | Branch | Merge style | Ruleset |
|---|---|---|---|
| k8s-config (GitOps) | main | squash | none (merge = production deploy) |
| Container/workflow fleet (reusable-workflows, foundryvtt-docker, weewx-docker, prusa-connect-container) | develop | **merge commit** (branch commits enter history) | required_signatures + review + strict up-to-date + status checks |
| weewx-home-assistant | develop | merge commit | no signature rule |
| claudeaux plugin | main | rebase, no squash (collab-conventions skill) | release-please runs with app token: commits arrive signed |

## Who signs what ##

dependabot, felddy-renovate, and `createCommitOnBranch` commits arrive
GitHub-signed (verified=true). **release-please commits are unsigned**, as
is the render-docs commit its workflows stack on release branches — those
need the rebase-sign dance. Check, don't assume:
`gh api repos/O/R/pulls/N/commits --jq '.[].commit.verification.verified'`.

## Dance: bot dependency PR ##

1. Diff must be exactly the stated change (lockfile-only, digest-only,
   one-line pin). Read release notes on majors; for k8s-config majors,
   read the in-file comments next to the pin and `helm template`
   render-diff both chart versions.
2. Checks green, commit verified, then: `gh pr review N --approve` →
   `gh pr merge N --merge` (squash on k8s-config).
3. `BEHIND` → `gh pr update-branch N`, wait CI, merge. Safe on
   dependabot/renovate branches; **never** on release-please branches.
4. k8s-config only: after merge, `flux reconcile` source → kustomization →
   helmrelease, `kubectl rollout status`, confirm the new digest in pod
   *spec* (imageID lies under containerd dedup), compare firing alerts to
   the pre-merge baseline.

## Dance: release-please release ##

Goes **last**, after every other merge settles (the branch force-rebuilds
on each develop push and re-versions if feat/fix merged meanwhile).

1. Wait until the branch's oldest commit's parent == develop HEAD.
2. Fetch over HTTPS (`-c credential.helper='!gh auth git-credential'` —
   SSH fails in these shells), `git worktree add`, then
   `git rebase --force-rebase origin/develop` — re-signs every commit;
   warn Mark a pinentry/YubiKey touch is coming.
3. `git push --force-with-lease=<branch>:<oldhead>` to the same branch;
   remove the worktree.
4. Wait CI, then `gh pr merge --merge --admin` (self-authored release PRs
   can't be approved; Mark pre-authorizes the override for release-please
   **only**).
5. Verify: GitHub release exists, vX.Y.Z git tag == merge commit, floating
   major tag moved (the release Build run moves it), and for container
   repos watch the release Build to completion.

## Dance: rolling a reusable-workflows release to consumers ##

Consumers ride floating `@vN` workflow refs (no PRs needed) plus
`# lint-base-version:` pins in `.pre-commit-overlay.yaml` (foundry, prusa).
Dispatch `gh workflow run Renovate` in pin repos to get the bump PRs now;
weewx regenerates via its Config Sync workflow instead. Then shepherd each
consumer's queue: bot PRs first, releases last, one repo's release at a
time.

## Dance: Claude-authored change ##

Claudeaux bot flow (global CLAUDE.md): mint token via claudeaux-token,
create branch ref (REST), commit via GraphQL `createCommitOnBranch`
(GitHub-signed, bot-attributed), open the PR ready-for-review. **Never
approve or merge the bot's own PR with Mark's credentials** — his review
is the point. Validate locally before the PR (render merges, run the exact
failing tool, smoke-test forced dependency majors).

## Unfixable-vulnerability gates ##

New CVEs with no fixable upstream release block whole repos. Try the fix
first (bumps/overrides) and smoke-test it locally; coupled dependency
families (e.g. the fb55/cheerio generation) break when one member is
forced. Fallbacks, both self-expiring:

- **Trivy image gate**: OpenVEX doc at `.github/openvex.json` (weewx and
  foundry have precedents), `not_affected` + justification, wired via the
  pipeline's `vex-file` input; the staleness check flags statements to
  remove once findings clear.
- **uv-audit hook**: override the hook in `.pre-commit-overlay.yaml`
  (overlay hooks REPLACE base hooks by id — restate the full definition)
  adding `--ignore-until-fixed <GHSA-id>`; it resumes failing the moment a
  fix ships.

## Mark's calls — never Claude's ##

Approving/merging claudeaux-authored PRs; external contributors' feature
PRs; month-old "parked" release PRs (ask, don't merge); any ruleset
change (`make apply-ruleset` is a standing-rules change requiring explicit
confirmation); Talos/Kubernetes version merges in k8s-config.

## Gotchas ##

- API reads right after a push are stale; sleep ~10s before verifying.
- `gh run watch` chokes on ambiguous workflow names (`release-please.yml`
  vs `_release-please.yml`); filter `gh run list` by workflowName.
- mergeState BLOCKED = missing review; BEHIND = update-branch.
- A failing check at admin-merge time must be explained, not ignored:
  force-pushes cancel/fail racing CodeQL and docs runs — confirm the
  post-merge develop run is green.
- Release PRs may carry a stacked render-docs commit; the rebase re-signs
  both.
- `startup_failure` with empty `referenced_workflows` → check
  githubstatus.com before theorizing.
- Renovate queue limits on k8s-config (10 concurrent / 5 per hour) —
  a full queue silently blocks new PRs.
