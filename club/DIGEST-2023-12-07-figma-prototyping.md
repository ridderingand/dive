---
type: episode-digest
ip: dive-club
class: interview
status: ingested
show: club
guest: Nikolas Klein + Garrett Miller
host: Ridd
title: "Figma prototyping masterclass"
youtube_id: t73m5uW8-Ng
url: https://www.youtube.com/watch?v=t73m5uW8-Ng
published: 2023-12-07
duration_min: 48
tags: [ip/dive-club, prototyping, design-tools, collaboration, product-strategy, feedback, design-systems]
flags: [prototype-feedback]
source: 2023-12-07-figma-prototyping.md
source_type: descript
slug: 2023-12-07-figma-prototyping
generated: 2026-12-14
generator: dive-club-ideas
schema: 1
---

## Summary

Niko (Nikolas) Klein (designer) and Garrett Miller (PM) from Figma's prototyping team walk Ridd through the behind-the-scenes of the advanced prototyping features shipped at Config 2023: variables in prototypes, expressions, the expression builder and inline preview. YouTube title: "A Figma prototyping masterclass from the team who designed it (Dive Club Ep. 27)"; the description says "we get to hear from Niko Klein and Garrett Miller from the prototyping team at Figma." Arc: backstory — on June 6, 2022, a year before Config 2023, an internal all-hands ("Fignation") presentation laid out the plan to reduce "noodle messes"; about six months of open-ended research, interviewing "up to 20 people" across skill levels; two broad uses, demoing/communicating vs validating; people already built realistic prototypes in Figma painfully (a checkout flow via "400 screen combinations"), "a perfect opportunity for a big feature break" (00:00:00-00:03:50) → variables came in as the way to abstract the relation between global state and which variant is shown, removing redundant screens (00:03:50-00:05:07) → collaboration with the design systems team: tokens and variables both hold individual values; "we knew that we needed to build one underlying system," despite design systems needing thousands of tokens and prototyping often only a couple of variables (00:05:07-00:06:56) → Garrett joining: end of summer 2022, former Slack engineer/designer working on the space between design and engineering ("Wouldn't it be nice if the rectangles that were being created by designers were also the rectangles that were being poked by the users?"); prototyping as a "Trojan horse"; in design systems a variable is a source of truth, in prototyping it is state you modify and run expressions on; weekly meetings with design systems continue (00:06:56-00:10:05) → text/variant binding: "It doesn't need to be perfect"; binding works both directions; if a text string has no matching variant, "it just doesn't work," accepted to avoid a complexity cost; designers without a coding background adopted it easily, developers were skeptical (00:10:05-00:13:20) → beta testing: multiplayer means a feature can't be flagged for some members, so entire organizations were invited, starting with smaller trusted teams; goldfish-in-aquarium users; two people rebuilt a CPU; Ridd recalls a full keyboard "within like 45 minutes"; users building "life sized Lego sculptures" from building blocks (00:13:20-00:18:06) → edge cases: "a machine that creates nothing but edge cases"; bug bashes with test-case files as "one of our main insurance policies" (00:18:06-00:19:45) → Niko and engineer John on the expression builder: integrate the engineer so he "cares about the quality of the experience" (00:19:45-00:21:10) → expression builder: "low floor, high ceiling"; an empty text box is daunting, experts want to type; the "operator drawer" lets you click expressions together while typing stays smooth (00:21:10-00:24:02) → surprise addition: inline preview came from a dev-mode prototype built in about a week and set aside; "are you going to finish that?"; maker weeks; turning it off for a day showed how much they missed it (00:24:02-00:28:16) → vision: a customer said engineers used to hold the biggest lever at stakeholder decisions; realistic prototypes give designers "a larger say"; prototyping as laying "a board down and walk over it" across gaps (00:28:16-00:31:19) → **prototyping cultures:** push ideas further, close the empathy gap; validate with users despite vulnerability; internal programs to uplevel prototypers; leadership should expect prototypes in product reviews and give time, since "my design is not done when all the static artifacts are done"; "once you know 15 things that don't work, you'll find the next one that works" (00:31:19-00:35:50) → **fidelity:** bell-curve meme "just build what you need"; for a demo where you know the story, single-path fidelity is fine ("the effect is the thing that matters"); Niko's scrolling prototype an engineer thought another engineer had built; for usability tests where users choose paths, multi-path fidelity that keeps "this fourth wall" up (00:35:50-00:40:56) → scrappy variables: if you duplicate screens for tiny changes or forget to update an animation, "try using one variable"; local interactive components as "efficiency helpers" in scrappy exploration (00:40:56-00:43:30) → future: Garrett on AI helping move "from a rough approximation of a behavior to an actual abstraction," like learning to code from Dreamweaver; Niko on designers and engineers building prototypes together in the collaborative space; Config 2024 plug (00:43:31-end).

**Flags evidence:** prototype-feedback — the guests describe giving prototypes to the people you build for ("try it out, like, what do you think?", 00:32:35), usability testing with prototypes (00:33:15), and choosing multi-path fidelity so users' realistic responses come back (00:39:58-00:40:24). inflight-relevant not set: the discussion is about Figma-native prototypes, not preview links or code-based review.

