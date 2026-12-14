---
type: episode-digest
ip: dive-club
class: interview
status: ingested
show: club
guest: Luis Ouriach
host: Ridd
title: "Strategies for using variables in Figma"
youtube_id: ehlD_PUzExI
url: https://www.youtube.com/watch?v=ehlD_PUzExI
published: 2023-08-10
duration_min: 43
tags: [ip/dive-club, design-systems, design-tools, collaboration, ai-creative-tools, tool-bending]
flags: []
source: 2023-08-10-luis-ouriach.md
source_type: descript
slug: 2023-08-10-luis-ouriach
generated: 2026-12-14
generator: dive-club-ideas
schema: 1
---

## Summary

Luis Ouriach (designer advocate at Figma; joined June 2020) talks with Ridd about how designers and teams should adopt Figma variables, a few weeks after variables were unveiled at Config 2023. This is his 2023 episode (YouTube "Luis Ouriach - Strategies for using variables in Figma (Dive Club Ep. 12)"); the catalog's 2026-03-10 Luis Ouriach episode is a separate, later recording. Arc: joined Figma from the professional plan and went "way more component focused," publishing resources; drilled customers on tokens, naming architecture and aliasing levels, then prepared Config assets and spoke on stage "in front of 4, 000 people" about something he "technically didn't know about very much" months earlier (00:00:00-00:03:18) → learning in public: Ridd says Luis's Twitter replies are "the best place to learn about tokens or variables on the internet right now"; Luis wants to open the door for people about to hit the same walls, not be attached to "being right or wrong," and run a "feedback loop of share, feedback, share, feedback, publish" (00:03:18-00:05:17) → **don't copy public systems:** "people mostly copying publicly available systems, which is great, but also kind of problematic"; take your existing work and retrospectively build the variables to support it (00:05:17-00:06:29) → product-owner lens: first ask whether you need variables at all and whether it helps the business; advice is similar across team sizes, only the amount and surrounding process change; a UI kit succeeds if it gives a foundation "rather than the answer" (00:06:29-00:07:55) → startups: wait for product-market fit before larger-company complexity, but small wins like border-radius and auto-layout spacing variables reduce errors in production (00:07:55-00:09:33) → string variables: "very easy to think of them as a content database," but keep them as close to the design as possible unless they are global, like a translation database (00:09:33-00:11:31) → primitive ("call it what it looks like," green/300) → semantic (background success) by alias; component-level tokens are "contentious" but Luis likes them for findability (searching "input" instead of "background inactive"); if used, hang semantic and component off primitive at the same level (00:11:31-00:16:34) → starting from scratch: use the fewest variables that support the most cases; run a workshop asking people what they would call every color on a screen and group the answers, because findability drives adoption (00:16:34-00:18:01) → red flags: many variables with the same value; predicting variables you never need, like hover/focus/disabled for everything (00:18:01-00:19:06) → semantic naming: split by application (background, text, icon, border), then states, then modes; nail the default mode, duplicate the screen into dark mode and adjust pairs side by side (00:19:06-00:21:41) → library structure: a one-person team may not need the primitive/semantic split; bigger teams should not expose primitives; prefixing a collection with an underscore or period is "a little bit fragile," so Luis prefers primitives and semantics in separate files for permissions and separate release cycles (00:21:41-00:25:25) → avoid "on" syntax: theming should be defined by the parent or container, like CSS, going top-down; names like "text on overlay" mean "we've got around the system in a negative way" (00:25:25-00:30:15) → existing systems: ask how complex the setup is; keep Token Studio where it serves a pipeline, white label or JSON sync; small wins are radius, padding and gap, and consolidating light/dark/high-contrast styles into one collection with modes; keep using styles and "feed them with the variables" (composite tokens); don't let the Figma roadmap decide your system (00:30:15-00:34:59) → AI in Figma: "reduce inefficiency," not "replace ideation"; admin, file invites, canvas organization, and matching a raw hex to a system variable, which Ridd calls positioning AI "as a potential auditor or linter" (00:34:59-00:37:46) → quick hits: Foundation Icon Scaler and Organizer plugins; Shift+Enter/Enter layer navigation with batch rename; Flappy Bird made with variables; proudest file is the "design systems structure megafile" and a variable boilerplate meant to spark internal discussion (00:37:46-end).

**Name / ASR notes (disclosed, raw left verbatim):** speaker labels are **Luis** and **Ridd**, both correct. Descript marker typos left as-is: "Variables through the lense of a product owner" (00:06:29), "Practical advice with regarding to texturing variables" (00:09:33; YouTube chapter reads "How to leverage text string variables," and the body is about string/text variables), "Stratey for structuring libraries with variables" (00:21:41). Ridd says "the GIF of the Floppy Bird one" (00:40:51) while Luis says "Flappy Bird" (00:40:34) — same Flappy Bird prototype. No other name corrections.

## Takeaways (Granola)

granola: none. No "Editing" note for this 2023 episode exists in Ridd's Dive Granola (a 2023-07-01 to 2024-03-01 date listing returned no notes; the earliest Dive editing notes found are from June 2024). The later "Editing Luis" note (not_xucns9tpzjpdg1, 2026-03-06) belongs to the 2026-03-10 episode and was not used. Gold below is descript-marker only.

## Mile Markers

