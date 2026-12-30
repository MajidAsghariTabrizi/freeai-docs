# Use FreeAI with Free Best Router

[Free Best Router](https://github.com/MajidAsghariTabrizi/free-best-router) is a self-hosted, OpenAI-compatible router for free-tier models. FreeAI support is opt-in: the router ships with `providers.freeai.enabled` set to `false` in `config.json` and only creates the FreeAI adapter when that flag is `true` (merged in [PR #7](https://github.com/MajidAsghariTabrizi/free-best-router/pull/7); opt-in test in [PR #8](https://github.com/MajidAsghariTabrizi/free-best-router/pull/8)).

## Set up FreeAI in Free Best Router

1. Clone and install the router, without the FreeAI token in your environment. The project requires Node.js 22 or newer (`engines` in `package.json`); its only runtime dependency is `undici`. Installing runs normal npm package install scripts, so review the commit you check out. This guide targets commit `074bcad` (the revision tested here; at that commit FreeAI support is listed under `Unreleased` in the changelog):

   ```sh
   git clone https://github.com/MajidAsghariTabrizi/free-best-router.git
   cd free-best-router
   git checkout 074bcad4a6c016591b93995c79d0e0059c4116e7
   npm ci
   ```

2. [Create a FreeAI token](api.md) and load it into the environment of the router without writing it to history or committing it (or use your secret manager). In Bash (for example on macOS or Linux with bash; the `read -rsp` options are Bash-specific):

   ```sh
   read -rsp "FreeAI token: " FREEAI_API_KEY && export FREEAI_API_KEY
   ```

   In other shells (including zsh) use your secret manager or that shell's own non-echoing prompt to set `FREEAI_API_KEY`. The running router process receives this token and sends it to `https://www.freeai.com/api/v1`.

3. In `config.json`, inside the existing `providers` object, set `"enabled": true` in the existing `freeai` block (the shipped config has `"enabled": false`; leave `"baseUrl": "https://www.freeai.com/api/v1"`). This is a fragment of `providers`, not a complete file:

   ```jsonc
   // providers.freeai (fragment inside the "providers" object of config.json)
   "freeai": {
     "enabled": true,
     "baseUrl": "https://www.freeai.com/api/v1"
   }
   ```

   The shipped block also contains `"apiKeyEnv": "FREEAI_API_KEY"`; the adapter reads the environment variable named `FREEAI_API_KEY` directly (`src/index.mjs`), so that name is fixed.

4. Start the router and wait for `GET /health` to return `{"status":"ok","route":"free-best"}`. It listens on `http://127.0.0.1:4098` by default (`server.host` / `server.port` in `config.json`, overridable with `FREE_ROUTER_PORT`; README → Quick start):

   ```sh
   npm start
   ```

   In another terminal:

   ```sh
   curl http://127.0.0.1:4098/health
   ```

Without `FREEAI_API_KEY`, the adapter's `configured()` check (`providers/openai-compatible.mjs`) is false, so FreeAI is not routed. After discovery the router admits only `auto/coding:free`, `auto/chat:free` and `auto/reasoning:free` when the catalog entry has `free: true` (see `providers/freeai.mjs` and `test/freeai.test.mjs` in the router repository).

## Verify that FreeAI served the request

Send a request to the router's single model ID, `free-best`, and inspect the `x-free-router-model` response header (router README → "Response headers"):

```sh
curl -i http://127.0.0.1:4098/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"free-best","messages":[{"role":"user","content":"Reply with OK"}],"max_tokens":8}'
```

- If `x-free-router-model` is `freeai/auto/coding:free` (or another `freeai/auto/*:free` route), FreeAI served the request.
- If it names a different provider, another configured provider was selected or FreeAI failed over to it. A successful response alone does not prove FreeAI was used.

`GET http://127.0.0.1:4098/diagnostics` lists provider health, the ranked models and runtime stats (router README → "Diagnostics").

## Notes

- **Failover:** provider errors such as HTTP 429 or 5xx go through the router's failure classification and fallback logic (router README → "Features" and "Routing algorithm"). When no candidate can serve the request the router returns 502/429; the response may include `Retry-After` and/or `x-free-router-next-eligible` when the router can determine them (each header is set conditionally in `src/server.mjs`, so either can be absent; router README → "Response headers").
- **Session pinning:** requests carrying `x-free-router-session` are pinned to the route that last succeeded, honoured only while that route passes the normal filters (router README → "Session pinning"). FreeAI may choose a different underlying model between requests, so a pin holds the route, not a specific model.
- **Privacy:** the router README warns that some FreeAI upstream providers may train on prompts and links to [FreeAI's privacy page](https://www.freeai.com/privacy); check that page before sending data. The router labels FreeAI's data policy as `provider-dependent`. When the router falls back, prompts go to the other providers you configured.
- **Security:** the router does not authenticate inbound requests; keep it on `127.0.0.1` or a trusted network (router `SECURITY.md`).
- The router's compatibility label for FreeAI is **Mock-tested** (`test/freeai.test.mjs`, `test/freeai-optin.test.mjs`); no live FreeAI request is recorded in the router's documentation.
