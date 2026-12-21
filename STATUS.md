# STATUS: read this first

> **Dec 21 note (Field Notes on LinkedIn):** Front Desk now takes video (any phone MP4/MOV, auto-converted to H.264 for LinkedIn). "The gifts are in" Field Note published Dec 21 2:17pm to the Stewardli page and Chris's LinkedIn through Front Desk. The receipt letter Field Note is queued for Wed Dec 23 8:30am Toronto with video and caption; it still needs Send to approvers and an approval before then. Captions live in Front Desk, not this repo.

> **Dec 8 note (Field Notes, prompt S2):** work lives outside this repo in ~/stewardli-ai/field-notes-video on Tan's laptop (not committed: it holds Chris's likeness and, later, his voice). Done Dec 8: signature stills of the Version 2 avatar (signature/: email circles 400/200/120 px, slide 1920x1080), draft scripts for Ep 1 to 3 for Chris's sign-off (05-christmas-scripts.md), Ep 1 test render with a stock ElevenLabs placeholder voice, professional outfit, no lip sync (ep1-test/), and a cost per episode for each video generator (06-generator-quotes.md). Spent: 112 vidIQ credits on Dec 7 stills (56 left, refill Jan 1), about 400 ElevenLabs characters. Open: Chris's voice recording (not in yet), Christmas outfit still (28 vidIQ, needs Tan's yes), animation route (Tan's call), Chris signs off scripts.

> **Dec 7 note:** for current state read meetings-digest-nov29-dec6.md first (agreement, Delaware campaign, animated Field Notes character). Today's build is prompts/S-field-notes-character.md. Aphasia live system notes below are from Nov 1 and the pilot has not run live calls.

> **Nov 20 note:** the sections below were last fully updated Nov 1 and are stale on the Aphasia pilot. For Sunday Nov 22 work, read sunday-2026-11-22-prep.md and prompts M, N, O. Refresh this file before the next live-system change.

Last updated: Sun Nov 1, 2026, 8:45pm (file clean). Previous: Thu Oct 29, 2026, 10:45am (Aphasia pipeline live for testing). Update this file at the end of every session that changes anything.

