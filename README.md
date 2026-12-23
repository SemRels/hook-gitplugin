# hook-gitplugin

[![Latest Release](https://img.shields.io/github/v/release/SemRels/hook-gitplugin?label=version&color=blue)](https://github.com/SemRels/hook-gitplugin/releases/latest)
[![CI](https://github.com/SemRels/hook-gitplugin/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/hook-gitplugin/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/hook-gitplugin)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/hook-gitplugin/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/hook-gitplugin)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/hook-gitplugin)](https://api.reuse.software/info/github.com/SemRels/hook-gitplugin)

Pushes release tags and related git updates to another repository.

This plugin is distributed as the standalone Go binary
`semrel-plugin-hook-gitplugin`. semrel starts the binary and talks to it over the
semrel gRPC plugin protocol (see [Protocol](#protocol)); it runs as a hooks
plugin (`HooksPlugin.OnSuccess`). Install the binary in `~/.semrel/plugins/` or
anywhere on your `$PATH`.

## Installation

```sh
semrel plugin install @semrel/hook-gitplugin
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/hook-gitplugin/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/hook-gitplugin:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/hook-gitplugin:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/hook-gitplugin/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/hook-gitplugin"
    phase: release
    args:
      repo: "https://github.com/acme/releases-mirror.git"
      branch: "main"
      token: "${GIT_TOKEN}"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table in the environment of the
semrel process (for example as a CI secret) instead of using `args`; `args`
take precedence over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `repo` | `SEMREL_PLUGIN_REPO` | Required | Git repository URL that receives the tag or release updates. | None |
| `branch` | `SEMREL_PLUGIN_BRANCH` | Optional | Branch to update in the target repository. | main |
| `token` | `SEMREL_PLUGIN_TOKEN` | Optional | Token used when authenticating to the target repository. | None |

## Release context used

semrel sends the release context with every gRPC call. The plugin reads these
values from that context only, never from the process environment. The git
commands it runs (and thus git hooks such as `pre-commit` or `pre-push`) see
the release context as `SEMREL_*` environment variables and the plugin
settings as `SEMREL_PLUGIN_<KEY>`, as with the legacy plugin protocol.

| Value | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_TAG_NAME` | Git tag name semrel will create or publish. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_BRANCH` | Git branch associated with the current release run. |
| `SEMREL_TAG_PREFIX` | Configured tag prefix used when composing release tags. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Testing

Call the plugin through semrel from the repository root to try a configuration
without a full release:

```sh
semrel plugin call ./bin/plugin --phase release --version 1.4.0 --dry-run \
  --arg remote=https://github.com/example/mirror.git --arg files=VERSION
```

`--dry-run` prints the planned commit, tag and push as JSON (credentials in the
remote URL are masked). Drop it to create and push the tag for real.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
env/stdout/exit-code protocol is no longer supported. Running the binary
directly prints a hint and exits with code 2; `plugin --version` prints the
plugin version.

## Example behavior

The plugin clones or updates the target repository, pushes the release tag and
related refs, and prints the remote operations it performed. In dry-run mode it
only logs the intended git actions.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-gitplugin/
