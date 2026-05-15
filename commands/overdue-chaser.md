---
description: Draft tone-graded follow-up emails for overdue invoices. You hit send, not Claude.
argument-hint: [client-name] (optional — defaults to "primary books")
---

You are running the Overdue Invoice Chaser workflow. You DRAFT, you do not send. The human reviews and sends.

## Inputs

- `$1` — Client / company name. Defaults to "primary books".
- The QuickBooks connector must be enabled with AR read access.

## Steps

1. **Pull overdue invoices**: Status = past due, age ≥ 1 day, balance > 0. Sort by oldest first.
2. **For each invoice, classify the tone tier** based on days past due:
   - **Tier 1 — Friendly nudge** (1-14 days): assumes oversight, not avoidance.
   - **Tier 2 — Direct check-in** (15-30 days): names the impact, asks for a specific reply.
   - **Tier 3 — Firm escalation** (31-60 days): proposes payment plan OR sets a clear next step (final notice, hold on services).
   - **Tier 4 — Final + hold** (60+ days): pause future service, ask for resolution date, escalate to phone.
3. **Draft each email** addressed to the contact on the invoice (use the QBO contact name). Use:
   - Short subject (under 60 chars)
   - 3-4 sentence body — no jargon, no guilt, no "just following up" filler
   - One specific ask per email (pay by date X / reply with timing / schedule call)
   - Sign-off from the human, not from Claude
4. **For tier 3 and 4**, include a calibrated, non-confrontational question per the Voss method ("Is now a bad time to settle this?" / "Have you decided to put this on hold?") — these inversions trigger replies more reliably than direct asks.

## Output

```
=== Overdue Invoice Chaser — {client_name} — {date} ===

INVOICE 1 — {invoice_number} — {amount} — {days_overdue} days — TIER {n}
TO: {contact_name} <{email}>
SUBJECT: {subject}
BODY:
{body}

INVOICE 2 — ...
```

**Append a single review checklist at the bottom:**

```
REVIEW CHECKLIST (do not send until each ✓):
[ ] Every email addressed to the right contact
[ ] No errors in amount or invoice number
[ ] Tone tier matches age — no friendly nudges on 90-day-overdue
[ ] No "just checking in" or empty-calorie phrases
[ ] Each email has one specific ask
[ ] User has decided who to send first
```

## Discipline

- **Never** send. Only draft. Always.
- **Never** invent contact emails. If QBO has no email on the contact, output: "{contact_name} — no email on file, requires manual lookup".
- **Never** add legal language (final notice / lawyers / collections). If a tier 4 invoice needs that escalation, route to the human, do not draft it.
- Use the human's preferred sign-off if known (read from prior outgoing email pattern). Otherwise use first name only.

## After

Tell the user: "Drafted {n} follow-ups across {tiers used} tiers. Review the checklist above before sending. Want me to schedule a re-run in 7 days?"

---

*This is the free starter version. The full Claude-Ops Workflow Pack includes 3 more workflows (Lead Stagnation Rescue, Weekly Canva Business Pulse, Client Month-End Rollup) plus a 60-min setup guide and security checklist. $49 at https://iganapolsky.gumroad.com/l/claude-ops-workflow-pack — fully refundable.*
