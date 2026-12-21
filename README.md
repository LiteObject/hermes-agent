# Hermes Agent via LiteLLM

Local deployment of [Hermes Agent](https://github.com/NousResearch/hermes-agent)
(`nousresearch/hermes-agent:latest`) with all LLM calls routed through a local
[LiteLLM](https://docs.litellm.ai/) proxy instead of calling providers directly.

> This repo contains only the deployment files (`docker-compose.yml`, this
> README). Hermes itself runs from the published Docker image; its state
> (`config.yaml`, keys, sessions) persists in `~/.hermes` on the host.

## How it works

```
Hermes (container) ──► http://host.docker.internal:4000/v1 ──► LiteLLM ──► Meta API
                     (OpenAI-compatible, provider: custom)     (meta/muse-ember-1.1)
```

Hermes treats LiteLLM as a generic OpenAI-compatible `custom` endpoint.
LiteLLM translates to the upstream provider (Meta Muse Ember here).

## Files

| File | Purpose |
|---|---|
| `docker-compose.yml` | Hermes container: `~/.hermes` → `/opt/data`, Webapp on `127.0.0.1:9120`, `host.docker.internal` for LiteLLM |
| `.env` (gitignored) | `LITELLM_API_KEY`, `META_API_KEY` — copy from `.env.example` |
| `~/.hermes/config.yaml` (host, not in repo) | `model.provider: custom`, `base_url: http://host.docker.internal:4000/v1`, `api_key: ${LITELLM_API_KEY}` |
| `LiteLLM/litellm_config.yaml` (sibling repo) | `muse-ember-1.1` → `meta/muse-ember-1.1` using `META_API_KEY` |

## Prerequisites

- Docker with Compose v2
- A running LiteLLM proxy on `http://localhost:4000` (UI: http://localhost:4000/ui/)
  with a `muse-ember-1.1` model configured, e.g. in `litellm_config.yaml`:

  ```yaml
  model_list:
    - model_name: muse-ember-1.1
      litellm_params:
        model: meta/muse-ember-1.1
        api_key: os.environ/META_API_KEY
  ```

  Models added in the LiteLLM UI (stored in DB, `STORE_MODEL_IN_DB=True`) also
  work — just use that `model_name` in `~/.hermes/config.yaml`.

## Setup

### 1. Configure `.env`

```powershell
Copy-Item .env.example .env   # then fill in real values
```

```dotenv
LITELLM_API_KEY=<scoped virtual key, see below>
META_API_KEY=<only needed for direct Meta calls, not via LiteLLM>
```

### 2. Create the scoped LiteLLM virtual key

Hermes uses a **scoped virtual key** named `hermes-agent`, not the master key:

- `models: ["muse-ember-1.1"]` only — other models return `403 key_model_access_denied`
- `max_budget: $10` per `30d`, `rpm_limit: 60`, `tpm_limit: 200000`
- Owned by user `hermes-agent` on team `agents` (enables shared Memory, below)

Create the team/user/key in the UI (http://localhost:4000/ui/ → Teams,
Internal Users, API Keys) or via API:

```powershell
$mk = "<LITELLM_MASTER_KEY>"
curl.exe -s -X POST http://localhost:4000/team/new -H "Authorization: Bearer $mk" -H "Content-Type: application/json" -d '{"team_alias":"agents","team_id":"agents","models":["muse-ember-1.1"],"max_budget":50,"budget_duration":"30d"}'
curl.exe -s -X POST http://localhost:4000/user/new -H "Authorization: Bearer $mk" -H "Content-Type: application/json" -d '{"user_id":"hermes-agent","user_email":"hermes-agent@localhost","user_role":"proxy_admin","team_id":"agents","teams":["agents"],"models":["muse-ember-1.1"],"max_budget":10,"budget_duration":"30d","auto_create_key":false}'
$body = @{ key_alias = "hermes-agent"; user_id = "hermes-agent"; team_id = "agents"; models = @("muse-ember-1.1"); max_budget = 10; budget_duration = "30d"; rpm_limit = 60; tpm_limit = 200000 } | ConvertTo-Json
curl.exe -s -X POST http://localhost:4000/key/generate -H "Authorization: Bearer $mk" -H "Content-Type: application/json" -d $body
```

> The user must be `proxy_admin` — this build rejects `internal_user` on
> `/v1/memory` with `401`. The key itself stays model/budget-scoped; do not
> hand Hermes the master key.

Put the returned key in `.env` as `LITELLM_API_KEY`. Rotate/revoke in the
UI, then update Hermes with:

```powershell
docker compose exec hermes-agent hermes config set LITELLM_API_KEY <new-key>
```

### 3. Configure Hermes (`~/.hermes/config.yaml`)

```yaml
model:
  default: muse-ember-1.1
  provider: custom
  base_url: http://host.docker.internal:4000/v1
  api_key: ${LITELLM_API_KEY}

providers:
  litellm:
    api: http://host.docker.internal:4000/v1
    key_env: LITELLM_API_KEY
    transport: chat_completions
    default_model: muse-ember-1.1
```

> The image sets `HERMES_HOME=/opt/data`, so `~/.hermes` must mount there
> (not `/root/.hermes`) — already handled in `docker-compose.yml`.

### 4. Start Hermes

```powershell
docker compose up -d
docker compose exec hermes-agent hermes doctor
docker compose exec hermes-agent hermes chat -q "Say hello in one sentence"
```

Inside the chat you can switch models with `/model custom:litellm:<model>`
or `/model custom:<model>`.

## Browser UI (Webapp)

Enable the gateway Webapp (binds `0.0.0.0:9120` in-container, published as
`127.0.0.1:9120` on the host):

```powershell
docker compose exec hermes-agent hermes webapp password --username admin --password-stdin
docker compose exec hermes-agent hermes webapp --host 0.0.0.0 --port 9120 --no-open
```

- **Open:** http://localhost:9120 — redirects to `/login` (sign-in required
  because the in-container bind is non-loopback)
- **Status:** `docker compose exec hermes-agent hermes webapp --status`
- **One-use link instead of password:** `hermes webapp --host 0.0.0.0 --port 9120 --no-open`

Terminal UI alternative: `docker compose exec -it hermes-agent hermes`
(add `--tui` for the newer TUI).

## Shared memory between agents

LiteLLM's Memory store (`/v1/memory`, UI → Agentic → Memory, Postgres-backed)
lets agents on the same team share key-value entries. Hermes' key is owned by
user `hermes-agent` on team `agents`, so any other agent key on that team/user
can read/write the same entries:

```powershell
# Write / read / list (from any agent with a team-scoped key)
curl.exe -s -X POST http://localhost:4000/v1/memory -H "Authorization: Bearer $LITELLM_API_KEY" -H "Content-Type: application/json" -d '{"key":"shared:playbook","value":"Deploy via docker compose up -d"}'
curl.exe -s http://localhost:4000/v1/memory/shared:playbook -H "Authorization: Bearer $LITELLM_API_KEY"
curl.exe -s "http://localhost:4000/v1/memory?key_prefix=shared:" -H "Authorization: Bearer $LITELLM_API_KEY"
```

Conventions: `shared:*` for team-wide notes, `user:*` per-user, `agent:*`
per-agent working memory. Entries are **not** auto-injected — fetch them and
include them in the system prompt (or a Hermes skill) to take effect.

## Talking to other agents (A2A via LiteLLM)

LiteLLM's Agent Gateway (UI → Agentic → Agents) registers external
[A2A](https://github.com/google/A2A) agents and invokes them through
`POST /a2a/{agent_id}` (JSON-RPC) or as a chat model (`a2a/<agent-name>`).
Hermes has no native A2A client, so it calls agents through LiteLLM using
its own scoped key — via the `litellm-a2a-agents` skill
(`~/.hermes/skills/devops/litellm-a2a-agents/`) or a model alias
(`/model echo-agent` → `a2a/echo-agent` on the `litellm` provider).

Prerequisites for a new agent:

1. The agent serves an A2A agent card at `/.well-known/agent.json`.
2. Register it: UI → Agentic → Agents → **Add New Agent**, or
   `POST /v1/agents` with `agent_name` + `agent_card_params` (`url`,
   `protocolVersion`).
3. Allow the model on **both** the key and its team, or calls fail with
   `403 key_model_access_denied` / `team_model_access_denied`:
   `models: ["muse-ember-1.1", "a2a/<agent-name>"]`.

Demo agent (`demo-a2a-agent/`, stdlib-only Python A2A 0.3 server answering
via `muse-ember-1.1`):

```powershell
Copy-Item demo-a2a-agent/.env.example demo-a2a-agent/.env   # fill DEMO_AGENT_API_KEY
docker compose -f demo-a2a-agent/docker-compose.yml up -d --build
# then ask Hermes: "Use the litellm-a2a-agents skill: ask echo-agent who it is"
```

> Hermes itself does not serve A2A, so other agents cannot call Hermes
> through the gateway without a custom adapter in front of Hermes'
> `api_server`. Hermes-to-Hermes messaging is built in via `hermes peer dm`.

## Local model (Unsloth GGUF via llama-server)

A locally served GGUF model can be used as an additional Hermes model through
the same LiteLLM proxy — no Hermes changes needed, just another `model_list`
entry. Example: Unsloth Studio's `llama-server` serving
`Muse-Glimmer-1.5-30B-GGUF` (IQ2_XXS) on the host at
`http://127.0.0.1:64454/v1` (OpenAI-compatible, `--api-key-file` auth,
`--jinja` chat template). LiteLLM reaches it via `host.docker.internal`:

```yaml
# LiteLLM/litellm_config.yaml
- model_name: muse-glimmer-local
  litellm_params:
    model: openai/unsloth/Muse-Glimmer-1.5-30B-GGUF
    api_base: http://host.docker.internal:64454/v1
    api_key: os.environ/LLAMA_SERVER_API_KEY   # llama-server key, in LiteLLM .env
```

Allow `muse-glimmer-local` on the Hermes key **and** team `agents`
(`POST /key/update`, `POST /team/update`), restart LiteLLM, then switch per
session — the default stays `muse-ember-1.1`:

```powershell
docker compose exec hermes-agent hermes chat -q "..." --provider custom:litellm -m muse-glimmer-local
# or in an interactive session:  /model custom:litellm:muse-glimmer-local
```

Verified: plain chat and tool calls (terminal tool execution) work through
this path. Caveats: the local server must be running (Unsloth Studio) and its
port/key are machine-specific; a 30B IQ2_XXS quant is noticeably weaker at
long multi-step tool chains than Muse Ember — good for offline/private
tasks, keep the cloud model as default for heavy agent work. To make the
local model the default instead, set `model.default: muse-glimmer-local` in
`~/.hermes/config.yaml`.

## Notes

- **Auxiliary tasks** (compression, titles, vision) default to the main model,
  so they also go through LiteLLM. Pin cheaper ones under `auxiliary:` in
  `config.yaml` if desired.
- **Alternative networking:** join the `litellm_default` Docker network and use
  `http://litellm:4000/v1` instead of `host.docker.internal`. The host-gateway
  approach above needs no network changes and works from any container.
- **Native Hermes install (no Docker):** use `http://localhost:4000/v1` as
  `base_url` in `~/.hermes/config.yaml` instead of `host.docker.internal`.
- **Adding more providers:** add entries to LiteLLM `model_list` (or via UI),
  then reference them by `model_name` in Hermes — no Hermes restart needed
  beyond a new session.

## Secret protection

`.gitignore` stops accidental commits, but `git add -f .env` overrides it.
Three layers prevent that:

1. **Local pre-commit hook** (`.githooks/pre-commit`) — blocks staged secret
   files (`.env*`, `auth.json`, `config.yaml`, `*.db*`, `webapp-password.txt`)
   and real key material in the diff, even if force-added. Install once per
   clone:

   ```powershell
   git config core.hooksPath .githooks
   ```

   Deliberate bypass only: `git commit --no-verify` (auditable in history).

2. **CI secret scan** (`.github/workflows/secret-scan.yml`) — fails push/PR
   checks if a secret file or real key ever lands on a branch, even if the
   local hook was bypassed. Make it required under
   **Settings → Branches → Require status checks → `secret-scan`** so it
   cannot be merged around.

3. **GitHub secret scanning + push protection** (enable in repo settings) —
   blocks pushes containing recognized provider keys server-side. If a secret
   ever lands, **rotate it immediately** — deleting the file does not remove
   it from history.

## Upstream

- Hermes Agent: https://github.com/NousResearch/hermes-agent ·
  Docs: https://hermesagent.com/docs/
- LiteLLM: https://docs.litellm.ai/
