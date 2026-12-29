# Changelog

## 1.3.25

- Update the Go module lock for `github.com/cenkalti/backoff/v7` v7.1.5.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.3.24

- Update the Go module lock for `cloud.google.com/go/cloudsqlconn` v1.27.4.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.3.23

- Update the Go module lock for `cloud.google.com/go/secretmanager` v1.26.0, `github.com/cenkalti/backoff/v7` v7.1.0.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.3.22

- Build from MCP Toolbox v1.21.0 and preserve the reviewed connector patches and approved profiles.
- Update the Go module lock for `github.com/envoyproxy/protoc-gen-validate` v1.3.4, `github.com/gabriel-vasile/mimetype` v1.4.17, `github.com/grpc-ecosystem/grpc-gateway/v2` v2.35.0, `google.golang.org/genai` v1.85.0.

## 1.3.21

- Update the reviewed Go module lock for `cloud.google.com/go/auth` v0.24.8, `cloud.google.com/go/cloudsqlconn` v1.27.3, `cloud.google.com/go/dataplex` v1.40.0, `cloud.google.com/go/iam` v1.16.0, `cloud.google.com/go/longrunning` v1.6.0, `cloud.google.com/go/monitoring` v1.33.0, `cloud.google.com/go/sql` v0.9.0, `cloud.google.com/go/trace` v1.19.0, `github.com/spiffe/go-spiffe/v2` v2.11.0, `golang.org/x/crypto` v0.62.0, `google.golang.org/genai` v1.83.0.
- Rebuild the Linux AMD64 and ARM64 extension archives with the pinned Go toolchain.

## 1.3.20 - 2026-12-15

- Update the pinned Toolbox source to v1.20.0 and preserve the approved database profiles.
- Rebuild Linux AMD64 and ARM64 with the verified Go 1.27.5 SDK.
- Refresh the reviewed module lock for OTLP, gRPC, Google Cloud, and golang.org/x dependencies.
## 1.3.19 - 2026-12-05

- Update OpenTelemetry contrib instrumentation and autoprop to v0.73.0, and the linked propagators to v1.48.0.
- Update the OpenTelemetry GCP detector to v1.48.0.
- Update golang.org/x/crypto to v0.60.0 and rebuild Linux AMD64 and ARM64.

## 1.3.18 - 2026-12-04

- Update the pinned Toolbox source to v1.19.0 and preserve the approved database profiles.
- Update OpenTelemetry Go to v1.48.0, Google Gen AI to v1.80.0, GAX to v2.27.1 and Cloud SQL Connector to v1.27.2.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.

## 1.3.17 - 2026-12-02

- Update Google Enterprise Certificate Proxy to v0.3.26.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.

## 1.3.16 - 2026-12-01

- Update golang-jwt/jwt/v5 to v5.4.0.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.

## 1.3.15 - 2026-11-30

- Update the linked SPIFFE Go module to v2.10.0 and refresh its transitive module requirements.
- Rebuild both Linux targets from the updated Go module lock.

## 1.3.14 - 2026-11-26

- Use the upstream Gorilla WebSocket masking fix for GHSA-w67g-5rqw-f597.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.
- Update Google API to v0.317.0 and Google Cloud Auth to v0.24.5.

## 1.3.13 - 2026-11-24

- Update the pinned Toolbox source to v1.18.0 and refresh the reviewed Linux AMD64 and ARM64 dependency locks.
- Update Cloud SQL Connector, Spanner, LZ4 and the OpenTelemetry Auto SDK in the build graph.
- Retain the approved database profiles and the Flow Steward driver-binding contract.

## 1.3.12 - 2026-11-21

- Refresh the reviewed Toolbox Go dependency lock and rebuild both Linux runtime targets.

## 1.3.11

- Rebuild Linux AMD64 and ARM64 native payloads with grpc-gateway v2.34.0 and its required YAML v4 and Go tooling module updates.
- Preserve pinned Toolbox v1.17.0, verified Go 1.27.4, database safety controls and approved profiles.

## 1.3.10

### Added

- Added a Support tab with links for reporting a problem, asking a question or requesting a feature in this extension's GitHub repository, and what to include in a report.

## 1.3.9

- Rebuild Linux AMD64 and ARM64 native payloads with google.golang.org/api v0.315.0 on the pinned Toolbox v1.17.0 and verified Go 1.27.4 baseline.
- Preserve the other selected dependency versions, connector controls and approved profiles; reject the superseded Google API module during package verification.


