## [0.1.4] - 2026-12-13

### 🐛 Bug Fixes

- *(ci)* Build the release artifacts with uv build

### ⚙️ Miscellaneous Tasks

- Drop the pull_request trigger from tag-release
- *(release)* Merge master into develop after v0.1.3
## [0.1.3] - 2026-12-12

### 🐛 Bug Fixes

- *(ci)* Look up the lockfile update branch without a 404 body

### 📚 Documentation

- Add the feature work checkpoint pointer

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.1.2
- Commit lockfile updates as sweetrpg-ci through the GitHub API
- Open lockfile updates as pull requests
- Update dependencies (uv lock --upgrade)
- Grant id-token to release and deploy workflow callers
- Call the shared lockfile update workflow
- Read the CI app key from Akeyless in the release workflow
## [0.1.2] - 2026-08-28

### 🐛 Bug Fixes

- Refresh lockfile, fix stale test imports, scope one upstream warning

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.1.1 (release run failed before merge-back, pre-lockfile-fix)
## [0.1.1] - 2026-08-28

### 🐛 Bug Fixes

- Actually publish to PyPI on release

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.1.0 (release run failed before this step, pre-sweetrpg-db-fix)
## [0.1.0] - 2026-08-28

### 🚀 Features

- *(ci)* Add coverage step summary, artifact, threshold, badge (#99)

### 🐛 Bug Fixes

- *(ci)* Fix coverage badge percentage parsing and gh-pages wipe race (#100)
- *(client)* Propagate traceparent context and use structured logging
- Avoid python name-mangling on __logger inside class methods
- Bump marshmallow pin to 3.26.1, matching locked requirements

### 🚜 Refactor

- Rename sweetrpg-library-objects dependency to shelf-objects (#101)
- Migrate to uv packaging and fix wrong catalog-objects dependency name

### ⚙️ Miscellaneous Tasks

- Add repo scaffolding baseline (dependabot, community docs, AGENTS.md)
# Changelog

## [Unreleased]

- Migrated packaging to uv (pyproject.toml + uv.lock), replacing setup.py/setup.cfg/tox.ini.
- Fixed the type registry's dependency: it was wired to `sweetrpg-shelf-objects`/
  `sweetrpg-library-objects`, but the classes it actually uses are Catalog domain objects -
  renamed to `sweetrpg-catalog-objects`.
- Replaced the ad hoc `relekang/python-semantic-release` publish step with the standard
  prepare-release/release/tag-release workflow family.
- Repo scaffolding brought up to platform baseline (dependabot, community docs, AGENTS.md).

<!--next-version-placeholder-->

## v0.0.57 (2022-03-10)


## v0.0.56 (2022-03-10)


## v0.0.55 (2022-03-09)


## v0.0.54 (2022-03-09)


## v0.0.53 (2022-03-09)


## v0.0.52 (2022-03-09)


## v0.0.51 (2022-03-09)


## v0.0.50 (2022-03-09)


## v0.0.49 (2022-02-07)


## v0.0.48 (2022-02-07)


## v0.0.47 (2022-02-06)


## v0.0.46 (2022-02-06)


## v0.0.45 (2022-02-06)


## v0.0.44 (2022-01-31)


## v0.0.43 (2022-01-31)


## v0.0.42 (2022-01-31)


## v0.0.41 (2022-01-31)


## v0.0.40 (2022-01-15)


## v0.0.39 (2022-01-10)


## v0.0.38 (2022-01-08)


## v0.0.37 (2022-01-08)


## v0.0.36 (2022-01-08)


## v0.0.35 (2022-01-08)


## v0.0.34 (2022-01-08)


## v0.0.33 (2021-12-27)


## v0.0.32 (2021-12-27)


## v0.0.31 (2021-12-24)


## v0.0.30 (2021-12-24)


## v0.0.29 (2021-12-24)


## v0.0.28 (2021-12-15)


## v0.0.27 (2021-12-14)


## v0.0.26 (2021-12-11)


## v0.0.25 (2021-12-11)


## v0.0.24 (2021-12-11)


## v0.0.23 (2021-12-06)


## v0.0.22 (2021-12-06)


## v0.0.21 (2021-12-06)


## v0.0.20 (2021-11-27)


## v0.0.19 (2021-11-27)


## v0.0.18 (2021-11-27)


## v0.0.17 (2021-11-27)


## v0.0.16 (2021-11-26)


## v0.0.15 (2021-11-22)


## v0.0.14 (2021-11-22)


## v0.0.13 (2021-11-22)


## v0.0.12 (2021-11-22)


## v0.0.11 (2021-11-21)


## v0.0.10 (2021-11-21)


## v0.0.9 (2021-11-21)


## v0.0.8 (2021-11-21)


## v0.0.7 (2021-11-21)


## v0.0.6 (2021-11-19)


## v0.0.5 (2021-11-18)


## v0.0.4 (2021-11-17)


## v0.0.3 (2021-10-31)


## v0.0.2 (2021-10-24)


## v0.0.1 (2021-10-23)

