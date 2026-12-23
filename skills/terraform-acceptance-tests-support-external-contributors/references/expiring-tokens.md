# Secrets that expire

An expired token shows up as 401s in only the tests that use it, on a PR that didn't cause them. Offer the user both options.

## OIDC federation

This is the lasting fix, if the provider's API accepts GitHub's OIDC tokens. Each run gets its own short-lived token and nothing is stored. Look up the setup in the vendor's docs.

- Match the subject exactly: `repo:<owner>/<repo>:environment:test`. The gate then protects the token too. A wildcard such as `repo:<owner>/<repo>:*` also matches ungated runs.
- Add `id-token: write` to the `test` job only.

## A make target that refreshes the secret

This suits a vendor CLI that can print a fresh token. The user runs it shortly before merging or approving. After a 401, they run it again and re-run the failed jobs.

Capture the token before calling `gh`. In a plain `print-token | gh secret set` pipe, `gh` still runs when the first command fails, and stores an empty secret.

```make
.PHONY: auth-token
auth-token: ## Refresh the expiring auth token used by CI acceptance tests
	@# Not a plain pipe to gh: a failed check would store an empty secret.
	@token=$$(vendor-cli print-credentials --json | jq -er ' \
	  if .organization_name != "EXPECTED TEST ORG" then \
	    error("wrong organization: \(.organization_name)") \
	  else .access_token end') && \
	printf '%s' "$$token" | gh secret set NAME --env test
```

Read the token and the details you check from the same output, so the token that was checked is the one uploaded. Check that it belongs to the test account and has the scopes the tests need.

Test it with fake `gh` and vendor commands first on `PATH`: a good token reaches `gh`, while a wrong account, a missing scope, a missing token and a logged-out CLI all stop before `gh` is called.

`auth-token` in the `GNUmakefile` of `jianyuan/terraform-provider-anthropic` is a working example.
