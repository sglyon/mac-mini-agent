---
title: "feat: Add auth and bind address hardening to Listen server"
type: feat
date: 2026-03-09
---

# feat: Add auth and bind address hardening to Listen server

## Overview

Add bearer token authentication, configurable bind address, and input validation to the Listen HTTP server. This addresses the top security findings from the audit: unauthenticated RCE on all interfaces.

## Problem Statement

The Listen server at `apps/listen/main.py` binds to `0.0.0.0:7600` with zero authentication. Any device on the network can POST arbitrary prompts that execute with `--dangerously-skip-permissions`. The spec anticipated this: line 383 says "No auth -- First version is bare. Add API key header later."

## Proposed Solution

Three changes, all in the HTTP layer:

1. **Bearer token auth** via `LISTEN_API_KEY` env var, enforced on all endpoints
2. **Configurable bind** via `LISTEN_HOST` (default `127.0.0.1`) and `LISTEN_PORT` (default `7600`)
3. **Input validation** — job_id regex, prompt max length

## Technical Approach

### Phase 1: Server-side auth + bind + validation

#### 1.1 Auth dependency (`apps/listen/main.py`)

Add a FastAPI dependency that checks `Authorization: Bearer <key>` on every endpoint:

```python
# apps/listen/main.py
import os, secrets
from fastapi import Depends, HTTPException, Security
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

_API_KEY = os.environ.get("LISTEN_API_KEY", "")
security = HTTPBearer()

def verify_token(creds: HTTPAuthorizationCredentials = Security(security)) -> None:
    if not _API_KEY or not secrets.compare_digest(creds.credentials, _API_KEY):
        raise HTTPException(status_code=401, detail="Invalid or missing API key")
```

Apply via `app = FastAPI(dependencies=[Depends(verify_token)])` so no endpoint can skip it.

**Key design decisions:**
- Use `secrets.compare_digest` for timing-safe comparison (SpecFlow Gap 1)
- Fail-closed: if `LISTEN_API_KEY` is empty/unset, all requests get 401 (server still starts but rejects everything — this avoids a startup crash when the server is imported for testing)
- Add a startup check that logs a CRITICAL warning if the key is unset or shorter than 32 chars

#### 1.2 Startup validation (`apps/listen/main.py`)

```python
@app.on_event("startup")
def check_config():
    if not _API_KEY:
        import logging
        logging.critical("LISTEN_API_KEY is not set — all requests will be rejected")
    elif len(_API_KEY) < 32:
        import logging
        logging.warning("LISTEN_API_KEY is shorter than 32 chars — consider a stronger key")
```

Print bound address on startup: `f"Listening on {host}:{port} with auth {'enabled' if _API_KEY else 'DISABLED'}"`.

#### 1.3 Configurable bind (`apps/listen/main.py`)

Replace the hardcoded `uvicorn.run(app, host="0.0.0.0", port=7600)` with:

```python
if __name__ == "__main__":
    host = os.environ.get("LISTEN_HOST", "127.0.0.1")
    port = int(os.environ.get("LISTEN_PORT", "7600"))
    uvicorn.run(app, host=host, port=port)
```

Default to `127.0.0.1` (secure default). Users set `LISTEN_HOST=100.x.y.z` for Tailscale access.

#### 1.4 Input validation (`apps/listen/main.py`)

**job_id** — Use FastAPI `Path` annotation on both endpoints that take `job_id`:

```python
from fastapi import Path as PathParam

@app.get("/job/{job_id}", response_class=PlainTextResponse)
def get_job(job_id: str = PathParam(pattern=r"^[a-f0-9]{8}$")):
    ...

@app.delete("/job/{job_id}")
def stop_job(job_id: str = PathParam(pattern=r"^[a-f0-9]{8}$")):
    ...
```

This prevents path traversal uniformly via FastAPI's built-in validation (SpecFlow Gap 9, Question 4).

**prompt** — Add max_length to the Pydantic model:

```python
from pydantic import Field

class JobRequest(BaseModel):
    prompt: str = Field(..., max_length=100_000)
```

Note: the worker already writes the prompt to a temp file for tmux (`worker.py:101`), but `main.py:49` also passes it via `subprocess.Popen` argv. On macOS `ARG_MAX` is ~1MB so 100KB is safe, but if this becomes a concern later, main.py can switch to passing the prompt via a file reference instead (SpecFlow Gap 10).

### Phase 2: Client-side auth

#### 2.1 Auth in `client.py` (`apps/direct/client.py`)

Add a module-level helper that builds headers from the env var:

```python
# apps/direct/client.py
import os

def _auth_headers() -> dict:
    key = os.environ.get("LISTEN_API_KEY", "")
    if not key:
        raise RuntimeError(
            "LISTEN_API_KEY is not set. "
            "Set it in your .env or export it: export LISTEN_API_KEY=<key>"
        )
    return {"Authorization": f"Bearer {key}"}
```

Every `httpx` call passes `headers=_auth_headers()`. This handles the `latest_jobs` internal calls too (SpecFlow Gap 18).

The client fails closed with a clear error message before making any HTTP request (SpecFlow Question 3).

#### 2.2 Click CLI entrypoint (`apps/direct/main.py`)

The justfile's `set dotenv-load := true` makes env vars available when using `just send`. For direct `uv run` invocations, add dotenv loading in the CLI entrypoint:

```python
# apps/direct/main.py — at top of file
try:
    from dotenv import load_dotenv
    load_dotenv()
except ImportError:
    pass  # dotenv is optional; env vars can be set directly
```

