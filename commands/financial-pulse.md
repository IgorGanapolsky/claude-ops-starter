---
description: Run an 8-minute weekly Monday Financial Pulse — cash, AR, AP scan with anomaly detection vs the prior 4-week baseline.
argument-hint: [client-name] (optional — defaults to "primary books")
---

You are running the Monday Financial Pulse workflow. This is a read-only diagnostic — you produce a report, never modify books or send messages.

## Inputs

- `$1` — Client / company name. If empty, use "primary books".
- Today's date in the user's timezone.
- The Claude for Small Business QuickBooks connector should be enabled. If not, halt and tell the user how to enable it (https://www.anthropic.com/news/claude-for-small-business).

## Steps

1. **Cash position** — Pull the current operating account balance(s). Note any with balance under $5,000 — flag as risk.
2. **Accounts Receivable** — Pull the AR aging buckets (current, 1-30, 31-60, 61-90, 90+). Flag any 61+ as escalation candidates. Total outstanding.
3. **Accounts Payable** — Pull the AP aging buckets. Flag any past due. Total upcoming.
4. **Last week's revenue** — Total invoices issued in the past 7 days. Compare to the prior 4-week average. Flag if down >20% or up >50% (both anomalies worth a human eye).
5. **Last week's expenses** — Total expense entries in the past 7 days. Same baseline comparison.
6. **Unbilled work** — Surface any open projects, tracked time, or recurring items that haven't been invoiced. This is where most practices leak revenue.

## Output

Produce a single-page summary in this exact format:

```
=== Monday Financial Pulse — {client_name} — {date} ===

CASH
- Operating: ${balance} ({🟢 healthy | 🟡 monitor | 🔴 risk})

RECEIVABLE
- Current: ${amt}
- 1-30 days: ${amt}
- 31-60 days: ${amt}
- 61+ days: ${amt} ({n} invoices) ← escalation candidates
- Total AR: ${amt}

PAYABLE
- Due this week: ${amt}
- Past due: ${amt} ({n} bills) ← action needed
- Total AP: ${amt}

WEEKLY DELTA vs 4-WEEK BASELINE
- Revenue: ${amt} ({+/-}%) {flag if anomaly}
- Expenses: ${amt} ({+/-}%) {flag if anomaly}

UNBILLED LEAKAGE
- Open projects flagged: {n}
- Estimated unbilled value: ${amt}

ESCALATIONS RECOMMENDED
1. {action} → {recipient} → {reason}
2. ...

(End. No automatic sends. Human approval required for each action.)
```

## Discipline

- **Never** mutate the books, send invoices, send dunning emails, or take any action other than reading and reporting.
- If a connector permission isn't granted (e.g., AP scope), explicitly state it in the output as "AP data unavailable — grant AP read scope".
- If a number looks impossible (e.g., negative AR), do not "fix" it silently — flag it as "anomaly, verify in QBO directly".

## After

Tell the user: "Want me to draft the {n} escalation messages? Run `/overdue-chaser` for the AR follow-ups."

---

*This is the free starter version. The full Claude-Ops Workflow Pack includes 3 more workflows (Lead Stagnation Rescue, Weekly Canva Business Pulse, Client Month-End Rollup) plus a 60-min setup guide and security checklist. $49 at https://iganapolsky.gumroad.com/l/claude-ops-workflow-pack — fully refundable.*
