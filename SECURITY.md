# Security Policy

## Supported versions

Security fixes are applied to the latest release only.

## Reporting a vulnerability

Please do not report security vulnerabilities through public GitHub issues.

Report it privately through [GitHub Security Advisories](https://github.com/TheStreamCode/copilot-byok-switcher/security/advisories/new) on this repository. If GitHub reporting is unavailable, email [michael@mikesoft.it](mailto:michael@mikesoft.it). Include the affected version, impact, reproduction steps, and any suggested mitigation.

You can expect an initial acknowledgement within five business days and a status update within 30 days.

## Scope

In scope:

- credential exposure or leakage caused by this project;
- bypasses of the key-store permissions, credential redaction, or secret-stripping rules;
- command injection or privilege escalation in shipped code;
- credentials forwarded to an origin other than the configured provider.

Out of scope:

- vulnerabilities in GitHub Copilot CLI or a provider API, which must be reported upstream;
- custom provider configurations that the user wrote and controls;
- misconfiguration of the operating system or shell environment.

## How credentials are handled

**Provider keys.** They are read from environment variables or, if you opt in, from the local key store. In router mode the keys stay in the router's own process: they are attached to that provider's outgoing request and stripped from the environment handed to Copilot CLI, so the agent process never sees them. In `--native-byok` mode the CLI reads them from a temporary `providers.json` written by this tool: the directory and the file are made owner-only before the file is written, the session is aborted if that restriction fails, and the registry is passed through `COPILOT_PROVIDERS_CONFIG`. It is deleted on normal exit, on failure to start, and on SIGINT/SIGTERM/SIGHUP; a hard kill can leave it behind, so registries older than a week are swept at the next native session. In `--legacy` mode the selected credential is passed to Copilot itself, because that mode uses Copilot's built-in BYOK variables.

**The local key store.** `copilot-byok keys set` and the `/byok` command write to `~/.config/copilot-byok/keys.json` (`%APPDATA%\copilot-byok\keys.json` on Windows), created with mode `0600` and an owner-only ACL on Windows. **Keys stored there are plain text on disk**, protected by file permissions alone; if that does not fit your threat model, use environment variables, which always take precedence and are the default. The store is never created unless you use it. Keys are only accepted from an interactive prompt, never from command-line arguments or pipes, so they do not reach shell history or process listings.

**Your GitHub token.** In router mode Copilot's traffic passes through a local proxy, so the token flows through it in order to reach GitHub. It is never logged, never written to disk, and never sent anywhere other than the GitHub Copilot API. The router binds to `127.0.0.1` on an ephemeral port and exits with the session.

**Configuration files.** They name environment variables rather than holding secrets. Inline `apiKey` and `bearerToken` fields are rejected, as are secret-bearing model headers and credential-like URL query parameters. Review custom provider URLs before use and do not run untrusted configurations.

**Model catalog requests** (legacy mode) are made by the launcher itself; credentials are sent automatically only when the catalog and the API share the same origin. Cross-origin catalog authentication requires an explicit `modelsAuth` mode: `bearer`, `x-api-key`, or `api-key`; `true` remains a backward-compatible alias for `bearer`.

## The COPILOT_API_URL dependency

Router mode relies on `COPILOT_API_URL`, an environment variable that Copilot CLI honours but does not document. It repoints Copilot's API endpoint at the local router. This is worth stating plainly:

- Nothing is intercepted at the TLS level, no certificate authority is installed, and no system trust store is modified. Copilot talks in the clear to loopback, and the router opens its own ordinary HTTPS connection to GitHub.
- Requests that are not for a BYOK model are forwarded to GitHub unchanged.
- Because the variable is undocumented, a Copilot CLI update may change or remove it. If that happens the router stops receiving traffic; `--native-byok` uses the CLI's supported `providers.json` registry instead, and `--native` and `--legacy` also remain available.

## The shim

`copilot-byok shim install` writes a small `copilot` launcher into a per-user
directory and tells you to put that directory first on PATH. Nothing is done to
PATH automatically, and the original CLI is neither moved nor modified: the shim
simply runs earlier and hands the real path to the launcher. Removing it is
`copilot-byok shim uninstall` plus undoing the PATH change.

## Extension

The `/byok` command runs as a Copilot CLI extension, in its own process, and is installed only when you run `copilot-byok extension install`. It receives the ids of the providers configured through environment variables — never their values — so it can report their state.
