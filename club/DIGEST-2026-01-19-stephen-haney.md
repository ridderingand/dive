---
type: episode-digest
ip: dive-club
class: interview
status: ingested
show: club
guest: Stephen Haney
host: Ridd
title: "The 2026 AI Design Field Report (tools, process, and what's working)"
youtube_id: Y0n6F9VlLVc
url: https://www.youtube.com/watch?v=Y0n6F9VlLVc
published: 2026-01-19
duration_min: 45
tags: [ip/dive-club, ai-creative-tools, design-tools, prototyping, design-engineering, collaboration, ai-impact, product-strategy]
flags: [prototype-feedback, coded-prototypes, inflight-relevant]
source: 2026-01-19-stephen-haney.md
source_type: descript
slug: 2026-01-19-stephen-haney
generated: 2026-12-14
generator: dive-club-ideas
schema: 1
---

## Summary

Stephen Haney, founder of the design tool Paper, spent recent months talking with designers and executives at companies such as Atlassian, Shopify and Notion about how top teams actually use AI. He walks Ridd through that "field report" and how it is shaping Paper's strategy: AI mandates in performance reviews, designer forks of production repos, more Claude Code and Cursor than cloud-hosted prototyping tools, handoff that is not dead, the new localhost sharing problem, and a future where canvas, IDE and coding agent talk to each other. This is a different recording from the catalog's 2025-05-16 Stephen Haney episode.

Speaker labels: the Descript export uses diarization labels. **Speaker 5 = Stephen (guest)**; **Speaker** and **Speaker 3 = Ridd (host)**; **Speaker 6** is one unclear "Yeah," at 00:16:41 (see the raw transcript header). Quotes below are attributed by these mappings.

Arc: **the new "should designers code?"** The AI-era version is "should designer ship"; Stephen sides with much of what "Kari" said but is biased toward craft; AI is "an amazing tool, for, especially like stateful prototyping"; design and engineering are not the same thing; design is "an expansion of… problem space", "design as a search"; collaboration was lost when work moved to local dev (00:00:00-00:02:34) → **continuum:** from low-fidelity vision through product design to building, pixel precision, design engineering, backend choices and pagers; "Designers aren't gonna start wearing pagers" (00:02:34-00:04:01) → Ridd's double-diamond lens: words and arrows for early exploration, code in the second diamond; Stephen prefers Basecamp hill charts and Shape Up; AI removes constraints; a Shopify designer could finally show engineers where modal focus should go; vision: agents do the building, with canvas, IDE and text as input methods; Paper desktop app with local file system and MCP (00:04:01-00:09:38) → **field report:** ground truth over Twitter hype; companies "all pretty much doing the same thing" (00:09:38-00:10:58) → AI use mandated in designer performance reviews; stateful prototyping is the unlock; designers fork production into "designer copies of their repos… like a designer playground"; "nobody is pring to prod" (00:10:58-00:12:31) → more Claude Code and Cursor than Lovable, "Rept", v0, because the "starting place" is your real app; startups differ; "handoff is dead" is not what he sees; specs with more information (00:12:31-00:15:47) → Ridd, at a seed-stage startup, now fixes polish with his own PRs; at Paper "everyone Codes, everyone ships" (00:15:47-00:17:33) → **the new Localhost problem:** maintaining two copies of the app; local setup, linting, painful sharing, no real-time collaboration; one company built "a vibe code sharing platform" that deploys previews; Ridd doesn't know how to share his coded deliverables or which Vercel link to send; preview links are built for engineering; people prompt version pickers and markdown state lists (00:17:33-00:21:38) → **is it faster?** A four-week prototype may not be faster; "I'm not sure that I'm actually faster. It's certainly easier."; Ridd spent two days on a Lovable prototype that solved the wrong problem; "Tommy" tweet (00:21:38-00:24:42) → **network effects:** Ridd's engineer approved his PR after just playing with it; Tailwind and component libraries locking in (00:24:42-00:28:05) → **Paper strategy:** Figma's proprietary format constrains AI; Paper as an open, programmable canvas; coding agent as central orchestration; agent in Paper replacing the layer tree; canvas as context; stateful prototyping with your repo, share by link with a PM (00:28:05-00:35:05) → **source of truth:** "designs, being disposable is like a good thing"; LLMs translate between formats (00:35:05-00:36:37) → **Tailwind partnership** (00:36:37-00:39:06) → advice: lean in, have fun, don't buy the hype, watch who is in the replies; Carpathy feeling behind (00:39:06-end).

