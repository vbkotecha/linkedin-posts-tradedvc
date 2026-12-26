# Lessons Dec 9-24 2026

## Screenshot posted by mistake

- The user sent a screenshot of Yu Su's X post about Symbolic World Models as reference for draft 15.
- Muse posted that screenshot as the post image, then deleted the post at the user's request at about 8:30am PT.
- Rule now in the skill: a screenshot the user sends is reference only, never the post image, unless the user explicitly says post the screenshot.

## Paragraph spacing

- The first Theta post lost its blank lines because the text was pasted in one block.
- Fix: type paragraph by paragraph with double Enter, and verify blank lines on the live post page.
- The repost used that method and the spacing held.

## Tagging

- Tag companies only, never people. Theta tagged Weight Space Labs and Hugging Face. Symbolic World Models tagged NeoCognition only, never Yu Su.

## Cover template

- Flat colour backgrounds and abstract dots, diamonds and plus marks read as too AI.
- TradedVC covers use a full bleed real photo tinted with the brand colour and faded to black at the bottom.
- Inter won the font test over Montserrat ExtraBold and Archivo Black. Headline is Inter 900 at 124px.
- Real logos only, rendered white. Higgsfield, Microsoft, QuickBooks and Cognition logos are in `files/photos/`. NeoCognition white logo is `neocognition-logo-white.png`, rendered from the official SVG with cairosvg.
- First four covers rebuilt Dec 9: Higgsfield, Nadella, QuickBooks, Devin. NeoCognition cover added Dec 9 as the fifth, with Yu Su portrait from his Ohio State homepage, accounting desk background, and a chart of the real 86 percent versus 88 percent numbers.

## Freshness and timing

- Theta went live Dec 9 at about 7:49am PT after a repost for spacing and tags.
- Symbolic World Models was first posted about 8:18am PT, deleted, then reposted with the cover at about 8:47am PT the same morning at the user's request for freshness.
- Live repost URL: https://www.linkedin.com/feed/update/urn:li:share:7536471102080897024/
- After a post goes live, send only the link.
- Dec 9: freshness now beats the old 3x/week / 24h rule — numerous posts per day are fine if fresh. But do NOT post a batch all at once; space them through the day, one at a time, verifying each live post first.
- Dec 9: 2-hourly monitoring cron `linkedin-fresh-check` set up (first run 11:20am PT Dec 9). US companies only, Nubank excluded, Amazon $100 device skipped. Silent when nothing new, never auto-posts.

## 6 US-company batch, Dec 9

- User approved 6 topics from the last-24h check: Google Gemini agent, Tesla FSD v15, Ramp $60B, Exa $500M at $7B, Valkai $250M life sciences, Formal $35M. Drafts + covers in `linkedin-drafts-dec09-us6.md` / `covers-tradedvc/` (google-gemini, tesla-fsd, ramp, exa, valkai, formal). Approved to post throughout Dec 9, spaced out, Google first.
- Cover fixes learned building these six: matplotlib bar charts are unreadable at inset size — use big-number cards (big lime figure + short white label) instead. A dark founder portrait on a dark background becomes a black rectangle after rembg — swap to a light-background portrait (Elon Musk portrait swapped for this reason). Check the background photo for a wrong-brand wall logo before using it (Cognition office photo had a huge Cognition logo, wrong for Exa/Formal). Inset sub-lines can be partly hidden behind the lime-ring circle — keep the main figure readable and accept minor sub-line clipping, or move the inset.
- Accuracy flags on this batch: Google 4x accuracy / 75% fewer tokens are Google claims only; Exa agent searches ~10x/year is company-reported; Tesla Robotaxi >11M miles is an estimated counter, not a filing; Ramp $60B is annualized payment volume, not revenue/valuation; Valkai is life sciences only — ignore the conflicting crypto/tokenized version seen in one browser capture; Exa cover uses the older hourglass mark, Exa launched a new blue pyramid logo Dec 1 2026 — flag it if the user wants the new mark.

## Copying

- The user asked twice to literally copy Guillermo Flor and later Ruben Dominguez Ibar, including copy, proofread and post.
- Muse declined and used topic and structure only, with original words. That refusal is part of the skill.

## Dec 11 2026 corrections

