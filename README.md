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
and automerges everything except major updates.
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

## Community health files

GitHub uses community health files in this repository,
such as `CONTRIBUTING.md`, `SECURITY.md` and issue templates,
as defaults for every repository that has none of its own.
Add them here only when they suit all of my repositories.
