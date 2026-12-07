# Contributing

```sh
go test ./...
```

The browser approval cannot be automated; see [docs/manual-test.md](docs/manual-test.md).

Land changes through pull requests: they are squash-merged automatically once CI passes, and the release notes are
generated from them.

## Releasing

[tagpr](https://github.com/Songmu/tagpr) keeps a release pull request open. Approve its CI run, then merge it; the
`tagpr` workflow tags the commit and publishes the binaries. If publishing fails, run the workflow manually with the
tag.

The release is a patch unless the release pull request has `tagpr:minor` or `tagpr:major`. tagpr adds them when a
pull request merged since the last release has `minor` or `major`; add or remove them to change the bump.

These settings live outside the repository:

- Settings → Actions → General → "Allow GitHub Actions to create and approve pull requests"
- Settings → General → "Allow auto-merge" and "Automatically delete head branches"
- A ruleset on the default branch that requires the CI checks, with a bypass for repository admins
