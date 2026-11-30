# Followup drafts — Wed 25 Nov 2026

**Running in prepare mode — send permissions not yet enabled.** Nothing below has been sent. NetSuite verification was skipped on your call, so every draft is based on the email/Teams evidence only; where a NetSuite fact would have changed the wording it is marked `[verify]`.

---

## 1. Ready to paste — internal team (Teams 1:1 unless noted)

### Abhiram — IC FX revaluations + Syed TB note (Oct close)
> Abhiram, two things for today so Syed can close Oct:
> 1. Pull every revaluation entry (CREV) in Oct 2026 that hit an IC account in any entity, not just UAE/Pte, delete them, and reply on the "Fx revaluation in NS" thread with the list of what was removed. I told Syed last night we'd do this.
> 2. The TB tie-out note to Syed on the 2 remaining accounts (Planful elimination entries removed / items in his sheet not in NetSuite) — I asked Monday, haven't seen it go out. Please send it today.
> Anything blocking either, tell me now.

### Sindhuja — entity 95 depreciation JEs, leases 74–81, Syed's IS report
> Sindhuja, three items:
> 1. Anusha's mail yesterday 8 PM on entity 95: JE-MOPUR-54 came out in Jan 2025 with a wrong amount (not needed) and JE-MOPUR-55 shows $1,380.57 at header vs $0.73 in the schedule. Please look at both today and reply on the thread — it's holding the Oct close.
> 2. Obulesu wants leases 74–81 (Template 3, lease payments) checked in SB for the interest / liability-asset differences. Obulesu is out till Thu, so get the SB findings ready for when he's back.
> 3. Syed's monthly IS report — did the department re-check (SB vs prod) close the yellow-section gap? Need a yes/no to Syed.

### Prasanth — secondary-book reversal JE + Planful UAT ETA
> Prasanth, Anuj is waiting for the secondary-book reversal JE (Normal JE + Advanced IC JE) in SB — what's your ETA? Also Agnelo has escalated the Planful UAT use case that's still "In Progress" (Region not populating, Opportunity ID). I need an owner and a date to give him today; Kumar was out yesterday, so please confirm you own it and tell me when it closes.

### Yaswanth — today's AirTrunk demo + India reversal JEs
> Yaswanth, welcome back. Two things:
> 1. 2:30 PM today — AirTrunk SuiteProjects walkthrough for Ashish & Simran. Scope is WBS only: project budgets at WBS level, PO linked to a project showing the CIP impact, AirTrunk logo on the demo account. I'll share the demo-account access now; let's sync 15 min before.
> 2. Megha's points 8–10: JE-MTPUS-148/149/150 and JE-MIPUG-170 — I saw the 146 adjustment went in. Are the other four corrected? Reply on her thread today either way.

### Jyoti — Oracle perf actions + Anuj's book-specific ICJ
> Jyoti, from yesterday's Oracle checkpoint: Praveen needs the repro steps, timing and frequency for the 27-second customer-selection delay — please send him that today on the case thread. Separately, before Oracle deactivates "unused" scripts, we need a usage/dependency list of the installed bundles and scripts — can you start that with Saran? And Anuj's "Book Specific Advanced Intercompany Journal" still won't load (CSV and UI) — please pick it up with Kumar; it's needed for Oct close.

### Saran — Manjunath's report variations
> Saran, after your call with Manju last night he sent the three variations (TB for different-FY entities 29/30/92/93, AP aging vs TB, AR aging remaining = document amount). What's the fix and ETA for each? He wants a reply this week.

### Roselin — four open replies
> Roselin, these are all waiting on a reply from you:
> 1. Sham Sundar — he asked to move the Telecom Experts bill to Nov 2026; you told him to edit it himself. Please confirm with him that it's done `[verify]`.
> 2. Florian (SIGOS) — vendor addresses & VAT numbers: the agreed line is AP/IT to update, we add state + zip where possible. Email reply hasn't gone out.
> 3. Sarika Donhe — do the IC payment entries from cutover need booking in NetSuite? Still unanswered from 18 Nov.
> 4. Ronson's additional vendor (GP transaction after 29 Oct cutover) — created? Let him know.

### Kumar — when you're back (sorry about your uncle)
> Kumar, no rush today, but three things are waiting:
> 1. Sandeep Maroo's high-importance question from 17 Nov on the Allocation % logic in the Oct AR load (SINMTM262700002 split 26.92/73.08 in Sharma's file vs single allocation in NS) — he's had no answer for 8 days. Please reply on the thread.
> 2. Mobileum location on the MTPL payment and bank lines from the Oct 26 AR load — done?
> 3. NSAW reports are released but the release email never went out — please send it.

