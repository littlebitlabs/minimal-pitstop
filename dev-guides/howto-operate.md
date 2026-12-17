# How to operate an installed stack

Goal: keep a running install healthy, back it up, change its licence, recover from a failed start, and remove it cleanly. Every command runs in the install folder.

## Is it healthy?

```bash
docker compose ps
```

One-shot services show `Exited (0)`; the rest show `Up`, and `caddy`, `minimal`, `resolver` and `relay` show `(healthy)` (`app` and `zitadel` have no health check by design). The real check is the tour:

```bash
docker compose run --rm tour
```

It signs in as the demo editor and reads a staff table (HTTP 200), repeats the call as the viewer (HTTP 403), and probes the MCP door (401 without a token). `Done.` and exit 0 is the verdict.

## Read the admin password again

The initial password is shown by the installer's **Reveal the initial password** (it must be changed at the first sign-in); to read it again:

```bash
docker compose run --rm admin-password
```

It dies at the first sign-in, which forces a change. If an AI agent runs your commands, do not let it print the password — have it write a file only you can read, and delete the file after you changed the password:

```bash
(umask 077; docker compose run --rm -T admin-password > admin-password.txt)
```

## Back up

```bash
umask 077 && docker compose run --rm -T backup > pitstop-backup.tar
```

The archive opens with a `MANIFEST` and `SHA256SUMS`, then the three database dumps and the stack's state. It holds **every secret** — encrypt it before it leaves the machine. Two keys nothing can recreate:

```bash
docker compose run --rm -T backup keys
```

Keep what it prints offline.

## Restore

Onto a fresh host carrying the same compose file, licence folder, `pitstop.yaml` and `.env`:

```bash
docker compose run --rm -T restore-state < pitstop-backup.tar
```

```bash
docker compose run --rm -T restore-data < pitstop-backup.tar
```

```bash
docker compose up -d --wait
```

**Restore only an archive you made yourself and kept private.** The checksums sit inside the archive, so they prove it was not damaged, not who made it: a doctored archive can carry gateway routes (code that runs in the gateway), a settings file the stack's scripts read as shell, and database set-up scripts, all of which run on your server. Keep archives where only you can read them, and never restore one that came from anywhere else.

## Replace the licence or the secret

A new key file from the portal goes over the old one, then one start with the new secret exported:

```bash
cp /path/to/NEW-KEY-FILE.json licence/licence.json
```

```bash
LICENSE_SECRET=… docker compose up -d --wait
```

No reset is needed; the first start stored the secret inside the stack, so afterwards `unset LICENSE_SECRET`.

## A failed start, and the clean retry

First see whether setup finished:

```bash
docker compose ps -a setup
```

- Not `Exited (0)`: fix the cause ([When something fails](reference-troubleshooting.md)) and run `docker compose up -d --wait` again. Nothing needs resetting.
- `Exited (0)`: setup is done; read the failing service's last lines (`docker compose logs --tail 20 <service>`), fix, `docker compose up -d --wait`. Only what changed is recreated, and no data is lost.

`docker compose down` (without `-v`) is also safe. Only `docker compose down -v` resets the fixed inputs — and deletes **all** data.

A host reboot needs nothing: Docker brings the stack back by itself.

## Check for organisations you did not create

The identity service of an install made with release 0.6.0 or earlier let anyone who could reach the sign-in address create an organisation of their own. Whoever owns one can register an app in it that asks for this project's audience and roles, and one sign-in by a user of your install through that app's link then gives the app a token with that user's access. From the release after 0.6.0 on, provisioning closes public organisation sign-up and answers 404 for the old sign-in pages, and `docker compose up -d` applies it to an install that already runs (the output names any other organisation it finds). To close it on a running install without waiting, and to see which organisations exist:

```bash
docker compose run --rm --no-deps -T --entrypoint sh provision -c '. /pub/endpoints; printf "Authorization: Bearer %s\n" "$(cat /pats/provisioner.pat)" > /tmp/h; z() { curl -sS -m 15 -H @/tmp/h -H "Host: $AUTH_HOST" -H "Content-Type: application/json" "$@"; }; z -X PUT -d "{\"disallowPublicOrgRegistration\":true}" http://zitadel:8080/admin/v1/restrictions >/dev/null; z http://zitadel:8080/admin/v1/restrictions; echo; z -X POST -d "{}" http://zitadel:8080/admin/v1/orgs/_search | jq -r ".result[] | .id + \"  \" + .name" | tr -cd "A-Za-z0-9 ._\n-"'
```