Flags evidence: `prototype-feedback` — sharing coded prototypes for review is a recurring pain: "sharing is really painful. There's no real time collaboration" (00:19:14); Ridd: "the last few design deliverables that I've had, have been more in this iteration second diamond and. I don't actually really know how to share them" (00:19:48); designers prompt "a version picker… because I, I have two different versions I want my stakeholder to see" (00:20:26). `coded-prototypes` — big-company designers work in forked production code as "designer playgrounds" (00:11:53-00:12:28), and Paper plans stateful prototyping where "if you wanna just send it to your pm you can just send them a link and they can come in and look at your prototype" (00:32:47). `inflight-relevant` — set alongside both; one company "has built this entire like, vibe code sharing platform… it deploys a preview for them" (00:19:14).

*Name and spelling flags (disclosed, not silently corrected in the raw transcript):* (1) **"Kari"** (00:00:24, 00:01:48, 00:04:01, 00:23:33) and **"Cari"** (00:05:37) are **Karri**; the YouTube description mentions "the great Ryo vs. Karri debate". (2) **"Ryan"** at 00:01:13 ("Ryan at one point said, uh, it's the same thing") is likely **Ryo**; not verified. (3) **"or Cell"** (00:09:38, "Shopify or Cell Notion") is likely **Vercel**. (4) **"Rept"** (00:13:03), **"replicate"** and **"repli"** (00:13:03-00:14:00) are **Replit**. (5) **"VL"** (00:19:48) and **"versel"** (00:20:10) are **Vercel**. (6) **"Radis"** (00:26:31) is likely **Radix**. (7) **"pill chart"** (00:05:57) is **hill chart** (Stephen says "Hill charts" at 00:05:48). (8) **"LMS"** (00:36:57) is **LLMs**. (9) **"modules"** (00:35:05, "my previous company") is kept as transcribed. (10) The YouTube welcome and cold-open captions spell the guest "Steven".

## Takeaways (Granola)

