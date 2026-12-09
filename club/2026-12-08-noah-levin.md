---
schema: 1
ip: dive-club
show: club
type: transcript
youtube_id: qXQ1WzNxicE
slug: 2026-12-08-noah-levin
source_type: descript
source: https://web.descript.com/d7c92a9b-385f-4eaa-9e45-745e446271ac (project "Noah Levin" in Deep Dives/Fall 2026, composition "Noah Levin Final" 75822717-c8a7-499b-b50c-5f63924d87a8)
guest: Noah Levin
host: Ridd
title: "The new way Figma builds Figma (in Figma)"
published: 2026-12-08
duration_min: 58
generated: 2026-12-09
generator: dive-club-ideas
---

Speaker labels in Descript are mapped to names in this project: **Noah = Noah Levin (guest, VP of Design at Figma)** and **Ridd (host)**. A few short backchannels carry no label and are resolved by context. Labels and ASR spellings are NOT corrected here (see digest for name-slip flags). Markdown export 2026-12-09 via the Descript API (export_transcript: speaker labels on speaker change, markers on, timecodes at every paragraph / speaker change / marker + every 60 s).

Composition choice: the project "Noah Levin" (`d7c92a9b-385f-4eaa-9e45-745e446271ac`) lives in Deep Dives/Fall 2026 and was last updated 2026-12-08 08:10 ET, before the YouTube publish at 08:55 ET. This export is the composition **"Noah Levin Final"** (75822717-c8a7-499b-b50c-5f63924d87a8, 57:34 = 3,453.8 s; the export runs 00:00:00-00:57:32 and ends on Noah's "It's been a lot of fun"). It was chosen because it opens on Noah's "There are two big moments, for us internally that have shifted our, our practices", which is where the YouTube interview starts (YT 00:50, YouTube chapter "How Figma builds Figma in Figma"), and because all 12 of its Descript markers match the 12 post-Intro YouTube chapter titles exactly, in order. The composition **"Noah Levin · Episode"** (f166b8f7-fa6c-4848-80af-990521480b7b, same duration 3,453.8 s, published unlisted on Descript 2026-11-27) was not exported. The composition **"Noah Levin (order 66)"** (0157d72c-2b73-4a1d-b53b-4e72d7c04f7c, 51:35) was NOT used: it opens on Noah's "I have always been passionate about prototyping", which in the published video comes at YT 02:31 (D 00:01:36 in this cut, the order-66 cold open reused in this cut's intro section); it has only 7 of the 12 chapter markers; and its caption offsets drift steadily (about +2:33 near its start to about +7:00 near its end), so it is a different, re-timed cut. The separate project "Noah Levin — Bot Workspace" (Deep Dives/Fall 2026/Bot Workspaces) and the "🪝 Hook Ideas" composition were not used.

Timecodes are Descript edit-time; **YouTube = Descript + offset**, measured by matching unique 6-word windows starting at Descript paragraph timestamps against yt-dlp auto-captions (en-orig), then confirmed with spot checks at the start of each segment and with the YouTube chapter titles. All three offsets are **confirmed** against captions. Offsets: **+0:51** (00:00:00 through 00:06:03; spot checks: "There are two big moments" at D 00:00:00 = YT 00:50.8; "so there's kind of two reasons for it" at D 00:06:03 = YT 06:53.4; the YouTube chapter "How Figma builds Figma in Figma" at 0:50) / **+2:26** (00:06:08 through 00:25:04, after the Paper remote MCP and Framer ads; spot checks: "I think in this conversation we're probably gonna bounce in and out" at D 00:06:08 = YT 08:35.2, chapter 8:35; "what does handoff even look like now" at D 00:20:32 = YT 22:57.9; 44 paragraph matches in this span have median +2:26.0) / **+2:52** (from 00:25:05 to the end, after the Dive Talent Network mid-roll; spot checks: "And I think one of the things that I'm particularly interested in" at D 00:25:24 = YT 28:17.2; "it's been a lot of fun" at D 00:57:32 = YT 60:24.8; the five YouTube chapters from 35:49 to 57:18 are each +2:52 from their Descript markers; 83 paragraph matches have median +2:52.8).

Two YouTube-only differences to know when remapping: (1) the sponsor block (Paper's remote MCP read, then a Framer-in-Slack read) runs YT 06:59-08:35 and sits in the Descript gap between 00:06:03 ("…how many are playing at a given time") and the marker at 00:06:08. (2) The Dive Talent Network mid-roll runs YT 27:31-28:05 and sits between Noah's "It's, it's a really interesting thing" (D ~00:25:04) and Ridd's turn at 00:25:05; YouTube also cuts Ridd's first sentence of that turn, "Well, the, the fact that you listen is still surreal, and I'm gonna try to gracefully move on from that and not, fanboy too hard.", which is in this Descript cut but not in the YouTube captions. So the Descript marker "When to prompt vs directly manipulate" (00:25:05) lines up with the YouTube chapter at 28:06 (+3:01), but the first spoken words on YouTube after the mid-roll are "The other question that popped into my head", about 8 s into that paragraph; content from 00:25:05 on uses +2:52. Remap individual quotes against the captions before any public clip list.

The YouTube video (60:53 = 3,653 s) = Descript cut + cold open (the "next big hurdle… decide what to make" clip, taken from D 00:39:26) and Ridd welcome (YT 00:00-00:50) + Paper and Framer ads (YT 06:59-08:35) + Talent Network mid-roll (YT 27:31-28:05) + Dive Radio plug after the sign-off (YT 60:26-60:53). None of those YouTube-only inserts is in this transcript, except the cold-open line, which is in the cut.

## [00:00:00] How Figma builds Figma in Figma

[00:00:00] **Noah:** There are two big moments, for us internally that have shifted our, our practices. one is the introduction of code layers, which, we'll spend a lot of time today hopefully chatting about and, and walking you through, like, why that has made our, like, agent processes more multiplayer again and brought us together. another is the introduction of specs, so the idea that you can have like a living and breathing document alongside your design work on the canvas. 

[00:00:25] **Ridd:** can you just walk us through, like, 

[00:00:27] what does it look like to build Figma in Figma using something like code layers?

[00:00:31] **Noah:** Yeah, it is, it is wild. I mean, so in for this conversation, I, I kind of just like asked the design team, you know, there's about seventy or so of us now, like, "Hey, can anyone share like some recent code layers examples with me so I can show them on this podcast?" and sure enough, lots of people, shared all kinds of stuff.

[00:00:47] So you'll see kind of faces, throughout this document where I'll, I'll kind of demo different layers that people have been making for real moments of building Figma in Figma. and, and then I actually just before this podcast, so just like a couple minutes before we [00:01:00] jumped on, I asked the

[00:01:01] **Ridd:** Perfect

[00:01:01] **Noah:** list them all out and describe what, you know, what they are in one sentence. and you know, and it can go through and like find all the code layers, read the information, and like actually, you know, summarize like what all of the ones we, we might look at today are. and so I feel like there's no better way to describe it than to show it. and, and I'll-- so I'll show you a bunch today and, and when I do that, I'll also-- I'll be excited to show you kind of the behind the scenes of like what it took to make these to begin with.

[00:01:26] and

[00:01:27] **Ridd:** Cool

[00:01:27] **Noah:** that's kind of what we're gonna talk about with this area over here, about like the prototyping playground environment, which I know is a hot topic these

[00:01:34] **Ridd:** Yeah, I definitely was gonna

[00:01:35] ask

[00:01:35] about it.

[00:01:36] **Noah:** It's, yeah, it's, it's, it's very cool and, and very exciting. you know, and, and before I jump into this, like I have always been passionate about prototyping and building our ideas as designers.

[00:01:45] You know, like even going back many, many years and, you know, working with teaching designers how to code, like it just felt like such a cool superpower designers could have to like make their ideas real. And, and to just be able to do that in a prompt now is wild to me that we can [00:02:00] just like express our ideas in like the highest fidelity possible. and so as an example, you know, we launched Motion a couple months ago, and, Dana, one of the designers on the team, was sharing with me like one of these kind of wildly impressive prototypes that she and the team had, had made. I'm gonna go into full screen here to show it. and basically, this is a, you know, a fully working code layer.

[00:02:20] **Ridd:** I can hit space to like kind of show a, you know, so this isn't Figma itself, right? This is basically a prototype of Figma. And, and so this was really, really helpful 'cause we wanted to dial in every detail about how the timeline would work, and actually like have it kind of give you a, a general idea of what this would look like. Okay, hold on, hold on. Pause. This ti- the timeline is the prototype in this situation?

[00:02:41] **Noah:** Y-yeah, everything here is

[00:02:43] **Ridd:** It's so trippy, man. Okay.

[00:02:46] **Noah:** prototype, which is kind of wild and pretty comprehensive, you know?

[00:02:49] and this, this needed to be the case, like a lot of people can work, and we can talk about this later too, like in production code, in front-end commit previews.

[00:02:57] But when a product doesn't exist yet,

[00:02:58] can't

[00:02:59] you

[00:02:59] [00:03:00] quite do that in, in the same ways. You can maybe build on top of it, but sometimes you wanna build from like a fresh environment. and so pretty, pretty cool. And this, you know, I, I'm sure you, you see a lot of these in prototypes. But like people, you know, you need to show different instances or edge cases or scenarios and thinking through each of them and being able to pivot across those scenarios here, becomes like a helpful tool.

[00:03:20] Or even like dialing in the details of the animation styles, or introducing audio and like, what does that look like? But, but you know, like figuring out what a timeline for audio needs to feel like alongside video. Like all of these things exist, just within this code layer.

[00:03:35] I can actually hit Command period to go into full screen, so it feels like kinda more, you

[00:03:39] immersive. But, but kinda wild stuff, you know, and, and kind of really fun to, to, to kind of like see in a real canvas. but we don't just like... When we're working together, we can definitely just share the link to these code layers and, and people can use all the features they're familiar with.

[00:03:54] They can give comments, they can, you know, edit, directly with direct manipulation tools in different places and so on. [00:04:00] But like, but I would say in practice, what we actually do is we bring these into a crit file, like a Figma file. That's the beauty of having them on the canvas. And so as an example, you know, I have a couple crit files prepared for like when, when we were working on this.

[00:04:13] So this is like a real file we were working in for text animation details. you can see that like we'll include the code layers directly in context to the design beside it. And so we'll do this, you know, so that people during the meeting can like play around with some of the, the prototypes on the canvas, but then can extract, the different states and comment on them throughout and use comments and so on, so that you can really see all the different moments this might show up or the different permutations. and so in, in practice like we, we still do crits in a somewhat similar way that we always have. Like

[00:04:47] up in a file together, we jam, we riff, we give comments. But the difference of course is that more of them are prototyped forward than they used to be, because

[00:04:56] to make them.

[00:04:56] And so there's just code layers gonna be in almost every crit [00:05:00] file I'm in, because why not? Like you can grab anything and just ask our agent to like make a, you know, build this with code and just in context have like a working, living, breathing So it's just, it's, it's a fun way to just kind of get in there and get into the details and, and discuss them and, and debate the, the, you know, every aspect of it or riff with the team.

[00:05:18] **Ridd:** What's the

[00:05:19] little play button you're hitting there? How's that working?

[00:05:21] **Noah:** Oh, yeah. So basically, any code layer on the canvas, has a play button so that you can kind of preview it or not. And, you know, we, we talked a lot about this actually because, you know, when you're rendering an entire code base on a canvas, some of those code bases can be small, like prototypes, certain ones might be like five megabytes.

[00:05:38] But some of them might be rendering like an entire production code base that's like a gigabyte or

[00:05:41] And as a result, Figma prides itself in performance, right? Being able to move and pan really quickly. And so we thought about, well, maybe they should always be live all the time. But then, of course, you'll hit huge performance trade-offs.

[00:05:53] And, and so we, we generally have a start and stop mechanism, to make sure that we can kind of both control the interactions so that I can drag [00:06:00] this and that mouse event won't conflict with the prototype event.

[00:06:03] so there's kind of two reasons for it. And then the other, of course, is that you can have a little bit of control over how many are playing at a given time


## [00:06:08] Does low fidelity still belong in crit

[00:06:08] **Ridd:** Yeah. I think in this conversation we're probably gonna bounce in and out of how you all work, but then also how you thought about building the tools that you're using to work, and hopefully we can hold that tension throughout. But one of the things that I'm interested in, in talking about a little bit is like how you guys think about the fidelity of an idea for something like Crit, 'cause I think historically there's been almost this linear progression of fidelity, right?

[00:06:35] And now all of a sudden it's like that timeline example, for instance, is really fascinating to me 'cause that is a re- I mean, that's a really robust prototype, right? Like that, it's a whole product. Like she built the product, you know? And I guess like how often are people coming with that level? Like the first time that an idea is introduced, are you-- is it pretty much always coming with that level of a, of a prototype?

[00:06:58] Are there different, you [00:07:00] know... Does low fidelity even have a place in Crit, in team process anymore? Like how do you think about that?

[00:07:05] **Noah:** Yeah, I love this question. You know, like winding back many years ago, even the concept of wireframes and sketches were, were really dominant in the design industry and, and they made sense at the time because it was expensive to render ideas in a fully fleshed out kind of way, and people got distracted sometimes by those details. But I have a hot take or maybe it's not so hot anymore, but like, I don't really think that they're that valuable. Like they can be useful when you're quickly kind of es- evaluating some architectures or diagrams of something. But generally, like it's so cheap anyway to get to that fidelity, why not just start there in a lot of cases?

[00:07:36] But, but actually, like one thing-- I'll just kind of move around a bit because this is topical to, to your question. So one, one, one trick that one of our designers, Kat, put into her crit files is this kind of diagram at the top left of her, of her crit file where she'll say, "Hey, here's kind of the fidelity that I'm at. Here's like, you know, I'm in-- I'm exploring or I'm building, I'm crafting, or I'm actually thinking more about high level structure and [00:08:00] here's the kind of feedback I want." You know, we, we wrote many years ago about all our crit processes, and we probably are due to update that at some point because they've evolved. But these are good ways to, to your point, like highlight, well, where am I even in my fidelity spectrum? And like be really intentional about it. And so, you know, even in this crit file, you can kind of see she, she does a lot of really cool work up here where she's thinking about like how to conceptualize.

[00:08:22] You know, she's working kind of in our CMS and in code bases team and thinking through like, you know, here's the team and like kind of giving up like kind of the setting the stage, if you will, and then getting into some of the finer details below. And so

[00:08:34] **Ridd:** Wow

[00:08:35] **Noah:** I think to answer your questions, like we kind of are-- we try to be a little intentional and even tee up to the team, like, "Here's where I'm at. Here's kind of like how I'm thinking about it." But we also try not to stay stuck in like wireframe land or whatever very long given, why not? Just like, why not build it

[00:08:50] time, you know, you, you show something like that to, to someone, they'll give you feedback and then when they really see it for real, their entire feedback changes.

[00:08:58] Like even if

[00:08:59] they agreed to [00:09:00] something early on, I feel like unless they're really living and breathing it, the higher fidelity the prototype, the higher fidelity the feedback. Like the

[00:09:06] **Ridd:** I love that.

[00:09:08] **Noah:** get

[00:09:08] **Ridd:** I love that 'cause the common pushback is always like, "Well, we'll- we're gonna prematurely latch onto an early concept if we see it at too high fidelity." I'm like, "Yeah, I- I've had that happen before," but you know what I've had happen more often? I get alignment at a really low fidelity level, and then people just trust that the details are gonna get ironed out in a way that they want, and then I get to the finish line, even though I had perfect directional alignment, and then everyone's like, "What the hell is this?

[00:09:34] **Noah:** Yeah, exact

[00:09:35] **Ridd:** What,

[00:09:35] What did you do?" You know? "This isn't what I said yes to." That happens all the time for me.

[00:09:39] **Noah:** Totally. I mean, every detail matters, you know, and, and it's what we, what we're hired to do is to really, like, see something through end to end and make it as

[00:09:46] **Ridd:** And, and so, yeah, I think it's just a really important thing to be on the same page with the team about where you're at and what feedback you want, you know, and even tee up stuff like, "Hey," like, here's the, you know, you leave your sticky notes or people customize them sometimes, whatever. good

[00:09:58] **Noah:** you know, it's useful. And then we [00:10:00] also, in this case, you know, we might have to pull in Zoom comments because otherwise they live in the e-ether after a meeting. and then after that, one cool thing to show out here, we have a skill, that lets you summarize all the feedback throughout everything. and it can even-- the agent can synthesize from images to comments to stickies. And in this case, you can do different frameworks when using the agent. But in this case, like we try, do try consider, if you've heard that one. I think like Asana popularized it many

[00:10:24] **Ridd:** Yeah, it's nice

[00:10:25] **Noah:** it's kind of a way to like bucket stuff and, you know, these can actually even deep link back to the comment where they took place, 

[00:10:31] **Ridd:** Cool

[00:10:32] **Noah:** And so you kind of just like, you know, can summarize this like dense and interesting rich conversation also using the agent. So we kind of find ourselves using it for like all kinds of stuff.

[00:10:41] **Ridd:** I love this file. I love everything about this file. I love the visuals of it, the layout of it, that graphic of fidelity, I'm totally gonna steal that. Because you're right, like, you just don't know. Like, y- I might have one-shotted this and it ran overnight and it's incredible. Or I could be [00:11:00] 40 iterations deep and on the surface you actually can't tell as a reviewer anymore.

[00:11:03] And being able to give that, like, ballpark graphic is such a big deal. I, I love... Well done, Kat

[00:11:08] **Noah:** Yeah, it's, it's a lot of fun and, and you know, like it reminds me of like when you're building tools, there's sometimes where we, designing these tools can influence or suggest or give people a way that they should use them. But there's other times where you're really giving people a blank canvas and they decide how to use it, obviously, and they

[00:11:24] set the stage and the context for how to work.

[00:11:27] Just like when people in companies have like design principles or ways they wanna work, like, you know, that's independent of a tool. That's like sort of a context that a company and a team gets to bring every day to their, to their team, and they can lay that out however they want. So like I kinda like, you know, it's always a tricky balance of like where do you enforce a way of working in a tool and where do you just let it live as people, you know, as they need in


## [00:11:45] Inside Figma's nightly prototyping playground

[00:11:45] **Ridd:** Feel like we're just getting a really fun window into how you all work right now. So I, I kinda just want you to keep going, honestly. So like what are, what are some of the other things that you all are, are thinking about or practicing right now?

[00:11:55] **Noah:** Yeah, yeah. So, you know, we-- I, I mentioned I wanted to get into playgrounds a [00:12:00] little bit, because I think it's really, unique how we're doing it, or at least interesting and fun and, and to your earlier question of like new in the last three months, this is very, very new. and so one of the things that we've been doing, which is-- was super interesting, you know, if-- for those who are listening who don't know what a playground is, by the way, it's, it's like a, it-it's basically a simulated version of your product that is lighter weight than the actual thing. and so, you know, tons of companies, even on your podcast, it's been talked about a lot, like Notion, Shopify, a bunch of other, you know, Ramp, they all kind of create these simulated environments. And a lot about how do we wanna do that, and also how do we want our customers to do that. And so what we ended up experimenting with was we took our monorepo, our huge, you know, I don't know, eight, ten gigabyte Figma.

[00:12:40] You can imagine over ten plus

[00:12:41] **Ridd:** Totally

[00:12:42] **Noah:** it's a massive code base that would be hard to render as a code layer here. Possible, but, but a lot. so instead, every single night, we, we basically created a simplified version of Figma, like, that's just like a lighter weight canvas. It doesn't have all the dependencies, all the baggage of all the, you know, of, of all the different types [00:13:00] of database and so on, real content. We, we made like a very small version, and we actually every night compare it to production and have a swarm of agents create the difference. Meaning you can wake up guarantee that when you click on this Code Layers button and you look at the published templates on the side, that these are as real as possible, at least as real as possible looking, so that you can wake up and just drop one in and start riffing.

[00:13:25] **Ridd:** Cool

[00:13:26] **Noah:** so we've been talking a lot about playgrounds because they're really efficient. They're, they're good for being fast and broad, and we'll play with a bunch of those, you know, later or throughout the conversation. but they're not always the, the way that we work on the team. We work a lot of the time that way in code layers, but we also sometimes work in production.

[00:13:40] You know, we have a coding agent we use through Slack, like many other companies these days. We'll create front-end commit previews, so like a URL that has like a staging environment that lets you test a new feature. tons and tons and tons of those PRs that never see the light of day. Like, a lot of people think when designers are working on PRs that it means you're shipping code. That's not actually always the case. If anything, we don't try to encourage [00:14:00] that too much because you don't wanna be on call and, you know,

[00:14:02] trying to deal with like all the other things that engineers need to do. But we do like to use those front-end, environments to like play with something with real data. so what's cool about this choice is you can basically ask yourself, "Is what I'm doing, does it require real data? Does it require like the precision of the full production code base? Do I need to actually even know and understand like how loading works in that real environment?" If so, stick with the production environment.

[00:14:29] We'll work with Slack agents. We can, we can help do that. But a lot of the time, maybe the majority of the time, you can actually just stay in playgrounds. And then the cool thing is the playground and the monorepo are both hosted on GitHub. They're both code. And you can help to bridge them together once you decide through the playground what the right design is. And so once you finish creating your prototype, you can send it and create a front-end commit preview from the actual code base. So in other words, you're getting to really do your iterative cycles really quickly in a

[00:14:57] like, environment. But then once it's [00:15:00] just real enough, you can use our new specs feature to even outline it on the file, and we can show some examples of that if we want. and then basically, like, publish this front-end commit preview and then have a review then. Like a lot of times, what's different now than a year ago is you used to start with the specification, you used to start with the BRD, you used to start with the FigJam. Now you often start with a prototype

[00:15:18] you can.

[00:15:19] And so we'll do that, but then we will still go into FigJam or Slides or Specs or whatever the right medium is for the conversation. Sometimes you need to do a deck. If you're a larger company, you're having to persuade a large group of people what to build, you know, so maybe a deck is appropriate. If you're just trying to jam on something casually, maybe FigJam is right.

[00:15:36] Or if you want it to feel like a document that you can just read and review, then a document might be the right format. And eventually you'll align, and then you'll ship it. So this, this is pretty new. Like, we ha- we had been investing in our playground maybe the last six months, but this particular method of automating the creation of them is very new.

[00:15:53] **Ridd:** Cool

[00:15:53] **Noah:** been super fun to see. And so you can kind of see each of our products. These are examples of them, right here, and you can[00:16:00] 

[00:16:00] **Ridd:** These are the templates that you're, you can just drag out? Okay

[00:16:02] **Noah:** Yeah, exactly. So you can either do kind of a sticker sheet model, so we have like a file that people can just like go to and duplicate, or you can, actually just click on code layers, and this part isn't like released yet, but we'll be working on it, where you can actually just have your templates that your company creates available to everyone in your company.

[00:16:18] And so these little check marks mean that an admin in your company had approved them, so they're showing for all of your employees.


## [00:16:24] How close the playground gets to production

[00:16:24] **Ridd:** Okay. So c-can we talk a little bit about the Playground repo, like one level deeper, which I guess it's obvious to me, like of course you're gonna remove all of your dependencies, all the back end, you're gonna probably populate with dummy data, that kind of a thing. But even within just the front end, like is this pretty much completely...

[00:16:42] Like what level of parity basically is there with production? Like are there things that you are lopping off just 'cause it doesn't make sense? Like is it an 80/20, even down to like the design system, that kind of a thing? Can we talk about that?

[00:16:52] **Noah:** Yeah, I mean, well, let's just play with it. So

[00:16:54] **Ridd:** Okay

[00:16:55] **Noah:** I think my high-level answer is it's like s- 60 to 70% parity in a [00:17:00] way, in terms of like

[00:17:01] **Ridd:** Okay

[00:17:01] **Noah:** functioning. Like, you know, I can click between all of these different, you know, items, but I don't have the entire design system published, you know, every, like, inside of the product, of course.

[00:17:11] There's no real data in that way. It's just like some, some fake data. Even this, you can see, isn't totally clickable. but what... You know, so it, like, feels a lot like it. There's a canvas that I can move

[00:17:20] to zoom, I can, I can actually, like, duplicate. You can do quite a lot. you know, I can copy-paste things. I can, You know, there's this toolbar down here that's, like, pretty feature-full. So it's, it's often, you know, confusing when I know that I'm in a prototype or in Figma. You know, Figma, Figma. It happens a

[00:17:35] **Ridd:** I'm just, I'm like laughing. I'm, it's just, it's so trippy, man.

[00:17:40] **Noah:** It is. It is. And you, you don't-- You know, you kinda get used to some of it, but you, you don't always get used to it. But like, you know, so the agents, that's another example where, like, it can kind of work, but it's not as feature-full and real. But you can still, and we can prompt later and show you, like, you can, you can do a little bit of chat, so you can work with like, you know, non-deterministic models inside of the [00:18:00] playground, which is useful for companies that are all working with AI and, like, want to prototype that experience.

[00:18:05] But it's not, it's not like living on the cutting edge of our harness. It's not actually... You know, it's very, very simulated. but it's-- But you know, it gives you a good enough sense of things. And, you know, a funny example of this was, like, the FigJam one. We just did this partnership a couple weeks ago with Hello Kitty, and that's not, like, an ongoing feature in FigJam, is to have this, like, Sanrio mode or whatever that's there.

[00:18:27] But because the playground did nightly builds, it caught it and put it in because it was like, "Oh, this, you know, this must be a feature you guys, you know, you have now."

[00:18:34] **Ridd:** That's cool

[00:18:35] **Noah:** not everything will work, but most things do. You know, I can type sticky notes, I can drag them around, I can, you know, select their color.

[00:18:41] But you'll-- If you, if you're, you know, really eagle-eye, you might notice that it's not gonna feel perfectly the same. it's just enough to be able to get the gist of it. and so you can still like, you know, in slides or specs or any of these tools, you can still, like, get your way through, like, a navigational change and try it out, you know, and, and really feel the [00:19:00] gist of, of dragging and dropping and putting in content.

[00:19:02] But again, if it's-- there's a-- it's not gonna use real data, you know, from, from any real projects, and, and so there's limitations for sure. But for a lot of tasks, you know, it's pretty reasonable. Like, here's one where, know, we were like, "Okay, like, let's kinda riff on a bunch of examples for like, different places to adjust our left navigation."

[00:19:20] We've been getting feedback that it's like, you know, it's a little intrusive or a little too long and, and it took one prompt just to put, like, a bunch of different options together and play with them and,

[00:19:28] and it's interactive still too, so you can even see like, okay, what are some of these trade-offs if I s- as I start to, like, play with these different permutations and stuff.

[00:19:36] So it, it gives you just enough fidelity. You know, in this case, I even asked it to make a spec beside it of some of those options, so if people want to, like, live in a document instead to review them, they could. so yeah, it, it's... Yeah, I don't know if I answered your question. It's like most of the way there, but it's like you're definitely gonna notice the cracks if you, if you're, like, really trying to do something very real.


## [00:19:56] How handoff is changing at Figma

[00:19:56] **Ridd:** Yeah. I'm-- No, I mean, this is pretty far along. Like I [00:20:00] would-- It, it, it's definitely a lot more robust than maybe I was even thinking. So I guess I kinda have two questions in my head. The first is: how does this change the way that y'all think about Handoff? Like, what does that actually even look like, you know?

[00:20:14] Because I c- I have that timeline example still in my head right now. I'm like, okay, the, the core playground is pretty damn close to production in terms of the front end at least. That is incredibly robust. I mean, how much are you even doing beyond just sending that link and saying, "Here you go," like, "Feed this to your agent and build it"?

[00:20:32] What does Handoff even look like now?

[00:20:33] **Noah:** Yeah. Well, let's just look at an example. So, let's take-- So we've been working on this project, we announced it at Config India recently, to centralize your design system in one, one place. And, this is a project that Maria is the design lead on. She's, she's amazing and put together this, like, really detailed prototype for it, and I'll show you the handoff file that she created. And so the first thing that I, I thought was impressive, and I'll go into full screen for a second for this, for this prototype. So basically, the feature, just to explain it, is you set up your code [00:21:00] base, alongside your design library, so you can have, like, a, a blended source of truth for, for your, your design system. And once you create it, you know, you can start to visualize, all the different components in your system. You can start to think about, over time, you know, how you can hill climb on the quality of them. So, for example, what she did here in this prototype, which was really clever, is she said, "Okay, this is what's gonna launch at config for handoff," right?

[00:21:23] "This is what we can build. But then where do I want it to go from there? Like, how do I evolve this? How do I

[00:21:28] **Ridd:** Cool

[00:21:28] **Noah:** be, you know, much more than it is today?" And, and so there's something really cool about-- And she even put different crits for different dates where she was, like, having the team walk through it, even had her context in the code layer. And then if I show you the file that this came from, and this is the handoff file. You can see 'cause it says, "Ready for dev." We'll still mark layers whenever they're, like, finalized. she'll have the code layer at the top, but then she will extrude all of the different states, which you can do, like, pretty easily from just,

[00:21:56] either record the flow or, you know, select an element or whatever. And then [00:22:00] everyone, and engineers, you know, PMs, Conor's an engineer, Matt's a PM, they're all in here kind of jamming on this spec. and, and then when you, when you have, like, the ready for developments that, like, your developers need, like, you can still list them all out, and review them and make sure that they feel like they match, you know, what-whatever the developer was looking to build at that time. so in this case, you know, she's marked these as, like, safe to build or whatever. And when developers are using this, they can now reference not only these static design, you know, moments, but also that code layer. one of the things we've noticed when talking to customers is as much as we would all love to have, like, completely automated the, like, handoff process, in practice, there's so many edge cases and moments that you can't fully get all the way there from a prompt or two. And so that's kind of why we noticed a lot of companies still come back to, to Figma files to spell that out a bit more just to make sure that everything is covered. They can still use agents in our MCP to, like, read all of that and make sure that they see all of those moments, [00:23:00] but, you know, create descriptions and notes, whatever is necessary. And this would have felt kind of maybe archaic a couple years ago because it would have taken so much time. Like, even

[00:23:08] specs you and I are old enough to remember. you don't really need to do those anymore. Agents can, but you still need to specify the behavior, and so you still benefit from a Figma file that can articulate all of those different things. and so I think that's, I don't-- that's kind of a peek into an example of, of how we might do a handoff, for, for, like, kind of a complex project

[00:23:26] **Ridd:** Yeah. I, that prototype even is so interesting to me as well. Like, there's always been so much creativity in design around the artifact, what are you actually making? I feel like there's so much more opportunity for creativity in the process and what you're making internally that users would never even see.

[00:23:43] Like, just the fact that there was, like, the vision toggle and the handoff, and, like, everything's so greenfield in terms of what you even make inter- like what you're sharing with the team, right? Like, t- two years ago, it was the exact same ti- thing every single time. I'm making a bunch of things in Figma, I'm laying them out as static screens on a page, and I [00:24:00] send it to you.

[00:24:00] It's the same link, the same format, same organization, same internal component libraries, and now there's this, I can build literally anything to support how I want to steward an idea internally and get so creative around it. I, I think that's like... I almost am as interested in that piece of design as I am about the end product of what people are making nowadays.

[00:24:20] **Noah:** Yeah. Yeah, me too. I mean, the meta of how designers design is, like, what I feel like I'm dedicating my career to and, like, trying to figure out, like, how we do this and, and it's never... It never gets stale because

[00:24:33] every, you know, every couple months there's some new capability or possibility that either a model offers or the market changes or people's tastes or expectations change. And so we kind of just have to keep reevaluating. It's kind of honestly like, you know, one of the reasons I love your podcast so much is, like, I get to hear from all these different people at different companies, like, what doing or how they're thinking about it or how they're doing their handoff, how they're...

[00:24:54] Like, it's so, it's so interesting to me, you know? And it, it honestly helps us at Figma to listen too, to understand [00:25:00] what happens in trends and, you know, what we can do to support all these different needs that people have. It's, it's a really interesting thing


## [00:25:05] When to prompt vs directly manipulate

[00:25:05] **Ridd:** Well, the, the fact that you listen is still surreal, and I'm gonna try to gracefully move on from that and not, fanboy too hard. But the other question that popped into my head earlier when you were looking at the prototype of the different states for the toolbar, and you talked about how, you know, it's kind of a one shot, and you can just see this toolbar.

[00:25:24] And I think one of the things that I'm particularly interested in right now and paying attention to in my own practice is when am I reaching for prompting versus when am I reach- reaching for direct manipulation? Especially because I almost feel like I can just continually re-roll over and over and over again, and eventually narrow in on something that feels really, really good.

[00:25:46] And that prototype was pretty interesting, right? Like it-- there were some concepts in there that felt really good. If that's a one shot, then for sure after a few more shots, you could probably get to something that maybe you'd even feel comfortable handing off. What are you noticing [00:26:00] internally in terms of the composition of work on the design team at Figma in terms of how much direct manipulation is happening?

[00:26:08] How... Are there people that are only prompting? You know, like, what are you seeing?

[00:26:12] **Noah:** Yeah, I think, you know, I know you sent a, a survey or a poll about this on X the other day, and I think it tracks reasonably well to us internally too. I mean, even in this file, because we have multiplayer, I can see the blend of, right, of people's prompts,

[00:26:25] **Ridd:** Oh, cool

[00:26:26] **Noah:** And so even just in this file, and this is just in like iterating on, on code layers that already existed, you can kind of get a sense that-- and this is just the last twenty-four hours, you know, there's a lot of prompts going on. And, but what's cool about having this in the same living and breathing space as a design file is that, you know, with code layers, you can extract anything for either a particular element, a whole flow or a current state. when you do that, like you can get the best of both worlds, where you can go ahead and if you prefer to iterate in layers because it's just faster, you're used to it, it's like you said, you can iterate in a way that's really comfortable. You can still do that. Like, you can go in and, you know, [00:27:00] start to like play around with different, you know... For-- If you're anything like me, I like to attach auto layout like crazy when I'm like, when I'm moving quickly and like, you know, gonna admit that fully here. And, you know, and so I, I, I find it's just really helpful to just like rapidly move around. In this case, it's funny, it extracted all of the toolbar modes, as you can see. and so like it, neat 'cause like I can just go in and be like, "Ah, I don't know, like what if I wanted to rearrange like a couple of, a couple of these elements and, you know, get the feel for what that would look like if these felt like they were in different positions or something." but interestingly, and this is kind of a, a meta, you know, moment for us as a company, is you can also do a lot of those things in code, of course, and you can also do them in code layers, you know, by selecting a particular element that you're looking to change.

[00:27:41] and so it's-- this is gonna get really meta because we are now looking at

[00:27:46] **Ridd:** I'm holding on for dear life right now.

[00:27:47] **Noah:** I know. It's, oh, it's wild. we are now looking at a direct manipulation of our direct manipulation properties panel. it's nuts. and so you could do it here as well, but because code typically [00:28:00] implies, you know, relative and, and auto layout positioning, you know, it's-- you can move these things around within their

[00:28:07] areas, and maybe you can move them into other places, but it's not gonna feel as freeform. And there's

[00:28:11] ideas we've been, we've been jamming on to, like, make them feel more connected so that the direct manipulation experience in there feels more similar to the direct manipulation experience you might have and that you're used to here. But they're different, right? Because they're-- one's layer-based, it's very fluid, it's very, like, you know, can be positioned in any way, versus code usually prefers some structure.

[00:28:31] And so we're, we're actively working through that problem now and thinking about, to your point, how do you blend direct manipulation prompts? And on top of that, we also think about, like, the prompting experience as well. And, like, you'll see in this, in this version, we're exploring, like, maybe it should come from the bottom instead of from the left side or, you know, we-- you'll, you'll notice, this is-- I'm showing you, like, an internal staging environment.

[00:28:50] so we have, like, lots of different things we're playing with. But, you know, where is even the right place to prompt, and in what context? And within prompting, how do I generate, like, multiple different, [00:29:00] versions of something and, and have them all kind of come out side by side? And what does that look like when you're generating an image? You know, how do I-- Like, what, how do I make those experiences, like, really feel fluid? And so we're not stuck in just typing the whole time, but you can blend those experiences a little bit. So we're still figuring it out, but I would say it largely tracks to the survey you sent, where it's, like, increasingly maybe, like, forty percent or so prompting. You know, there's also, of course, you know, like in many coding agents, you can, you know, use annotations and draw on top of things and, you know, describe the stuff that you wanna do and add notes and all that. So, you know, it's, it's kind of a, a blend of a lot of different things. But, you know, we'll see how it comes together over the next year and, you know, and, and I, I kind of imagine that, you know, you're always gonna want a little bit of both.

[00:29:45] You're gonna want some, like, parameterized controls that you can really, like, you know, play with, like Josh Puckett's style kit and other kinds of

[00:29:51] help you get into that moment. But a lot of the times, you can just describe what you want pretty quickly, and the faster that agents work, you know, the more that that'll feel...

[00:29:59] [00:30:00] You know, you're not quite in flow state, you know what I mean? Like, I think that's one of the challenges with prompting is it's, like, very ADHD. It's like you send a bunch of prompts to a bunch of different, you know, agents or work trees or whatever, and, like, y- it's very, very different, like, even emotionally or viscerally or tant-- like tactically than when you're just in there, like, meditatively moving pixels.

[00:30:19] And do wonder how we can create those worlds that they still feel like flow state a little bit. So I still feel like I'm, you know, back, you know, thirty, forty years ago, when people would be sketching on their desk. Like,

[00:30:29] and focused and real. So I don't know how to do that yet. I don't

[00:30:33] **Ridd:** I was about to say, have you figured that out yet? 'Cause that is like one of the main things where I'm like, I don't feel like my flow state is anywhere near what it was two years ago. Like, there's a lot of pros and cons, but the cons are clear.

[00:30:43] **Noah:** is getting worse because of

[00:30:44] It's like, it's feeding that, like, temptation to move around and kind

[00:30:48] off a bunch of different agents to do different things and revisit them. But, you know, it's still fun and interesting, but it is very different

[00:30:54] **Ridd:** m-

[00:30:54] You have to be like allergic to loading states basically. Like I feel inefficient when I'm just [00:31:00] waiting for an agent to process a layer, and so then I go and move on to something else, and then all of a sudden you realize like, "Oh, I'm working on four things simultaneously. I don't even remember where I was on, on that first thing."

[00:31:10] You know? It's, it's, just another way that the, the, the day-to-day is changing fast.

[00:31:14] **Noah:** Totally. And then we think about collaboration in that environment too, right? Like, what does it mean if we're both prompting things and we're prompting them together? Like, what does that feel like? And so, like, you know, it-- even if you're in a live conversation and we're describing each other, "Oh, let me just try this."

[00:31:29] Trying this could've been really fast and moving a few things around and then pointing to it. But sometimes trying this means, "Give me a minute, I need to send a couple prompts off."

[00:31:35] and so maybe it makes things more asynchronous. Like, here's a fun one where, like, we have this Chrome extension and, you know, Iris and Harvey were working on it, and it basically just lets you, like, you know, this is, It's showing an example. You go to a webpage, and what is the interactions and refining them. I would have never probably invested the time to riff on this with the team, especially as a person who's leading an organization. But because they had already made this code layer, I was able to riff with them, like, pretty quickly.

[00:31:59] And so in [00:32:00] this, riff, this is kind of a fun one, I was like, all right, how do we make this Chrome extension feel like more like I'm going from any website on the internet directly into my Figma? And I don't know how to do this technically speaking yet, but I was like, I wanna just explore that. So in this one, I was like, okay, I'm gonna bring it into Figma, I'm gonna have it, like, load, and then Figma just shows

[00:32:18] **Ridd:** Ooh

[00:32:18] Ooh

[00:32:19] **Noah:** You know? wouldn't that be cool if you were, like, on any webpage-- And webpages, by the way, often these days mean local host. It means my

[00:32:25] environment, and I just wanna bring that in to directly manipulate it and get to that flow state again. And so that's kinda one of those things that, that I would never have built if it weren't for code layers and if it weren't for, like, the team being in the same place, to actually, like, experiment with that because they had already set up the scaffolding.

[00:32:41] Like, I'm just duplicating code that they already made. Like, I'm not... Just like how Figma ten years ago, do whatever, you could just do that with a frame. Now I can do it with code, which is, like, so cool. I just noticed a bunch of people popped up. Did you see that?

[00:32:53] **Ridd:** Oh, oh, what is going-- Oh, I see Eddie


## [00:32:57] Noah's team builds playful FigJam features live

[00:32:57] **Noah:** oh, yeah, Eddie's here. All right. All right. so [00:33:00] okay. So I, I threw in a little surprise for us today, Red. I invited a couple designers. It wouldn't be a Figma discussion if we didn't bring in multiplayer, if we didn't bring in the team. you will now see Eddie and Dana, Harvey and Jake jumping in here.

[00:33:12] So I set up an activity where I basically was like, "All right, team, AI is lonely. It's single player too much these days. We need to make this feel joyous, celebratory, exciting. let's just, let's just have some fun. Like, what, what would it look like to add a playful feature FigJam, already a playful environment?" What would it look like to, to build something that helps people connect with each other? I gave them that prompt,

[00:33:34] **Ridd:** I love this

[00:33:35] **Noah:** know, gave them... looks like someone was duplicating it. I'll put it, put that one back. Lord Don is here too. That's awesome. you know, so let's see what they come up with.

[00:33:43] They're gonna be sending some prompts out. I left an example that I built ahead of time. This is one I made last night, where I was like, all right, like, what if you had like the little... Remember those, like, mini printers, like the little, like tiny, like little printers you could get? So I was like, what if they just like spit out like sticky notes? Like a,

[00:33:59] **Ridd:** It's [00:34:00] so good

[00:34:00] **Noah:** hot

[00:34:00] take or something. Like, what, how do we bring the light back into software? You know, how do, how do we make it feel like exciting? And so in this case, like, you know, just threw out a couple prompts, you know, and, and was able to kind of riff on something that kind of feels like native to FigJam, you know? and could be an interesting way to like get an icebreaker going in a group of people. and so I don't know if anyone's done yet. They just got here. but I'm seeing at least one. okay, so we've got Jake playing with, a Whac-A-Mole button next to the toolbar. I don't know what that is, but I don't know.

[00:34:28] Let's give it a shot. can play them either on the canvas or in full screen. So he's Whac-A-Mole. Start game.

[00:34:34] **Ridd:** Yes

[00:34:36] **Noah:** I don't know, some kind of little like fun mini game. you know, let's see what other people are doing. They're still working. I want...

[00:34:41] **Ridd:** Wait, this is so great. This is so great.

[00:34:43] **Noah:** play-

[00:34:44] **Ridd:** This is making me happy right now

[00:34:45] **Noah:** Yeah, I mean, that's like, you know, I, I...

[00:34:47] As mu- There's such-- There's definitely an intoxicating feeling about prompting and seeing your idea come to life. But I feel like we're also humans, we're social creatures. Like, we wanna be with each other, we wanna hang out,

[00:34:57] celebrate those moments with each other. Like, that, [00:35:00] that's such a big part of the human experience.

[00:35:01] But yet software isolates us sometimes. You know, we celebrate tiny companies of one person. It's cool, don't get me wrong, but, like, I don't know, it's more fun to build with other people.

[00:35:10] **Ridd:** and so I, I think it's, like, neat to see. Let's see what they come up with here as they're riffing, and we might have to come back to this, when they're doing that, freezer tool.

[00:35:17] **Noah:** Okay, we got a couple more now. Eddie, what's, You know, Harvey's working on one. Jake's working on flashcards now. you know. Oh, this is cool. This is a would you rather. Let's see. And by the way, like, I can look at her prompt. So, like, this is Laura Donna in the file a prompt. I can, like, go and see what she's playing with.

[00:35:33] So this is cool. So this is, like, kind of a, you know, know, a would you rather kind of thing. You can put, you know, you can stamp your face. Whoa, it actually works. I didn't know if stamping was gonna work, but it did. you know, and you can go to next. That's crazy. So like hitting next actually took you to a different one. So that's like a different of canvas interaction I have never seen on FigJam, actually. So like

[00:35:50] **Ridd:** Yeah, that's fun.

[00:35:51] **Noah:** I, I didn't know what

[00:35:51] This is cool. that's really fun. So, so that's a would you rather.

[00:35:55] Let's see. We've got Harvey over here playing with a, a Mario Kart kind of [00:36:00] game. Let's see what he's got. okay, here we go. okay, cart controls. Okay, gotta drop the cart. Whoa.

[00:36:05] **Ridd:** Yes.

[00:36:07] **Noah:** What is go-

[00:36:08] **Ridd:** Oh, dude.

[00:36:08] **Noah:** This...

[00:36:09] **Ridd:** this has my vote.

[00:36:14] **Noah:** crash into each other. That is crazy. oh my God. It's fun to just like see his prompts too and see like what is he doing here. and you can see actually with the ultra fast kind of turned on with, OpenAI's models, it's like kind of crazy fast. wow

[00:36:27] **Ridd:** is ridiculous. I mean, this has been like three minutes, four minutes. This is ridiculous

[00:36:31] **Noah:** Yeah. Let's see. flashcards. Yeah, we'll look at one more, but, man, okay, so this one is flashcards, so interactive flashcards. 

[00:36:40] we'll see if this one is working somewhere. I don't know. Oh, here 

[00:36:43] it is, 

[00:36:43] down here. 

[00:36:44] Oh, okay, cool. So, you know. So you can kind of do like a,

[00:36:47] **Ridd:** Nice

[00:36:48] **Noah:** kind of thing, shuffle them.

[00:36:49] That kind of makes sense. So, you know, it's just, they, they keep g- I don't know which ones are which. There's Dana's freezer tool. But yeah, you, you get the point. I mean, it's just, it's so kind of fun [00:37:00] and, and interesting to just see what people come up with and, freezer tool in the toolbar. Let's see what this one is. Freezes sticky notes. I don't know where, where that

[00:37:08] **Ridd:** I,

[00:37:09] **Noah:** so I'm

[00:37:09] **Ridd:** I like watching you have to figure out where the

[00:37:10] **Noah:** I

[00:37:11] **Ridd:** the new UI is

[00:37:12] **Noah:** we've actually been talking about that too, and like, should the AI like kind of guide you in prototypes a little bit? Should it like walk you through? We've been playing around with that kind of concept as well and thinking through like, you know, what, what would that look like?

[00:37:24] And, we'll come back to that one maybe some other time. But anyway, it's, it's, yeah, it's just fun to build with friends, you know? Like it's, it's, it's very like, know... I don't know, one last one, one last one. We got a Pac-Man. I wonder if it's gonna eat the stickies or something. I don't know. Okay, look at

[00:37:38] **Ridd:** Yes

[00:37:39] **Noah:** so look,

[00:37:40] **Ridd:** This is

[00:37:40] **Noah:** It

[00:37:41] **Ridd:** so good.

[00:37:42] **Noah:** at the sticky note. It, like,

[00:37:43] mean? It didn't, like, Anyway, so,

[00:37:45] ah,

[00:37:45] dude, it's just, it's... I feel very lucky to get to do this for a living. It's kind of wild to think that we're just, like, playing Mario Kart and Pac-Man sometimes, you know?


## [00:37:52] How ideas win when building is cheap

[00:37:52] **Ridd:** All right. This is, this is leading me to another topic that I wanna talk about, and I'm gonna, I'm gonna

[00:37:56] **Noah:** do it

[00:37:57] **Ridd:** try to maybe get you out of your comfort zone a little bit, and I'll toss a [00:38:00] hypothetical your way. Because what that little chunk of time demonstrated to me is the fact that, man, ideas have gotta just be flying around right now in Figma.

[00:38:10] Like, the time to idea is nothing. It's cheap. There were very interesting ideas in literally three minutes, and I think what I'd love to talk a little bit about is what are the traits of the ideas that actually get people excited and bought in, and how do you, how do you steward that idea internally when, you know, the faucet is turned up to the max in terms of the amount of ideas that are flying around?

[00:38:32] So, you know, maybe it... the example could be the FigJam thing you looked at, or maybe it's even the Chrome extension prototype that you made. For a second, I would like you to imagine that you are not Noah. You are some, you know, product designer two that's been in the role for six months kinda thing. You don't have a ton of clout in the org.

[00:38:52] How would you think about putting that idea in front of people in the best possible way to get people excited when the Slack work [00:39:00] in progress channel is popping?

[00:39:01] **Noah:** Yeah. That's a great question. I feel like, you know, you're asking about, like, when you have a million ideas, how do you pick? Or how does a, how does an, a stake- how does an executive pick? How does a... And how does a person show up in that environment credi- like, and not get lost in the, in the mix or not get

[00:39:17] **Ridd:** Totally

[00:39:17] **Noah:** the, And so

[00:39:19] **Ridd:** Especially when it's not only designers that are prototyping, they are now competing probably with a bunch of PMs too that are also throwing ideas in there, you know? It's like

[00:39:26] **Noah:** Totally. Yeah, it is-- I would say it's the next big hurdle. Like, the first hurdle was like it took... The bottleneck was like it took a long time to make stuff. This next hurdle is it takes a long time to decide what to make. And then there's even a hurdle after that, which is, like, human attention.

[00:39:42] Like, let's say

[00:39:43] all those things. Think about the, the person on the other, other end of the line who has a million apps on... Like, I don't want a million apps on my phone. I just, like, want a few good ones that I need every day. I don't need a million of them. So not only is the problem you're describing a problem for a company and a designer in that company, problem for end users.

[00:39:58] It's a problem for people who [00:40:00] now have too much software to pick from and too much to, to do. So I think it's a really hard problem. And I think it, like, it means that we're entering a moment where, like, navigating decision-making is like the next design challenge or the next design tool or the next design moment.

[00:40:15] It's like how do you a company to make its choices? So to make it kind of tangible, it's like there's a lot of ways you could do that. You could say, "Well, we're just gonna have these principles or these goals, and we're gonna state that any prototype that's not aligned with that, we're just gonna have to discard for now." or you could just say, "We're gonna have, you know, a decision-making framework at the company, like a DACI model, a decider, an approver, a contri-- whatever," and the decider's gonna make those calls. And to your question, if you're a designer and you want to hope that they pick the one that you were excited about, you know, your best bet, I think, is just to make that demo really compelling, to back it up with why you think it's compelling, and then to tell a good story around it.

[00:40:49] Like, we're, we're all, whether or not we like to admit, we're all storytellers. We have to be. And that skill set is, like, I feel like one of the most important skill sets right now because, [00:41:00] you can AI generate a story, but people can smell it. They can tell. They can

[00:41:04] when you didn't really put your own personality or thought or attention into it.

[00:41:08] Not all stories look the same. Not all books you read have the same authors with the same style. Like, you, you gravitate to things because they speak to you in some way. And so I think, like, that's gonna be a big one. And, and you know, I, I don't know, like I, I struggle to even give advice on this 'cause we struggle with this at Figma, you know?

[00:41:23] Like, I feel like is of just like a stack of reviewers behind them now and, and it just takes a lot , it takes, takes a while. You could try to automate a little bit of that with principles, but you can only get so far. And so, actually-- So I'll give you an, a example of that right now even. We are working on a Figma dot design page. Like, you know, we, we've never made one. Like, like, kind of like how do we celebrate our team? And we're like, "Man, how do we do, how do we even make this process for it?" It's like you know how people always talk about designing the port-- your own portfolio as like, you know, cobbler shoes situation?

[00:41:52] Like, you


## [00:41:52] Exploring concepts for Figma's team page

[00:41:52] **Noah:** Like, it's like the biggest task. Like, I feel the same way being at a company like Figma trying to design our, our portfolio or our, our team page. And so [00:42:00] are early in this process, so I'm gonna give you a little peek into it. you

[00:42:02] **Ridd:** Nice

[00:42:03] **Noah:** and Brendan, a designer in, on the brand team and, and on the product design team, have been playing around with a bunch of different concepts. And I'm showing you this 'cause I think it's actually very related to the question you had, which is like, okay, I'm gonna show you eight things, right, and then maybe you could tell me which one you like, but

[00:42:16] a team, we're gonna have to decide which, which ones we like and why as well. So here's, here's the first They're, they're playing around with like, you know, maybe there's, I'll go into full screen for some of these. This is kinda like more of a manifesto-oriented concept where, like, maybe it's just, you know, a bunch about who we are, and you can click in, and there's fun interactive moments with each of these, like,

[00:42:33] **Ridd:** Yeah, that's nice

[00:42:34] **Noah:** or, you know, or kind of experiences that you can get to. You know, make it-- maybe feels like Figma. It's multiplayer. I don't know. and so,

[00:42:40] **Ridd:** Cool

[00:42:41] **Noah:** there's maybe a manifesto-oriented approach. Here's another version of something like that where, you know, maybe this one is, goes into a little bit more like it's less text-heavy and more visual. let's see when this one boots up. just give it a minute

[00:42:52] **Ridd:** Yeah, no rush

[00:42:53] This is why I give the disclaimer at the beginning here, Mike. 'Cause they know that if I don't give the discl- disclaimer, then your heart starts racing. It's like, [00:43:00] you know what? Your heart doesn't have to race. It's fine.

[00:43:01] **Noah:** I love it. 

[00:43:02] **Ridd:** All right, go, go ahead

[00:43:03] **Noah:** I appreciate that. Okay, so this is another one that's also kind of manifesto-like, but in this one Cat was playing with like, okay, maybe the record, you know. And by the way, the concept behind this is like, how do we the idea of work in progress? And like, what does it mean as a team to

[00:43:17] progress?

[00:43:17] You know, there's one we're like, okay, what if the whole thing was a canvas? You know, what if like the whole page, or the whole experience that you get to when you go to this page is-- feels like a canvas that you can kind of move between. but each of those canvas also has like kind of Easter eggs where like you can go into like, you know, the Source Materials, like a new kind of thing we've been doing, video series.

[00:43:36] Like maybe the history of the company, and you can kind of scrub through it or

[00:43:39] **Ridd:** Nice

[00:43:40] **Noah:** you know, maybe, you know, our open roles or the, you know, photos of the team and, and moving through them. know, my... And so it, it, you know, that's, that's kind of more of a canvas word one, but maybe there's also still like some navigations.

[00:43:50] You can go between like news, gallery. You know, maybe it's like just an image gallery, like just like kind of different kind of experiments with that. okay, so then this [00:44:00] one, I'm gonna jump to a crazy one. what if we just like went nuts with shaders, you know? Like, what if we just like took the config... You've been to config. You remember these big, giant, fluffy things?

[00:44:09] **Ridd:** Oh, totally.

[00:44:10] **Noah:** I don't know if

[00:44:10] **Ridd:** I have many pictures in my phone of those in the ceiling. the ones from Europe spe- the London ones specifically

[00:44:15] **Noah:** Oh, nice. Yeah, so this is like what if we made them like, I don't know, Jell-O or jelly?

[00:44:20] and I don't know if you can hear, there's sound.

[00:44:22] **Ridd:** I can't

[00:44:22] **Noah:** pretty subtle, but, so it, you know... so then there's, you know, I'll show you just like one more, I guess. There's a lot in here. one where it's like, okay, what if the whole experience is like kind of a, you're like zooming into it, and, it, it, you know, it brings you into the experience of giving a minute

[00:44:36] **Ridd:** This is a fun little behind the scenes. Thank you for doing this, by the way.

[00:44:40] **Noah:** Yeah, yeah. Oh

[00:44:41] **Ridd:** It's cool

[00:44:42] **Noah:** like, we're truly very early stage with this project too. I don't know where it's gonna land. We're

[00:44:45] **Ridd:** It's, it's awesome. Yeah. It's great

[00:44:47] **Noah:** we'll see where this one goes

[00:44:48] Okay. So in this concept, like this is one where it's like a, like a, just kind of a

[00:44:52] **Ridd:** Ooh

[00:44:53] **Noah:** of scrolling, you know? And like, you can kinda just like go in and kinda see all these different, objects that we like on the design team. Like, [00:45:00] just like, you know, something fun that isn't, taking ourselves too seriously, just but shows the personality of the team, you know, like maybe we can

[00:45:05] stuff that way. but maybe still has some, you know, components to it or, or sub navigation. So, you know, stage, just wanted to give you a, a fun peek at that. Like, we'll see where it goes, but like, to your point, like I don't know how we're gonna decide. We're just gonna

[00:45:16] our way through, you know? We're just gonna d- discuss it as a team and pick the one that feels like us

[00:45:21] **Ridd:** 


## [00:45:21] What Figma is dead feels like from inside

[00:45:21] **Ridd:** I want to, I wanna get real for a second here. 

[00:45:23] And then there's a very real thing happening on social media right now, where we live in this hyperbolic land of every day you wake up and it's Figma is dead all over Twitter. Man, what's that like? 

[00:45:34] Like, what is that like for you as the leader? What is that like for team? How do you even handle all that kind of stuff?

[00:45:39] **Noah:** It, yeah. I, I appreciate you asking this, 'cause it is hard. It is very hard.

[00:45:44] like, it's been a roller coaster, Red. Like, I've been at Figma over nine years, and every year has been different and has its challenges and its ups and downs. And this moment we're in, or the last year, has been one of the hardest because it...

[00:45:58] You know, we, we've, [00:46:00] we are a very customer-centered company. We love reading every social media post, to learn and to grow. And when increasingly a lot of those posts are like, you know, "Oh, I don't use Figma anymore," that's like, it, it hurts, but it's also important. Like, we have to listen to

[00:46:14] why is that happening.

[00:46:15] but it does affect morale internally to see those things too. And, you know, fortunately, I guess, every other day there's a different narrative. And so, like, to your point of, like, hyperbolism, it's hard to track, like, what, what is

[00:46:27] **Ridd:** you know, sentiment from what isn't. But I think there is a lot of realness to the fact that our tools and our environments are changing, and we as a company can never get comfortable.

[00:46:35] **Noah:** Like, as, as soon as you take your foot off the gas, a million other companies come around from every side to explore the same kinds of

[00:46:42] with, with, you know, new and, and fresh approaches. so it is hard to see all of these posts, but it's also important for us to, to lean into it and just, like, don't, like, entirely look away either.

[00:46:54] Don't, don't let it affect your day-to-day so much that you get paralyzed by it. But, but really lean in and listen, and we just, [00:47:00] we have to just ask people, like, "Tell me more. Show me what you're up to. Like, what, what's going on? What's working for you? What isn't?" all companies change. They have to keep changing.

[00:47:07] We're not stuck in 2020. You know, the pandemic was one shift I was a part of through this company, and in the introduction of FigJam and all these new products. Like, know, I-I've never been to business school, but apparently one of the things they teach you is, like, your company, your culture, the talent up mattering the most, even over the, like, exact product you have in a given day.

[00:47:26] Just like the classic story of, like, Netflix and, like, pivoting from DVDs, right? Like,

[00:47:30] we, we cannot get too comfortable, and, and we just have to keep trying new things and working on stuff and, and simplify it too. That's another challenge I think a lot about is, like, we've introduced a lot of complexity over the years.

[00:47:42] Our product has become a little bloated with a lot of, you know, a lot of features and capabilities, which is cool. But in an environment where day people learn about a new tool, if we're also doing that and we give them, like, 20 new tools, then everyone just is too overwhelmed, and then they just, like, freeze up or they just stick with what they're comfortable with.

[00:47:58] So we have to [00:48:00] simplify. We have to pull back. We have to cut stuff. We have to integrate better. It's super messy. It's, like, super messy and super hard. and you know, some days I wake up and I'm not sure how good of a job we're doing, and other days I wake up and I see the kind of stuff that we're looking at here, and I'm like, "Okay, this is cool."

[00:48:14] Like, you know, we're,

[00:48:15] it out. We're working through it. But yeah, it's, it's a, a unique moment in time, for sure. And, and it's just,

[00:48:21] a...

[00:48:21] it's one of those things where we just have to kind of keep, keep our head up, keep trying, keep listening, keep building stuff and, and see what happens.


## [00:48:28] How Figma's model design team works

[00:48:28] **Ridd:** I wanna return to the model design piece. Because given a-- I mean, I'm sure a lot of the excitement that's happening internally is the stuff that's very forward-looking and, and the ways that you're kinda pushing the frontier in that regard.

[00:48:38] So how much can we talk about that piece? Like, what goes into it? Talk to me a little bit about, like, the evals, how that team works. Like, that's such a black box, a black but exciting box for me, and so maybe we could talk a little bit about this part.

[00:48:51] **Noah:** Yeah, totally. so more and more companies start to build with agents and start to have experiences that their customers are building with [00:49:00] agents, our job as designers at those companies becomes, okay, well, what is... Our job is always about user experience. What experience is someone at? Let's say you work at a bank, and let's say more and more of the end user experience working with your bank is just like you ask an agent what you need from whatever, and it does it. So what is our job as designers? Well, you could say, "Well, it's just the, the look and feel of the results from the agent." but in practice, the experience you have also has to do with model quality, also has to do with the outputs and suggestions that different models offer. And with each new model, it's not always a step forward.

[00:49:30] Like, sometimes models become too verbose or they become off track from what you needed and, and you have to have an infrastructure as a company to test, to evaluate, evals, right? Like you, you need to know, like, did this model help us or hurt us? And then how do I tune and change this model to my company's needs? And so there's an entire suite of design tools, I think, in the future that are gonna come out around this, around how do you train and improve a model's output. Because that's, at the end of the day, still about design and user experience because that's the experience you [00:50:00] have. So we, basically spun up a team maybe less than a year ago, I don't know, and hired a, a director, Emily Campbell, who has basically been hiring a bunch of, model designers.

[00:50:10] We've got, I think five of them now.

[00:50:11] **Ridd:** Cool

[00:50:12] **Noah:** and it's been a really cool new discipline that she's been creating. And, you know, people from all different kinds of backgrounds. You have like content and UX writers kind of in there given how text-heavy, you know, prompts tend to be. You've got people from, you know, more classic design background, more engineering background. and we're trying to figure this all out together, and I'll show you a couple examples of what that kinda looks like. So for slides, we actually just GA'd our slides agent recently. And, and when you're building a slides agent, so like, you know, if I just like go to Slides file, you know, you have an agent on the left, and you can ask, know, for a zero to one deck, you can refine a deck, you can make a bunch of changes. we needed to know, like how good is this model at producing slide decks? And this is just one of many, many, many, many, many tools and processes and programs, we've done. And, and interesting about this one is Emily's team, we don't [00:51:00] only centralize eval work to her team because she knows to scale the efforts of model quality, she's gonna need the help of every designer.

[00:51:08] Like, if you think about how good have gotten at code and math, and they haven't gotten amazing at design, right? They're pretty good at design. Definitely have gotten pretty good, but it's not as, objective as math and science. Design is just as much art as it is science. It's just as much, you know, intuition and figuring out what people need.

[00:51:26] It's not always clear. There are some methodologies, but when someone says, "I want the best deck ever," what does, what does that mean? If that's their prompt, like how do I

[00:51:32] Does that mean something different to Shopify as it does Walmart? Like- All these different experiences might be different. So anyway, this, this file is just one of many examples where like, you know, we look at a prompt, we test it across a series of outputs. We describe like what, like what we're evaluating it against.

[00:51:49] We build a rubric around that. We describe how the model is, is effectively, you know, meeting that goal. we grade it. we also look, of course, in any prompts, you'll have a thumbs up or thumbs down rate, and look [00:52:00] at that. we build tools to evaluate these things quickly. This is just an example of how like a canvas is actually pretty helpful for evals, right?

[00:52:06] Like, you

[00:52:06] **Ridd:** Mm-hmm.

[00:52:06] **Noah:** quickly get a sense of like, oh, okay, like here's some issues. Like, you know, that doesn't look so good over here. Or, you know, maybe that... There's-- And there's some like science you can apply. So for example, classic rules around line height and words per line. Like, I feel like we figured that out as people, like a little bit, or at least designers have looked in enough to know no more than nine words per line, ideally.

[00:52:24] That's for the way that

[00:52:25] **Ridd:** Mm-hmm.

[00:52:26] **Noah:** read with saccadic jumps or whatever. Like, how do we figure that out? Those you can encode into a model a little bit and say like, "Let's-- These are some best practices." But a lot of other things might be your design system, might be choices that you make and maybe needs to get stored in memory.

[00:52:40] So there's just like a million different types of problems. Another example of an eval, this is from, the PM on the motion team who was looking into like, like, how do I use code layers to kind of see like how well these text animations are translating to code when you are like, if you started with the design layer and you made it into a code layer, used our NCP [00:53:00] to like take the motion feature to build it in production. And he basically like sent a swarm of agents to build a ton of code layers to evaluate how, how much the code layer matched the original design. and he would like, you know, kind of go in and produce like a giant file of a ton of these to go and investigate and try to debug and, and figure out like which of these...

[00:53:18] In particular, he was looking at clipping, so like where the clipping happens. and so there's so many examples of this, but it, it has become a new discipline. I would argue that over the next few years you're gonna see a lot more of them. Like, I think right now frontier companies have them. you know, a couple companies here and there I think have a few. But ultimately, you're gonna want to pair someone with a deep understanding of human psychology and design, whether that's visual design or, you know, product design, UX design, whatever. gonna wanna apply those with ML researchers, 'cause a lot of companies are embedding ML researchers now, you're gonna wanna see what magic happens when you put those two groups together. engineers know how to make a model better, but [00:54:00] better again, can be subjective without defining it. So there's so much more in this topic. This could be an entire session. You should chat with Emily sometime about it if you want, or, or others like, I mean, it's-- it goes deep. and, and, and this is like the, the high, like this is... I'm not doing it justice, let me just put it that way. I think this is like the, the, the highest level surface answer to it, but there's so much to do to like figure out what it looks like to help improve models and help

[00:54:24] **Ridd:** Yeah

[00:54:24] **Noah:** improve user experience and people prompting.


## [00:54:26] Noah on designing harnesses, not just products

[00:54:26] **Ridd:** Yeah, there's like a tweet that keeps popping up on my timeline about how we're moving from this world where people are designing products to designing harnesses. And I've been kind of wondering like, you know, what does that actually look like? And I, I, I think this is so fascinating and timely f- for me because yes- last night?

[00:54:43] Oh, time's blurring together. Last night, I think, was the first time where I realized, oh, the canvas is a pretty good way to dump potential model outputs that I can review. And so I built this like m- you know, eval's maybe a strong word, but like a mini eval system for a [00:55:00] pre-generated Slack message for in-flight to be able to like share it into a Slack channel.

[00:55:05] And I could play with a bunch of variables and then look at like, here's the input, and then here are the three different types of outputs, and then scale that across like six different scenarios, and I can kinda go through and just give feedback on all of them. And it was very much so an aha moment where I was like, oh, this idea of the visual eval on a canvas is, one, really good, and two, you can start to realize like, oh, this is actually gonna be a pretty big part of what it looks like to design software-based experiences moving forward.

[00:55:32] **Noah:** Yep. Yep. Yeah, just like, I think that's a great example. And just like how people are building their own tools for all kinds of design work, that's a great example of exactly that. That is a tool you've built for yourself around that. And we-- we're thinking a lot about how do we enable that too, both through like our MCP and through like things like Gen tools and plugins.

[00:55:49] But, like, how do we empower people who want something really custom to, to dial in that experience in just the right way? I think it's, it's a, yeah, it's a pretty wild time that we can do that. And you're right, a canvas happens to [00:56:00] be a really useful way to like

[00:56:01] **Ridd:** Yeah

[00:56:02] **Noah:** bunch of options and decide which ones are good. I still think there's like canvas mechanics that we have to figure out and get right so you can like move between objects more fluidly, especially for, you know, we as designers grew up in canvases. Like we, we know how to zoom in and out and pan around, and it's comfortable. Most people live in documents and slides

[00:56:18] **Ridd:** Mm-hmm.

[00:56:19] **Noah:** So like it's still a big new hurdle for us to, to try to-- And that's kind of part of what Specs is about, among other things, is like how do you simplify the ways that you engage with material and content? Like maybe instead of a canvas, if it's eval, should it be more Tinder-like where you're just saying yes or no to a couple options?

[00:56:34] Should it-- I

[00:56:35] **Ridd:** Yeah

[00:56:36] **Noah:** like we're gonna need new materials on the canvas. and it's like why we, you know, have also added like motion and other kinds of stuff too, is like we know that we need new capabilities to kind of keep expressing all of these trade-offs and making great products around them.

[00:56:52] **Ridd:** Well, Noah, this has been awesome, man. I mean, thank you for coming on, but also just thank you to the team. Like please tell the team [00:57:00] thank you for putting all this together and, and I know that there was some thought and prep that went into just like showcasing how you all work and the different things that you're making.

[00:57:08] It's just so cool, man. I just-- I'm inspired in many different directions and just grateful for you coming on and showing everything that y'all are up to today

[00:57:17] **Noah:** Dude, thank, thank you. Thanks for having me and, and letting me share all this and, and I'm just such a, a big fan of the podcast and I, I... This is my first time on it, so I'm just-- I'm

[00:57:26] Just in time for, yeah, for your baby coming up. So thanks

[00:57:29] yeah, for letting me kinda sneak in in the final hours here.

[00:57:32] It's been a lot of fun
