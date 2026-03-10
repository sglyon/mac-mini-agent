# Listen Server Security Hardening

**Date:** 2026-03-09
**Status:** Ready for planning

## What We're Building

Security hardening for the Listen HTTP server (`apps/listen/main.py`) to protect against network-based attacks. The server currently accepts unauthenticated requests on all interfaces, which is the highest-risk finding from the security audit.

## Why This Approach

The system runs on a dedicated Mac Mini behind Tailscale VPN. Rather than full hardening of all 16 audit findings, we're focusing on the **HTTP API attack surface** — the only network-facing component. This gives maximum security improvement with minimal code changes (~50 lines).

Local attack surface items (temp files, shell injection, worker timeouts) are deprioritized because:
- Tailscale isolation means no untrusted local users
- The system is single-user by design
- These are lower severity when network access is controlled

## Key Decisions

1. **Authentication: Bearer token via env var**
   - `LISTEN_API_KEY` in `.env`, required as `Authorization: Bearer <key>` header
   - Direct CLI reads same env var and sends it automatically
   - If env var is unset, server refuses to start (fail closed)

2. **Bind address: Tailscale IP only**
   - `LISTEN_HOST` env var (e.g., `100.64.1.23`) replaces hardcoded `0.0.0.0`
   - Blocks both LAN exposure AND localhost CSRF attacks from browsers
   - `LISTEN_PORT` env var defaults to `7600`

3. **Input validation (low-effort additions)**
   - `job_id`: validate against `^[a-f0-9]{8}$` regex, reject path traversal
   - `prompt`: add `max_length=100_000` to Pydantic model

## Scope

### In scope
- Bearer token auth middleware on all endpoints
- Configurable bind host/port via env vars
- Direct CLI updated to send auth header
- job_id and prompt validation
- `.env.sample` updated with new vars

### Out of scope (for now)
- TLS (Tailscale handles encryption)
- Rate limiting (single-user system)
- CORS middleware (Tailscale IP binding prevents CSRF)
- Temp file hardening
- Shell injection fixes in drive
- Worker timeout
- Dependency pinning

## Open Questions

None — ready to proceed to planning.
