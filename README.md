# MCP Server Pro Playbook

**25 topics** on building **Model Context Protocol servers** — the standard way to give AI agents tools, data, and prompts. Grounded in the **MCP 2026-07-28 spec** (stateless core, Streamable HTTP, elicitation & Multi-Round-Trip Requests, OAuth 2.1, MCP Apps & Tasks).

Every topic is taught five ways so it sticks:

- **What / Why / How** — a three-column breakdown so students *and* pros get the meaning
- **An ASCII diagram** — the idea drawn out visually
- **Two analogies** — a plain-life one and a second angle
- **Real code** — Python you can read and adapt
- **"In plain words"** — an 8th-grade-simple explanation of the same idea
- plus a **Do / Don't** and the **gotcha that bites in production**

🔗 **Live:** https://baluraut.github.io/mcp-server-playbook/

## What's inside

**Part I — Fundamentals (01–09):** what MCP is, the M×N problem, host/client/server roles, the three server primitives (tools/resources/prompts), client capabilities (sampling/roots/elicitation), JSON-RPC, capability negotiation, transports (Streamable HTTP), and the stateless core.

**Part II — Building a Server (10–18):** your first server in ~20 lines, designing tools, resources, prompts, sampling, elicitation & Multi-Round-Trip Requests, roots, building a client, and testing with the Inspector.

**Part III — Shipping Securely (19–25):** local vs remote, OAuth 2.1, the security model (tool poisoning & trust), least privilege & sandboxing, the Tasks extension for long-running work, publishing & the registry, and a **capstone server, end to end.**

Includes a **round-based quiz** (5 questions per round, 25 total) that **saves your progress in the browser** — come back anytime and continue.

## Companion

This is **Playbook 1 of 2**. Once your server exposes tools, build the agents that *use* them in the companion [Agentic AI Playbook](https://baluraut.github.io/agentic-ai-playbook/).

## View locally

Open `index.html` in a browser — single self-contained file, no build step.

## Publish (GitHub Pages)

Push to a repo named `mcp-server-playbook`, then **Settings → Pages → Source: `main` / root**.

---

Part of the [Backend Engineer's Field Library](https://baluraut.github.io/field-library/).
