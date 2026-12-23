---
name: terraform-acceptance-tests-support-external-contributors
description: Approval-gated acceptance tests for a Terraform provider repo, so PRs from forks and external contributors can run TF_ACC tests with secrets once a maintainer approves the run. Covers the pull_request_target workflow, the GitHub environments and secrets, the Actions policy, and proving the gate works. Use whenever the user wants acceptance tests on fork or outside-contributor PRs, says those tests fail because secrets are missing, asks to copy the acceptance-tests.yml setup from terraform-provider-sentry or terraform-provider-anthropic, asks whether a pull_request_target test workflow is safe, or hits a startup_failure or "GitHub restricts pull_request_target" error on one.
---

# Approval-gated acceptance tests for external contributors

GitHub gives no secrets to `pull_request` runs from forks. `pull_request_target` runs do get them, so running PR code there hands the secrets to any stranger. The **gate** is a maintainer approving each run after reading the diff:

- `approve` job: uses the `test-external` environment, which has required reviewers and no secrets.
- `test` job: needs `approve`, and uses the `test` environment, which holds the secrets and only accepts runs from the default branch.

Pushes to the default branch and manual runs skip the gate.

## 1. Look at the repo

```bash
R=$(gh repo view --json nameWithOwner -q .nameWithOwner)
gh repo view --json visibility,defaultBranchRef
cat .github/workflows/*.yml
grep -rnE 'Getenv|LookupEnv|PreCheck' --include='*.go' .
gh secret list
gh api "repos/$R/environments"
gh api "repos/$R/actions/policies"
gh api "repos/$R/actions/permissions/fork-pr-contributor-approval"
gh run list --limit 20
```

Done when you can name:

- the job that runs the acceptance tests, its command, timeouts and Terraform versions
- every secret it uses, and whether any of them expires. If one does, read [`references/expiring-tokens.md`](references/expiring-tokens.md).
- every other workflow that uses those secrets or the same test account
- every other workflow triggered by `pull_request_target`. On a public repo without an Actions policy these are already failing with `startup_failure`, and step 4d covers them too.

On a private repo, check that its plan supports required reviewers on environments. Without them there is no gate, so stop and tell the user.

## 2. Write the workflows

Copy `assets/acceptance-tests.yml` to `.github/workflows/acceptance-tests.yml` and adapt:

- `PROVIDER-acceptance` and `PROVIDER_API_KEY`: the provider's name and its real environment variables.
- the test command, timeouts, Terraform matrix and `paths-ignore`: keep what the repo already uses.
- `main`: the default branch, if it has another name.
- action pins: current releases, with commits from `gh api repos/<owner>/<action>/commits/<tag> -q .sha`. Keep the `# vX.Y.Z` comment, which Renovate and Dependabot update.
- `concurrency` on `test`: share the group name with any other workflow that uses the same account. Drop it if runs can safely overlap.

Everything else in the asset closes a specific hole:

| Part | Why |
|---|---|
| `ref: github.event.pull_request.head.sha` | Tests the exact commit that was approved. With a branch name, the author could push new code after approval. |
| `approve` as its own job | One approval covers the whole matrix, and a waiting PR doesn't hold the queue for the test account. |
| `test` runs for a PR only if `approve` succeeded | A skipped or failed gate never counts as approval. |
| `allow-unsafe-pr-checkout` | `actions/checkout` v7 needs it for fork code on this event. The gate is what makes it acceptable. |
| `permissions: {}`, then `contents: read` on `test`, and `persist-credentials: false` | PR code gets the weakest possible token, and it isn't left in the git config. |
| cache off on PR runs | Release builds restore the default-branch cache, so PR code stays away from it. |
| secrets only on the test step, actions pinned to commits | Other steps never receive the secrets, and a moved tag can't take them. |
| values reach `run:` through `env` | PR titles and branch names are attacker-controlled, and `${{ }}` inside a script would execute them. |
| `queue: max` | Matrix jobs and runs wait in line. By default a newly queued job cancels the one already pending. |

Then take the secrets out of the existing test workflow: delete its acceptance job, and any concurrency group that existed only for it. Keep build, lint and generate on `pull_request`, and add `go test ./...` without `TF_ACC`, where acceptance tests skip themselves. Contributors then get unit test feedback without waiting for approval.

Leave out a nightly `schedule` unless the user asks, and mention it, because acceptance tests create real resources.

## 3. Check the files