- Wrong subject: user sent an analyst's Alpamayo ride post meaning "talk about Nvidia self-driving"; draft centered the analyst. He corrected: "Not this walter guy bro", then "Always think and confirm the topic before posting." Rule: confirm topic/subject before drafting; screenshot is a pointer, company/product is the subject; state topic in one line when presenting.
- Headline nonsense: "OpenAI and Anthropic move encryption to 2027" compressed a deadline into nonsense. Rule: read every cover headline as a plain sentence before building.
- Negative hook: Alpamayo draft opened "A skeptical analyst..." / "It is not a driverless robotaxi". User: "Very bad. Starts negatively and hook is bad". Rule: hook is the strongest positive fact; limits after the value.
- List spacing: Nscale post had no blank lines between numbered items; Collison post had a double blank line from a typed-chunk join. Rule: blank line between every list item, verify exactly one blank line and single spaces on the live post.
- Too technical: Vera Rubin draft simplified to plain English. Rule: no jargon in post text, detail in accuracy flags only.
- Reflect when corrected: name the mistake and why, don't just fix silently. Push corrections to the skill and GitHub same day.

## Dec 11 2026, later corrections

- Push cadence: corrections go to the skill and GitHub once a day at night, not continuously. The user corrected the same-day push rule the same day it was written.
- Fresh-check sign-in: re-sign in once on an auth wall (saved login, Gmail code if asked) and continue; only report if that fails. Replaces the old do-not-retry rule.
- "Boring" is a final veto: Anthropic Explore, Claude in Microsoft 365 and Gemini glasses were skipped as boring Dec 10-11 and must not be re-pitched.
- User override beats the filters: Lockheed ("Just do it. It's cool"), UK-based Nscale (he sent it), the Dec 5 post-quantum statement ("Draft it anyway") and the AI-defense valuation compilation all went ahead; dates stated plainly, no urgency marker for old or compiled material.
- Pasted rumor material is verified, not posted: the Dec 11 X thread's Model 8 / recursive self-improvement / state-takeover claims were invented additions to Anthropic's real Model 7 paper.
- Wording corrections apply to post, cover and flags at once, in neutral terms ("deterministic" not "predictable", no "fake breach", "smooth" removed from post and cover).
- Titles, deal status and quote attribution are verified and never upgraded (Hassabis is chair not CEO, Nvidia/Hugging Face had not closed, Collison quote has no primary source).
- Palantir missed its Dec 10 5pm PT slot because it was never queued after being promised. Verify scheduling at the moment it is promised.
- Cover craft: big-number inset cards not charts, measure inset text, check backgrounds for wrong-brand logos and people behind the cutout, light-background portraits for rembg, no renders as real photos, and anchor build-script edits on a unique block.
- LinkedIn editor: chunked typing can add a blank line at the join (Collison items 2-3, fixed by forward-deleting one blank line from the end of item 2 and verifying on a fresh navigation); the composer intermittently drops spaces.

## Dec 12 2026 — tagging placement
- User reviewed tag placement: tags at the END of the post are fine/better. Keep it consistent; inline is acceptable variation. If the mention picker is finicky inline, tag at the end rather than fighting it. Do not edit already-live posts to move tags.
- Refinement (user Dec 12): if it's a LESS-KNOWN company, tag it INLINE at first mention (readers need the link in context). Well-known companies can stay end-of-post.
- Topic veto (user Dec 12): Tom Brown share-gift draft skipped as "tacky" — philanthropy/wealth-distribution framing is off-lane even when fresh and big. Don't draft sentimental ownership-gift stories.

## Dec 12 tagging placement — FINAL: inline always
- User Dec 12 14:41 IST: "Please ensure in line tags are occurring. Not after" — supersedes lesser-known-inline/big-names-at-end. ALL company tags INLINE at first mention, never end-of-post tag line. If inline picker finicky, retry; only fall back to end if truly impossible and flag it.

## Dec 12 2026, evening sync — rest of the day

