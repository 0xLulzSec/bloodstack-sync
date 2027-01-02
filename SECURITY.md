# Security Policy

`bloodstack-sync` (`bloodstack_sync`) — Local-first sync engine in pure Blood: operation log, vector and Lamport clocks, last-writer-wins with tombstones, offline outbox, conflict detection, and a JSON sync protocol.

This package follows the
[Bloodstack umbrella security policy](https://github.com/0xLulzSec/bloodstack/blob/main/SECURITY.md).
Where this file is stricter, this file wins for this package.

Blood is early pre-alpha, and this package inherits that reality.
This package uses Blood's `std.crypto` (SHA-256 checksums and
Ed25519 batch signing), and no TLS. That cryptography is unaudited
upstream; nothing here is audited or certified. A SHA-256 state
checksum detects corruption, not tampering by someone who can
rewrite the state.
Do not treat a green test or lint result from this package as a
security audit of your own code.

## Reporting a vulnerability

**Do not open a public issue for a security vulnerability.**

Report it privately through GitHub private vulnerability reporting
for this repository:
<https://github.com/0xLulzSec/bloodstack-sync/security/advisories/new>
or by email to <anonymous@rebirth666.com>.

A useful report includes:

- the package name and exact version, and the Blood toolchain version
  (`blood --version`);
- the affected component and the security property that fails;
- a minimal reproduction: code, configuration, and steps;
- the impact you observed, and the conditions needed to trigger it.

Please do not include real credentials, tokens, or private data from
third parties. Redact secrets and use synthetic values.

## Responsible disclosure

- Coordinated-disclosure window: **90 days** from the private report,
  or until a fix is released, whichever comes first. If a fix needs
  longer, maintainers will say so in the private thread and agree a
  new date with the reporter.
- Do not access, modify, or exfiltrate data that is not yours while
  testing. Test against your own installation and your own data.
- Do not run denial-of-service tests against infrastructure you do
  not own.
- Good-faith reporters are credited in the advisory and changelog,
  unless they ask not to be named.
- There is currently **no paid bug-bounty program**.

## What to expect from maintainers

Targets for an independently maintained project, not an SLA:

| Step | Target |
|---|---|
| Acknowledge a private report | within 7 days |
| Confirm or dispute the issue, with reasoning | within 14 days |
| Fix released, or a dated plan shared with the reporter | within 90 days |
| Public advisory with the fix | together with the fixed release |

## Supported versions

| Scope | Supported |
|---|---|
| This package | The **latest released version**, on the Blood toolchain version stated in its release notes. |
| Older releases | **Not supported.** Security fixes land in a new release; upgrade to the latest. |
| Unreleased branches and forks | Not supported. |
| Before the first tag | Only the current `main`; no version is labeled shipped. |
| Blood itself | Upstream — report toolchain vulnerabilities to the Blood project. |

## Declared surface

- Capabilities (`caps`): none in the manifest (`caps: []`) — `Replica.save`/`load` declare
  `needs { std.sys.Fs }` at the function level for the caller to
  grant, scoped to the state path (and its `.bak`) the caller names
- FFI / native bridges: none
- Dependencies: none (`deps: []`)
- External services / data leaving the machine: none of its own — the package owns no socket; sync batches are
  JSON documents the caller moves over its own transport

Merging a remote batch is trusting its author. Where replicas are
not mutually trusted, require Ed25519-signed batches verified
against pinned trusted keys for the claimed actor, and drop batches
that fail verification before merge; unsigned batches from an
untrusted transport can spoof actors and resurrect tombstoned data.
Seeds are the caller's to generate, store, and rotate, and exported
replica state must be treated as containing the user's data.

Anything beyond this declared surface is a defect; report it as above.

## Scope

In scope: this package's code and its published release artifacts.
Out of scope: the Blood toolchain itself (report upstream),
third-party services this package merely connects to, and
vulnerabilities that require an attacker to already control the
machine, the deployment environment, or the application's own
secrets. When in doubt, report privately and let maintainers triage.