### Vadivel — ICICI UAT / EFT
> Vadivel, Agnelo asked on 20 Nov what's holding the ICICI UAT and whether it's only the Oracle EFT bundle — no reply on his mail, and nothing in the EFT chat since my question on 19 Nov. Please reply to Agnelo today with the blocker and the date.

### 3L group chat — Harini / Raviteja / Ashok
> Team, good work on the Texas demo. Please confirm in this chat: (1) the use-case file went to Safi and Linda and we've asked for written sign-off; (2) Raviteja — Safi's question on why inventory can't find some items in NetSuite; (3) UAT-without-integration sign-offs — which users have signed, which haven't. Jan 1 go-live.

---

## 2. Drafted for your approval — client-facing / sensitive

### A. Agnelo — Planful UAT ownership + ETA (reply on his "Gentle Reminder" thread)
> Agnelo, apologies for the gap — Kumar was out on an emergency yesterday. Prasanth owns the open Planful use case (Region population, Opportunity ID and PCC/Tax line mapping on the collection report). ETA for completion and re-validation with Ashwini: **[date from Prasanth]**. We'll confirm on tomorrow's hypercare call so the UAT can be signed off in total.

### B. Syed — IC revaluation cleanup (reply on "Fx revaluation in NS")
> Syed, Abhiram is identifying every revaluation entry posted to IC accounts across all entities and deleting them today; we'll send the list of removed entries on this thread. Agree with the approach — AP/AR revaluation at entity level by Sambaiah, bank revaluation centrally once bank rec is complete.

### C. Jahanavi / Venky — intern offer letter
> Approved from my side — Votturu Sai Krishna, Technical Consultant, ₹15,000/month, joining 1 Dec. Venky, over to you.

### D. Tim / Grant / Blanaid — Sol7 REIT design (needs your decision first)
> Thanks Tim — Zone & Co confirmed what we suspected: subsidiary restrictions on the Sol7 role with many subs selected cause the hang, so leaving role 1113 on All is right. To keep REIT-only users from seeing non-REIT data in Sol7, I'd propose **[option: a separate "Sol7 – REIT" role restricted to the REIT subs only / Sol7-side report filters by subsidiary]**. Happy to walk through it on tomorrow's REIT tech standup.

### E. Tom + Sarma — AP approval walkthrough slot
> Tom, for the 30-min walkthrough of the invoice-approval steps with Gerald's team: Sarma and I can do **Wed [time] or Fri [time] IST** (Thu is your holiday). We'll cover the approval workflow, notifications and history, and bring the written process doc Gerald asked for ahead of the ISO audit.

### F. Ripu / Tom / Vijay — SteerCo email update (send Wed; migration starts Thu)
> Ripu, Tom — as agreed, this week's update by email in place of Thursday's call. Deck attached. Headlines: Oct close — remaining items are the IC FX revaluation cleanup, one fixed-asset entry in entity 95, IC partner balances and the TB tie-out, all in hand this week; historical data loads approved for NSAW only (complete by end FY26), NetSuite data migrated to date is final; GCP India backup — Mobileum IT refreshes sandbox next week, scope document going over first; NetSuite Next performance case opened with Oracle ACS; SSO pilot users approved. Flag: Tom's cover from 15 Dec still to be named.

---

## 3. At risk (3+ days or blocked) — in bold on the board
- **Kumar — Sandeep Maroo's Allocation % question: 8 days, high importance, no reply.**
- **Vadivel — ICICI UAT / EFT: 6 days with no answer to you or Agnelo.**
- **Flexxray go-live 1 Dec (6 days): no update from Jithin since the 9 Nov MOM — confirm O2C and Canada commissions testing started.**
- **Nov 9 MOM items with no movement in 16 days: Surendra (PN JE mapping, AirTrunk credit memos), Abhiram (PN use-case demo), Sandeep (BOI P2P), Sreeteish (Trail Energy record type), Sagarika (Miss A use-case doc), Jithin (Consumer Beverages discovery), Ashok (NSAW cash-outflow dataset).** Suggest a 10-minute sweep in today's ERP internal meeting rather than 7 separate nudges.

## 4. All clear on
Gainsight (awaiting Holly's signature only), Franklin (client hold), Brock & Scott (ticket open with NetSuite), Aspora (invoice ask with Vijay), Welcomely/3L order app (waiting on Scott's slot).
