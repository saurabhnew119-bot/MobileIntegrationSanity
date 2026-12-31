# MobileIntegrationSanity: versions

What changed in each version, newest first. Each version is a Git tag.

## v0.2.0 (2026-12-31): Works when a port is taken

- If the proxy port is in use, the next free port is used instead of stopping with an error.
- The phone's proxy is set to, and cleared from, the port really in use.

## v0.1.0 (2026-12-01): First version

- Records an app's third-party API traffic on a real device and gives a PASS / FAIL verdict.
- Project guide and configuration template.
