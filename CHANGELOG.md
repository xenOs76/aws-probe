# Changelog

## 0.3.3 (2026-12-13)

### CI

- Add GitHub SLSA Build Provenance attestations
  (`actions/attest-build-provenance@v4.2.2`) to
  `.github/workflows/release.yml` for `.deb`, `.rpm`, `.apk`, `.tar.gz`,
  `*.sbom.json`, and `*_checksums.txt` release assets with least-privilege job
  permissions (`id-token: write`, `attestations: write`, `contents: write`).
- Add Alpine `apk` package output to `.goreleaser.yaml` (`nfpms.formats`) for
  `franti` (`repo.os76.xyz/apk/`) parity.
- Drop `darwin/amd64` binary builds from `.goreleaser.yaml` (keep
  `darwin/arm64` and `linux/{amd64,arm64}`).
- Add Syft `sboms` (archive + source) and GPG signing stanzas (`signs` +
  `nfpms.*.signature`) to `.goreleaser.yaml`, attest `dist/*.sbom.json` in
  `.github/workflows/release.yml`, and pass `--skip=sign` until CI GPG signing
  secrets are configured.
- Update GitHub Actions workflows and Go module to Go 1.27.5 (and align
  `go_lint` to the matrix Go version).

### Chore

- Upgrade Go dependencies (AWS SDK v2, `modelcontextprotocol/go-sdk`,
  `franz-go`, `lipgloss`, `testify`, and transitive modules) and refresh
  `vendor/`.

### Doc

- Update `README.md` with GPG-verified APT, signed YUM/DNF, and Alpine APK
  repository setup instructions, updated supported architectures, and IAM CLI
  examples.

## 0.3.2 (2026-11-22)

### CI

- Update GitHub Actions workflows and Go module to Go 1.27.4.

### Fix

- Resolve `GO-2026-6859` (stdlib `net/http`) via Go 1.27.4 and `GO-2026-6865` /
  `GO-2026-5841` by upgrading `github.com/klauspost/compress` to `v1.20.5`
  (with updated `vendor/`).
- Handle `fmt.Fprint` / `fmt.Fprintf` / `fmt.Fprintln` errors and simplify
  control flow across CLI/internal packages to pass `golangci-lint`.

## 0.3.1 (2026-08-22)

### CI

- Switch to Go 1.26.7.

## 0.3.0 (2026-07-21)

### Feat

- Added IAM inspection to the CLI, including role and managed policy listings
  plus detailed policy and role dumps.
- Added MCP tools for listing roles and policies and retrieving policy or role
  details in structured output.
- Added local IAM roles, policies, credentials, and role-assumption workflows
  for development and testing.

### Doc

- Updated CLI reference and README documentation with IAM commands and tools.
- Simplified available MCP documentation resources.

### Chore

- Expanded local environment setup and verification commands for IAM scenarios.

## 0.2.0 (2026-06-04)

### Feat

- Added MCP server functionality to expose aws-probe to AI clients via
  stdin/stdout using the new mcp CLI command.
- Added eight MCP tools: identity verification, S3 operations, SQS operations,
  Secrets Manager, SNS, MSK, CloudFront certificate inventory, and bounded MSK
  message consumption.
- Added MCP prompts for credential checking, S3 auditing, and CloudFront
  certificate reporting.
- Added MCP resources including CLI reference and agent documentation.

### Doc

- Updated README with MCP server setup guide, tool reference table, and
  resource links.

## 0.1.3 (2026-05-28)

### Feat

- Added shell completion support for bash, zsh, fish, and powershell shells.
- CloudFront command now supports `--output` and `--theme` flags for customized
  output.

### Doc

- Updated README with shell completion setup examples and CloudFront usage
  documentation.

### Tests

- Added comprehensive tests for completion commands and command validation
  logic.

## 0.1.2 (2026-05-21)

### CI

- Update release GitHub action with missing Nix dependencies.

## 0.1.1 (2026-05-21)

### Feat

- Add cloudfront command.

## 0.1.0 (2026-05-05)

### Fix

- Missing AWS SSO variables.
- Early fail in cmd test. fix: nil pointer guard in NewService function. fix:
  check on empty S3 listing. fix: missing nil pointer guard in secrets.
- Naming convention used for interfaces.
- Possible redirect to http in install script.
- Duplication issues.

### Refactor

- Move AWS related code into packages.
- Split code in internal. Keep the Cobra commands under cmd and move the code
  related to AWS services in dedicated packages. ci: draft a development
  environment simulating an AWS account with Ministack.

## 0.0.4 (2026-04-20)

### Feat

- MSK auth via IAM, produce and consume.

## 0.0.3 (2026-04-16)

### Feat

- Add list-bucket flag to s3 command.

### Fix

- Trivy action version.

## 0.0.2 (2026-04-12)

### Fix

- Missing variable check for static creds auth.

### Refactor

- Split list command.

## 0.0.1 (2026-04-11)

### Feat

- Initial import.
