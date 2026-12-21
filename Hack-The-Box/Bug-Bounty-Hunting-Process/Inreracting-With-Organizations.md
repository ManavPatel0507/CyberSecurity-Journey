# Interacting with Organizations / BBP Hosts

## Golden Rule

> **Don't ping. Wait. Let them work.**
> Give the triage team time to process, validate, and ask questions. Check the program's **Vendor Response SLA** for their stated turnaround. No spamming, no "any update?" every 4 hours.

## The Flow

Submit report
│
▼
Wait (respect the SLA)
│
├─ No response in a reasonable time?
│ → Request Mediation through the platform
│
▼
They respond
│
▼
Note their username → tag them in all future messages
│
▼
Resolve / Disagree?
│
├─ Disagree on severity / bounty
│ → See below
│
▼
Done → Keep it professional, log the outcome


## Do / Don't

| ✅ Do | ❌ Don't |
|-------|----------|
| Stay calm, professional tone | Get defensive or emotional |
| Tag the assigned triage member | Message random team members |
| Stick to the **platform** for all comms | Reach out on Twitter, LinkedIn, email |
| Reference your report ID in every message | Resubmit the same bug as "new" |
| Respect the SLA before chasing | Flood with follow-up pings |

## Disagreement on Severity / Bounty

If they push back on your CVSS score or the payout:

1. **Defend your score, metric by metric.**
   Walk them through each CVSS value you chose and *why*. "I set Scope: Changed because the exploit pivots from the web app to the internal API, which is a separate security boundary."
   → Most disagreements end here.

2. **Re-check the program policy & scope.**
   - Is your vuln actually in scope?
   - Does the bounty tier match the program's published table?
   - Cite the specific policy line that supports your position.

3. **Escalate.**
   Request **Mediation** through the platform (HackerOne, Intigriti, etc.). This is their neutral arbiter. Do it last, not first.

> 📌 **Pro tip:** A calm, evidence-backed "here's why I scored it 8.1, not 6.5" outperforms any amount of "I think you're undervaluing my work."

## Next Steps

- [ ] Read your target program's SLA + mediation process *before* you submit anything.
- [ ] Keep a small `report-template.md` with the CVSS justification section pre-filled so you're ready if they push back.
