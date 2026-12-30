# NEXVORA

NEXVORA is an owner-controlled browser automation and agent-integration project. The public repository contains the dashboard; the private `nexvora1` repository contains the browser engine, MCP service, deployment configuration, and security controls.

## Project components

- **Dashboard:** Persian RTL, responsive owner interface served through GitHub Pages.
- **Browser engine (private repository):** FastAPI + Playwright/Chromium with isolated browser contexts.
- **Approval queue:** Browser navigation and supported interactions are queued; owner approval is required before execution.
- **MCP service:** Streamable HTTP MCP endpoint with OAuth authorization-code flow and PKCE.
- **Durable records:** SQLite-backed agent, task, event, browser-action, and OAuth metadata.
- **Egress boundary:** Altare single-container profile routes browser egress through Squid and blocks private/reserved destinations.
- **Deployment:** GitHub Actions builds and smoke-tests the private GHCR image before publishing.

## Current development status

This project is under active development and is **not production-certified**. A successful frontend CI run validates JavaScript syntax and required static assets; it does not prove that the private backend, OAuth flow, browser egress, or Altare deployment is operational.

The dashboard can be viewed at:

https://abedrj2776-rgb.github.io/nexvora/

## Frontend development

The dashboard is a static HTML/CSS/JavaScript application. No build step is required.

A GitHub Actions workflow checks every inline JavaScript block with Node.js and verifies the manifest and service-worker assets.

## Backend and deployment

Backend source and deployment instructions are maintained in the private repository `abedrj2776-rgb/nexvora1`. The deployment guide is `docs/ALTARE_FREE_DEPLOYMENT.md` in that repository.

Expected private image:

`ghcr.io/abedrj2776-rgb/nexvora-browser:latest`

The GHCR package is intended to remain private. Altare requires private-registry credentials with `read:packages`. Never commit credentials or paste them into chat.

## Security model and limitations

- API and owner-approval credentials are separate.
- Agent credentials are issued and revoked independently.
- Browser navigation and interactions require explicit owner approval.
- Shell execution is not exposed as an MCP tool.
- The Altare profile is designed for one browser session and one public app slot.
- A static dashboard status is not proof of backend availability.
- Review OAuth, DNS/egress protections, persistent storage, and recovery behavior before production use.

## Deployment checklist

1. Confirm private backend CI passes its image build and container smoke tests.
2. Confirm the GHCR package exists and visibility is private.
3. Create the Altare Docker App with port `8080` and persistent `/data`.
4. Configure unique browser, operator, and owner OAuth secrets in Altare.
5. Set the exact public HTTPS base URL and allowed hostname assigned by Altare.
6. Verify `/health`, `/ready`, OAuth discovery, MCP connection, and owner approval flow.
7. Test restart persistence and confirm no secret values appear in logs or audit records.

Do not mark NEXVORA production-ready until all runtime checks pass.