Add `python-dotenv` as an optional dependency in `apps/direct/pyproject.toml`. This resolves SpecFlow Question 1.

### Phase 3: Config and docs updates

#### 3.1 `.env.sample`

Add new vars with a generation hint:

```
# Listen server auth (required)
# Generate with: python -c "import secrets; print(secrets.token_hex(32))"
LISTEN_API_KEY=

# Listen server bind address (default: 127.0.0.1)
# Set to your Tailscale IP for remote access, e.g. 100.64.1.23
LISTEN_HOST=
LISTEN_PORT=
```

#### 3.2 Installer commands

Update these files to include auth headers:

**`.claude/commands/install-agent-sandbox.md`** (line ~191):
- Change `curl -s http://localhost:7600/jobs` to `curl -s -H "Authorization: Bearer $LISTEN_API_KEY" http://$LISTEN_HOST:7600/jobs`

**`.claude/commands/install-engineer-devbox.md`** (line ~99):
- Change `curl -s -m 5 http://SANDBOX_HOST:7600/jobs` to include auth header
- Update any `just send` references to note `LISTEN_API_KEY` must be set

#### 3.3 Justfile

- The `AGENT_SANDBOX_URL` default stays as-is (client config) — document that it must match the server's `LISTEN_HOST:LISTEN_PORT`
- No recipe changes needed since dotenv-load already handles env vars

## Files to Modify

| File | Change |
|------|--------|
| `apps/listen/main.py` | Auth dependency, bind config, input validation, startup checks |
| `apps/direct/client.py` | Add `_auth_headers()`, pass headers on all requests |
| `apps/direct/main.py` | Add optional dotenv loading |
| `apps/direct/pyproject.toml` | Add optional `python-dotenv` dependency |
| `.env.sample` | Add `LISTEN_API_KEY`, `LISTEN_HOST`, `LISTEN_PORT` |
| `.claude/commands/install-agent-sandbox.md` | Update curl commands with auth |
| `.claude/commands/install-engineer-devbox.md` | Update curl/direct commands with auth |

## Acceptance Criteria

- [ ] All endpoints return 401 without valid bearer token
- [ ] All endpoints succeed with valid bearer token
- [ ] Server defaults to `127.0.0.1:7600` when env vars unset
- [ ] Server binds to custom host/port when `LISTEN_HOST`/`LISTEN_PORT` set
- [ ] Server logs CRITICAL warning if `LISTEN_API_KEY` is unset
- [ ] Server logs warning if `LISTEN_API_KEY` is shorter than 32 chars
- [ ] `job_id` with path traversal characters returns 422
- [ ] Prompt over 100K chars returns 422
- [ ] Direct CLI fails with clear error if `LISTEN_API_KEY` not set
- [ ] Direct CLI sends auth header on all requests including `latest` subcommand
- [ ] `.env.sample` documents all new vars with generation instructions
- [ ] Installer commands include auth headers

## Red Tests (Write First)

Tests that must FAIL before implementation begins:

### test_auth.py

```python
import httpx

BASE = "http://127.0.0.1:7600"

def test_no_auth_returns_401():
    """All endpoints reject requests without auth header."""
    r = httpx.post(f"{BASE}/job", json={"prompt": "test"})
    assert r.status_code == 401

def test_wrong_token_returns_401():
    """Wrong bearer token is rejected."""
    headers = {"Authorization": "Bearer wrong-key"}
    r = httpx.get(f"{BASE}/jobs", headers=headers)
    assert r.status_code == 401

def test_valid_token_succeeds():
    """Correct bearer token is accepted."""
    headers = {"Authorization": f"Bearer {os.environ['LISTEN_API_KEY']}"}
    r = httpx.get(f"{BASE}/jobs", headers=headers)
    assert r.status_code == 200

def test_job_id_path_traversal_rejected():
    """job_id with path traversal chars returns 422."""
    headers = {"Authorization": f"Bearer {os.environ['LISTEN_API_KEY']}"}
    r = httpx.get(f"{BASE}/job/../../etc", headers=headers)
    assert r.status_code == 422

def test_prompt_too_long_rejected():
    """Prompt over 100K chars returns 422."""
    headers = {"Authorization": f"Bearer {os.environ['LISTEN_API_KEY']}"}
    r = httpx.post(f"{BASE}/job", json={"prompt": "x" * 100_001}, headers=headers)
    assert r.status_code == 422
```

## Out of Scope

- TLS (Tailscale handles encryption)
- Rate limiting (single-user system behind VPN)
- CORS middleware (Tailscale IP binding prevents browser CSRF)
- Health check endpoint (not needed for single-user)
- Temp file hardening, shell injection fixes, worker timeout
- Prompt content sanitization (bearer token is the defense boundary; anyone with the key is trusted)

## Review Checkpoints

- [ ] **After Phase 1** (server changes): Run `/workflows:review` → fix findings → `/workflows:compound` non-trivial fixes
- [ ] **After Phase 2** (client changes): Run `/workflows:review` → fix findings
- [ ] **Before PR**: Final `/workflows:review` → all P1 findings resolved

## References

- Brainstorm: `docs/brainstorms/2026-03-09-listen-server-hardening-brainstorm.md`
- Design spec: `specs/listen-and-direct-init.md` (line 383: "Add API key header later")
- Security audit: conversation context (2026-03-09)
- FastAPI security docs: `fastapi.tiangolo.com/tutorial/security/`
