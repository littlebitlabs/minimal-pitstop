# Give an agent framework a static credential (workspace tokens)

**Goal:** a Dify, Langflow, n8n, LangGraph or CrewAI integration — or a plain script — calls your Minimal's REST API with one fixed header, no OAuth flow. Release 0.4.0 and later.

**You need:** a running install, a shell in its folder (the machine that runs Docker), and a decision about the roles the integration gets — least privilege wins.

## Why this exists

The sign-in flow in [The REST API](reference-rest-api.md) mints a short-lived JWT per session. A framework's HTTP tool cannot do that dance; it sends the same headers every call. A **workspace token** is the credential for exactly that: minted once by you, verified on every request by the stack's own resolver, revocable in one command, and never stored anywhere in the clear — the stack keeps only its sha256 hash.

## Mint one

```bash
docker compose run --rm --no-deps resolver token mint --slug <your org slug> --roles viewer
```

The `mk_…` value prints **once**, alone on stdout (pipe it straight into a file with `umask 077` if a person should not see it). Choices at mint time:

- `--roles viewer|editor|admin` (CSV allowed) — the token's whole authority. It acts with these roles and nothing else; what each role may read or write is [the roles reference](reference-roles-and-access.md).
- `--expires 90d` is the default; `30d`, `12h`, or the explicit word `never` (discouraged).
- `--minted-by <id>` — stamped as the acting user on every request the token makes; use a real user id where writes should be attributable.

## Use it

One header, either spelling:

```text
LB-Access-Token: mk_…
Authorization: Bearer mk_…
```

```bash
curl -sS -H "LB-Access-Token: $(cat mk-token.txt)" \
  "https://api.<your name>/minimal/api/rest/auto/v1/<org>/<project>/pg/acme/<table>?ps=5&pg=0"
```

In a framework, paste the header into the HTTP tool's settings — that is the whole integration. `examples/tier2-token/` in the repository has a curl and a Python client with the token held server-side. Every downloadable API collection (Postman, Bruno, Insomnia, OpenAPI) ships with an **empty** `mk_token` variable and this mint command in its docs; nothing fills the variable for you, by design.

## Audit and revoke

```bash
docker compose run --rm --no-deps resolver token list   --slug <org slug>
docker compose run --rm --no-deps resolver token revoke --slug <org slug> --id <n>
```

`list` shows metadata only — never a value, never a hash. A revoked token refuses on its very next call.

## Read the refusals

The response body names the cause — read it before re-minting:

| Body | Meaning |
|---|---|
| `token_never_issued` | no such token for this workspace (typo, wrong install, or a Core-minted token — those use `/minimal-token/*`, not this path) |
| `token_expired` | past its `--expires`; mint a new one |
| `token_revoked` | someone revoked it; that is final |
| `no_role_in_workspace` | minted with no usable roles |
| `rate_limited` | over the per-minute budget (per workspace, or per client address) |
| `token_store_unavailable` | the `pg-resolver` database is unreachable; sign-in is unaffected |

## Service accounts instead

When the integration can do OAuth client-credentials, a Zitadel **machine user** is the richer alternative: a real identity, short-lived JWTs, roles from grants. Create the machine user (token type JWT), grant it a project role, and request the token with the scopes `urn:zitadel:iam:org:project:id:<project id>:aud` and `urn:zitadel:iam:org:projects:roles` — both are required, or the token carries no roles and every call answers 403. Humans on Entra, Okta or Google sign in through the identity service's federation templates; no Pitstop change is involved either way.
