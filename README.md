# .github

Shared configuration for my repositories.

## Renovate

`default.json` is the Renovate preset my repositories extend:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>sahidvelji/.github"]
}
```

It pins GitHub Actions to digests,
waits three days after a release before proposing it,
automerges everything except major updates,
and opens every update it finds on each run rather than two an hour.
A repository adds its own settings after the `extends`;
its `packageRules` apply after the preset's, so they win.

`renovate-config.json` is what Renovate looks for
when it onboards a new repository:
the onboarding pull request extends it,
so new repositories pick up `default.json` without copying it.

Repositories follow the default branch,
so a change here reaches all of them on their next Renovate run.
A broken preset makes Renovate open a configuration-error issue
in every repository that extends it.
`renovate-config-validator` can catch that before pushing,
but it is optional.

## Repository settings

`repo-settings/` holds the GitHub settings my public repositories share,
and `mise run repo-settings` applies them:

- `settings.json`: merge options, features, secret scanning,
  and the default `GITHUB_TOKEN` permissions.
  Dependabot stays off, since Renovate proposes updates.
- `ruleset.json`: the `main` ruleset,
  which blocks deleting or force-pushing the default branch
  and asks for a pull request, with no approvals needed.
  Admins can bypass it.
- `repos.json`: the repositories to manage,
  each with the checks it requires.

Every run sends the full settings,
so running it again changes nothing
and running it fixes a repository that drifted.
Name repositories to apply only those,
and pass `--dry-run` to print the requests instead of sending them.
It needs a `gh` login with admin rights.
Add a new repository to `repos.json`, then run the task for it.

## Community health files

GitHub uses community health files in this repository,
such as `CONTRIBUTING.md`, `SECURITY.md` and issue templates,
as defaults for every repository that has none of its own.
Add them here only when they suit all of my repositories.

## Linting

`hk.pkl` runs the same linters as my other repositories,
with tools pinned in `mise.toml`:
`mise run lint` checks everything and `mise run fix` applies fixes.
CI runs the same check on every pull request and push to `main`.
