---
name: improve-makefile
description: Self-documenting Makefile, where `make help` lists the targets people run, grouped under headings. Use when the user asks to improve, tidy or document a Makefile, wants a help target, is adding targets to a Makefile that has no help, or asks whether to move from Make to just or Task.
metadata:
  author: Jian Yuan Lee
  url: https://www.jian.fyi/blog/a-better-self-documenting-makefile
---

# Improve a Makefile

Make a Makefile **self-documenting**: `make help` lists every **public target** (one people run by name, such as build, test or deploy) with a one-line description, grouped under headings, in file order. Helpers, file targets and pattern rules stay out of the help.

Edit only what serves the help. Target names, recipes and indentation stay as they are, because scripts, CI and habits depend on them. Report any recipe bug you notice to the user.

If the user is only asking about just or Task, go straight to [Make, just or Task](#make-just-or-task).

## The help target

```make
##@ General
help: ## Show this help
	@awk 'BEGIN { FS = ":.*## " } \
	  /^##@ / { printf "\n\033[1m%s\033[0m\n", substr($$0, 5); next } \
	  /^[a-zA-Z0-9_.\/-]+:.*## / { printf "  \033[36m%-15s\033[0m %s\n", $$1, $$2 }' $(MAKEFILE_LIST)
```

It prints:

```
General
  help            Show this help

Development
  build           Build the binary
  test            Run the tests
```

It works with stock macOS tools (GNU Make 3.81, BSD awk) and on Linux. When adapting it:

- **Width:** `%-15s` fits names up to 15 characters. If the longest public target is longer, use its length plus 2.
- **Names:** only `name: ... ## text` lines with a single target match. Widen `[a-zA-Z0-9_.\/-]` if a public target uses other characters.
- **Includes:** `$(MAKEFILE_LIST)` covers `include`d files, in the order Make reads them.

## Steps

1. **Sort the targets.** Read the Makefile and every file it `include`s. Save the `make -n <target>` output of each public target for step 6. Done when every target is marked public or internal.

2. **Add the help target**, replacing any existing one. The common `egrep | sort | awk` version uses the same `## ` format, so its descriptions carry over. Tell the user what changes: targets now appear in file order under headings, and recipe lines containing ` ## ` no longer show up.

3. **Describe every public target** on its target line: `test: build ## Run the tests`. Start with an imperative verb, use sentence case with no full stop, and stay under 50 characters. Base the text on what the recipe does, since names can mislead. Done when every public target has a description and no internal one does.

4. **Group targets under `##@` headings** if there are more than about five, for example General, Development, Testing and Release. Put headings around the existing order where you can. Moving a block can change behaviour: the first target is the default goal unless `.DEFAULT_GOAL` is set, variables in target lines expand where they are read, and Make 3.81 picks the first matching pattern rule.

5. **Settle the default goal and `.PHONY`.**
   - Look for bare `make` calls in the README, CI config and scripts. If there are none and the Makefile is a task runner, add `.DEFAULT_GOAL := help` at the top. If something calls bare `make`, or bare `make` builds the project, ask the user first. Until they agree, set `.DEFAULT_GOAL` to the current default if adding `help` would displace it.
   - Declare `help` and every other target that doesn't create a file of its own name as `.PHONY`.

6. **Verify.** Done when all of these hold:
   - `make help` shows each public target once, under the right heading, with aligned columns and nothing else
   - bare `make` does what step 5 settled on (check with `make -n`)
   - `make -n <target>` matches the output saved in step 1 for every public target, apart from `help` and any target that `.PHONY` now correctly forces to run

## Make, just or Task

Keep Make where the README, CI or contributors already rely on `make <target>`, or where file targets do real work. For a pure task runner, these have help built in:

- [just](https://github.com/casey/just): the comment above a recipe is its description in `just --list`, and `[group('dev')]` adds sections.
- [Task](https://taskfile.dev): `task --list` shows each task's `desc:`.

Migrate only when the user asks for it.
