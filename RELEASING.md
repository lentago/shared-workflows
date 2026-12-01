# Release process

This file covers how to cut a new release of `lentago/shared-workflows` and
how callers upgrade. It is the operational complement to
[ADR-0005](docs/adr/0005-immutable-semver-tags-replace-main-consumption.md),
which records the decision to move from `@main` to immutable semver tags.

## What must be green before tagging

- `docs-check / docs-check` passes on `main` (this is the repo's one required
  check; it runs the relative-link resolver on this repo's own markdown).
- No open PRs are waiting to merge that belong in this release — `main`
  should reflect the intended release state.
- The workflows you are releasing have been validated against at least one
  real caller repo on a branch ref (`uses: lentago/shared-workflows/...@<branch>`)
  before landing on `main`. This is the test-before-publishing discipline from
  [CLAUDE.md](CLAUDE.md); a release does not substitute for it.

  **Exception: the `claude-code-action` workflows** (`claude-review.yml`,
  `claude-responder.yml`). The action refuses to run when the caller's workflow
  file differs from the default branch's copy, so a caller PR that repins to a
  branch ref always self-skips and can't validate anything. For these, validate
  immediately *after* tagging instead:
  1. Repin one caller on its `main`. Its PR is reviewed locally, because it
     self-skips.
  2. Open a throwaway PR in that repo and confirm the workflow does what the
     release claims.
  3. If it doesn't, cut a patch release before repinning any other caller.

  The release PR records who runs that check.

  **Exception: `site-deploy.yml`.** The solidago deploy role trusts only the
  OIDC subject for a caller's `main` (`repo:<org>/<repo>:ref:refs/heads/main`),
  so a caller branch that repins to `@<branch>` can't assume the role and never
  reaches the deploy steps.
  - **The default is before tagging.** Merge a `@<branch>` pin to one caller's
    `main` for one deploy, then repin that caller to the tag. Any change to
    what gets built, pushed or deployed takes this route: the image,
    the tags, the task definition, or the arguments of `update-service`.
  - **After tagging is allowed only for a change that adds reads or changes
    what the job reports**, leaving the build, push and `update-service`
    arguments as they were. Then one caller's version-bump PR is the
    validating deploy, following steps 1–3 above. If that deploy shows the
    release is wrong, cut a patch release before any other caller repins.
    The release PR states the residual risk: what a wrong release would do
    to that first deploy.

  Either way, test the step scripts first. Extract them from the workflow and
  run them against the live service with a stub `aws` that answers the
  mutating calls. Use fixtures for any branch a real deploy can't safely
  produce, such as a circuit-breaker rollback.

## Semver policy for reusable workflows

**What counts as a breaking change (major bump):**

- Removing or renaming an input a caller could have been passing.
- Changing the *default* of an existing input in a way that alters behavior
  for callers that rely on the default (adding a new optional input with a
  sensible default is always backwards-compatible; changing an existing one
  is not automatically so).
- Changing which context a status check reports to (e.g., renaming the job
  so `required-checks.json` no longer matches).
- Tightening permissions beyond what callers have granted via `secrets: inherit`
  or explicit `permissions:` blocks, in a way that causes a caller job to fail.
- Removing a workflow file entirely.

**What counts as a minor release:**

- New optional input with a sensible default.
- New workflow file added to the repo.
- Behavior improvements or new features inside a workflow that do not change
  the caller-facing interface.

**What counts as a patch release:**

- Bug fixes that do not change the caller-facing interface.
- Documentation and comment changes inside workflow files (these don't affect
  behavior but are included in the tag for completeness).
- Dependency updates inside a workflow (e.g., bumping a SHA-pinned third-party
  action to a newer commit).

## How to cut a release

1. Ensure `main` is in the state you want to release and the green-gate above
   is satisfied.
2. **Bump this repo's own internal references to the version you are about to
   cut, and merge that first.** The reusable workflows here call this repo's
   composite action by its full external form
   (`uses: lentago/shared-workflows/.github/actions/render-claude-summary@<ref>`)
   rather than a relative `./` path — inside a reusable workflow, `./` resolves
   against the *caller's* repo, not this one, so the pinned form is required.

   The consequence is easy to miss: if those refs still say `@v1.0.0` when
   `v1.1.0` is tagged, then the workflows *inside* v1.1.0 keep running the
   v1.0.0 action, and a fix to the composite action ships to nobody even though
   a new release went out. Bump them to the version being cut, merge, then tag
   that commit — the refs resolve once the tag exists.

   ```bash
   grep -rn 'shared-workflows/.github/actions/.*@v' .github/   # all must be the new version
   ```
3. Create the GitHub release from the
   [GitHub UI](https://github.com/lentago/shared-workflows/releases/new) or
   via `gh`:
   ```bash
   gh release create v<X.Y.Z> \
     --title "v<X.Y.Z>" \
     --notes "$(cat <<'EOF'
   ## What's new

   <!-- Summarize changes since the previous release.
        For breaking changes, call them out explicitly and
        show the before/after caller snippet. -->

   ## Callers

   Bump your `uses:` refs from `@v<PREV>` to `@v<X.Y.Z>`. Dependabot will
   open these as PRs automatically where it is enabled.
   EOF
   )"
   ```
4. Do **not** create or move a floating `@vX` major tag. Immutable tags only —
   see [ADR-0005](docs/adr/0005-immutable-semver-tags-replace-main-consumption.md)
   for why.

## A patch release from a release branch

Every release reaches the fleet within about a week: Dependabot opens a bump PR
in each caller and the sweeper merges patch and minor bumps. When `main` carries
unreleased changes that a patch must not ship, cut the patch from the previous
tag instead of from `main`:

1. **Land the change on `main` first**, through a normal PR, with a
   `## vX.Y.Z` CHANGELOG entry that says it is cut from `vPREV`. The next
   release from `main` then carries the change too.
2. **Create the release branch from the previous tag:**
   `git push origin vPREV:refs/heads/release/vX.Y.Z`.
3. **Open a PR into `release/vX.Y.Z`** from a branch of it that applies only
   the change's workflow and action files (not docs, which differ on `main`) and
   bumps the internal `render-claude-summary` refs to `@vX.Y.Z`. Step 2 of "How
   to cut a release" applies to the release branch here, not to `main`; `main`'s
   refs move at its own next release. The PR is the record. Its review
   self-skips when this repo's `claude-review` caller differs from the default
   branch's copy; review it locally then.
4. **Check before tagging.** Tags can be neither moved nor deleted (the
   `release-tags` ruleset), so after the merge confirm that
   `git diff vPREV origin/release/vX.Y.Z` shows only the change and the ref
   bump, and that the `grep` in step 2 above shows `@vX.Y.Z` everywhere. Then
   `gh release create vX.Y.Z --target release/vX.Y.Z`.
5. **Validate** as for any release, the `claude-code-action` exception
   included, then delete the release branch: the tag keeps its commit.

## How callers upgrade

Each caller repo references a specific version in its workflow file:

```yaml
jobs:
  claude:
    uses: lentago/shared-workflows/.github/workflows/claude-responder.yml@v1.0.0
```

To upgrade, open a PR in the caller repo that bumps `@v1.0.0` → `@v1.1.0` (or
whatever the new version is) across its `.github/workflows/` files. Once merged,
that caller picks up the new behavior.

**Dependabot automates this.** Where `dependabot.yml` includes the
`github-actions` ecosystem, Dependabot opens bump PRs automatically when a new
release appears. The fleet-wide Dependabot rollout
([lentago/.github#114](https://github.com/lentago/.github/issues/114)) is in
flight; repos that are not yet enrolled handle bumps manually until they are.

## `@main` is not a supported consumption path

`@main` continues to work mechanically — GitHub does not enforce this — but it
is not a supported consumption path. A change merged to `main` may or may not be
production-ready, may or may not be reflected in release notes, and callers that
float on `@main` accept silent, instant propagation of any merge here with no
staging window. That was the original design (ADR-0002) and is now superseded
(ADR-0005). Migrate to a semver tag.