## 1.3.4 — 2026-11-10

- Rebuild the same Toolbox source and module graph with checksum-pinned Go 1.27.4.
- Preserve approved profiles, bound queries and existing native safety controls.

## 1.3.8

- Rebuild native Linux payloads from official Toolbox v1.17.0 with the reviewed dependency security updates and Go 1.27.4.
- Build native artifacts in CI and generate checksums and provenance from the resulting binaries.

## 1.3.3 — 2026-11-10

- Upgrade pinned Toolbox to v1.16.0 and Go 1.27.3 with the reviewed dependency graph.
- Retain approved database profiles, driver parameter binding and native security gates.
- Disable startup version checks for fixed offline stdio launches.

# Changelog

## 1.3.7

- Clarify workflow action names, descriptions and field help; add setup and input examples. Existing action IDs, input schemas and runtime behavior are preserved. Move the unchanged test launcher under tests/ so installer runtime checks accept the package.


## 1.3.2

- Rebuild both native targets with Go 1.26.10 and the reviewed module security baseline.
- Retain pinned Toolbox source and driver-bound query safety controls.
- Record actual per-target linked modules and reject stale payloads before release.

## 1.3.1

- Use official database brand artwork with recorded source attribution.


## 1.3.0

- Bind GoogleSQL and PostgreSQL parameter styles to their fixed Spanner interfaces and reject mismatched dialect overrides.

- Forward resolved nested secret environment overrides without changing established precedence.

- Show Spanner throughout setup, connections, dataset catalog and workflow actions.
- Expose only supported Spanner settings and SQL interfaces; preserve relevant authentication and cloud settings.
- Preserve stable extension/connection/action IDs, SQL safety guards, native binaries and provenance.
- Keep the existing 1.2.0 release immutable; publish separate 1.3.0 target archives.

## 1.2.0

- Publish spanner as its own repository and two Linux architecture archives, preserving the existing extension ID.
- Add workflow INSERT, UPDATE and DELETE through native bound driver parameters and explicit host-resolved project connections. No trigger surface is exposed.
- Require account/project scope and an external-effect claim; suppress test-mode writes and report uncertain outcomes without automatic retries.
- Execute SQL writes on a dedicated connection; Spanner uses statement-based DML with explicit commit.
- Preserve dataset saved SQL and visual query scope behavior, capped at 100 rows and 480 KiB inline responses.
- Preserve the byte-exact upstream Apache license and include reproducible pinned-source native builds.

## 1.1.2

- A saved query may use SQL keywords before a parenthesis: `JOIN … USING (id)`,
  `ON (…)`, `EXISTS (subquery)` and `IN (…)`, including a plain `IN ('open', 'paid')`
  list. The read-only check took each of them for a call to an unknown function and
  refused the query. A name that does call something must still be a known
  read-only function, so `nextval(…)`, `pg_sleep(…)` or `dblink_exec(…)` inside
  those parentheses are refused as before.

## 1.1.1

- The logo (`icon.png`) now has a transparent background; in 1.1.0 the Flow Steward wave sat on a black box on dark themes.

## 1.1.0

- Speaks the final extension host contract `extension_host_v2`
  (`runtime.contract_version`) and is built on `flowsteward-extension-sdk` 0.4.0.
  A request of another contract, with a missing execution-scope key
  (`group_id`, `for_each_id`, `step_id`, `step_execution_id`), with both a Group
  and a For each as its owner, or with a step but no step execution, is refused
  with `invalid_host_envelope` before Toolbox is started. An older Flow Steward
  does not run this release.
- Works the same for a step at the root, in a Group or in a For each.
- Logo: `icon.png`, the Flow Steward wave mark.

## 1.0.0

- Initial reference release for Flow Steward dataset connectors.
- Adds read-only Google MCP Toolbox database connector operations for connection tests, schema introspection, query validation, preview, execution, and output-schema inference.
- Includes declarative extension UI pages and a deterministic local smoke test fixture.
- Packages checksum-verified linux-amd64 and linux-arm64 Google MCP Toolbox 1.3.0 source builds.
- Uses bounded MCP stdio with timeout cleanup and sanitized protocol failures.
- Removes SQLite and all private extension persistence paths.