Timecodes are Descript edit-time. YouTube = Descript + offset, measured against yt-dlp auto-captions (en-orig) and spot-checked (details in the raw transcript header): **+1:05** (00:00:00-00:06:13); **about +0:52 shrinking gradually to about +0:41** (00:06:27-00:26:59; YouTube skips a ~13-16 s gap in the Descript cut at 00:06:13-00:06:29); **about −0:04 drifting to about −0:09** (00:27:08-end; YouTube cuts Luis's first answer on naming syntax, D 00:26:21-00:27:08). The offset is not constant, and the YouTube chapters (+60 s flat) do not reflect the cuts, so remap every quote individually before any public clip list.

| Timecode | Topic | Key claims | Gold |
| --- | --- | --- | --- |
| 00:00:00 | Active learning for best-practice advice | Joined Figma June 2020; org-plan customers talking design systems at scale were "alien"; pivoted to component-focused practical guides, "publish, publish, publish"; asked customers about tokens, naming architecture, aliasing levels; prepared Config assets, spoke "in front of 4, 000 people" on something new to him months before | descript-marker |
| 00:03:18 | Continual sharing and feedback | Ridd: Luis's Twitter replies are the best place to learn tokens/variables; Luis: open the door for people about to hit the same walls; not attached to being right or wrong; loop of "share, feedback, share, feedback, publish"; responsibility to amplify people doing good work without his platform | descript-marker |
| 00:05:17 | How big companies are handling tokens | Common thread: copying publicly available systems, "great, but also kind of problematic"; what applies to one company doesn't apply to another; retrospectively build variables for your existing work to learn what you need | descript-marker |
| 00:06:29 | Variables through the lens of a product owner | First ask whether you need it and whether it helps the business; baseline advice is similar across team size/industry, only amount and process differ; UI kits should give a foundation "rather than the answer" | descript-marker |
| 00:07:55 | Variables & primitives as a startup | Need product-market fit before larger-company complexity; efficiency is core to design; border-radius and auto-layout spacing variables improve consistency and cut production errors | descript-marker |
| 00:09:33 | Practical advice on string (text) variables | Easy to treat as a content database, "but that's not necessarily how it should be used"; keep them close to the design unless global (e.g. translations for a button); decide location by application, like components | descript-marker |
| 00:11:31 | Primitive, semantic & component-level tokens | Primitive = "call it what it looks like"; semantic = intention (background success); alias primitive into semantic; component tokens contentious, useful for component-level versioning; Luis likes them for findability; if used, semantic and component at the same level under primitive | descript-marker |
| 00:16:34 | Core primitives starting from scratch | Fewest variables to support the most cases via the semantic layer; workshop: ask people what they'd call every color on a screen, group themes; findability in the search panel drives adoption; "background success" may need to be "background positive" for your team | descript-marker |
| 00:18:01 | Red flags in your design system | Many variables with the same value can be good or bad; biggest red flag is predicting variables never needed (hover/focus/disabled for everything); build and release as needs come up | descript-marker |
| 00:19:06 | Semantic naming system | Break color down by application (background, text, icon, border), then states, then modes; nail the default mode, feed primitives in, duplicate screen to dark mode and check contrast and pairs; side-by-side dance between panels and screen | descript-marker |
| 00:21:41 | Strategy for structuring libraries with variables | One-person team may skip primitive/semantic split; don't expose primitives to consuming files; underscore/period prefix "a little bit fragile"; prefer primitives and semantics in separate files for permissions and separate release cycles; plan for multiple brands/products | descript-marker |
| 00:25:25 | Avoiding "on" syntax (after "pre planning… make a map in FigJam") | Ridd recalls a developer arguing for an "on material" token; Luis: naming should aim at simplicity and comprehension but not crowbar in words; theming should be defined by the parent/container, top-down like CSS; "text on overlay" = getting around the system negatively | descript-marker |
| 00:30:15 | Integrating new Figma features into an existing design system | Ask how complex the existing setup is and the migration cost; keep Token Studio if it supports a pipeline, white label or JSON sync; small wins: radius, padding, gap; consolidate light/dark/high-contrast styles into one collection with modes; keep styles, feed them with variables; don't decide your system by the Figma roadmap | descript-marker |
| 00:34:59 | Future role of AI in Figma | "reduce inefficiency at all stages," not "replace ideation"; admin, inviting collaborators, organizing frames; catch wrong system implementations, match raw hex to a variable; Ridd: AI as "auditor or linter"; Luis: "the designers equivalent of" a robot vacuum | descript-marker |
| 00:37:46 | Underrated Figma plugin | Foundation Icon Scaler generates icon size variants; Organizer (built by "a good friend Luke") orders frames on the canvas daily; relies more on shortcuts than plugins | descript-marker |
| 00:39:24 | Power move to commit to muscle memory | Enter drills into layers, Shift+Enter goes back; combine with Cmd/Ctrl+R batch rename and plugins like Styler; Ridd adds Option+L to collapse folders | descript-marker |
| 00:40:17 | Cool use case for variables in a prototype | Flappy Bird made with variables, "way beyond my level of understanding"; games show people pushing the feature | descript-marker |
| 00:40:51 | Luis's most proud Figma file | "design systems structure megafile," organizing files regardless of team size; variable boilerplate gives foundational starting points to spark internal discussion; Ridd: "Sometimes you just need something to react to" | descript-marker |

## Notable Quotes

> "The common thread that I do see is people mostly copying publicly available systems, which is great, but also kind of problematic because they have figured it out for their company." — Luis (00:05:32)

> "I think a UI kit would be way more successful if it gave you some sort of foundation rather than the answer." — Luis (00:07:42)

> "Sure, the primitive level is the, call it what it looks like." — Luis (00:12:13)

> "The biggest red flag that even I have done when I've been playing around is predicting variables that I end up never needing." — Luis (00:18:35)

> "So continuous styles, feed them with variables, and everyone should be pretty happy." — Luis (00:34:53)

> "I get asked this semi regularly, and my perspective is that I would like to reduce inefficiency at all stages. I wouldn't like to replace ideation." — Luis (00:35:19)
