# Skills

Agent skills I use and share. They follow the [Agent Skills](https://agentskills.io) format, so they work with Claude Code, Codex, Cursor and other agents that read `SKILL.md` files.

## Install

Install with [skills.sh](https://skills.sh):

```sh
npx skills add jianyuan/skills
```

To install one skill:

```sh
npx skills add jianyuan/skills --skill improve-makefile
```

## Skills

| Skill | What it does |
| --- | --- |
| [improve-makefile](skills/improve-makefile/SKILL.md) | Makes a Makefile self-documenting: a single-awk `help` target, `## description` comments on each target and `##@` section headings. Background: [A better self-documenting Makefile](https://www.jian.fyi/blog/a-better-self-documenting-makefile). |
| [land-changes](skills/land-changes/SKILL.md) | Commits finished work and lands it on main. A branch is squashed into one commit, then deleted locally and on the remote. Stops if the remote has changes you don't have. Add `push` to always push main. Uses the [humanizer](https://github.com/blader/humanizer) skill for commit messages. |
| [resolve-merge-conflicts](skills/resolve-merge-conflicts/SKILL.md) | Finishes a conflicted merge or rebase, or merges main into a branch that conflicts with it. Reads why each side changed, regenerates lock files, renumbers clashing migrations and looks for breakage git doesn't flag. Shows you the result before pushing; add `push` to push it too. |
| [terraform-acceptance-tests-support-external-contributors](skills/terraform-acceptance-tests-support-external-contributors/SKILL.md) | Lets PRs from forks run a Terraform provider's acceptance tests once a maintainer approves the run. Covers the workflow, GitHub environments, secrets and Actions policy. |
