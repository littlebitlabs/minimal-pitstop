# How to administer your install over a secure tunnel

Goal: Minimal Studio on your own machine, connected straight to Core, without going through the public sign-in. The public address keeps working as before.

```mermaid
flowchart LR
  S[Studio on your machine] -->|SSH tunnel| H[server: 127.0.0.1:13145]
  H --> C[Core]
```

*The tunnel carries Studio to a port that only the server itself can reach.*

## Read this first: this connection asks for no password

- **Core believes whoever reaches its port.** A request that says it is `admin` is accepted, with or without the server key.
- So keep the port on `127.0.0.1`, use a server that only you can log in to, and close the port when you finish.
- Before you add a database of your own, [deactivate `svc-admin`](reference-roles-and-access.md#who-holds-what-after-an-install).

## 1. Open Core to the server only

On the server, in the install folder, save this as `docker-compose.override.yml`. If you already have that file, add the two lines to it.

```yaml
services:
  minimal:
    ports: ["127.0.0.1:13145:3045"]
```

```bash
docker compose up -d
```

```bash
docker compose port minimal 3045
```

It must answer `127.0.0.1:13145`. **Never leave out `127.0.0.1`:** the port would be open to your network, and a firewall such as `ufw` does not stop a port that Docker publishes.

## 2. Open the tunnel

On your own machine, and keep this window open:

```bash
ssh -L 13145:127.0.0.1:13145 you@your-server
```

If Minimal runs on your own computer, skip this step.

## 3. Get the server key

On the server. It prints the key, so treat what you see like a password:

```bash
docker run --rm -v pitstop_state:/v:ro alpine:3.20 cat /v/provision/server_key
```

`pitstop` is the Compose project name. Use yours if you set `COMPOSE_PROJECT_NAME`.

## 4. Connect Studio

1. Choose **Direct to Core**, then **I have a server key**.
2. Type `http://127.0.0.1:13145` as the **Server URL** and paste the key.
3. Open **Identity options**. **User ID** is your name: the activity log records exactly what you type. Leave **Roles** as `admin`. Make it `admin,schema` only when you will change tables, because **Schema Changes** is refused without `schema`.
4. Accept the terms if Studio asks, and press **Continue**.

   ![The Direct to Core form](images/tunnel-01-sign-in.png)

   *The key shows as dots. `john.doe` stands for your name.*

5. Paste the organization ID. It is `org_id` under `core` in `<your API address>/app/config/config.json`. Project and space are picked for you. Press **Open Studio**.

   ![Picking the workspace](images/tunnel-02-workspace.png)

   *Your install's organization, project and space.*

![The databases, over the direct connection](images/tunnel-03-databases.png)

*Signed in directly: the admin pages are open, with no authenticator step.*

## 5. Close the port

Delete the override file (or the two lines you added) and start again:

```bash
docker compose up -d
```

```bash
docker compose port minimal 3045
```

It must now answer `no port 3045/tcp for container …`.

## What was tried

Release 0.5.3 with Minimal Studio 0.193.1, all on one machine. The screenshots are from Studio's browser version. A tunnel between two machines and the desktop app have not been tried.
