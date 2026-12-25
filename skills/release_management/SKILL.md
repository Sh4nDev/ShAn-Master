---
name: managing-python-releases
description: Running releases for a Python library — semantic versioning, a Keep a Changelog style changelog, release automation through GitHub Actions, and deprecation workflows. Use it when planning a release, writing changelog entries, automating the pipeline, or announcing breaking changes.
---

# Cutting a Release

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Version numbers

Semantic versioning packs the compatibility story into three numbers:

```
MAJOR.MINOR.PATCH (for example 1.2.3)

PATCH  bug fixes only, no API change
MINOR  new features, still backward compatible
MAJOR  breaking changes
```

## The changelog

Follow the Keep a Changelog layout: an Unreleased section collecting pending entries, then one dated section per release, with compare and tag links at the foot.

```markdown
# Changelog

## [Unreleased]
### Added
- New `batch_encode()` function

## [1.2.0] - 2024-03-15
### Added
- Support for custom formats (#123)

### Fixed
- Edge case at -180 longitude (#145)

### Deprecated
- `old_function()` - use `new_function()` instead

[Unreleased]: https://github.com/user/repo/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/user/repo/releases/tag/v1.2.0
```

Entries sort into six headings: Added, Changed, Deprecated, Removed, Fixed, and Security.

## Where the version lives in code

Either state it directly, or read it back from the installed package metadata:

```python
# src/package/__init__.py
__version__ = "1.2.3"

# Or use importlib.metadata
from importlib.metadata import version
__version__ = version("my-package")
```

## Automating the release with GitHub Actions

The usual shape is a workflow triggered by a version tag that builds the package and publishes it through trusted publishing, so no registry token sits in secrets. The example targets PyPI; swap the publish step for whichever registry the project really uses — npm, crates.io, and so on.

```yaml
# .github/workflows/release.yml
on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write      # create the GitHub release
      id-token: write      # trusted publishing
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv build
      - uses: softprops/action-gh-release@v2
        with:
          files: dist/*
      - uses: pypa/gh-action-pypi-publish@release/v1
```

## Deprecating something

Warn, name the replacement, name the removal version, and pass `stacklevel=2` so the warning points at the caller rather than at your own code:

```python
import warnings

def old_function():
    """Deprecated: Use new_function() instead."""
    warnings.warn(
        "old_function() deprecated, will be removed in 2.0.0",
        DeprecationWarning,
        stacklevel=2,
    )
    return new_function()
```

## The release sequence

```bash
# 1. Move the Unreleased changelog entries under the new version
# 2. Bump the version in the project manifest
# 3. Commit, tag, and push both
git commit -am "Release v1.2.0"
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin main --tags
# 4. CI publishes on its own if automated; otherwise publish by hand
```

## Checklist

```
Before releasing:
- [ ] Every test passes
- [ ] CHANGELOG is up to date
- [ ] Version number bumped
- [ ] Documentation reflects the release

After releasing:
- [ ] The registry actually shows the new version
- [ ] A fresh install works end to end (not merely that tag/publish succeeded)
- [ ] GitHub release exists
- [ ] Docs updated
```

## How this repository (ffmpeg-skill) differs

Its `CHANGELOG.md` keeps a `## Unreleased` section plus one `## X.Y.Z` section per version, and since releases became automatic the headings carry no dates. Two things differ from the generic PyPI picture above:

- **Nobody cuts a release by hand.** `.github/workflows/release.yml` fires on every push to `main`. It works out the next version from the labels on merged PRs (`.github/scripts/resolve_version.py`), bumps `package.json`, the plugin manifests, `server.json`, `docs/contract.md`, and `docs/roadmap.md`, folds the `changelog.d/` fragments — and anything sitting under `## Unreleased` — into the new version's section, pushes that commit, tags it, creates the GitHub Release, and publishes to npm with provenance, the `plugin` branch, and the MCP Registry entry. A PR contributes its notes as a fragment file `changelog.d/<slug>.md` (see `changelog.d/README.md`) and never bumps a version itself, with one exception: a major bump is done by hand inside a PR. If a version got tagged but never reached npm, the workflow's `recover` job finishes the job (see CONTRIBUTING.md, "Pull requests") — never a local `npm publish`. The last hand-cut release was 0.10.0, before this workflow existed.
- **npm is the registry, not PyPI**, and there is no `__version__` in the code: both `skill_version()` in `scripts/_contract.py` and the `version` field reported by `doctor` read `package.json` directly. The related merge-conflict and publish-verification patterns are covered in this repo's own `concurrent-branches` and `build-artifacts` skill notes.