The first line printed must contain `"disallowPublicOrgRegistration":true`. The lines after it are your organisations, an id and a name each (names are shown with every unusual character removed): one, `pitstop`, is expected. The restriction stops new sign-ups only. An organisation that already exists stays until you remove it, so remove any you did not create: the identity console lists organisations, and the API call is `DELETE /management/v1/orgs/me` with the header `x-zitadel-orgid` set to that organisation's id, never the id of `pitstop`, which holds your users. Then list your Core access tokens (`GET /minimal/system/api/v1/access/token/all`) and suspend any you do not recognise. If an administrator may have signed in through a link from someone else, change the passwords of the databases registered in your project.

## Read the tool-call audit of the MCP doors

Every tool call through the three MCP doors (the local admin door, the management door at `mcp.<your host>`, the read-only data door at `mcp-data.<your host>`) is recorded: who called, with which client and agent, which tool, per session, with the outcome and the shapes of the arguments — never their values. The records stay inside the install, on their own volume, and are kept 180 days (set `PITSTOP_MCP_AUDIT_RETENTION_DAYS` in `.env` for a different number of days). Rollups and the raw lines, from the install folder:

```bash
docker compose exec -T mcp-audit mcp-audit report
```

```bash
docker compose exec -T mcp-audit mcp-audit tail -n 50
```

`report` takes `-since 2026-12-01` and `-door platform|data` to narrow. The receiver is reachable only by the three doors on an internal network: there is no public address and nothing to expose. If it is down, the doors keep working and drop their events until `docker compose up -d` brings it back. A client name in the records is what the client CLAIMED about itself — read it as a label, not as proof.

## Someone is locked out of sign-in

From this release an install locks a user after **3 wrong passwords** (or 3 wrong one-time codes) in a row. The lock stays until it is lifted, and the sign-in page then says only "Failed to authenticate": a locked user sees the same words as for a wrong password, even with the right one. When the locked user is your only admin, nobody can sign in to lift it, so it is lifted from the install folder, with the login name:

```bash
docker compose run --rm --no-deps --entrypoint sh provision /unlock-user.sh admin@pitstop.auth.localhost
```

It says whether the account was locked, lifts the lock and reads the state back. It finds the user by the exact login name (the full `name@domain` shown on the sign-in page) and changes nothing else. Another person's lock is lifted the same way, or by an admin in the identity console. Installs made before this release get the lockout at their next `docker compose up -d`.

## A person or a service account is closed: end their tokens too

A token Core made for someone outlives the credential that made it: deactivating a user or `svc-admin` stops new sign-ins, it does not end tokens they already made. To end **every** Core token of one owner, give the owner's id (the user's id in the identity console; an AI client's is `mcp:<name>`):

```bash
docker compose run --rm -T mcp-token --revoke-owner <owner id>
```

It prints how many it deleted, never a token. Workspace tokens (`mk_...`) are the resolver's: list and revoke them with `resolver token list` and `resolver token revoke`.

## A suspected leak

If a backup archive, a volume copy or the install folder may have reached someone else, assume they can use what was in it. The two long-lived access tokens of the identity service (the provisioner's, which can create users, grant roles and reset the admin, and the sign-in page's) were made at the first start to expire in 2099 and work from the internet. Replace both, then restart the sign-in page:

```bash
docker compose run --rm --no-deps -v pitstop_zitadel-pat-login:/pats-login -v pitstop_zitadel-pat-provisioner:/pats-provisioner --entrypoint sh provision /rotate-pats.sh
docker compose restart zitadel-login
```

(`pitstop_` is the Compose project name, `pitstop` whatever the folder is called; `docker volume ls` shows the two volumes if yours differs.) A new token is made for each, proved with one call, written over the file the stack reads, and only then are the older tokens deleted: a failure leaves the old ones as they were, and the old ones answer 401 afterwards. The new ones live 365 days (`... rotate-pats.sh 90` for 90): run it again before they end. Then:

- change the admin password and every demo credential you used, and end tokens you made (the sections above, and Studio's token list);
- take the machine's address off **Relay access** and replace the licence secret in the portal if the licence files were in the copy;
- read the identity console's audit trail for what the old tokens did while they were exposed: rotation cannot undo that.

Not covered by the command: the demo users' client secrets and the identity service's signing keys. A backup archive made before the rotation still holds the old tokens, now dead, and everything else the archive holds (database passwords, the encryption key): treat it as exposed.

## Uninstall

```bash
docker compose down -v
```

deletes all data, irrecoverably — back up first. Then delete the folder and run `docker image prune`. On a Hosted install, also remove the DNS records and the machine's entry under **Relay access** in the licence portal.

## Verify

- The tour ends with `Done.` and exit 0.
- `tar -tf pitstop-backup.tar | head -2` prints `MANIFEST` and `SHA256SUMS`.
- After a licence replacement, `docker compose ps` shows `relay` back to `(healthy)`.
