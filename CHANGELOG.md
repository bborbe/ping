# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5

## v0.4.3

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.4.2

- chore: update github.com/bborbe/errors to v1.7.1

## v0.4.1

- chore: remove stale vulnerability ignore IDs that no longer apply

## v0.4.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line

## v0.3.5

- chore: update Go to 1.27.4

## v0.3.4

- chore: update github.com/bborbe/errors to v1.6.6

## v0.3.3

- chore: update Go to 1.27.3 and github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0

## v0.3.2

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.3

## v0.3.1

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.3.0

- feat: add .reviewignore for the PR size gate

## v0.2.3

- chore: update Go to 1.27.1 and github.com/bborbe/errors to v1.6.1

## v0.2.2

- chore: update github.com/bborbe/errors to v1.6.0

## v0.2.1

- chore: update github.com/bborbe/errors to v1.5.21

## v0.2.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs


## v0.1.15

- chore: update Go to 1.27.0 and update dependencies

## v0.1.14

- chore: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0, and run gofmt last in the format target, for Go 1.27 toolchain compatibility

## v0.1.13

- chore(security): bump `golang.org/x/mod` v0.37.0 -> v0.40.0 (GO-2026-6179 / GO-2026-6180, CVE-2026-56864 / CVE-2026-56865)

## v0.1.12

- chore: update Go to 1.26.6 and update dependencies

## v0.1.11

- docs: add a License section to the README

## v0.1.10

- Update Go to 1.26.5 and update dependencies (ginkgo/v2 v2.29.0 → v2.32.0, gomega v1.41.0 → v1.42.1, bborbe/errors v1.5.13 → v1.5.17)

## v0.1.9

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v0.1.8

- Bump Go to 1.26.4
- Update ginkgo/v2 v2.28.3 → v2.29.0
- Update gomega v1.40.0 → v1.41.0
- Exclude cloud.google.com/go v0.26.0
- Add .maintainer.yaml with autoRelease/autoApprove

## v0.1.7

- bump go 1.26.2 → 1.26.3
- bump github.com/bborbe/errors v1.5.12 → v1.5.13

## v0.1.6

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 504 to 26 lines

## v0.1.5

- chore: Add golangci-lint v2 with standard linter config, modernize Makefile with lint/gosec/osv-scanner/trivy targets, update tools.go with current tool dependencies

## v0.1.4

- chore: Verify project health — all tests pass, linting clean, precommit succeeds

## v0.1.3

- go mod update

## v0.1.2

- go mod update

## v0.1.1

- go mod update

## v0.1.0

- Initial release
