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
and bumps the hk package URLs in `hk.pkl`,
which Renovate has no manager for.
A repository adds its own settings after the `extends`;
its `packageRules` apply after the preset's, so they win.

`renovate-config.json` is what Renovate looks for
when it onboards a new repository:
the onboarding pull request extends it,
so new repositories pick up `default.json` without copying it.

Repositories follow the default branch,
so a change here reaches all of them on their next Renovate run.
Check it with `renovate-config-validator` before pushing.

## Community health files

GitHub uses community health files in this repository,
such as `CONTRIBUTING.md`, `SECURITY.md` and issue templates,
as defaults for every repository that has none of its own.
Add them here only when they suit all of my repositories.