Source: Granola note **"Editing Stephen Haney (2)"** (`not_g0wv3rgpf4dnjt`, https://notes.granola.ai/d/not_g0wv3rgpf4dnjt, created 2026-01-14 11:31 AM ET, updated 2026-02-03 3:15 PM ET) in Ridd's **Dive** Granola account. Ridd's typed private notes = highest weight. This note has **no "Clips" or "Takeaways" heading**. Ridd typed an opening quote, a section titled **"His research notes"**, Description, Title Ideas and Show Notes. The research notes are recorded below as his typed layer.

**Ridd's typed opening quote:** "I've been talking to designers at Atlassian, at Shopify or Cell Notion like all these companies, and I kind of like, I've come to you to share what I've learned." (verified at 00:09:38) — what companies are actually doing doesn't really match up to what you're seeing on Twitter (verified: "is not necessarily matching up to what you'll read on Twitter" at 00:09:38-00:10:00).

**Ridd's typed "His research notes" (typed layer):**

- "if you're looking to work at a top company, you should probably think start skilling up in, in a way that fits into this world" (verified verbatim at 00:10:41)
- AI usage is being mandated in performance reviews for designers (verified: 00:10:58)
- Very few designers at big companies are PRing to prod. Handoff isn't dead. Designers are just handing over functional prototypes with way more context instead. (verified: 00:11:53-00:12:00, 00:14:42-00:15:00)
- But they are forking production and creating designer copies of their repos almost like a designer playground (this is the Dessn value proposition) (verified: 00:11:53-00:12:28)
  - The "new friction" is environment variables and local databases and linting and deploys (verified in part: local environment and linting at 00:19:01-00:19:14)
- He's seeing a lot more Claude Code and Cursor than v0 and Replit because of the value of designing in production (verified: 00:13:03-00:13:39)
- Seed stage companies are already coding and shipping PRs (verified: 00:14:20-00:14:37; Ridd's own flow 00:15:47-00:16:32)
- Thew new localhost problem → "one of the companies he interviewed built a custom vibe code sharing platform where it creates a preview for them" (verified: 00:19:14)
  - (empty typed sub-bullet)
- People are building their own tools (ex: version pickers, markdown files that list all permutations of component state, branding exploration tools, etc.) (verified: 00:20:26-00:21:23)
- When we first talked they weren't doing anything related to prototyping but their vision for how design will work in the future is clear now:
  - (empty typed sub-bullet; verified in substance: stateful prototyping in Paper, 00:32:30-00:33:02)
- Design as disposable and no longer being the source of truth (verified: 00:35:05-00:35:19)
  - (empty typed sub-bullet)

**Description (provenance):** How designers are working at startups vs. big companies.

**Title Ideas (provenance):** AI Design Field Report.

**Show Notes (provenance):** Basecamp's "Shape Up" philosophy.

## Mile Markers

Timecodes are Descript edit-time. YouTube = Descript + offset: **+1:03** (00:00:00-00:03:59), **+2:19** (00:04:01-00:19:41), **+2:49** (00:19:48-end). All confirmed against YouTube auto-captions; see the raw transcript header. YT times in parentheses below use those offsets.

| Timecode | Topic | Key claims | Gold |
| --- | --- | --- | --- |
| 00:00:00 | YouTube intro / cold open (YouTube-only) | Not in Descript as a timeline. Ridd's cold open ("There's been a heck of a debate around the future of coding and design tools lately…") with Stephen clips ("I've been talking to designers at Atlassian, at Shopify…"), then Ridd's welcome introducing Stephen as founder of Paper. Interview starts at YT 01:02.8 = D 00:00:00. | inferred |
| 00:00:00 | The new version of "should designers code?" | Header (Descript marker; YT chapter 1:02). AI-era version: "should designer ship"; "yes, if you want to" (00:00:00). Paper is biased toward craft. AI is great for stateful, interactive prototyping; Figma prototyping is "drawing noodles" (00:00:24-00:01:13). Design and engineering are not the same; "Ryan" said it's the same thing. Design as expansion of problem space; "Kari posted design as a search" (00:01:48). Local dev lost Figma-era sharing (00:02:02). (YT +1:03) | descript-marker |
| 00:02:34 | Stephen's continuum for building products | Header (Descript marker; YT chapter 3:36). Continuum chart made in Paper: low-fidelity vision (founder/CEO/PM) → product design questions → building, pixel precision, design engineering → backend specifics → pagers (00:02:34-00:03:29). Handoff still exists; "Designers aren't gonna start wearing pagers" (00:03:46). Ridd's double-diamond lens: word maps early, code later (00:04:01-00:05:20). Hill charts and Shape Up (00:05:48-00:06:02). Tools that remove constraints are good; prompting beats screenshotting production into Figma (00:06:02-00:06:38). Shopify designer showing modal focus (00:06:48-00:07:04); Ridd: that's UX missing from deliverables. Hype claims that canvas tools are gone are not true; agents plus input methods; Paper desktop app, MCP (00:07:30-00:09:14). (YT +1:03, then +2:19 from 00:04:01) | descript-marker |
| 00:03:59 | Sponsor block: Framer, Mobbin (YouTube-only, skippable) | Not in Descript. YouTube inserts Ridd's Framer custom-domain read and Mobbin read (YT 05:03-06:13) between D 00:03:59 and D 00:04:01. Offset goes from +1:03 to +2:19. | inferred |
| 00:09:38 | What Stephen has learned researching today's top design teams | Header (Descript marker; YT chapter 11:56). Everyone talks to a tool maker; conversations with designers at Atlassian, Shopify, "or Cell", Notion; "field report"; ground truth over hype (00:09:38-00:10:28). Anonymous; companies "all pretty much doing the same thing"; skill up for this world (00:10:41). AI use "being mandated in performance reviews for designers" (00:10:58). Stateful prototyping is the unlock (00:11:26). Forking production: "nobody is pring to prod"; designer copies of repos, "like a designer playground" (00:11:53-00:12:28). Ridd's typed research notes. | takeaway |
| 00:12:52 | Claude Code/Cursor vs. AI prototyping tools | Header (Descript marker; YT chapter 15:10). "A lot more, uh, cloud code and cursor than lovable Rept V zero" (00:13:03). Local tools start from your real app or a fork; hosted tools start more from scratch (00:13:22-00:14:00). Desktop app for repo access. Startups are different (00:14:20). "It's still handoff"; specs with more information; designers don't want to PR to production and take on pager duty (00:14:42-00:15:28). Ridd's typed notes. | takeaway |
| 00:15:47 | An example of designers shipping at startups | Header (Descript marker; YT chapter 18:05). Ridd: seed-stage, his own boss; canvas for greenfield, traditional handoff, then "I just make a PR and I fix all of them" (00:15:47-00:16:32). At Paper "everyone Codes, everyone ships" (00:16:43). Stephen: startups are harder; lean into doing multiple things (00:16:50-00:17:25). Ridd's typed notes: seed stage shipping. | takeaway |
| 00:17:33 | The new Localhost problem | Header (Descript marker; YT chapter 19:51). Ridd asks whether companies set up designer forks top-down. Two copies of the design system, now two copies of the app (00:18:24). Lost cloud sharing and real-time cursors; local setup; linting (00:18:48-00:19:14). "Sharing is really painful"; one unnamed company built "a vibe code sharing platform" like an FTP server that deploys previews (00:19:14). Ridd doesn't know how to share coded deliverables or which "VL deployment link" to send (00:19:48-00:20:01). "versel preview links… the best it gets" but not a canvas (00:20:10-00:20:26). Prompted version pickers; markdown file listing state permutations as handoff, then controlling prototype state (00:20:26-00:21:06). Ridd's typed notes: localhost problem, people building their own tools. Evidence for flags. (YT +2:19, then +2:49 from 00:19:48) | takeaway |
| 00:19:41 | Talent Network read (YouTube-only, skippable) | Not in Descript. YouTube inserts the Dive Talent Network read (YT 22:05-22:37) between D 00:19:41 and D 00:19:48. Offset goes from +2:19 to +2:49. | inferred |
| 00:21:38 | Is AI prototyping actually faster? | Header (Descript marker; YT chapter 24:26). A designer spending four weeks on a dialed-in prototype: faster? "Not sure." Executives rewarded for AI adoption. Is software better or quicker? "I'm not sure that I'm actually faster. It's certainly easier." (00:22:19). Ridd: two full days on a Lovable prototype, "I wasn't even solving the right problem" (00:23:07-00:23:33); don't compress the thinking. "Tommy" tweet: working with designers vs AI (00:23:52-00:24:16). | descript-marker |
| 00:24:42 | The network effects of AI | Header (Descript marker; YT chapter 27:30). Ridd: stack differences will widen; his engineer approved a PR after just playing with it, trusting Opus (00:25:06-00:25:26); TypeScript/Tailwind/Supabase/Next flywheel. "Is this peak library"; Tailwind, "Radis" lock-in (00:26:20-00:26:43). Job titles will differ. Don't fix old flows; build new ones (00:27:10-00:27:52). | descript-marker |
| 00:28:05 | How Paper's product strategy has evolved | Header (Descript marker; YT chapter 30:53). Paper ~14-15 months old; Figma's proprietary format constrains AI (00:28:25-00:28:55). Was anti-MCP; now sees tools seeing into each other; open, programmable, "everything's an API" (00:29:27-00:29:57). Coding agent as central orchestration; canvas and IDE as input methods (00:30:26-00:31:06). Agent in Paper replacing the layer tree; canvas as context management (00:31:24-00:32:16). Stateful prototyping with your repo; send a PM a link (00:32:30-00:32:47). Shift since last conversation; core engine matured; build log (00:33:02-00:33:49). Ridd asks whether design lags code. Ridd's typed note on Paper's future vision. | takeaway |
| 00:35:05 | The changing role of design tools as the source of truth | Header (Descript marker; YT chapter 37:53). At "modules", design's source of truth was Figma; "designs, being disposable is like a good thing" (00:35:05-00:35:19). LLMs translate between formats; seamless flow is years out (00:35:19-00:35:55). Get stateful components back onto a canvas (00:36:11). Ridd's typed note. | takeaway |
| 00:36:37 | Paper's Tailwind partnership | Header (Descript marker; YT chapter 39:25). "LMS use tailwind"; shared philosophy; Tailwind gets early builds, SVG color editing (00:36:57-00:37:38). Tailwind-aware agent; import/export idiomatic Tailwind; components copied out and pasted into LLMs (00:37:52-00:38:11). Tokens and theming based on Tailwind's approach rather than separate design and engineering systems (00:38:11-00:38:39). | descript-marker |
| 00:39:06 | Stephen's advice to designers | Header (Descript marker; YT chapter 41:54). "Father Steven's advice": lean in, have fun, scale up, play with tools. "You're probably not left behind." Watch out for people selling; check who is in the replies (00:39:06-00:40:10). Effortlessness of AI prototyping. Ridd: process now differs per project (00:40:32-00:41:41). Extremes on both sides; times of change are opportunities (00:41:52-00:43:00). Carpathy tweet about feeling behind (00:43:05-00:43:43). Ridd received TestFlight apps from designers over the break. Sign-off; open DMs. | descript-marker |
| 00:44:52 | Stack end card (YouTube-only, skippable) | Not in Descript. YouTube adds Ridd's "my stack" end card from YT 47:43. | inferred |

## Notable Quotes

- **00:00:24** (YT 01:27) — **Stephen Haney (Speaker 5):** "I think that clearly AI is like an amazing tool, for, especially like stateful prototyping, interactive prototyping."
- **00:09:38** (YT 11:57) — **Stephen Haney (Speaker 5):** "And what I see these companies actually doing, is not necessarily matching up to what you'll read on Twitter."
- **00:10:58** (YT 13:17) — **Stephen Haney (Speaker 5):** "the first big takeaway is that AI usage is being mandated in performance reviews for designers."
- **00:14:42** (YT 17:01) — **Stephen Haney (Speaker 5):** "Another big thing is like, it's still handoff. I've seen some claims, like handoff is dead. you know, designers can code now. I'm not seeing that at all."
- **00:18:24** (YT 20:43) — **Stephen Haney (Speaker 5):** "And now it's like, well now we're gonna maintain two copies of our app, like the real copy and then the designer copy."
- **00:19:14** (YT 21:33) — **Stephen Haney (Speaker 5):** "sharing is really painful. There's no real time collaboration"
- **00:19:48** (YT 22:37) — **Ridd (Speaker):** "the last few design deliverables that I've had, have been more in this iteration second diamond and. I don't actually really know how to share them."
- **00:20:26** (YT 23:15) — **Stephen Haney (Speaker 5):** "but it just doesn't compare to being in a canvas."
- **00:22:19** (YT 25:08) — **Stephen Haney (Speaker 5):** "I'm not sure that I'm actually faster. It's certainly easier."
- **00:32:47** (YT 35:36) — **Stephen Haney (Speaker 5):** "if you wanna just send it to your pm you can just send them a link and they can come in and look at your prototype."
- **00:35:05** (YT 37:54) — **Stephen Haney (Speaker 5):** "designs, being disposable is like a good thing."
- **00:39:29** (YT 42:18) — **Stephen Haney (Speaker 5):** "Don't buy into the hype too much. You know, you're probably not left behind."
