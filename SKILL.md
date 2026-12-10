# LinkedIn Posts with TradedVC Covers

## Draft the post

- Write original words in the user's software factory voice, never copy another creator's post word for word.

- Take only the topic and the structure from Guillermo Flor and Ruben Dominguez Ibar, plus YC launches the user points to.
- Topics must fit the user's niche — software factories, infra, automation, AI agents doing real work — not just be fresh US companies. He deleted the Ramp $60B post Dec 9 after it went live because it felt off-niche for his branding. Life sciences is off-niche too — skip Valkai/life sciences posts (Dec 9).

- Use the Flor structure for every draft, with a big news hook first, a short plain English takeaway, a numbered breakdown of three to four points, and a question at the end.

## Hooks

- Lead with the news, not the setup. The first line must work on its own — LinkedIn truncates after about two lines.
- Model hook (Dec 8 abc conjecture post, 1,639 impressions, best recent post): "BREAKING: An Anthropic mathematician says he used Claude to crack the abc conjecture." Anatomy: urgency marker + named actor + surprising concrete claim + real stakes (a famous unsolved problem).
- Use BREAKING only for genuinely shocking hard news. Rubén used it 2x in his last 15 own posts (both Nvidia surprises — Jensen's $1 salary, $20.25M interim-CEO pay). Rare, about 1 in 7 posts.
- JUST IN is for a fresh drop or just-published resource — Rubén used it once ("JUST IN: 161 startups raising right now, in one sheet (with every pitch deck)"). 🚨 is occasional, for a big reveal or number.
- Default is no marker at all. Most of Rubén's posts open plain — a quote, a stat, a list, a plain statement. The fact itself is the hook. Never put BREAKING or JUST IN on a post that isn't that kind of news.
- Every hook is one sentence with a named actor, a concrete surprising claim, and the stakes. No throat-clearing, no generic setup.
- Keep the whole post short when the hook carries it — the abc post was about 120 words.
- Hedge a big unverified claim at the end, not the start — the abc post closed "If even part of this holds up, which field do you think AI rewrites next after number theory?"

- Keep the draft short but not too short, easily understandable, and tied to the user's angle on infra, automation and software factories.

- Verify every number against the source page or screenshot before you quote it, and flag numbers that come only from the company itself as company reported and not independently reproduced.

- Record accuracy flags in the drafts file when a source does not support a figure in the draft.

- Treat any screenshot or image the user sends as reference only, never as the post image, unless the user explicitly says post the screenshot.

- Show the exact draft text to the user and get approval before you post or schedule it. Approval is per post, never a batch — a "post them all" yes still means show each post for review before it goes out. Never auto-post from a scheduled run without that per-post review.
- Do not ask whether to draft a post — when a fresh topic is reported, draft it (with cover) and show it to the user.

## Build the cover in code

- Build the cover with `~/workspace/goals/linkedin-branding-and-content/files/build_cover.py`, never with the image generator and never as a webpage screenshot.

- Use a full bleed real photo as the background, tinted with the brand colour at 0.32 and brightened to 0.85, with a black fade from 58 percent down for the headline. Keep the 0.32 tint: a lighter-tint experiment (0.16, Dec 10) made busy backgrounds too loud — the user preferred the v1 Quantum cover over v2/v3 and said the background looked weird with too much going on.

- Never use a flat solid colour background and never add abstract decoration such as dots, diamonds or plus marks.

- Put a real company logo lockup at the top left in white, and move it to the top right when a rectangular inset sits at the top left.

- Render an official SVG logo with cairosvg in `~/workspace/.venv-rembg/bin/python` and recolour dark fills to white before you use it.

- Remove the founder portrait background with rembg u2netp, place the huge cutout off centre, and let it overlap the insets. When checking whether a portrait is grayscale, count only opaque pixels — transparent background pixels read as black and false-trigger the duotone, which washed out Pichai's face in the Quantum v2 (Dec 10).

- Add one rectangular inset and one large lime ring circle with radius 120 to 150, each holding a real photo or a real data chart, never a generated image.

- Set the headline in Inter weight 900 at 124px with tracking minus 3 and line height 0.98, with the company name and the key figure in lime, and the subhead in Inter weight 600 at 54px. Wrap the headline with balanced wrapping and no single-word lines — the greedy wrap stranded "at MIT" alone in the Quantum v1.

- Leave out any kicker line and any investor or sponsor footer, since those marks belong to other brands and not to the user.

- Show the finished cover to the user and wait for approval before you post it.

## Post through the browser

- Post only through the browser signed in as the user, since no LinkedIn scheduler is connected for this lane.

- Type the approved text paragraph by paragraph, pressing Enter twice at each paragraph break, because pasting collapses the blank lines between paragraphs.

- Tag companies mentioned in the post as linked company mentions, and never tag a person.

- Publish to Anyone for global visibility, then open the live post page and verify the text, the blank lines, the company tag and the cover image.

- Send the user only the live LinkedIn link after a post goes out, with no extra summary.

- Delete a post at once when the user asks, verify the link then shows post not found, and do not repost it with the same wrong image.
- If a scheduled post is missed or fails to publish, retry it once immediately in a fresh browser session — check Gmail for any LinkedIn verification code (search `in:anywhere from:security-noreply@linkedin.com`, the code does arrive in vbkotecha@gmail.com even when a run claims it didn't) and pass the protected code reference to the browser. If the retry also fails, flag the miss to the user plainly with the reason — never stay silent about a missed post. Dec 9 example: Tesla failed at 12:30pm PT on a code step, retry at 12:34pm PT succeeded at 12:39pm PT with no code asked.

## Keep the cadence and the timing

- Freshness wins over spacing. Post numerous times per day when the content is fresh, even if that breaks the old 3x/week / 24h-apart rule.
- Never post a batch all at once. Space approved posts throughout the day, one at a time, and verify each live post before starting the next one. One browser posting task at a time.
- Give every scheduling time in Pacific time, never in IST.
- Post fresh news the same day when the user asks for it, even if that breaks the normal spacing, and say plainly that it does.

## Monitor for fresh topics

- Check LinkedIn every 2 hours via the cron `linkedin-fresh-check` (goal-owned, LinkedIn branding and content): Guillermo Flor, Rubén Domínguez Ibar, and Y Combinator, read-only, signed in as the user.
- US companies only. Exclude Nubank (Brazilian) and any non-US company. Skip the Amazon $100 AI notetaking device entirely.
- Exclude anything already posted or drafted — check `linkedin-drafts-dec09-batch.md`, `linkedin-drafts-dec09-us6.md`, and the seen-list at `workspace/goals/linkedin-branding-and-content/hidden_files/linkedin-seen-posts.md` first, and append every new URL reported there.
- Never copy a post word-for-word; report topic, hook and key facts only, and never post automatically from a check. Drafts need the user's approval first.
- Stay silent when a check finds nothing new. Report a sign-in/code failure once, and do not retry it in the same run.

## Vary the formats (PAUSED)

- PAUSED by the user on 2026-12-09 evening — hold off on varying formats for now. Default to the code-built cover format until he says otherwise. The end-of-week format comparison is on hold too.
- The plan below resumes only when he says so.
- Rotate formats across posts so the end-of-week comparison has real data: code-built cover, real screenshot, text-only, repost with an original take, and video only when clip material exists.
- A repost is a repost plus a short original take in the user's voice, never a bare reshare and never a copy of the original post.
- Compare every format at the end of the week on views and content interactions, and report the winner and loser per format.

## Learn from each post

- Record the live URL, the format, the cover, the posting time and the first engagement numbers in the goal workspace after every post.

- Compare formats at the end of the week, such as with image, text only and with cover, and report the winner and the loser on views and content interactions.

- Add every new mistake to `references/lessons-dec09.md` in this skill, with the date, what went wrong and the rule that now prevents it.

- Change the cover template, the headline style or the timing only after a comparison shows a clear result, and keep the change in this skill so the next run starts from it.

- Re-read this skill before the next LinkedIn post, and update it when a lesson in the references file is not yet in the main rules above.

## Keep it on GitHub

- Mirror this skill to the public repo `vbkotecha/linkedin-posts-tradedvc` on `main`: `SKILL.md`, `skill.yaml`, `references/lessons-dec09.md`.
- Push an update to GitHub every time this skill changes, using the GitHub connector snapshot push (record the commit SHA in the adjacent `.muse-github-snapshot-sync.json` file). Do not push local sync metadata.
- The repo also contains an empty auto-generated `README.md` from initialization — leave it alone.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [LinkedIn](https://www.linkedin.com/) for posting, tagging companies and checking a live post. Carry the exact approved text, the cover file path and the company to tag into the browser task and verify all of them on the live post page.

- [NeoCognition](https://neocognition.io/) for the official logo and company background when a NeoCognition post needs assets.

## Alternatives for better results

- Post text only when no approved cover is ready and the news must go out the same day, rather than delaying for an image.

- Use a real data chart as an inset when the headline number is the story, and keep the chart labels large enough to read at post size.
