# Parloa API CLI

[![fern shield](https://img.shields.io/badge/%F0%9F%8C%BF-CLI%20generated%20by%20Fern-brightgreen)](https://buildwithfern.com?utm_source=github&utm_medium=github&utm_campaign=readme)

Command-line interface for the Parloa API.

This repository publishes releases only and does not accept issues or pull requests. For help, contact Parloa support. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Table of contents

- [Installation](#installation)
- [Authentication](#authentication)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Documentation](#documentation)
- [Base URL resolution](#base-url-resolution)
- [Advanced](#advanced)
  - [Common flags](#common-flags)
  - [Environment variables](#environment-variables)
  - [Output formats](#output-formats)
  - [Stale writes](#stale-writes)
  - [Shell completion](#shell-completion)
- [Attribution](#attribution)

## Installation

### Shell (macOS / Linux)

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/parloa-oss/parloa-cli/releases/latest/download/parloa-cli-installer.sh | sh
```

### PowerShell (Windows)

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://github.com/parloa-oss/parloa-cli/releases/latest/download/parloa-cli-installer.ps1 | iex"
```

The installers put `parloa` in `$CARGO_HOME/bin` (by default `~/.cargo/bin`). Check the installation:

```bash
parloa --version
```

### Manual install

Download the archive for your platform from the [latest release](https://github.com/parloa-oss/parloa-cli/releases/latest):

| Platform | Archive |
|---|---|
| macOS, Apple silicon | `parloa-cli-aarch64-apple-darwin.tar.gz` |
| macOS, Intel | `parloa-cli-x86_64-apple-darwin.tar.gz` |
| Linux x86_64 | `parloa-cli-x86_64-unknown-linux-gnu.tar.gz` or `parloa-cli-x86_64-unknown-linux-musl.tar.gz` |
| Linux arm64 | `parloa-cli-aarch64-unknown-linux-gnu.tar.gz` or `parloa-cli-aarch64-unknown-linux-musl.tar.gz` |
| Windows x86_64 | `parloa-cli-x86_64-pc-windows-msvc.zip` |

Each archive has a `.sha256` file next to it. Download both, check the checksum, unpack the archive and run the binary. On macOS and Linux:

```bash
target=x86_64-unknown-linux-musl
base=https://github.com/parloa-oss/parloa-cli/releases/latest/download
curl --proto '=https' --tlsv1.2 -LO "$base/parloa-cli-$target.tar.gz"
curl --proto '=https' --tlsv1.2 -LO "$base/parloa-cli-$target.tar.gz.sha256"
expected="$(cut -d' ' -f1 "parloa-cli-$target.tar.gz.sha256")  parloa-cli-$target.tar.gz"
if command -v sha256sum >/dev/null 2>&1; then
  echo "$expected" | sha256sum -c -
else
  echo "$expected" | shasum -a 256 -c
fi
tar -xzf "parloa-cli-$target.tar.gz"
./parloa-cli-$target/parloa --version
```

On Windows:

```powershell
$archive = "parloa-cli-x86_64-pc-windows-msvc.zip"
$expected = (Get-Content "$archive.sha256" -TotalCount 1).Split(" ")[0]
if ((Get-FileHash $archive -Algorithm SHA256).Hash -ne $expected) { throw "Checksum mismatch" }
Expand-Archive $archive -DestinationPath parloa
.\parloa\parloa.exe --version
```

Move the binary to a directory on your `PATH`.

### Linux: glibc or musl

The `-gnu` archives link the system OpenSSL 3 (`libssl.so.3`). Minimal containers and older distributions often do not have it, for example Debian slim images or Alpine. Use the `-musl` archive there: it is statically linked and needs no system libraries.

### macOS: unsigned binaries

The macOS binaries are not signed yet. An archive downloaded in a browser gets a quarantine flag, so Gatekeeper blocks the binary. The shell installer and `curl` downloads do not set the flag. If you downloaded the archive in a browser, remove the flag:

```bash
xattr -d com.apple.quarantine ./parloa-cli-aarch64-apple-darwin/parloa
```

## Authentication

Exchange your API client's id and secret for an access token, then give that token to the CLI. `parloa oauth token` takes `--client-id` and `--client-secret`. `grant_type` and `audience` are fixed by the server. A `--json` body that includes `grant_type` fails local validation and the command exits with code 3.

```bash
parloa oauth token \
  --client-id "<client id>" \
  --client-secret "<client secret>" \
  --format json
```

The response includes `access_token` and `expires_in` (lifetime in seconds). The token request stays on the control plane: `https://api.parloa.com`, or the host given by `--base-url`. The US host is `https://api.parloa.us`. Use the token on the region that issued it.

Export the token for the current shell. A `.env` file in the working directory is loaded on startup. Tenant gateway resolution reads `PARLOA_TOKEN`.

```bash
export PARLOA_TOKEN="$(
  parloa oauth token \
    --client-id "<client id>" \
    --client-secret "<client secret>" \
    --format json | jq -r .access_token
)"
```

To store the token in the keyring, pipe `access_token` into `auth login`. `--scheme oauth2` is required, because `bearerAuth` is also declared.

```bash
parloa oauth token \
  --client-id "<client id>" \
  --client-secret "<client secret>" \
  --format json \
  | jq -r .access_token \
  | parloa auth login --with-token --scheme oauth2
```

Login stores that access token. When `expires_in` elapses, request a new token and log in again. A set `PARLOA_TOKEN` overrides the stored token. Gateway resolution still reads `PARLOA_TOKEN`, so export it or put it in `.env` for commands that should select the tenant gateway.

## Quick start

List available commands:

```bash
parloa --help
```

Call an API endpoint:

```bash
parloa <resource> <method>
```

Run `parloa <resource> --help` to see available methods for a resource.

## Usage

Every API resource appears as a subcommand (e.g. `parloa <resource> <method>`). Run `parloa <resource> --help` to see available methods.

Provide request parameters as flags or as JSON:

```bash
parloa <resource> <method> --json '{"key": "value"}'
```

When a `--json` body has fields that the API marks read-only and the command does not accept, such as `id` and `created_at`, the CLI removes them. It names the removed fields on stderr, unless you set `-q`. For most resources, you can then send back a body that a read returned. Other fields stay in the body. When the command lists the fields it accepts, a field that is not in the list still fails, with exit code 3. `--body` is sent as it is.

## Documentation

See [reference.md](reference.md) for the full command reference, and [CHANGELOG.md](CHANGELOG.md) for the changes in each release.

In the terminal, run `parloa --help` for the list of resources, and `parloa <resource> --help` for the methods of a resource and their flags. `parloa --help --format json` prints a machine-readable catalog of every operation.

## Base URL resolution

Before an API command runs, the CLI fetches your tenant's public endpoint map
from `GET /v1/urls`, selects the gateway for that command's resource, and
prints the selected URL to stderr:

```text
Resolved base URL for agent_blueprints: https://de.stamp-gateway.parloa.com
```

The API response remains on stdout, so JSON output can still be piped to other
tools.

For example, this resolves the `agent_blueprints` gateway and lists the agent
blueprints visible to your token:

```bash
parloa agent-blueprints list --format json
```

That lookup uses `https://api.parloa.com` unless `PARLOA_BASE_URL` or
`--base-url` names another control plane. The command is sent to the resolved
gateway.

```bash
parloa --base-url https://api.parloa.us agent-blueprints list
PARLOA_BASE_URL=https://api.parloa.us parloa agent-blueprints list
```

To pin the command to a specific host, export
`PARLOA_DISABLE_BASE_URL_RESOLUTION=1` and set that host. `true`, `yes`, and
`on` are also accepted.

```bash
PARLOA_DISABLE_BASE_URL_RESOLUTION=1 parloa --base-url https://de.stamp-gateway.parloa.com agent-blueprints list
PARLOA_DISABLE_BASE_URL_RESOLUTION=1 parloa agent-blueprints list
```

Resolution is skipped for help, `--schema`, `--spec`, utility commands
(`completion`, `man`, `errors`, `profiles`, `tenant-urls`), and `oauth`, so
`parloa oauth token` stays on the control plane. Resolved URLs must use `parloa.com`,
`parloa.us`, or a subdomain of either. If the lookup fails or
returns an unsafe URL, the command stops rather than sending the request to the
default host.

## Advanced

### Common flags

These flags are available on every operation:

| Flag | Description |
|------|-------------|
| `--dry-run` | Validate the request locally and print the HTTP request without sending it |
| `--json <JSON\|->` | Supply a request body as JSON (or `-` to read stdin) |
| `--params <JSON>` | Merge extra parameters as JSON (overrides individual flags) |
| `--format <json\|table\|yaml\|csv>` | Output format (default `json`) |
| `--output <PATH>` | Write binary responses to a file |
| `--base-url <URL>` | Control-plane URL for tenant gateway resolution |
| `--no-extract` | Print the full response body instead of the `x-fern-sdk-return-value` extraction |
| `--no-retry` | Disable retries declared by `x-fern-retries`, including network errors |
| `-q, --quiet` | Suppress stdout output on success (errors still go to stderr) |

Operations the spec describes how to page (via `x-fern-pagination` or a root `page_token` parameter) also accept:

| Flag | Description |
|------|-------------|
| `--page-all` | Auto-paginate and stream results as NDJSON |
| `--page-limit <N>` | Max pages to fetch when auto-paginating (default `10`) |
| `--page-delay <MS>` | Delay between page fetches in milliseconds (default `100`) |
| `--no-pager` | Disable the pager even on interactive terminals |

Operations the spec marks as streaming (via `x-fern-streaming`) also accept:

| Flag | Description |
|------|-------------|
| `--no-stream` | Buffer the streaming response and print it as a single value once complete |

### Environment variables

| Variable | Description |
|----------|-------------|
| `PARLOA_TOKEN` | Bearer access token from `parloa oauth token`. Used for API calls and for tenant gateway resolution. Overrides a token stored with `auth login` |
| `PARLOA_BASE_URL` | Control-plane URL for tenant gateway resolution. The resolved gateway replaces it before the command runs. Defaults to `https://api.parloa.com` |
| `PARLOA_DISABLE_BASE_URL_RESOLUTION=1` | Pin the command to `--base-url` or `PARLOA_BASE_URL` and skip tenant gateway resolution |
| `PARLOA_CA_BUNDLE` | Path to PEM file with extra trust roots (or `SSL_CERT_FILE`) |
| `PARLOA_INSECURE=1` | Skip TLS verification (debugging only) |
| `PARLOA_PROXY` | HTTP(S) proxy URL |
| `PARLOA_TIMEOUT_SECS` | Total request timeout in seconds |

Standard environment variables (`HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY` / `SSL_CERT_FILE`) are also honored.

### Output formats

Use the global `--format` flag to control output. Supported values: `json`, `table`, `yaml`, `csv`, `jsonl`, `raw`, `http`.

Without `--format`, output (including errors) is `table` when stdout is a terminal and `json` when it is piped or redirected — so scripts and agents get JSON by default. Pass `--human` to keep the interactive rendering when piping to a pager, and `--format json` to pin JSON in a terminal.

```bash
# Pipe JSON output through jq
parloa <resource> <method> --format json | jq

# Keep the human rendering even when piped
parloa <resource> <method> --human | less

# Machine-readable catalog of every operation (same as --schema)
parloa --help --format json | jq '.operations | length'
```

### Stale writes

A write with `--if-match` runs only if the resource still has that `ETag`. Read the `ETag` with `--format http`, which prints the status line and the response headers before the body:

```bash
etag=$(parloa skills getHangup --agent-blueprint-id "$AGB" --skill-id "$SKILL" --format http \
  | grep -i '^etag:' | cut -d' ' -f2- | tr -d '\r')

parloa skills updateHangup --agent-blueprint-id "$AGB" --skill-id "$SKILL" \
  --if-match "$etag" --body patch.json
```

When someone changed the resource since your read, the write is refused with `412` and the command exits non-zero: read it again, and repeat the write on the new state. Without `--if-match`, the last write wins.

### Shell completion

Generate shell completion scripts:

```bash
parloa completion <bash|zsh|fish|powershell>
```

## Attribution

Built on [fern-cli-sdk](https://github.com/fern-api/fern), Copyright Fern, licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

