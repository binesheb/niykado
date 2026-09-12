# NIYKADO

> Historical repository for the NIYKADO Technologies project.

## Status

This repository currently contains project documentation only. The original source history available here is limited to the initial repository commit, so this repository should not be treated as an active software release or installer.

## Project context

NIYKADO Technologies explored engineering and technology projects, including advanced automotive concepts. This repository is retained as a stable public project reference and can become the source of truth for any code, designs, documentation, or reproducible releases that are intentionally restored here.

## Repository structure

```text
README.md        Project overview and maintenance guidance
CHANGELOG.md     Version history
```

## Versioning

Repository documentation follows [Semantic Versioning](https://semver.org/):

- **MAJOR** — incompatible restructuring or a new repository direction.
- **MINOR** — new documented capabilities or restored project components.
- **PATCH** — documentation, maintenance, or safety fixes.

The current documentation baseline is **0.1.1**.

## Validation and releases

There is currently no application build, test suite, CI workflow, or published GitHub release for this repository. Changes to the documentation baseline are therefore reviewed directly from the repository history rather than presented as software releases.

If implementation is restored in the future, add appropriate automated validation and a versioned release process before treating restored components as deployable software.

## Updating

Because this repository is currently documentation-only, automatic runtime updates do not apply yet. When deployable software is added, its platform-specific automatic update mechanism must be documented alongside it.

For a local checkout, use the safe manual update path:

```bash
git fetch --tags origin
git pull --ff-only
```

To reproduce a known revision, check out a specific tag or commit instead of tracking the moving branch:

```bash
git checkout <tag-or-commit>
```

If a future update causes a problem, return to the previously known-good tag or commit:

```bash
git checkout <previous-tag-or-commit>
```

## Release policy

Meaningful changes should be released with a versioned Git tag and matching release notes. Do not create releases for unchanged revisions.

## Contributing

Small, focused changes are preferred. Before adding implementation work, document the intended architecture and deployment/update path so the repository remains reproducible.
