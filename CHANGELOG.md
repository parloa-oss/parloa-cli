# Changelog

All notable changes to the Parloa API CLI (`parloa`) are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-16

### Fixed

- A `--json` body with read-only fields, such as a body that a read returned, no longer fails with `Unknown property` and exit code 3. The CLI removes the fields that the API marks read-only and the command does not accept, such as `id` and `created_at`, names them on stderr (not with `-q`), and sends the rest. Other fields stay in the body, so a field that the command does not accept still fails when the command lists the fields it accepts.

## [0.1.0] - 2026-12-14

The first stable release. The `parloa` command is the same as in 0.1.0-rc.10.

### Added

- Commands for the resources of the Parloa API, as `parloa <resource> <method>`, for example `parloa agent-blueprints list-versions`. See the [command reference](https://github.com/parloa-oss/parloa-cli/blob/main/reference.md).
- `parloa oauth token` to exchange an API client's id and secret for an access token, and `parloa auth login` to store the token.
- Tenant gateway resolution: each API command is sent to the gateway that `GET /v1/urls` returns for its resource.
- Output formats `json`, `table`, `yaml`, `csv`, `jsonl`, `raw` and `http`, auto-pagination and retries. `table` output fits the terminal, and `--properties` chooses the fields to show (comma-separated, or `all`).
- Validation of values against the patterns in the API definition before the request is sent. A value that doesn't match fails with an error that shows the expected pattern.
- Errors for requests that the API refuses as unauthenticated or forbidden name the credential source that the CLI used.
- Shell completion: `parloa completion` sets up completion for the shell it runs in (bash, zsh, fish or PowerShell).
- Shell and PowerShell installers, and archives for macOS, Linux (glibc and musl) and Windows, each with a SHA-256 checksum.

[0.1.1]: https://github.com/parloa-oss/parloa-cli/releases/tag/v0.1.1
[0.1.0]: https://github.com/parloa-oss/parloa-cli/releases/tag/v0.1.0
