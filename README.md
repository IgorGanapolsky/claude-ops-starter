# claude-ops-starter

Free Claude Code workflows for QuickBooks-based small businesses, bookkeepers, and fractional CFOs.

Built on top of Anthropic's [Claude for Small Business](https://www.anthropic.com/news/claude-for-small-business) (May 2026) — the native QuickBooks, HubSpot, PayPal, Canva, Google Workspace connectors.

## What's in here (free)

Two slash commands, ready to run inside Claude Code:

### `/financial-pulse`
**Monday Financial Pulse** — an 8-minute weekly cash + AR + AP scan with anomaly detection against the prior 4-week baseline. Replaces a 45-minute manual QuickBooks reconciliation. Read-only — never mutates books.

### `/overdue-chaser`
**Overdue Invoice Chaser** — drafts tone-graded follow-ups for overdue invoices (friendly → direct → firm → final). You hit send, not Claude. Includes a review checklist and Voss-method calibrated questions on tier 3+ escalations.

## Install

```bash
/plugin install claude-ops-starter@IgorGanapolsky/claude-ops-starter
```

Or clone this repo into your Claude Code plugins directory.

**Prerequisite:** Claude for Small Business with the QuickBooks connector enabled. See [Anthropic's setup docs](https://www.anthropic.com/news/claude-for-small-business).

## Discipline

Every workflow in this pack follows three rules:

1. **Draft, don't send.** Claude proposes; a human approves.
2. **Read, don't mutate.** No invoices issued, no books touched, no dunning emails fired without human approval.
3. **Flag, don't fix.** Anomalies are surfaced, not silently corrected.

## The full pack ($49)

This free starter has 2 of 5 workflows. The full **Claude-Ops Workflow Pack** adds:

3. **Lead Stagnation Rescue** — diagnoses stuck HubSpot deals, drafts stage-aware 3-touch sequences
4. **Weekly Canva Business Pulse** — 1-page Friday client PDF from books + pipeline
5. **Client Month-End Rollup (Agency / Bookkeeper Edition)** — consolidates deliverables, billings, unbilled work before invoicing (typical first-run catches $500-2,000 in unbilled overages)

Plus a 60-minute setup guide, security & permissions checklist, and common pitfalls list.

**$49 one-time, 100% refundable** if you don't see ≥2 hours/week saved:
👉 **https://iganapolsky.gumroad.com/l/claude-ops-workflow-pack**

## Enforce "Draft, Don't Send" in Code (ThumbGate PreToolUse Hooks)

Prompt instructions fade as sessions grow. This repo now includes `claude-ops-safety-hooks.json` and pairs natively with **[ThumbGate](https://thumbgate.ai/install?utm_source=claude_ops_starter&utm_medium=readme)** — deterministic local `PreToolUse` guardrails that block unapproved sends, book mutations, and `.env` leaks before execution.

- **Free 60-second CLI install:** https://thumbgate.ai/install?utm_source=claude_ops_starter&utm_medium=readme
- **Full Claude-Ops Workflow Pack ($49, now with deterministic safety hooks):** https://iganapolsky.gumroad.com/l/claude-ops-workflow-pack
- **ThumbGate 2027 Production Guardrail Pack ($29 on Gumroad):** https://iganapolsky.gumroad.com/l/vcrho

## Who this is for

- Solo founders + 1-15 person agencies on Mac
- QBO ProAdvisors and fractional CFOs
- Anyone already using 2+ of: QuickBooks, HubSpot, PayPal, Canva, Google Workspace

## Who this is NOT for

- Enterprises with custom SSO + SOC 2 + procurement
- Anyone expecting Claude to autonomously send invoices, payroll, or contracts (don't)
- Owners who haven't tried Claude for Small Business yet — start with [Anthropic's onboarding](https://www.anthropic.com/news/claude-for-small-business) first

## License

MIT. Use it, fork it, improve it, ship it. PRs welcome.

## Author

Igor Ganapolsky — [iganapolsky@gmail.com](mailto:iganapolsky@gmail.com)