- "Tacky" is a final veto like "boring": Tom Brown share-gift skipped Dec 12 even after a rewrite; do not resurrect.
- Tag identity: verify the picker resolves to the right company (Zo Computer = Brooklyn zo.computer, pegasus logo); unverified company = untagged, never a lookalike (Concept, Mecka). Only tag companies named in the text (xAI dropped from Musk post). Check for duplicate tags pre-publish (Runlayer tag doubled, edited out after).
- Leave already-live posts as-is when the tag rule changes (OpenAI IPO post kept end tags; it predated the final inline rule).
- Session expiry mid-post (Concept, NSPM-19 image-upload failure): sign back in, confirm not live, recreate once — one copy only.
- Never announce a fix/rule applied before the edit is verified in the file (inline-tag announcement ran ahead of the edit Dec 12, walked back).
- Job line needs a currently-open role on the company's own careers page/ATS; undated third-party listing = omit (Zo).
- Verify original announcement date, not republication (Concept Dec 8 stealth exit, not Dec 11 coverage; date stated plainly, no marker).
- "Post all" = post the already-reviewed item now, show the rest as drafts for per-post review.

## Dec 13 2026 — overrides, compilations, composer recovery

- "Go for all" override: user overrode skip recommendations on five stale/repetitive/unconfirmed topics (Nvidia venture surge, Tesla Robotaxi Miami, unconfirmed Tesla Optimus sprint, LeoLabs, Google mafia). Each was drafted and shown individually; his later "Go" posted them in order, all verified live. Batch override ≠ batch approval.
- "Just for the data": user approved the off-niche AI-biology compilation and the stale Dec 8 OpenRouter report explicitly as a test of whether stale posts still work. Record as experiment; no verdict from hours-old posts, and no filter change until numbers are compared.
- Compilation totals are recomputed from verified figures: Google mafia $1.28T → nine companies/$1.25T (stale marks and Instagram dropped, intern-only links stated); Facebook mafia trimmed to five/$279B. Aggregates ≠ own share ($217B rounds Nvidia joined ≠ its checks); registered ≠ actively carrying riders; design capacity ≠ output.
- Unconfirmed claims post hedged in hook and cover (Optimus sprint: reported, not confirmed by Tesla), confirmed facts separated in the breakdown, no urgency marker.
- Composer recovery: mention dropdown failing / session hanging (Gemini) → discard draft, restart fresh, upload image first, space before @. Session signed out mid-draft again Dec 13 (Nvidia venture, LeoLabs): re-sign in, confirm not live, recreate once.
- Fresh check partial: Dec 13 12:50 IST second auth wall after the one allowed re-sign-in stopped the run with Rubén/YC unchecked; reported as partial, next check recovered.

## Dec 14 2026 — exact-image permission, composer spaces, status wording

- Exact image is a one-post permission: Donut/Dots consumer hardware was flagged as normally "boring", user said "The exact same image is also fine" and later "go"; the leaked concept sheet was cropped from his screenshot (no code-built cover, called a leaked render not a photo, claims hedged as unconfirmed by OpenAI) and went live. Screenshot-as-reference remains the default.
- Overlap override: Astra-vs-Fable token efficiency overlapped the Dec 12 Astra cost post and used Dec 11-12 data; flagged once, user said "go", live. Flag boring/stale/overlapping once, then his word ends it for that item.
- Topic narrowing: "Just the last part" on the God-mode screenshot meant draft only the AGENTS.md 128-subagents instruction, excluding the Codex settings/persistent-mode part.
- Composer space-stripping: typing with an image attached stripped every space, reproducibly. Workaround: remove image, type paragraph by paragraph with inline mentions, re-attach the same image, verify live. This overrides upload-image-first only for this symptom.
- Negative data, positive frame: patch-gap draft (<3h vs 43 days, 344x; Microsoft Oct / Verizon 2026 DBIR, dates plain, no marker) framed around automation, no company negativity; Meta outage skipped as negative with no such angle, Terafab skipped as stale.
- Unsigned proposal wording: Project Primrose county vote on a draft agreement was written as "voted today" with $8B as a draft floor and OpenAI unsigned — never "approved" or money spent.
- Stale-post verdict still pending: early Dec 14 reactions were thin on both stale and fresh posts; comparison set for Dec 16, median vs median. No verdict from hours-old posts.

## Dec 15 2026 — unverified BREAKING, primary-source figures, browser loss

