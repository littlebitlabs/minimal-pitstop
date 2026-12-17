# How a Minimal install is put together

Four pictures of what `docker compose up` actually gives you, for anyone deciding whether to install or explaining the stack to a colleague. No step here is something you do — the install guides ([Local](install-local.md), [LAN](install-lan.md), [Hosted](install-hosted.md)) cover that.

## The whole picture

![The Pitstop architecture, left to right](images/pitstop-architecture.png)

*Follow a request left to right: your browser, API tools or AI assistant enter through Caddy — the only published ports — then the APISIX gateway, and reach Minimal Core only with a verified identity. The one outbound call is the licence check. The databases sit on a private network.*

## Tier by tier

![The same stack, top down, tier by tier](images/pitstop-architecture-tiers.png)

*The same stack top down. Only the edge tier can be reached from outside. The control tier (resolver and Zitadel) says who you are; the application tier (Core, the sample app, the relay) does the work; the data tier is private. Arrows between tiers are the only directions traffic flows.*

## What happens to one API call

![One API call, six steps](images/pitstop-request-flow.png)

*Every request walks the same six steps, and a bad one is refused at the earliest step that can see it is bad: forged identity headers die at the gateway, a bad token dies at the resolver, and a role without permission gets a clean 403 from Core. MCP calls from an AI assistant enter through the same gateway, which strips the same headers; their token is checked by Core itself, not by the resolver.*

## From nothing to running

![The install journey in five steps](images/pitstop-install-journey.png)

*What an install asks of you: a machine with Docker plus your licence, one file to download, one installer to click through. The first start narrates itself, and re-running it is safe.*

---

To go deeper: the install guides above, the [MCP guide for chat tools](mcp-chat-guide.md) and the [MCP developer guide](mcp-developer-guide.md).
