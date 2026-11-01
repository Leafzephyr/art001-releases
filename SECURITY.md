# Security

## Reporting a vulnerability

Please report security issues through GitHub's private vulnerability
reporting on the public release repository. Do not open a public issue for
an unfixed vulnerability. Do not include API keys, tokens, or personal data
in a report.

## Design boundaries

- **Keys never reach tools.** Tools call `host.models.*`; the shell's model
  gateway calls the local proxy. Tools run on a separate origin in the
  downloadable packages and cannot read the shell's storage.
- **Keys stay in the browser.** The local proxy is stateless and does not
  persist or log keys.
- **Local only.** The portable package binds the shell and tool origins to
  `127.0.0.1`, generates a random token at startup, and opens the system
  browser. It is not intended to be exposed to a LAN or the internet.
- **SSRF guard.** The model proxy blocks private, loopback, and link-local
  targets by default. Local model services require an explicit
  `ALLOW_PRIVATE_MODEL_TARGETS=1` opt-in.
- **Tool packages are signed.** Release packages include a public key used
  to verify the built-in tools and local catalog. The private signing key is
  never shipped.
- **Unsigned executables.** The Windows launcher and bundled runtime are not
  code-signed; Windows may show a SmartScreen warning. Verify the SHA-256
  checksums in the release notes/assets before running.

## Supported versions

Security fixes target the latest published release. Older release packages
may not receive fixes.
