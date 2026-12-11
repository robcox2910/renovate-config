# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) settings for all of robcox2910's repos, so every
repo updates its dependencies the same way. Each repo has a `renovate.json` that only points here:

```json
{ "extends": ["github>robcox2910/renovate-config"] }
```

What `default.json` does:

- Checks every Monday before 7am (UK time); security fixes go out at any time.
- **Minor and patch updates merge themselves** once the repo's CI passes. Major versions open a PR
  labelled `major-update` and wait for a person.
- GitHub Actions bumps arrive as one PR, and pre-commit hook bumps as another (pre-commit support
  is switched on here; it's off by default in Renovate).
- Lock files (`uv.lock` and the like) are refreshed on the 1st of each month.
- Each repo gets a "Dependency Dashboard" issue listing what's pending.

To change how every repo updates, change `default.json` here. A repo can still add its own
settings after the `extends` line in its `renovate.json`.

Repos with no CI get routine updates merged without any tests, so add CI to a repo before relying
on automerge there.
