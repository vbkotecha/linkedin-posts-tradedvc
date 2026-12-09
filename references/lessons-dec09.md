# Lessons from Dec 9 2026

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