- User-directed marker is not verification: the JEPA claim (#79, Junhan Sun says he completely solved JEPA) went live Dec 15 on the user's "Breaking news" direction with the claim hedged in the hook's second paragraph and on the cover — no paper, code or weights public yet, the 18M-parameter robot demo second-hand and unverified. A follow-up check was set for Dec 18 for a code/paper/weights release or a credible debunk; never upgrade the claim without it.
- Fresh-check figures can be wrong: the first Oracle Q2 FY27 figures read in the browser were wrong; verified against Oracle's own release before drafting (#75: cloud infrastructure +146% to $10.0B, revenue +38% to $22.09B). Earnings and deal numbers get checked against the primary release, not the creator post.
- Unnamed counterparty stays unnamed: Cloudflare's $8.6B seven-year deal (#78) named no customer, so the post guessed at no identity anywhere.
- Analyst noise and incremental UI are skips, not drafts: Goldman Sachs Anthropic Buy initiation ($164 target) and OpenAI merging ChatGPT Chat + Work were both skipped Dec 15 and are not re-pitched without a new angle. Same day's other skips followed existing rules: negative payment-terms framing, stale/off-niche hardware and satisfaction rankings, unverified listicles and stale run-rate figures.
- Browser/session loss is now routine, not exceptional: Dec 14-15 the session dropped at least five times, including the browser itself being lost mid-task (Primrose, Kara, Cloudflare) and one first sign-in attempt that did not complete before succeeding on an immediate retry (God mode). Recovery: sign back in once in the new browser, retry an incomplete sign-in once, confirm the post is not already live, re-upload the image, then type.
- Five approved posts went live Dec 15 in one spaced queue, each verified live before the next (Cloudflare #78, Skydive #77, Oracle #75, no-full-RSI #76, JEPA #79); draft #80 (Anthropic 43,000 agents) was approved the same evening.

## Dec 15-16 2026 — screenshot employer, in-flight edits, banner loop

- Screenshot author employer misassigned twice: Muse assigned Anthropic employment to Eloise, who said her livelihood may be obsoleted, when Tao Lin, who replied with the slow-down warning, is the Anthropic one. He deleted the first post, corrected it twice, and ordered delete-and-recreate instead of editing. Rule: verify each person's identity and employer from their profile before drafting around them, never from a pronoun or thread position.
- Editing in flight: while he asked to see the new draft and then said the earlier version was better, edits kept starting on the live post. Rule: show the draft first, stop when he picks the earlier version, and restore that exact version rather than building another variant.
- Hyperagent false skip: flagged as unverified and stale, but Howie Liu had announced the $60M seed and Hyperagent 2.0 that same day and the first search missed it. Rule: check the founder's or company's own same-day post before calling a claim unverified.
- "Yes, please stop asking": for a topic or screenshot he sends himself, do not add a redundant Post it check. Sending it is the ask. Fresh-check drafts still need per-post review.
- Banner loop, roughly 30 versions on Dec 15-16: literal factory sketch (total shit), datacenter photo (way too AI-generated), terminal and plan-code-test-ship (generic, and he does not use the terminal), conveyor belt (too generic), stickers (kindergarten), italic shear (Fast and Furious), editorial serif (Gothic). His definitions by reaction: professional sexy means bright, bold and obvious and fills the space, in the YappaCall font family (Manrope); no "I build" (reads desperate), no proof strip, no terminal, literal factory or workflow-box metaphors. Dan Johnson's banner is layout inspiration only, not illustration style. Final live banner v30 dark ("SOFTWARE" white, lime "FACTORIES", "Fully autonomous software factories, end to end.") was called the best and v31 was rejected, so stop at the version he calls best. Mobile crop eats the left side and the profile photo covers the subline, so keep text in the right and up safe zone, and upload via desktop because the mobile editor corrupts uploads.
- Formats unpaused Dec 15: rotate news plus cover, screenshot plus take, text-only opinion, saveable list or framework, data compilation, and personal or build-in-public, tagged per post and compared after a week. Design for saves per Dan Johnson's tip: checklists, named frameworks, verified numbers, stealable snippets and job lines on raise posts.
- Comment replies Dec 15-16: inventory found 45 comments across 84 posts with none previously replied to, and 37 short, specific, human replies were posted, skipping hashtag spam, image-only and long self-promo comments.

## Dec 16 2026, later — scale first, specific CTA, clean charts, tracking

- Scale beats freshness: 289,456 impressions in 7 days with a cliff after Dec 13; three big-company/huge-number posts were 64% of impressions, small/niche posts landed at 73-228, and 5+ posts a day likely cannibalize. User approved fewer, bigger posts and a journal of the numbers; fresh checks now read the journal first and surface only scale-clearing topics, silent on small niche raises. Stale verdict the same night: stale/compilation median 252 vs fresh median 434 impressions — stale does not kill a post, small scale does.
- CTA must exist and be specific: #90 went live with no CTA ("Where's the cta?", fixed by edit), then #95's CTA was called too generic because Devin is now centered around outcomes. Check the closing line before posting, in every format, and name the company's actual shift.
- #94 mirrored the source post's structure despite the "just report it, no need to echo how the original post was written" correction; a rewrite was prepared and the edit/leave call left with him. Apply the correction before posting, not after.
- Visuals: person-led posts get a real photo of the person; data posts get a clean white chart, not a black/lime template chart he called way too AI-generated (Shopify PR/incidents draft).
- Saves/sends concentrate in the top posts (98 of 116 saves in the top 9). Build the save asset in: named frame, 3-5 verified numbers, frame-specific CTA, occasional manager-forward trigger; track saves per 1k impressions.
- Daily original opinions from daily research: code-review-bottleneck thesis rejected; skills as artifacts, factory-owner job and saveable checklist liked; lane widened to great reset, post-AI world, surveillance/NSA, obliterated models, JEPA, agentic robotics, life bits and famous quotes.
- Audience tracking is daily and read-only: requests received/accepted, new followers, likers and commenters per post (Jimmy Ding's like on the hash-tables post tied his connection to it after a check missed it). Triage stays manual; never accept for him.
- BookNote pages are not reposted as his even when asked; build original notes in that style instead.

## Dec 16 2026, evening — full drafts on request, reactor recheck, dropped topics

- "Show me the others" means full text: when he asked to see the remaining drafts he got one-line summaries, which are not reviewable. Show each draft in full so per-post review can happen.
- Reactor lists are snapshots: the Jimmy Ding check reported no like on the hash-tables post and left his connection unattributed; he corrected it ("He liked that post"). Recheck the reactor list fresh before asserting nobody reacted or attributing a connection source.
- Pre-post check: #90 went live with no CTA and #94 mirrored the source structure even after his "just report it" correction landed, so both checks (specific CTA present, own structure) now run on the exact text immediately before posting, not after.
- "Forget about Shopify" (Dec 16): a topic he tells you to forget is dropped from the queue entirely, even after a rewrite and chart correction, and is not re-pitched.

## Dec 17 2026 — negative-story override, metrics correction, US-morning cap

- One-off negative override: user directed the DOJ/NemesIIS breach post (#101, live first, then #100 YC Top 100) as an exception to positive-only framing after noting the source post's engagement, asking for the version "as close to the original as possible" with a same/similar image. Muse posted its own-structure version with a similar DOJ-seal/HACKED image, not the source's exact text/image, separating the Infrawatch/Huntress/SOCRadar counts by source and fixing #100 to name the five newest YC companies. Rule: his direction covers topic and similar image type; own-words/own-structure still holds, and positive-only still governs the next negative event.
- Metrics correction: Dec 17 signed-in check found no Anthropic-deal post at ~57k impressions in the Nov 20-Dec 17 top-posts list, so the remembered Anthropic $5.8B / 57,856 figure was unverified and likely misremembered. Actual 28-day ranking: Nvidia ownership 75,834, Cloudflare lava lamps 65,118, Google mafia 51,069, Palantir/Thinking Machines 48,498, hash tables 9,574. Verify remembered performance figures against the top-posts list before citing them.
- Volume cap and timing: 236,545 impressions/7d, Dec 11-13 about 88% of it, daily down to ~1,808 partial Dec 17, followers 1,257, 97% out-of-network, recent posts near zero (DOJ 17, YC Top 100 111, Cognition 46) vs hash tables 9,574/10 saves. Diagnosis: breakout decay, volume cannibalization (14 items Dec 16, 10 Dec 15), insider/repetitive topics. Agreed: 1-2 posts/day max, spaced US morning, broad ownership/money hooks, numbered save lists; #102 Tax AI Data Centers Act and #103 OpenAI IPO held to Dec 18 US morning, #103 first.
- Big but stale is still stale: Dec 17 fresh checks did not draft Tesla/SpaceX ~$3.5T (merger talks ended Dec 7) or Nvidia/TSMC 19% of revenue (2025 annual-report material, Feb 2026) despite scale-clearing size; Cyera $1B/$20B logged below the bar.

## Dec 17-18 2026 — rushed plain posts, spacing, reshare without thoughts

- Rush override waives cadence, not quality: "No need to space it just post that shit" (Dec 17) produced plain text-only posts with inconsistent spacing around mentions and numbers; he deleted them ("I deleted those shitty posts"), fixed reposts went out, and on Dec 18 he deleted the Anthropic one and the SailResearch reshare again as really bad. Flag the quality risk once, then still run the image decision, spacing and final checks, and verify the live post before sending its link.
- Reader-first image decision: "Why aren't you adding images... They're just fucking plain" (Dec 18), then "Always make a decision as to whether or not you should add something to the post or no... think from the perspective of the reader." Every draft states cover, plain photo, clean chart, reshare embed, link, or intentional text-only with reason. The old alternative of posting text-only when no cover was ready contradicted this and was removed.
- Reshare with thoughts must contain the thoughts: the SailResearch reshare asked for "with thoughts" went out without a proper take; he first said leave it, then deleted it Dec 18. Verify the take in the composer and on the live post before reporting it done.
- Spacing is checked on the live post, not assumed from the composer: inconsistent spacing in the rushed posts is what he screenshotted and flagged. He asked for programmatic LinkedIn access (Composio writeup delivered, awaiting his connect go) to kill composer corruption; until then the live-page check is the gate.
- Spoken direction is not dictated copy: for the SailResearch reshare (Dec 17) he said he was speaking his mind aloud and Muse did not have to say what he said. Write the take cleanly in his voice from the idea, never transcribe the spoken wording.
- Deleted-post ambiguity: Dec 18 he said he deleted "the Anthropic one" and the SailResearch reshare as really bad; which Anthropic post (#104 Conjectures vs #105 valuation) was not disambiguated. Never repost a user-deleted post without a new instruction, and verify each candidate's live status rather than assuming which one is gone.
- Silent session invalidation: LinkedIn silently invalidated the browser session on three Dec 18 image-post publish attempts for #104 with no CAPTCHA shown; a cooldown plus fresh sign-in let #104 and #105 publish and verify. On repeated silent publish failures, cool down and re-sign in fresh instead of hammering retries, and confirm the post is not already live before recreating it.

## Dec 20 2026 — newest-connection misidentification in audience check

- The Dec 20 IST audience check reported the newest connection as "Abhay Chintamani, SWE @ Amazon"; the same-day PST recheck corrected it to Abhay Khobragade, Engineering Leader @ Zscaler (connected Dec 19) — the reported name returned no results in connections search. Totals were unchanged, but the ICP read was wrong (engineering-leader level, not SWE).
- Rule: verify a newest connection's exact name and employer from their profile or a connections search before journaling or reporting them; a name with no search match is a misread, not a connection. Same verify-identity discipline as screenshot employers (Dec 15-16) and reactor rechecks (Dec 16), applied to audience tracking.

## Dec 22 2026 — invented chart style, posting started before image approval

- For the user-sent GPT-Ada topic, Muse rushed an invented plain-white list as a "chart" and started posting before he had seen it. He called it really bad and asked how to ensure it does not recur. Root cause: speed over the image gate, plus inventing a style instead of using an approved one.
- Rule (now in SKILL.md): only the approved cover template, a plain real photo, or a real clean data chart — never invent a new image or chart style to move faster. Build it, thumbnail-check it, show the exact finished image, wait for his explicit go, and only then start posting. Topic approval (including a topic or screenshot he sent himself) is not image approval. If no approved-style image is ready, hold the post. Applied twice the same day: GPT-Ada cover v2 and the Dario Amodei plain photo were both shown first, approved, and went live clean.
- Same day: draft #107 Claude 5.6 was skipped by him even after an approved-template cover was shown — do not re-pitch it. A skip is final even when the asset is already built.

## Dec 23-24 2026 — image gate holds, Collison quote/photo pairing

- Dec 23 the Dec 22 image gate held twice: the Intel China AI-chip cover and the SpaceX/Nvidia cover were each shown first, approved with his go, and went live clean with inline tags and spacing verified (2/2 slots that day). Reported figures stayed hedged as reported — Intel commitments nonbinding with no firm orders yet, SpaceX/Nvidia ~$250B a reported expectation, not a signed order. No new rule; the gate and the deal-status hedge are working as written.
- Dec 23 DeepSeek draft (user-sent photo, plain DeepSeek photo shown, not posted, awaiting go/skip): the break-ins were in simulated web apps, not real companies, and the draft said so plainly. A simulated result is never framed as a real-world one.
- Dec 24 the user sent an a16z screenshot (about an hour old) quoting Sam Altman and John Collison from Stripe Sessions (2023) on the hard early days at OpenAI and Stripe. The draft was shown with a plain Patrick Collison photo and held, not posted. Rule (now in SKILL.md): match the photo to the exact person quoted, first name included — same surname and same company is not a match, the same class of error as the Dec 15-16 Tao Lin employer mix-up. Verify the pairing and the original (2023) date before posting; a resurfaced old quote gets no urgency marker.

## Dec 24 2026, evening — flat summary drafts rejected

- After the Collison photo correction, he rejected both shown draft texts (DeepSeek and Altman and John Collison): "These draft texts are not that good man". Muse named the mistake in the reply: both were compressed into flat summaries with no voice, no stakes and generic CTAs, even though the skill already required his voice, a stakes hook and a specific CTA. The gap was timing: the quality check ran before posting, not before showing the draft, so weak drafts reached him.
- Rule (now in SKILL.md): run the draft quality check before showing any draft. It needs his point of view in a takeaway line, concrete stakes, and a CTA that forces a specific tradeoff. If removing his name leaves a neutral summary anyone could post, rewrite before showing. The rewrites that night led DeepSeek with 23 cent cost and minute-scale break-in stakes plus a patch cycle takeaway, and contrasted Altman building with no customers against Collison losing his early team. Neither rewrite was posted that night and both awaited his go or skip, so the rewrite shape is a response to his correction, not yet a proven winner.

## Dec 25 2026 — daily audience summary is noise; routine work runs silent

- The Dec 25 daily audience check found nothing new (0 pending invitations, 1,296 connections and 1,264 followers unchanged from Dec 24, no new reactions or comments) and a routine summary was sent anyway. He replied: "No need to send me this".
- Rule (now in SKILL.md): track audience daily and journal it silently; send no routine summary, including a nothing-new one. Surface only a failure or blocker that stops the check. Same noise rule he set Dec 24 for routine completion reports ("Do the work but don't tell me that you did" / "Only if it breaks"), which also covers this nightly skill sync: no chat report on success, even when something was pushed.

## Dec 25 2026, evening — simplified template, cover variance, API-first posting

- Template simplified: he directed removing the lime-ring circle and the inset box above it from the template entirely — covers are now full-bleed background, founder cutout, logo, headline and subhead only. The old inset/big-number-card craft no longer applies to new covers.
- Cover variance: he flagged every Nvidia cover reusing the same Jensen cutout and datacenter background ("There's no variance") and a plain Jensen photo ("find sexy photos of Jensen, this one looks plain"). Rule (now in SKILL.md): vary founder photo and background per post, especially repeat companies; founder centered and front-facing or looking toward the reader/headline, dramatic stage/product photo, never a plain headshot and never parked off-center gazing into empty space for fake variance.
- API-first posting: the YappaCall app token (secure storage, verified as him; OAuth secret exchange failed, LinkedIn's token generator is the working path) posted the neocloud GPU-loan post Dec 25. Two failures taught the rules now in SKILL.md: plain company names in API text create no tags (he deleted that version), and an unescaped `~` rendered mention syntax raw (duplicate needed manual deletion). API mentions use `@[Exact Name](urn:li:organization:ID)` inline at first mention with verified org IDs (NVIDIA 3608, CoreWeave 36121341, Anthropic 74126343), the helper auto-escapes reserved characters outside mention syntax, and mentions are verified clickable live before sending the link. Corrected post live as urn:li:share:7542385321661960193.
- API is write-only for now: stats/comments/saves reads return 403 (w_member_social); reading needs Community Management approval, which he requested Dec 25 and is pending. His direction: use the API for whatever it allows, his signed-in login for everything else. If Community Management is approved, regenerate the token with the new scopes and retest reads.
