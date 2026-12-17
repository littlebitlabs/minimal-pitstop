# Reference: the REST API

Every registered table gets a REST API, governed by the caller's roles. This guide builds one real call from nothing — the address, the token, the query — and then gives the grammar. The examples run on a Local install with the CRM dataset; on LAN and Hosted only the addresses change (and LAN adds `--cacert pitstop-root.crt`).

## The address shape

A table read is:

```text
<api>/minimal/api/rest/auto/v1/<org_slug>/<project_slug>/pg/<schema>/<table>
```

The two slugs are published by your install, with no sign-in, at `<api>/app/config/config.json`:

```bash
curl -sS http://api.localhost/app/config/config.json
```

```json
{
  "org_slug": "acme",
  "project_slug": "crm",
  "project_id": "397826712638849027",
  "...": "..."
}
```

The sample datasets keep their tables in the schema `acme`, so CRM's `account` table is:

```text
http://api.localhost/minimal/api/rest/auto/v1/acme/crm/pg/acme/account
```

The API collection the installer offers (Postman, Bruno, Insomnia or OpenAPI) carries the exact address of every table in your dataset.

## A token

The API takes an OAuth2 bearer token from the install's own identity service. The demo service users exist for exactly this: the environment file from the installer's Ready screen — or, on the stack's machine, `docker compose run --rm -T postman-env` — carries their credentials and every address. With that file saved as `crm.postman_environment.json`:

```bash
jq -r '.values | map({(.key):.value}) | add | "user = " + ((.client_id+":"+.client_secret)|@json)' crm.postman_environment.json \
  | curl -sS -m 15 -K - http://auth.localhost/oauth/v2/token \
      -d grant_type=client_credentials \
      --data-urlencode "scope=openid profile urn:zitadel:iam:org:project:id:<project_id>:aud urn:zitadel:iam:org:projects:roles"
```

`<project_id>` is the `project_id` from `config.json` above. The answer carries `access_token`; the `jq | curl -K -` shape keeps the credentials out of your shell history and process list, which is how every secret should travel. The environment's `client_id`/`client_secret` are the editor; `client_id_viewer`/`client_secret_viewer` are the viewer.

An integration that cannot run this flow — an agent framework's HTTP tool, a cron script — uses a **workspace token** instead: one static `LB-Access-Token` header, minted and revoked by the operator. [Give an agent framework a static credential](howto-workspace-tokens.md) is the how-to (release 0.4.0+).

## The first read

With the token in a curl config file (again: never on the command line):

```bash
printf 'header = "Authorization: Bearer %s"\n' "$TOKEN" | curl -sS -m 15 -K - \
  "http://api.localhost/minimal/api/rest/auto/v1/acme/crm/pg/acme/account?fc=id,name&oy=id.as&ps=3&pg=0"
```

```json
[{"id":1,"name":"Borealis Freight"},{"id":2,"name":"Cinder Analytics"},{"id":3,"name":"Dunlin Hotels"}]
```

## The grammar

| Parameter | Meaning | Example |
|---|---|---|
| `fc` | the columns to return | `fc=id,name,stage_id,amount` |
| `<column>=<op>.<value>` | a filter | `id=eq.3` |
| `oy` | order | `oy=id.as` (ascending by `id`) |
| `ps`, `pg` | page size and page number — **mandatory** | `ps=3&pg=0` |

The same shape on the `opportunity` table:

```bash
"…/acme/crm/pg/acme/opportunity?fc=id,name,stage_id,amount&oy=id.as&ps=3&pg=0"
```

```json
[{"amount":6375.00,"id":1,"name":"Deal 1 — pilot","stage_id":1},
 {"amount":7750.00,"id":2,"name":"Deal 2 — expansion","stage_id":2},
 {"amount":9125.00,"id":3,"name":"Deal 3 — renewal","stage_id":3}]
```

## Writes

A write is a request against the same address — `POST` with a JSON array of rows to insert, `DELETE` with a filter — and the table's access class decides whether your role may make it ([who sees what](reference-roles-and-access.md)). On CRM, as the editor, this inserts one row into the working-class `opportunity` table (the body is a JSON array of complete rows: every column without a default is required, and `"id": null` lets the database pick the id):

```bash
printf 'header = "Authorization: Bearer %s"\n' "$TOKEN" | curl -sS -m 15 -K - \
  -X POST -H 'Content-Type: application/json' \
  "http://api.localhost/minimal/api/rest/auto/v1/acme/crm/pg/acme/opportunity" \
  -d '[{"id": null, "account_id": 1, "name": "REST test deal", "stage_id": 1, "amount": 1000, "currency": "EUR", "owner_email": "t@example.com", "close_on": "2027-01-31", "created_at": "2026-12-07 12:00:00"}]'
```

It answers:

```json
{"rows_affected": 1}
```

An install made before the sequence fix has the sample datasets' id sequences (every dataset except Acme) at 1, so `"id": null` is refused there with a duplicate key on `opportunity_pkey`; send an explicit unused `id` (for example 9001) instead.

The same insert as the viewer is refused:

```json
{"code":403,"status":"Forbidden","message":"insufficient permissions for this operation on this table, got [viewer]"}
```

and a `DELETE` is refused even for the editor, with `got [editor]`. A refusal names the role it judged, so a surprising 403 tells you which identity you actually sent.

## Who decides, and what Core is told

Every REST call passes the gateway, then the resolver, then Core. The design is described in [Inside the auth stack](https://littlebitlabs.github.io/agents-vs-databases/series/inside-the-auth-stack/) (7 December 2026); this is what it means on your install.

1. The gateway removes any identity header you send, and any credential written into the URL. Send credentials in headers only.
2. The resolver judges the credential. On refusal, Core never sees the request.
3. On success the gateway adds seven headers, and Core acts on them: `X-Org-ID`, `X-Project-ID`, `X-Space-ID`, `X-Feature-ID` (the workspace, from the resolver's own records, never from your token), `X-User-ID`, `X-User-Roles` and `X-User-Role` (the same value, kept for older tooling).

A refusal carries its name in the body. These are the ones you can meet:

| Status | Name | When |
|---|---|---|
| 401 | `no_credential` | no usable token in a header |
| 401 | `invalid_token` | a sign-in token that did not verify: signature, issuer, audience or expiry |
| 401 | `unknown_issuer` | a token from a provider the resolver is not configured for |
| 403 | `no_role_in_workspace` | a genuine token with no role here |
| 403 | `workspace_suspended` | the workspace was suspended with the resolver's command line |
| 401 | `token_never_issued`, `token_revoked`, `token_expired` | [workspace tokens](howto-workspace-tokens.md) |
| 429 | `rate_limited` | too many checks from one address (600 a minute unless changed), or too much workspace-token traffic |
| 503 | `verifier_unavailable`, `token_store_unavailable` | signing keys or the resolver's database could not be read. It refuses; it never lets the call through |

A `403` whose message names your role (`got [viewer]`) comes from Core instead: you signed in, but your role may not do that.

AI assistants use the [MCP door](../guides/mcp-developer-guide.md), which is checked differently: the gateway strips the same headers, and Core itself checks the MCP token.

## What else to know

- A burst well past the per-address rate limit at the edge is refused; back off and retry.
- Reads and writes beyond the Auto API — endpoints with their own SQL and Lua, open to agents — are Custom APIs, covered end to end in [Minimal over MCP](../guides/mcp-developer-guide.md#3-deploy-a-custom-api-and-call-it).
- Every call is subject to the same roles whatever the channel: the app, your code and an AI assistant hit the same wall in the same place.
