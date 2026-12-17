# Developer guide: Minimal over MCP

An AI assistant, or any client that speaks the Model Context Protocol, can use a running Minimal as a set of tools: it can deploy a Custom API, call it, read and change rows, build an app and read the audit trail. Every call is made as one identity, with that identity's roles, and every call is recorded.

This guide works through one install, the CRM dataset, from the first call to a finished app. Each step shows the request, the answer and, where data changes, the sample app in a browser before and after. The same steps ran unchanged on a Local install, on a LAN install and on a Hosted install. Only the address and, on LAN, the trusted certificate differ.

Before you start you need a running install ([local](install-local.md), [LAN](install-lan.md) or [Hosted](install-hosted.md)), its admin account and a shell on the machine that runs it.

```mermaid
sequenceDiagram
  participant C as MCP client
  participant G as Gateway
  participant M as Minimal
  C->>G: POST /minimal/mcp/rpc/v1 (token, session id)
  G->>M: the call
  M->>M: check token, roles, locks; record the turn
  M-->>C: the tool's answer as text
```

*A call from client to Minimal. Who you are comes from the token alone; no header you send can override it.*

## 1. Connect

An MCP token is minted by an admin and printed at mint; treat it like a password. (A caller can read its own token's full string again with `list_access_tokens` — no other identity ever can.) On the Ready screen press **Create a token**, or from the install folder:

```bash
docker compose run --rm -T mcp-token
```

The command prints the MCP address, a token and a session id. The token is named for its use, carries the admin role and lasts seven days. Put the two values in a file only you can read:

```text
LB-Access-Token: <token>
X-Session-Id: <session id>
Content-Type: application/json
Accept: application/json, text/event-stream
```

```bash
chmod 600 headers.txt
```

Keeping the headers in a file keeps the token out of your shell history and process list. The address is `http://api.localhost/minimal/mcp/rpc/v1` on a Local install and `https://api.<your-name>/minimal/mcp/rpc/v1` on LAN and Hosted. On LAN add `--cacert pitstop-root.crt` to every `curl` below, with the root certificate from [the LAN guide](install-lan.md).

List the tools:

```bash
curl -sS -H @headers.txt -X POST http://api.localhost/minimal/mcp/rpc/v1 \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```json
{"jsonrpc":"2.0","id":1,"result":{"ttlMs":60000,"cacheScope":"private","tools":[{"annotations":{"destructiveHint":false, ...
```

![tools/list](images/mcp-01-tools.png)

*The answer lists every tool — 116 of them on this release. Each has a description and an input schema; read both before you call it.*

Call a tool with `tools/call`. The answer is always the tool's own reply as text:

```bash
curl -sS -H @headers.txt -X POST http://api.localhost/minimal/mcp/rpc/v1 \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_org_details","arguments":{}}}'
```

```json
{"jsonrpc":"2.0","id":1,"result":{"content":[{"type":"text","text":"{\"abbreviation\":\"acme\", ...}"}]}}
```

In the rest of this guide a call is shown as the tool name and its `arguments`, and the answer as the text it returns.

![get_org_details](images/mcp-02-organisation.png)

*Your organisation, read with `get_org_details`.*

## 2. Find your identifiers

A Custom API names your organisation, project, space and user. Read them from your own audit trail: every row carries them.

```json
{"name":"read_my_audit_trail","arguments":{"page_size":4,"page_number":0}}
```

![The audit trail](images/mcp-33-audit.png)

*Each row names `org_id`, `project_id`, `space_id` and `user_id`, the call's URI and its status.*

On the CRM install they are `01JPITSTOPACMEORG000000000`, `01JPITSTOPACMEPEOPLE000000`, `01JPITSTOPACMEDEV000000000` and `mcp:claude` (the token's name).

## 3. Deploy a Custom API and call it

A Custom API is an endpoint you declare in one YAML document. It names the path, the roles that may call it, the database it talks to and the steps that run. Here is one that adds a deal.

```yaml
identifiers:
  org_id: 01JPITSTOPACMEORG000000000
  project_id: 01JPITSTOPACMEPEOPLE000000
  space_id: 01JPITSTOPACMEDEV000000000
  user_id: mcp:claude
  feature_id: crm
permission:
  - admin
http:
  method: POST
  uri: crm/new-deal
  version: "1"
  input_type: json
  output_type: json
logic:
  - sql: insert into opportunity (id, account_id, name, stage_id, amount, currency, owner_email, close_on, created_at) values ((select coalesce(max(id), 0) + 1 from opportunity), ?:account_id::int, ?:name, ?:stage_id::int, ?:amount::numeric, 'EUR', ?:owner_email, now()::date + 30, now()) returning id, name, stage_id, amount
config:
  rollback_version: "1"
  coalesce: false
  cache_result: false
database:
  type: postgres
  username: acme_api
  password: <api-password>
  name: acme
  machine:
    - host: pg-app
      port: "5432"
mcp:
  enabled: true
  mcp_roles:
    - admin
```

`acme_api` is a database login you make for your definitions — give it only what the endpoints need. (Writing the install's own registered login, `acme_core`, or no login at all, makes Minimal fill in the registration's credentials, and that needs a role in `schema_write_roles` — which this stack grants only to the first admin, so a plain admin token is refused 403.) From the install folder, generate a password into a file and create the login:

```bash
(umask 077; head -c 24 /dev/urandom | od -An -tx1 | tr -d ' \n' > api-password.txt)
```

```bash
docker compose exec -T pg-app psql -q -U acme_app -d acme <<SQL
CREATE ROLE acme_api LOGIN PASSWORD '$(cat api-password.txt)';
GRANT USAGE ON SCHEMA public TO acme_api;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO acme_api;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO acme_api;
SQL
```

The password is a secret: it lives in `api-password.txt` and in the document you deploy, nowhere else — keep both out of chat.

Send the document to `create_definition`. The endpoint is live when the call succeeds:

```json
{"name":"create_definition","arguments":{"document":"<the YAML above, as one string>"}}
```

```json
{"definition_id": "01M6E3CTZ8KAVWCWAAKBEMABGP", "final_url": "acme/crm/crm/new-deal"}
```

![create_definition](images/mcp-05-deploy-write-api.png)

*The document and the answer. The password is masked in the screenshot (taken on an earlier release: it still shows the registered login, which now needs `schema_write_roles`).*

`final_url` is the stored path: your project's prefix is put in front of the `uri` you wrote. `call_api` takes it, a method and a version. For `post` the `body` is the endpoint's input.

```json
{"name":"call_api","arguments":{"uri":"acme/crm/crm/new-deal","method":"post","version":"1","body":{"account_id":1,"name":"MCP demo deal","stage_id":1,"amount":"125000","owner_email":"demo@example.com"}}}
```

```json
[{"amount":125000,"id":41,"name":"MCP demo deal","stage_id":1}]
```

![call_api](images/mcp-06-call-write-api.png)

*The endpoint ran and returned the row it inserted.*

Open the sample app. Before the call it showed 40 deals; now it shows 41, and the new card is in **Prospect**.

![The app before](images/mcp-04-app-before.png)

*Before: **Pipeline.** with 40 deals.*

![The app after the insert](images/mcp-07-app-after-insert.png)

*After: the new card, outlined in the screenshot, in the **Prospect** column.*

The same call over the other two modes:

![call_api on a Hosted install](images/mcp-hosted-call-write-api.png)

*The call on the Hosted install, over HTTPS on the public domain.*

![call_api on a LAN install](images/mcp-lan-call-write-api.png)

*The call on the LAN install, with the stack's root certificate trusted.*

### What each section of the document does

- **identifiers** must name your own organisation, project, space and user exactly as your token resolves them; any other value is refused with 403. `feature_id` is stored as sent.
- **permission** lists the roles that may call the endpoint directly over REST.
- **mcp** opens the endpoint to agents. `call_api` admits a caller only when `mcp.enabled` is true and one of the caller's roles is in `mcp_roles`.
- **http** gives the method, the path, the version and the input and output types. A path and method are unique in a space; a second document on the same path and method is refused with 409.
- **logic** is an ordered list of steps. A step is `- sql: <one statement>` or `- lua: <name>` followed by `code:`. `?:name` takes the value of the input called `name`.
- **database** must name a database the project registered: the type and name must match a registration, and the hosts, pool size and timeouts are always the registration's (per-definition `timeout_secs`, `idle_timeout_secs`, `max_open_connections` and `max_idle_connections` are ignored, answered under `deprecated` and stripped from the stored document). With a username and password of your own login, anyone who may save definitions can deploy; naming the registered login, or none, needs a role in `schema_write_roles`.
- **identifiers**, **config** and the body types may be left out since Minimal 0.69.2: the definition is then saved as the caller's own, in the caller's space.

### Change and manage what is deployed

Move the deal to another stage with a second endpoint. `update_definition` replaces an existing document in full, so build it from the one you sent:

```json
{"name":"call_api","arguments":{"uri":"acme/crm/crm/move-deal","method":"post","version":"1","body":{"id":41,"stage_id":4}}}
```

```json
[{"id":41,"name":"MCP demo deal","stage_id":4}]
```

![The card moved to Negotiation](images/mcp-09-app-after-move.png)

*The app after the call: the card is in **Negotiation**.*

Replace the document, then call it again:

```json
{"name":"update_definition","arguments":{"document":"<the full YAML, with a changed query>"}}
```

![The card in Closed Won](images/mcp-14-app-after-update.png)

*After the replaced endpoint ran with `stage_id` 5, the card is in **Closed Won**.*

List what is deployed, filtered by tag if you like:

```json
{"name":"list_definitions","arguments":{"page_size":20,"page_number":0}}
```

![list_definitions](images/mcp-12-list-definitions.png)

*Each row gives the URI, method, version and definition id.*

### A step in Lua

A logic step can be Lua. This endpoint sums a query's rows:

```yaml
logic:
  - sql: select s.name as stage, count(o.id) as deals, coalesce(sum(o.amount), 0) as total from stage s left join opportunity o on o.stage_id = s.id group by s.id, s.name order by s.id
    omit: true
  - lua: summarise
    code: |
      function min_main()
        local deals, total = 0, 0
        for i = 1, #step_0 do deals = deals + step_0[i].deals; total = total + step_0[i].total end
        return { stages = #step_0, deals = deals, total = total }
      end
```

`omit: true` keeps that step's rows out of the answer. Later steps read earlier ones as `step_0`, `step_1`, and so on. The function is `min_main`; it takes no arguments and returns a table.

```json
{"deals":41,"stages":6,"total":1452500}
```

![The Lua endpoint](images/mcp-11-call-lua-api.png)

*The Lua endpoint's answer.*

### Refusals you should expect

| Call | Answer |
|---|---|
| `call_api` on an endpoint that needs an input you left out | `the API answered 424 Failed Dependency: … could not execute URI` |
| `call_api` on an endpoint whose `mcp.enabled` is false, after `patch_definition_attributes` closed it | `403 Forbidden … insufficient permissions for mcp …` |
| `create_definition` on a path and method already used | `409 Conflict`, `definition already exists` |
| `create_definition` with a document that does not compile | `400`, with the compiler's message, for example `identifier "feature_id" not found` |

## 4. Read and change rows with the Auto API

The Auto API is the generic row interface: `auto_read_rows`, `auto_insert_rows`, `auto_update_rows`, `auto_delete_rows`. Over MCP it is locked on every table at install time, so an assistant reaches your data only through endpoints you deployed. A call is refused:

```json
{"name":"auto_read_rows","arguments":{"type":"pg","schema":"acme","table":"opportunity","page_size":2,"page_number":0}}
```

```text
the API answered 403 Forbidden: {"code":403,"status":"Forbidden","message":"insufficient permissions for this operation on this table, got [admin]"}
```

![The refusal](images/mcp-03-locked-rows.png)

*An admin MCP session is refused: the table's lock and its permission template both have to allow the call.*

You can open one table on purpose. Two things gate a call: the table's **lock mask**, which says which operations are allowed on which channel, and the **permission template**, which says which roles may use them. Read the lock first:

```json
{"name":"get_table_lock_status","arguments":{"db_type":"postgres","schema":"acme","table":"note"}}
```

![The note table's lock status](images/mcp-15-auto-locked.png)

*On the `note` table every `mcp_*_locked` flag is true.*

Open the sample app's **Note** page for a baseline:

![The Note page before](images/mcp-16-notes-before.png)

*The **Note** page before any change.*

Create a template that gives `admin` the four MCP row operations, assign it to the table, and unlock the four operations:

```json
{"name":"create_permission_template","arguments":{"name":"guide-mcp-rows","description":"admin may use the row tools over MCP","auto_api_read_roles":"admin,editor,ops,power,viewer","auto_api_create_roles":"admin,editor","auto_api_update_roles":"admin,editor","auto_api_delete_roles":"admin","mcp_create_roles":"admin","mcp_read_roles":"admin","mcp_update_roles":"admin","mcp_delete_roles":"admin"}}
```

```json
{"name":"assign_table_permission","arguments":{"db_type":"postgres","schema":"acme","table":"note","template_id":"<the template_id from the answer>"}}
```

```json
{"name":"set_table_lock_mask","arguments":{"db_type":"postgres","schema":"acme","table":"note","mcp_create_locked":false,"mcp_read_locked":false,"mcp_update_locked":false,"mcp_delete_locked":false}}
```

![The template and the unlock](images/mcp-17-template-rows.png)

*The new template. The unlock is the call below it in the same run.*

![The four operations unlocked](images/mcp-18-unlock.png)

*The lock status after the unlock.*

Now the row tools work. Read, insert, update:

```json
{"name":"auto_read_rows","arguments":{"type":"pg","schema":"acme","table":"note","page_size":3,"page_number":0}}
```

![Rows read](images/mcp-19-read-rows.png)

*The first three notes.*

```json
{"name":"auto_insert_rows","arguments":{"type":"pg","schema":"acme","table":"note","rows":[{"id":1000,"opportunity_id":1,"body":"Written by an agent through MCP","written_by":"agent@example.com","created_at":"2026-11-02 12:00:00"}]}}
```

```json
{"rows_affected": 1}
```

![The insert](images/mcp-20-insert-row.png)

*One row inserted.*

![The Note page shows the new row](images/mcp-21-notes-after-insert.png)

*The **Note** page, searched for the new text, shows the row the assistant wrote.*

`set` is a list of `column.value` pairs and `query` says which rows: a key is a column and its value is `operator.operand`, here `eq.1000`.

```json
{"name":"auto_update_rows","arguments":{"type":"pg","schema":"acme","table":"note","set":"body.Edited by an agent through MCP","query":{"id":"eq.1000"}}}
```

![The update](images/mcp-22-update-row.png)

*One row updated.*

![The Note page shows the edit](images/mcp-23-notes-after-update.png)

*The edited text in the app.*

A delete is refused here, and not by the MCP lock. The `note` table is locked against deletes for every caller, over every channel:

```text
the API answered 403 Forbidden: {"code":403,"status":"Forbidden","message":"insufficient permissions for this operation on this table, got [admin]"}
```

![The delete refused](images/mcp-24-delete-refused.png)

*The table's own delete lock.*

That lock is the owner's decision. Lift it for the demonstration, delete, and see the row go:

```json
{"name":"set_table_lock_mask","arguments":{"db_type":"postgres","schema":"acme","table":"note","table_delete_locked":false}}
```

```json
{"name":"auto_delete_rows","arguments":{"type":"pg","schema":"acme","table":"note","query":{"id":"eq.1000"}}}
```

![The delete lock lifted](images/mcp-25-lift-delete-lock.png)

*The lock status with deletes allowed.*

![The delete](images/mcp-26-delete-row.png)

*One row deleted.*

![The Note page after the delete](images/mcp-27-notes-after-delete.png)

*The **Note** page is back to its original rows.*

A delete without a filter is refused, so a whole table cannot be emptied by accident:

```text
the API answered 417 Expectation Failed: {"code":417,"status":"Expectation Failed","message":"unable to perform delete","details":"a valid SQL statement could not be formed reason: blanket delete detected, rejecting request"}
```

### Put the table back

Restore every lock flag to its first value, assign the original template back and delete yours. The first `get_table_lock_status` is your reference: afterwards its `lock_mask` and `permission_template_id` must match.

![The table as it was](images/mcp-28-restored.png)

*After the restore the lock mask and template equal the first reading.*

## 5. Build an app

An app in Minimal is a catalogue entry. Its `app_info` is free-form, base64-encoded, and is handed back as HTML. An assistant can therefore read live data through a Custom API, write a page and store it.

1. Deploy a read endpoint for the data (`crm/stage-summary`: deals and value per stage) and call it.
2. Build a page from the answer and create the app. `is_public` lets `render_app` serve it to any caller who can read the project.

```json
{"name":"create_apps","arguments":{"apps":[{"app_id":"01JGUIDEAPP0000000000PIPE1","name":"Pipeline by stage","kind":"dashboard","description":"Deals and value per stage, built over MCP","creator_type":"human","is_public":true,"shared":true,"app_info":"<the page, base64-encoded>"}]}}
```

```json
{"rows_affected": 1}
```

![create_apps](images/mcp-30-create-app.png)

*The app registered. The answer is a count; send your own `app_id` if you need it back.*

3. Render it and save the answer as an HTML file:

```json
{"name":"render_app","arguments":{"app_id":"01JGUIDEAPP0000000000PIPE1"}}
```

![render_app](images/mcp-31-render-app.png)

*The stored page, returned as text.*

4. Open the file in a browser:

![The app built over MCP](images/mcp-32-built-app.png)

*The page the assistant built from live data: deals and value per stage.*

![The same app from a Hosted install](images/mcp-hosted-built-app.png)

*The same steps on the Hosted install.*

## 6. Tokens, sessions and the audit trail

`create_access_token` mints a token for another client. Its roles must be a subset of yours, and `key_type` is four characters in create, read, update, delete order: a letter where the operation is allowed and `-` where it is not.

```json
{"name":"create_access_token","arguments":{"name":"guide-reader","roles":"admin","key_type":"-r--","token_type":"mcp","expires_in_days":1}}
```

![A token minted](images/mcp-29-mint-token.png)

*The answer carries the new token once; it is masked in the screenshot. `list_access_tokens` and `delete_access_token` list and revoke.*

Every call you make is recorded to your session, and `read_my_audit_trail` shows the trail, as in section 2. Deleting what you deployed is part of the loop: `delete_definition`, `delete_app` and `delete_lua_module` remove their objects.

## 7. The external MCP doors (OAuth, and one local)

Besides the built-in listener above (token in the `LB-Access-Token` header), every install
also runs the standalone `minimal-mcp` server in three fixed roles:

| Door | Address | Sign-in | Toolset |
|---|---|---|---|
| Management | `https://mcp.<your auth host without the auth. prefix>/mcp` | OAuth (this install's identity service) | the full management toolset, as the signed-in user |
| Data, read-only | `https://mcp-data.…/mcp` | OAuth | one read tool per table whose governance opens MCP read (the dataset's shipped permissions decide the starting list; none exposed = zero tools, still healthy) |
| Local | `http://127.0.0.1:3100/mcp` on the box itself | none — admin | the management toolset |

What an OAuth client needs (all verified against a live install):

- Discovery is standard: `GET /.well-known/oauth-protected-resource` on either door names the
  door itself and the install's identity service (RFC 9728), so an MCP client that speaks
  OAuth finds the sign-in on its own. The install registers a connector client (`mcp-claude`)
  whose callback is `https://claude.ai/api/mcp/auth_callback`; connecting from claude.ai needs
  a Hosted install the internet can reach.
- A token must be minted with the scopes the doors advertise — the project audience scope,
  `urn:zitadel:iam:org:projects:roles` and `urn:zitadel:iam:user:resourceowner`. Without the
  last one the token names no organisation and is refused: the doors accept tokens from this
  install's own organisation only.
- Identity comes from the token alone. The install writes it (as user metadata that the token
  action copies into claims) for the three demo users and the first admin. A token without
  that identity authenticates but owns nothing: every call that needs context is refused, and
  identity arguments in a tool call cannot stand in for it. Forged identity headers without a
  token are 401.
- The local door exists only on the machine's own loopback (`127.0.0.1:3100`, port overridable
  with `PITSTOP_MCP_PORT` in `./.env`). It is the box owner's door — never publish that port.

The data door is the OAuth read-only path the built-in listener does not offer: expose a table
in governance (section 4 of the how-to on access control) and it appears as a typed, GET-only
tool on `mcp-data.…` within five minutes (the exposure list refreshes every 300 seconds; a new
MCP session after that sees the tool).

Every tool call through these three doors is recorded inside the install: who called, with
which client and agent, which tool, per session, with the outcome and the shapes of the
arguments — never their values. The records never leave the install; whoever runs it reads
them with `docker compose exec -T mcp-audit mcp-audit report` (the operate guide has the
details and the retention setting).

## Check yourself

- `tools/list` answers with 116 tools.
- A `create_definition` on a path that exists answers `409 Conflict`; a document without `feature_id` answers `400`.
- After the `crm/new-deal` call the app shows 41 deals; after you delete the row it is 40 again.
- `auto_read_rows` on a locked table is refused with `403`; after you unlock it and assign a template that names your role, it answers with rows.
- After section 4's restore, `get_table_lock_status` returns the same `lock_mask` and template as at the start.
- `render_app` returns HTML for an app whose `is_public` is true.

## Limits

- Deployed endpoints and apps live in the install's definition store. They are not part of the data tables, and `docker compose down -v` erases them with the rest.
- A token's secret is printed at mint, and `list_access_tokens` returns the caller's own token strings again — another identity never sees them. Revoke a token with `delete_access_token`, or with `docker compose run --rm -T mcp-token --revoke <token id>`.
- Switching MCP off removes the listener: with `mcp: false` in `pitstop.yaml`, or `PITSTOP_MCP=false`, every token is refused (the gateway still answers, with `401`).