**Name / ASR notes (disclosed, raw left verbatim):** Descript speaker labels are **Niko**, **Garrett** and **Ridd**. The site/assignment name is **Nikolas Klein**; within the transcript Garrett and Ridd say "Nico" (e.g. 00:14:32, 00:47:29), and the YouTube description uses "Niko Klein". Treat Niko/Nico as the short form of Nikolas. "Fignation" (00:00:00) = Figma's all-hands, left as spoken. "being asked from show" (00:00:30) and "to show cool motto or VP of product at Figma" (00:07:48) are ASR for Figma's VP of Product; YouTube captions render them "Sha" and "show K". Likely Sho Kuwamoto, but not confirmed, so left as spoken. "inlinePuby" (00:26:58) = inline preview. The project's source media filenames mention "Shannon Toliver"; she does not speak in this composition and is not listed as a guest.

## Takeaways (Granola)

granola: none. No "Editing" note for this December 2023 episode exists in Ridd's Dive Granola (a 2023-07-01 to 2024-03-01 date listing returned no notes). The later "Editing Figma Make episode" note (not_mtbrjswdxthuqu, 2025-07-24) is for a different episode and was not used. Gold below is descript-marker only.

## Mile Markers

Timecodes are Descript edit-time. YouTube = Descript + offset: **about +1:04** for the whole episode (per-minute medians +1:02 to +1:06), confirmed with 3 spot checks against yt-dlp auto-captions (en-orig); the YouTube chapters are a flat +60 s from the Descript markers. See the raw transcript header.

| Timecode | Topic | Key claims | Gold |
| --- | --- | --- | --- |
| 00:00:00 | Backstory to Config 2023 | June 6, 2022 internal all-hands plan to reduce noodle messes; open-ended leadership ask; up to 20 interviews across skill levels; demo/communicate vs validate uses; realistic prototypes possible but painful (400 screen combinations), opportunity for a big feature | descript-marker |
| 00:03:50 | Building on top of variables work | Variables abstract the relation between global state and shown variants, removing redundant screens | descript-marker |
| 00:05:07 | How the design team collaborated | Tokens and variables both hold values; design systems needs thousands of tokens, prototyping a few variables; one underlying system, not two | descript-marker |
| 00:06:56 | Garrett joining Figma | Joined end of summer 2022 from Slack engineering and a startup; design-engineering gap; prototyping as Trojan horse; variable as source of truth vs mutable state; ongoing weekly meetings with design systems | descript-marker |
| 00:10:05 | The design process for text variables in prototypes | Variant binding works both directions; unmatched text string just doesn't work, accepted vs complexity cost; non-coding designers adopted it, developers doubted it; intuitive abstractions over technical perfection | descript-marker |
| 00:13:20 | How Figma beta tests new features | Multiplayer means whole organizations must be flagged; started with usability tests, then small trusted teams/individuals; goldfish metaphor; CPU rebuild; keyboard in 45 minutes; life-sized Lego sculptures | descript-marker |
| 00:18:06 | How Figma keeps track of edge cases | "machine that creates nothing but edge cases"; bug bashes with test-case files; always find bugs, sometimes in other parts of Figma | descript-marker |
| 00:19:45 | How Niko collaborates with engineers | Doesn't design every edge case; integrate engineer (John) so he cares about experience quality; pulls engineers into design empathy | descript-marker |
| 00:21:10 | Designing a powerful expression builder (while keeping it simple) | Low floor, high ceiling; empty text box daunting; experts type; operator drawer for clicking; smooth typing was the hard edge-case work | descript-marker |
| 00:24:02 | A surprise addition to the project | Inline preview from a one-week dev-mode prototype set aside; prototyping team picked it up; largely shipped as prototyped, months of polish; maker weeks; missed it when flag off | descript-marker |
| 00:28:16 | Figma's vision for prototyping | Engineers used to have the biggest lever at stakeholder decisions; realistic prototypes give designers a larger say; design a larger seat at the table; shared artifacts between designers and engineers | descript-marker |
| 00:31:19 | Traits of the best prototyping cultures | Push ideas further; close empathy gap; validate with users despite vulnerability; internal programs; leadership expectations and time; design not done at static artifacts; 15 things that don't work | descript-marker |
| 00:35:50 | Strategies for fidelity levels in prototyping | Bell-curve meme "just build what you need"; effect matters; single-path fidelity for demos where you know the story; scrolling prototype story; multi-path fidelity for user tests to keep the fourth wall | descript-marker |
| 00:40:56 | How to build scrappy prototypes with variables and local components | Signals: duplicating screens for tiny changes, missed updates; try one variable; local interactive components; design system concepts used scrappily as efficiency helpers | descript-marker |
| 00:43:30 | Translating prototyping vision into shipping | Marker only (no separate content before 00:43:31) | descript-marker |
| 00:43:31 | The potential future of prototyping in Figma | AI to move from rough behavior approximation to abstraction and remove tedious steps; Dreamweaver learning analogy; designers and engineers building prototypes together; Config 2024 June 26-27 | descript-marker |

## Notable Quotes

> "It doesn't need to be perfect." — Niko (00:10:53; continues in the same paragraph: "iT needs [00:11:00] to be something that enables designers to be more creative")

> "in a design systems world, a variable is almost, it's, it's a source of truth." — Garrett (00:08:55)

> "Yeah, right. Yeah, we've joked in the past, actually, that we have created a machine that creates nothing but edge cases, right?" — Garrett (00:18:37)

> "my job is to find a way to communicate the story on how this feature should feel." — Niko (00:39:06)

> "my design is not done when all the static artifacts are done." — Niko (00:34:54)

> "once you know 15 things that don't work, you'll find the next one that works right." — Niko (00:35:19)

> "They're efficiency helpers. they're not just helpers for efficiency at scale." — Niko (00:43:13)