- `go test ./...` passes with `TF_ACC` and the provider's credentials unset.
- `go run github.com/rhysd/actionlint/cmd/actionlint@latest` on both workflows reports nothing except possibly `unexpected key "queue"`. actionlint 1.7.12 doesn't know that key, but GitHub documents it.
- No workflow reads the secrets at repository level any more. Any other workflow that needs them uses the `test` environment.

## 4. Configure GitHub, in this order

The order is the safety property. GitHub creates a missing environment on first use **with no reviewers**, so a workflow that is merged and allowed before its environments exist lets every PR through.

These settings are the user's call. Give them the commands, or run them once they say yes. Secret values are always typed by the user, so they never enter the conversation.

**a. Environments.** Reviewer IDs come from `gh api users/<login> -q .id`. `prevent_self_review` is `false` for a solo maintainer, who otherwise can't approve their own PRs.

```bash
gh api -X PUT "repos/$R/environments/test-external" --input - <<'JSON'
{"prevent_self_review":false,
 "reviewers":[{"type":"User","id":REVIEWER_ID}],
 "deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}
JSON
gh api -X PUT "repos/$R/environments/test" --input - <<'JSON'
{"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}
JSON
for e in test-external test; do
  gh api -X POST "repos/$R/environments/$e/deployment-branch-policies" -f name=main -f type=branch
done
```

Then the user turns off **Allow administrators to bypass** on `test-external` in Settings → Environments. It is on by default.

**b. Secrets**, for each one the tests use. GitHub can't show or move existing values, so the user needs the originals or new ones.

```bash
gh secret set NAME --env test
```

**c. Verify a and b.** Secrets easily land in the wrong environment.

```bash
for e in test-external test; do
  gh api "repos/$R/environments/$e" -q '{name, can_admins_bypass, reviewers: [.protection_rules[].reviewers[]?.reviewer | .login // .slug]}'
  gh api "repos/$R/environments/$e/deployment-branch-policies" -q '[.branch_policies[].name]'
  gh secret list --env "$e"
done
```

Done when `test-external` shows the reviewers, bypass `false` and no secrets, `test` lists every secret, and both allow only the default branch.

**d. Actions policy**, on public repos. GitHub blocks `pull_request_target` there by default, and the run ends in `startup_failure` with "GitHub restricts `pull_request_target` on public repositories by default". A policy limited to named files allows it for those files.

```bash
gh api -X POST "repos/$R/actions/policies" --input - <<'JSON'
{"name":"Allow pull_request_target for acceptance tests",
 "enforcement":"active",
 "conditions":{"workflow_path":{"include":[".github/workflows/acceptance-tests.yml"],"exclude":[]}},
 "rules":[{"type":"restrict_action_events","parameters":{"allowed_events":["pull_request_target","push","workflow_dispatch"]}}]}
JSON
```

- `allowed_events` is an allowlist. List every trigger of every included file, such as `schedule`, or those runs get blocked.
- If a policy already covers this event, extend it with `PUT repos/$R/actions/policies/<id>` and the full body, so there is one policy to reason about.
- Include another `pull_request_target` workflow only after reading it and the source of its actions. It qualifies if it never checks out or runs PR code, or if it has its own gate.

**e. Fork approval**, recommended: Settings → Actions → General → require approval for all external contributors.

## 5. Merge, then prove the gate

Commit, push or open a PR only if the user asks. The PR that adds the workflow can't exercise the gate, because `pull_request_target` always uses the default branch's copy. Say so in the PR.

After the merge:

1. The run on the default branch passes, with `Approve PR` skipped.
2. The user deletes the repository-level copies with `gh secret delete NAME`. Name each one, leave out unrelated secrets such as the release GPG key, and point out that adding `--env test` would delete the new ones. Until this is done, a workflow on any branch in the repo can read them.
3. The next push to any PR, a Renovate one included, leaves its run waiting with no test job started:

   ```bash
   gh run list --workflow acceptance-tests.yml --event pull_request_target
   gh api "repos/$R/actions/runs/<id>/pending_deployments" -q '.[].environment.name'
   ```

   A run that ended in `startup_failure` can't be re-run, so it takes a new event.
4. After the user approves, the tests pass. `gh api "repos/$R/actions/runs/<id>/approvals"` shows who approved.

Done when all four have been seen. Report any that haven't as untested.

## What approving means

Tell the user: approved code can read every secret in `test`, and has whatever access those credentials have. Read the whole diff first, including tests, `go.mod`, `go.sum` and `.github/`, and use credentials from a throwaway test account. Approval covers one commit, so a new push needs a new one.
