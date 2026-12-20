<div align="center">
    <img src="assets/pwnhound.png" alt="PwnHound logo" width="120" style="margin-right: 1.5rem;" />

# Pwnhound

</div>

**We're building a hackbot: an autonomous AI agent that finds and proves security vulnerabilities.**

[pwnhound.io](https://pwnhound.io) · [Docs](https://pwnhound.io/docs) · MCP server

## What we do

Pwnhound is a security platform for bug bounty hunters and security teams. You point it at a target you're allowed to test. It maps the attack surface, tests it the way a skilled hacker would, and files a report for each vulnerability it confirms. The work that used to take hours of manual enumeration and probing now runs on its own, while you keep control over scope, approvals and what gets submitted.

## How it works

1. **You set the scope.** Import a bug bounty program's scope, or define your own targets and off-limits hosts. Every tool and every request is held to that scope.
2. **Recon runs on our own engines.** Fast Rust engines enumerate subdomains, resolve DNS, scan ports, probe HTTP services, fingerprint technologies, crawl, brute-force directories and watch JavaScript for changes.
3. **The Hackbot investigates.** An orchestrating agent hands work to specialist sub-agents. They send requests through a scope-enforcing interceptor, drive a real browser, catch out-of-band callbacks and chain small findings into real impact.
4. **Findings are confirmed before they reach you.** A vulnerability is filed only with request/response evidence and a reproducible proof of concept. You review it, triage it and generate a report ready to submit.
5. **It learns from your feedback.** Memories, constraints and reinforcements carry what you teach it into the next run.

## Use it from your own agent

The same recon and testing tools are available through our MCP server at `mcp.pwnhound.io`, so Claude Code, Codex and other MCP clients can use Pwnhound's engines directly.

## Built with

Rust (recon engines, interceptor, MCP server) · TypeScript, LangChain and LangGraph (Hackbot) · Next.js (web app) · Kubernetes, NATS and Postgres

## Responsible use

Pwnhound tests only targets you're authorised to test. Scope is enforced at every layer, not left to the model.

## Get in touch

[pwnhound.io](https://pwnhound.io) · [pwnhound.io/docs](https://pwnhound.io/docs) · [contact TBD]
