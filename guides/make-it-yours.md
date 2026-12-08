# Tutorial: make it yours — serve your own database

You will add your own PostgreSQL database to a running Minimal, decide who may read and change it, and call it from your own address. Allow about thirty minutes.

This was run on release 0.5.3 with Minimal Studio 0.193.1 and a LAN install. The screenshots show Studio in a browser; the desktop app has the same pages. The address at the top right of the screenshots belongs to the test setup, so yours will differ.

```mermaid
flowchart LR
  A[Your database] -->|add it in Projects| B[Minimal]
  B -->|index| C[tables]
  C -->|template| D[who may read and write]
  D --> E[your API]
```

*Your database stays where it is. Minimal connects to it and puts rules in front of it.*

## What you need

- A running install served over HTTPS: [LAN](install-lan.md) or [Hosted](install-hosted.md). Studio in a browser refuses a Local install ("The issuer is not a safe https URL"), and the desktop app on Local has not been tried.
- Minimal Studio, from its [releases page](https://github.com/littlebitlabs/minimal-studio/releases). Check the download against `SHA256SUMS.txt` and its signature, as the repository describes.
- A PostgreSQL database with its tables in the `public` schema, and a login for it. Tables in other schemas are not served.
- The database must be reachable **from the server**, so `localhost` will not work. For a database on the same Mac, use `host.docker.internal`. On Linux use the machine's network address (not tried).

## 1. Protect your data first

Do both before you add anything real.

1. **Switch off the demo administrator.** It can read the passwords of the databases you add. In the console (`https://auth.<your-name>/ui/console`): **Users → Service Accounts → svc-admin → Actions → Deactivate**. Do not delete it: a deactivated account stays off after a restart or an upgrade, while a deleted one can be created again by a later release. The tour still passes, and an Admin environment file you exported earlier stops working.

   ![svc-admin shown as inactive](images/make-yours-01-svc-admin.png)

   *The demo administrator, deactivated.*

2. **Know the default.** As soon as you add a database, every role, the demo viewer included, can **read** all its tables. Writing is locked. Step 5 closes reading too.

## 2. Turn on an authenticator

Studio locks its admin screens for a sign-in without a code ([its book, chapter 4](https://github.com/littlebitlabs/minimal-studio/blob/main/book/04-identities.md#when-the-admin-screens-are-locked)). In the console: your picture → your account → **Password and Security → Add Factor → Authenticator Application**. Scan the code, type the six digits, and sign in again.

![An authenticator listed as Ready](images/make-yours-02-authenticator.png)

*The factor is **Ready**. Keep the setup key somewhere safe: there are no backup codes.*

## 3. Add your database to the project

1. Open Studio, choose **Gateway**, type `https://api.<your-name>`, and sign in with your password and code.
2. Open **Projects**. Your install serves **one project**, so your database joins it. Studio can create other projects, but your sign-in cannot reach them.
3. On the project press **Add database**. Fill in the host, port, user, password and database name.
4. Wait for **The Core can open this connection**, then press **Add database**.

![The Add database window](images/make-yours-03-add-database.png)

*The connection is tried before anything is stored.*

![The project with two databases](images/make-yours-04-two-databases.png)

*Your database (`shop`) beside the sample (`acme`). To remove it later: **Edit connections → Remove**, leaving **Also delete the catalogue** unticked. Nothing in your database is deleted.*

## 4. Make new tables known

The tables that exist when you add the database are picked up at once. For a table you create later:

1. Open **Table Indexing** and choose your database under **Scan**.
2. Press **Scan again**, then **Select all new**, then **Index 1 table**.

![A new table waiting to be indexed](images/make-yours-05-index.png)

*`warehouse` is new. After indexing, every role can read it, although the page says it is created locked.*

You can also change tables from Studio: **Schema Changes**, choose your database, type the SQL, tick **Re-index the database afterwards**, and run it. It runs as the login you gave in step 3, and a table made this way starts fully locked.

![A table created from Studio](images/make-yours-06-schema-change.png)

*`CREATE TABLE` succeeded on your database. On the sample database the same statement is refused (`permission denied for schema public`), which is intended.*

## 5. Say who may do what

1. Open **Permission Templates → New template**. Give it a name and add roles to each verb. Here editors and admins may create, read and update, and only admins delete. Press **Save**.

   ![The new template](images/make-yours-07-template.png)

   *Empty cells are closed. The viewer is in none of them.*

2. Open **Table Governance** and choose your database in the box at the top.

   ![Table Governance before any template](images/make-yours-08-governance.png)

   *Freshly indexed tables say **serving reads only**.*

3. In your table's row choose the template. Press **Apply and unlock these** so writing opens for the roles in the template.
4. Press **Access** to check. AI assistants (MCP) and machine channels stay locked.

   ![The access panel](images/make-yours-09-access.png)

   *The four verbs are open to the template's roles only.*

## 6. Check it as two people

The address of a table is `https://api.<your-name>/minimal/api/rest/auto/v1/<org>/<project>/pg/<database>/<table>`. The part before the table is your **database name** (Minimal calls it "schema"), not `public`. Get a token as in [The REST API](../dev-guides/reference-rest-api.md#a-token).

| Call on `shop/customer_order` | Viewer | Editor | Admin |
|---|---|---|---|
| read | 403 | 200 | |
| add a row | 403 | 201 | |
| delete a row | | 403 | 200 |

*Blank cells were not tried.*

To add a row, send **every** column that cannot be empty, including `id` and columns that have a default, or the answer is `417 missing required fields`.

## 7. Write your own endpoint

1. Give the endpoint its own database login that can only do what it needs:

   ```sql
   create role shop_api login password '<a-long-password>';
   grant usage on schema public to shop_api;
   grant select on product, customer_order to shop_api;
   ```

2. In Studio, **Features → New Feature** (endpoints live in a feature), then **Custom API → Pick a workspace**, choose it and press **Apply**.
3. The editor is filled in with your identifiers. Set the rest and press **Validate**, then **Deploy**:

   ```yaml
   permission: [ admin, editor ]
   database:
     type: postgres
     name: "shop"
     username: shop_api
     password: "<a-long-password>"
   http:
     uri: units-sold
     method: get
     version: "1.0"
     input_type: json
   logic:
     - sql: |
         SELECT p.name AS product, SUM(o.quantity)::int AS units
         FROM customer_order o JOIN product p ON p.id = o.product_id
         GROUP BY p.name ORDER BY units DESC
   ```

   ![The definition, deployed](images/make-yours-10-custom-api.png)

   *The password line is hidden in this picture. The definition holds a real password: keep it out of exports.*

4. Choose the endpoint in the list, open **Try** and press **Try it**.

   ![The endpoint's answer](images/make-yours-11-try.png)

   *Your data, through your own endpoint.*

Your app calls `https://api.<your-name>/minimal/api/rest/v1/<org>/<project>/units-sold?version=1.0`. An editor gets `200` and a viewer gets `403`. For a script or an agent that cannot sign in, use a [workspace token](../dev-guides/howto-workspace-tokens.md).

## Check yourself

- The project lists your database, and **Databases** with **Probe each database** ticked answers **yes**.
- A viewer is refused on your table and an editor is not.
- `svc-admin` shows **Inactive**.

## What stays as it was

- The downloadable Postman, Bruno, Insomnia and OpenAPI files describe the sample only.
- The sample database and its app are untouched. Keep them.
- `docker compose down -v` erases your connection, templates and endpoints. Your own database is not part of the stack and is not touched.