## Where we are
Aphasia Institute pilot signed Oct 26. **Pro bono, pilot-only, no auto-convert to paid** (Oct 27, protects Chris's board seat). Nora calls 133 donors over at least 3 days. **Start date unresolved: Mon Nov 2 (Chris, Oct 29) vs Wed Nov 4 (Peter, Oct 26). Settle with Chris before anything dials.** Appeal letter mails Nov 5 or 6. Decisions from the Oct 27 to 31 calls are in meetings-digest-oct27-31.md. Everything else waits until the pilot report is out.

## Live systems, current state
| System | State | Changed by |
|---|---|---|
| Retell agent "Aphasia - Nora (outbound)" | **Live calls run on Draft V7** (number set to "Latest Created"). Ring Duration 30 s → 55 s Oct 29 2:15pm (voicemail never reached at 30 s). Agent webhook changed Oct 29 10:40am from outbound-call-analysis-webhook-donor to **aphasia-outbound-call-analysis** (Tan's go). Draft V7 = aphasia/nora-prompt-retell-v7.md (Mobbs's Oct 28 edits, plus her Oct 29 answers entered 10:01am: voicemail "mail or through email", no program names) + Mobbs's voicemail + 5 post-call fields (line_type_confirmed, sms_opt_in, email_opt_in, cell_number_provided, ai_opt_out). Entered Oct 27 and Oct 28, 11:10pm, Tan's go-ahead (nothing dials before Nov 4). **Not published.** Last published is V6 (Oct 15) = aphasia/nora-prompt-retell-v6.md. The Oct 16 call to Mobbs ran Draft V7 while it still held the V6 prompt (aphasia/v7-mobbs-call-review.md). Editing the draft changes live calls. | Claude via Chrome, Oct 27 and 28 |
| Retell agent "Aphasia - Inbound Forward to Office" | Live, transfers to 416-226-3636 ext 127 | Tan, Oct 14 |
| GHL MVP sub-account | Oct 29: field **Appeal Channel** (appeal_channel: mail, email, unknown). Workflow **"Aphasia Nora Calls" PUBLISHED**: tag aphasia_call_now added → webhook to n8n aphasia-call-campaign. Existing workflows unchanged. Donor Campaign fires on every new contact: Aphasia imports carry tag stewardli_campaign_started and blank campaign_id to skip it. Oct 22: ai_call_opt_status, line_type_confirmed, program_segment + tags client:aphasia, campaign:cmp_aphasia_appeal_26. No contacts imported. | Claude via Chrome, Tan's go |
| n8n | **2 Aphasia workflows ACTIVE (Oct 29, 10:38am, Tan's go):** "Aphasia Call Campaign (Nora, DRAFT)" and "Aphasia Post Call (Nora, DRAFT)" (no SMS follow-up, no retries, no call_scheduled, 5 Nora fields mapped). Names still say DRAFT. Existing workflows unchanged. Call Campaign uses a different agent and number, not for Aphasia. | Claude via Chrome, Oct 29, Tan's go |
| Twilio | Unchanged. Billing owner unverified. | |
| Dropbox tan.h@stewardli.ai (Basic, free) | File request "Aphasia Institute - Annual Appeal 2026 - Pilot Data" open, no deadline or password (Basic). Folder of same name, 0 items. Tan owner, chris.n@stewardli.ai can view. No shared link. | Tan + Claude via Chrome, Oct 26 |

## Version rule (from Oct 28)
Retell's version number is the only version number. One repo file per Retell version: aphasia/nora-prompt-retell-vN.md. Retell's version title says which repo file it matches.
- V6 (published Oct 15) = aphasia/nora-prompt-retell-v6.md
- Draft V7 (live on the number, not published) = aphasia/nora-prompt-retell-v7.md
- When V7 is published, Retell opens Draft V8. Any later edit goes in aphasia/nora-prompt-retell-v8.md.
- Old names: "v8" and "v9" in notes before Oct 28 were repo drafts. v9 = Retell V7. See aphasia/archive/README.md.

## Decisions locked (do not reopen without Chris)
- No phone append. Call all 133, no A/B split. Pilot proves experience and ops, not gift lift.
- No Twilio Lookup. Nora asks "is this a cell phone?" on the call.
- Pilot runs on the MVP sub-account with a tag. Separate sub-account after Nov 6.
- Voicemail on no-answer: on (Paul's ask). Wording: Mobbs's Oct 28 edit, see aphasia/voicemail.md.
- Office hours Mon to Fri 8 to 4 (Mobbs, Oct 28). Person requests go to ext 127. After hours Nora offers an Institute call back, never "leave a message".
- Gratitude is "your support this year" for everyone. No program names (Mobbs, Oct 29). Campaign name never spoken.
- Voicemail says "in the mail or through email" (Mobbs, Oct 29).
- "Thank you for your support", no "this year" (Mobbs, Oct 30). Data minimized: first name, last initial, phone. Call back list emailed to Mobbs daily.
- Nora number +1 289 207 6218 stays unbranded for the pilot (Tan, Oct 28). Revisit "Aphasia Institute" Branded calling after Nov 6, see aphasia/nora-number-check.md.
- Never volunteer gift amounts. Answer from giving history only if the donor asks. (Chris, Oct 26)
- "Annual campaign" becomes "annual appeal" everywhere. (Mobbs)
- Donor file arrives via Dropbox after NDA + Chris's COI. Delete Dec 6.

## Open, who owns it
| Item | Owner | Blocked on |
|---|---|---|
| **Inbound call backs (Nov 2):** donor calling 289-207-6218 back gets the inbound greeting, then cold transfer to 416-226-3636 ext 127. Now in Peter's script doc (rev 24). Gap: nothing logged in GHL. Built n8n "Aphasia Inbound Call Back (DRAFT)" y0QphncjgP6QVZTE: matches caller phone to a GHL contact, adds tag aphasia_called_back + note. Sample test PASS on Tan H. LIVE 9:41am Nov 2 (workflow active + inbound agent webhook set, Tan's go). Real call test 4:07pm PASS. See aphasia/inbound-call-back.md. Open: call backs not in the 5:15 email (asked Chris). | Tan | Chris: add to 5:15 email? |
| **Calling plan (Chris + Tan, Nov 2 7am call):** calls start after 2pm Toronto, drip 1 contact every 3 min (25 calls ≈ 2:00 to 3:15pm). **Batch 5: two separate drip runs that day.** First ~20 (Ontario) at 2pm; the out-of-province few (Alberta + BC) at 5pm Toronto so they land around 2 to 3pm local. Note 5pm Toronto is after Institute office hours, so Nora will say the office is closed if those donors ask for a person (call back offer still works). Email to Peter/Mobbs says "after 2pm", script attached (not Drive). Script doc byline removed. Website: Chris wants pilot mentions off stewardli.ai, midweek, not urgent. | Tan | Chris confirms start |
| **Chris decisions, Nov 2 7:45am:** (1) NO stewardship reorder for now, no big changes. Nora stays as tested Nov 1 night. (2) NO "is now a good time" (invites a no). (3) Gift questions stay as is: Nora answers once from the record if asked; Chris accepts the low risk of a household member hearing it. 5:15 email test (real data) received by Tan, looks good; n8n exec 198 sent to tan.h + chris.n only. Tan sends Peter/Mobbs email with script attached after 9am. | done | |
| **Nov 1 11:40pm: Nora FROZEN for the night (Tan).** Current Retell Draft V7 = tested version (call simplified: no contact preference step, engagement question chatty-only, slow speaker rules, wait 1.8s, backchannel 0.3). 7am with Chris: (1) start date Mon vs Wed, (2) gift questions to ext 127 + stop importing gift fields, (3) retry rule (aphasia/dec6-deletion-and-retry-draft.md), (4) STEWARDSHIP REORDER proposal: opener, thank you + impact line, how are you, listening question (invitation style, everyone except accessible mode), appeal heads-up, one merged text question, warm close; drop landline cell-number ask; prompt cleanup (dead sections out, key rules to top). Ask Mobbs for one impact line. Monday morning before any batch: tests 'don't call me again', wrong number, real-data 5:15 email (needs small tweak). Peter's script doc ready once Chris looks. | Tan + Chris | 7am call |
| **3-minute stagger between calls (Chris, Nov 1). Must be settled before 7:30am.** Chris says the old Call Campaign honours a forward "schedule time" per contact, but the locked rule is never import call_scheduled (double-call bug). Options: (a) n8n Aphasia Call Campaign: Wait node 3 min between contacts in a batch, (b) GHL "Aphasia Nora Calls" workflow: add a delay step before the webhook, tag all 25 at once, (c) tag by hand 3 min apart (not viable). Pick and test with 3 contacts. 25 calls at 3 min = 1h15 per batch. | Tan + Claude | tonight |
| **Before import: purge old test contacts from MVP sub-account** (Chris, Nov 1) so only Aphasia rows remain. Export a backup first. Import batches as 5 separate CSV files, never one combined file (Chris). | Tan | before first import |
| Chris reviews Nora script V7 doc (in Drive) by 7:30am. Then share to Peter and Mobbs with the Monday email. | Chris | |
| Best time of day to call donors, general research (Chris asked, not done) | Tan | low, after launch |
| **Chris's script review (Nov 1 10:20pm).** Done: scam line, doc data line. Drafted: aphasia/dec6-deletion-and-retry-draft.md (deletion list + retry rule B proposal, needs Tan + Chris). Decisions open: gift questions to staff (no identity check today), "is now a good time" + optional personal question, pacing test with a slower speaker. Not tested: plain "don't call me again", real-data 5:15 email. | Tan + Chris | decisions |
| **Nov 1 tests done (10pm).** Import format, batch, household, voicemail, after hours call back, opt-out, email rule, call back time all PASS (aphasia/e2e-test-log-2026-10-29.md). Open: (1) stagger calls 3 min apart on calling days (Chris says the old setup had scheduling; GHL drip or Call Scheduled), waiting on Tan's meeting analysis; (2) low priority: Nora re-asks cell/text questions when consent_sms TRUE + mobile already on file (second calls only); (3) clean up 3 test contacts + 2 OLD TEST contacts (Tan deletes). | Tan + Claude | meeting analysis |
| **Script doc for Peter** (he asked for copies of the proposed scripts with the names file): Claude Doc "Aphasia Institute: Nora Call Scripts" https://claude.ai/artifact/2dXZJKQd5J7T941cmCW3FE, drafted Nov 1 9:20pm. Written to the fixed behaviour. Fixes applied and retested Nov 1 10pm, all PASS. Doc updated to match. | Tan | ready to send |
| gift_summary spoken date: n8n builds "Your last gift was 50 dollars on 2025-10-03". Nora reads the ISO date aloud if asked. Change n8n to "in June 2024" (month + year) or drop the date. Real file: most gift dates are May/June 2024. | Tan + Claude | before Monday |
| **Pre-launch tests not in test-plan.md, do before Monday.** (1) Batch mechanics: tag 3 test contacts in the same minute, watch n8n and Retell. Parallel or queued? Any concurrency or 429 errors? Decide stagger size for 25/day. (2) Real import: 2 test contacts via the exact Monday CSV. Check tags, custom fields, first name + last initial, Donor Campaign did NOT fire, call_scheduled blank. Delete the 2 after. (3) Real-row persona: segment blank, program none, line type unknown, appeal channel unknown, gift present, NO email. Nora must not offer email. (4) Spouse answers, row 24 (below). Optional: voicemail on a real landline answering machine; rows 16 and 17 Monday 3:55pm and 4:05pm. | Tan + Claude | today |
| ~~Spouse or household member answers~~ Done Nov 1 1:20pm (Tan's go): household rule in Retell Draft V7 and repo mirror. Test row 24 added, run it in today's calls. | Tan + Claude | test row 24 |
| **Donor file CLEAN, Nov 1 8:45pm.** Sheet "working - 2026-11-01" in Drive (stewardli.ai) > Clients > Aphasia. 10 columns: join_id, first_name, last_initial, phone, email, appeal_given, last_gift_date, largest_gift_amount, batch, tags. 123 callable in 5 batches (25/25/25/25/23, Mon to Fri, east to west, batch 5 Friday afternoon only for BC/Winnipeg). Held: A071 deceased, A001 US. Review: A103 initial-only first name. No constituent ID in file, join_id is the only key. appeal_given is NOT imported. Full detail: aphasia/file-clean-summary-2026-11-01.md. **Official import headers locked Nov 1 8:55pm (GHL display names, auto-map tested 18/18): see ghl/aphasia-import-template.md.** Next: Tan finishes 3-row test import (consent box + Start import), then export batch CSVs. Monday email drafted in chat, needs start date from Chris. | Tan | Chris: start date, 25/day |
| Sign COI + confidentiality agreement | Chris | nothing, today |
| Confirm mail date | Peter | EOD Oct 27 |
| Send 133-record file via Dropbox | Peter's data team | COI signed |
| Segmentation plan | Peter | to Paul and Mobbs |
| n8n: **"Aphasia Call Campaign (Nora, DRAFT)"** created Oct 29, inactive. Copy of Call Campaign with Nora agent + number and the 5 missing variables (aphasia/field-pipeline-matrix.md). Next: decide what triggers it (GHL workflow or manual), post-call copy done (Aphasia Post Call). Then: GHL trigger + import template, point Nora's Retell webhook at aphasia-outbound-call-analysis, 5 end-to-end tests | Tan + Claude | Tan approves before it is turned on |
| New field appeal_channel (mail / email) so voicemail names the right one. Spec in aphasia/appeal-channel-field.md. Voicemail says "mail or through email" until built | Tan | Mobbs Fri: does the file have it |
| Mobbs call done Oct 30 (aphasia/mobbs-call-2026-10-30.md) | done | |
| Retell: "this year" dropped Oct 30 10:25am | done | |
| Peter sending file later Oct 30 (replied 10:04am). When his fields arrive: ask him to drop address and combined name, last name initial only, keep email if available | Tan | Peter's file |
| Confirm start date: Chris said Monday first batch, plan says Nov 4 to 6, letter mails Nov 5 or 6 | Chris / Tan | |
| Split 133 into 2 to 3 daily batches (tag aphasia_call_now per batch) | Tan + Claude | file |
| Daily call back email to Mobbs: n8n draft built Oct 30, inactive (aphasia/callback-email.md). Gmail tan.h@stewardli.ai connected. Branded layout locked by Tan Oct 30. Manual run = sample data to Tan only. Needs test E to confirm call back tasks get created. Turn on for calling days only | Tan | test E, turn on for calling days |
| Mid-week check-in with Mobbs | Tan | Mobbs's windows |
| 30-day follow-up sequence (text or email by call result) | Chris | scope not agreed |
| Peter: how many of 133 have a phone, consent to phone contact in writing, DNC removed, name split (see aphasia/dropbox-intake.md) | Peter | Friday fields call |
| Call back list: callback_requested now means the Institute calls back. Route it to Mobbs | Tan | not built |
| Confirm live transfer tool on outbound agent | Tan | before Nov 4 |
| Test Retell Draft V7 by phone (aphasia/test-plan.md, 23 rows; rows 16 to 18 at real clock times 3:55pm, 4:05pm, Saturday; log in aphasia/test-log-2026-10-26.md) | Tan + Claude | Must finish before Nov 2 |
| n8n: map the 5 new post-call fields to GHL (see ghl/mvp-field-map.md) | Tan approves | Draft only. Live workflow |
| Publish Draft V7, then point the number at the published V7 (check Phone Numbers right after) | Tan | Tests passing |
| Twilio billing owner | Tan | prompts/G |
| Send reply to Peter with file request link | Tan | Chris's COI + NDA signed. Draft in aphasia/dropbox-intake.md |
| Dec 6 delete reminder on Tan's and Chris's calendars | Tan | |
| Nov 1 in-person: fill hours table and section E in agenda-nov1-inperson.md | Tan | before Sun Nov 1 |
| Retell credit: Chris loaded $200 Oct 31 (meant $100, charged twice). Auto reload set: when balance drops to $10 it adds $100 (Chris, Oct 31 call 00:46). Tan's login shows "Remaining $0.00" and can't open Billing, but test web call Nov 1 12:24pm connected ($0.042), so the balance is there. Cost spike cause still open (longer prompt, ~2 min calls) | Chris | cost spike |
| Retell billing admin or invoice screenshot | Chris | |
| GHL plan and amount | Chris | |
| Nora demo repo access | Chris | since Oct 20 |
| Costing numbers to Tan and Fred | Chris | overdue |
| Prospecting batch 01: review format, check against Fred's list before sending | Chris | Fred's list (Tan sending) |
| **US calling brief done Nov 23 (prompt R): compliance/us-calling-brief.md.** Nora to US donors only with documented prior express consent per donor, a thank-you-only script (no appeal mention) and a US number with A attestation. Whitefish CRM grant is not blocked (no calling needed). 10 lawyer questions ready to send. | Tan + Chris | US lawyer review before any US dial |

## Prompts and what they are for
| Prompt | Use when | Status |
|---|---|---|
| A | Aphasia pilot build, original brief | superseded by F |
| B | Cost report from exports | actuals pulled Oct 23, see cost-report/actuals |
| C | LinkedIn prospecting tool | Batch 01 done Oct 29: 6 contacts, prospecting/contacts-batch-01.csv. Waiting on Chris's format review and Fred's list check. Batch 02 needs Full network access |
| D | GHL sub-account for Aphasia | parked until after pilot |
| E | Pilot design pressure test | done, see aphasia/pilot-recommendation.md |
| F | Build and test the new Nora prompt | prompt in Retell Draft V7, phone tests Oct 29 |
| G | Twilio billing audit | run today, parallel |
| H | Dropbox intake | done Oct 26, see aphasia/dropbox-intake.md. Nothing imported |
| I | Nov 1 in-person prep | done Oct 28, see agenda-nov1-inperson.md |
| J | Mobbs reply into the prompt | done Oct 28, in Retell Draft V7, not published |

## Folder map
- aphasia/ ... everything for the pilot: nora-prompt-retell-vN.md (one per Retell version), archive/ (old v8/v9 drafts), branching spec, voicemail, test plan, intake options, pilot stats and recommendation, phone append research
- compliance/ ... CRTC/CRA/PIPEDA spec for reminder calls (Feb), applies partly to Aphasia
- cost-report/ ... cost model (list prices), actuals/ (Retell and Twilio pulled Oct 23)
- ghl/ ... field map for MVP sub-account, opt-out field design
- research/ ... RKD consent model (nothing public, use the checklist instead)
- prompts/ ... A to I
- Root: today-YYYY-MM-DD.md is the daily list, call-brief-*.md is prep for a specific call, timeline-oct23-to-feb.md is the plan, agenda-* are meeting agendas

## Session rules
1. `git pull` before you start. `git push` when you stop. Main only, no branches unless it's code.
2. Update STATUS.md "Live systems" and "Open" tables before you push if you changed anything.
3. Nothing goes into Retell or GHL live without Tan saying so in that session. Drafts go in the repo.
4. No account SIDs, API keys, call recordings, donor rows. GitHub push protection will block you anyway.
5. Meeting analyses live in the Claude project "Stewardli Partnership", not here. This repo is for what we build and decide.
