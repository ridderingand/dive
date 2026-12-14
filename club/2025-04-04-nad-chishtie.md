---
schema: 1
ip: dive-club
show: club
type: transcript
youtube_id: yfGuiamkgU8
slug: 2025-04-04-nad-chishtie
source_type: descript
source: https://web.descript.com/46f7154b-dbba-4d09-a382-a09c9254b50f/d7b9b (project "Nad Chishtie" in Deep Dives/Spring 2025, composition "Nad Chishtie" d7b9bd2f-6a29-4c92-adbc-6db986746774)
guest: Nad Chishtie
host: Ridd
title: "A new way to design and build with AI"
published: 2025-04-04
duration_min: 50
generated: 2026-12-14
generator: dive-club-ideas
---

Speaker labels in Descript are mapped to names in this project: **Nad = Nad Chishtie (guest, first designer at Lovable)** and **Ridd (host)**. Labels and ASR spellings are NOT corrected here (see the digest for name-slip flags; e.g. "lms" for LLMs, "super base", "lovable"/"loveable"). Markdown export 2026-12-14 via the Descript connector (export_transcript: format markdown, speaker labels on speaker change, markers on, timecodes on paragraphs / speakers / markers + every 60 s).

Composition choice: the project "Nad Chishtie" (`46f7154b-dbba-4d09-a382-a09c9254b50f`, Deep Dives/Spring 2025, created 2025-04-03) is the April 2025 episode. The catalog's 2025-12-19 Nad Chishtie (Lovable) episode is a different recording, and the projects 41f30a64 and 7666c0ce are other Nad projects; none of those was used. This export is the main composition **"Nad Chishtie"** (d7b9bd2f-6a29-4c92-adbc-6db986746774, 50:00 = 3,000.3 s; the export runs 00:00:00-00:49:57 and ends on Nad's "Great."). It opens on Nad's "I was, uh, basically hacking around with lms", which is where the YouTube interview starts (YT 01:59.6), and its Descript markers line up with the YouTube chapters. The project's hook/SHORT/TWITTER compositions were not used.

Timecodes are Descript edit-time; **YouTube = Descript + offset**, measured by matching unique 6-word windows starting at Descript paragraph timestamps against yt-dlp auto-captions (en-orig), then confirmed with spot checks. All three offsets are **confirmed** against captions. Offsets: **+2:00** (00:00:00 through 00:03:48; the long YouTube cold open and intro put this first segment at +2:00 rather than the usual ~+0:55; spot checks: "I was, uh, basically hacking around with lms" at D 00:00:00 = YT 01:59.6; D 00:03:36 = YT 05:36.4; 14 paragraph matches have median +2:00.3) / **+3:31** (00:03:50 through 00:38:41, after the Lovable and Granola ads; spot checks: "so roughly like 10 engineers every" at D 00:03:51 = YT 07:21.3; D 00:38:41 = YT 42:11.7; 135 paragraph matches have median +3:31.0) / **+4:17** (from 00:38:44 to the end, after the partners/stack mid-roll; spot checks: "how does the value proposition of design shift" at D 00:38:44 = YT 43:00.4; D 00:49:42 = YT 53:58.4). Two single-window outliers (D 00:01:17 +1:56.2, D 00:26:37 +3:25.5) sit inside stable segments.

YouTube-only inserts (not in this transcript): (1) a long cold-open montage of Nad and Ridd clips ("like people can do things that they never could do before…", "now I just generally will Design maybe the first state in figma and then punch out to lovable…") plus Ridd's welcome introducing "Nad Chishtie who's the first designer at Lovable", YT 00:00-01:59; (2) Ridd's Lovable read ("don't stay stuck in rectangle land") and Granola read, YT 05:50-07:19, spliced between D 00:03:48 and D 00:03:50; (3) the partners/"my stack" mid-roll, about YT 42:17-43:00, between D 00:38:41 and D 00:38:44; (4) a few extra seconds of outro talk on YouTube after Nad's "Great." (about YT 54:13, "real pleasure to meet and to talk"), which is not in this cut. The YouTube video is 54:20 (3,260 s). Remap individual quotes against the captions before any public clip list.


## [00:00:00] The Curiosity of Hacking with LLMs

[00:00:00] **Nad:** I was, uh, basically hacking around with lms, uh, in my spare time as like more of a hobby, you know, kind of got infected with the curiosity. I guess the same, the same as the rest of the world did with, uh, chat GBT. But I was super curious about like what I could use them for in design and kind of at the time I was working at a, um, a scale up that was working on, Kind of secure messaging and we had really, really good, uh, traction in public sector and we had to do all this kind of, design work around things like accessibility and, you know, contrast ratios and like meeting different accessibility standards for different platforms and different environments.

[00:00:35] And it was all quite, rewarding but a little bit grueling, I think, for the team. And so I started to build these little, utilities using LMS where I could do things like give an accent color to them and then use computer vision models to then create like a tailwind color scale from like a brand color or something like that.

[00:00:51] And then do like a crosscheck of what are the contrast ratios when these different color combos are working and stuff like that. And kind of built, started building these little design [00:01:00] utilities and then I just got completely bitten by this bug of like, wow, this just actually feels like this is what the future's gonna be like, rather than us having to kind of manually do everything, ourselves.

[00:01:11] So I, I started experimenting with that. 


## [00:01:13] Discovering GPT Engineer

[00:01:17] **Nad:** Um, and then that led me to an open source project called GPT Engineer, which was, a project, uh, made by Anton, who's one of our founders, where he had basically started experimental, good LMS for kind of the same reason, but in completely in parallel, over in Sweden he was the CTO of a YC startup.

[00:01:30] really loved what he was doing, but he actually got quite frustrated because he thought that all of his engineering peers were being, too unimaginative, uh, with lms. So he would be able to see like, I don't know, five, 10 years into the future and he'd be thinking. most code in the world is gonna be written by LLMs and people would say no to him and sort of tell me he was wrong.

[00:01:49] So he got really frustrated and he put together a proof of concept called GPT Engineer, which was basically a command line tool, uh, where you ask the AI to build something. if it doesn't [00:02:00] know what you mean, it asks you a question back and otherwise it just builds, for you. He built that and then overnight, well, not quite overnight, he, that became one of the largest, uh, most popular, uh, code gen, projects on GitHub.

[00:02:12] And so that went from zero to like 52,000 stars on GitHub. And so, um, yeah, I basically found that project, started playing around with it, then reached out to Anton, um, did some advisory stuff to begin with. So like a bit of contracting and a little bit of like, okay, let's go from like zero design to some design.

[00:02:28] but then flew over to meet the team, uh, in person. sort of since then, basically just decided to go on in.


## [00:02:33] Technical Background and Design Philosophy

[00:02:33] **Ridd:** Just quick context, how much of a technical background do you have as a designer?

[00:02:37] **Nad:** I would never call myself an engineer, but I've always seen it as a almost a professional responsibility to sort of really understand like my materials. And so I've just always hacked together front end, and I've always kind of to be technical enough that, um, I can have a high frequency, high bandwidth conversation with the [00:03:00] people I'm working really closely with.

[00:03:01] And so, I could go quite deep actually on things like technical architecture, but always in a way that kind of relates back to design. And so I would say engineering minded in the abstract. and sort of, I, I, yeah, and I can communicate very well with engineers.

[00:03:13] **Ridd:** It is cool 'cause you're the perfect type of person that then gets superpowers from a product like lovable and you get to create that future. So I would imagine it's quite fulfilling right now.

[00:03:21] **Nad:** a hundred percent. I feel very fortunate, uh, with sort of my, my kind of shape and skillset and sort of where, where kind of all of this is going. but I also think it's a bit of a correction in some sense as well. Like, I think, as designers, we know that like form follows function and that like they're as important as each other.

[00:03:36] But I feel like in the digital design world, we just kind of obsess over form. And so now, at least with ai, we can sort of widen back again and kind of, shape both sides and also, be way more cross domain and way more cross-functional.

[00:03:48] **Ridd:** Okay, so let's talk about lovable now. 


## [00:03:50] Life as the Sole Designer at a Fast-Growing Startup

[00:03:51] **Ridd:** So roughly like 10 engineers every day there's a new AI advancement. It's the fastest growing startup in European history. What the heck is [00:04:00] that like as the sole designer?

[00:04:01] **Nad:** really fun. I guess like, first of all, like there's definitely stressful moments or like, you know, moments of being underwater, but overall energy giving rather than energy taking. And like that's, I think that's the most important thing because if that, if that wasn't the case, everything else would more difficult.

[00:04:15] but super high paced. internally we, and culturally we put a very, very high emphasis on, maximizing learning above everything else. the way that we think about things and the way that I kind of work is I'm trying to challenge myself across both individual velocity, but also team velocity.

[00:04:32] And so for me what that means is, as a designer, I'm an enabler. the way that I see things, is that design decisions are happening all of the time. Like everyone in every single team, everywhere. is making decisions that in some way will resolve into user impact at the end of the day. my job is to enable kind of higher quality decisions across the board rather than, making all those decisions myself and then waterfalling them onto the team.


## [00:04:56] Designing for High Velocity and Quality

[00:04:56] **Nad:** what that means in practice is, uh, for us, a lot of the engineers are [00:05:00] carrying things end to end like as much as possible. I'm basically kind of guiding them. it's less so much about here's the perfect design that will exist in the abstract on a f canvas.

[00:05:09] And then we go and create it. And more so about, okay, let's align, first of all on what problems we're gonna solve. the engineers have a lot latitude on, you know, how to solve those. and then we, pair up on the best user experience along the way.

[00:05:20] **Ridd:** And it makes sense. You're basically removing yourself as a bottleneck when. If you're operating at a level of velocity that is required in this type of industry, in this stage of the company,

[00:05:29] **Nad:** even when I've been in like larger teams, like I've, found this to be like a healthy mode of operation as well because, I mean, first of all, it's not that designers have the best ideas, unfortunately. Like, you know, the, the very, very best things happen from, you know, from collaborating and also come from the most unexpected places.

[00:05:44] And so, always tried really hard to avoid, this sort of feeling of waterfall or that things are either designed or they're not designed. when the reality is that if, if people could update the products, it's always getting designed by someone.

[00:05:56] **Ridd:** I am sure there's somebody listening right now that's like, well, how do you [00:06:00] ensure the right level of quality in the product when engineering, in theory could take smaller things end to end everything's kind of being shaped all at once, and especially as the first designer. I don't know if you've ever experienced this.

[00:06:12] I've sometimes felt this like fear of pushing something to prod that isn't up to my bar because I know like it's never gonna get prioritized. Like you, everything's moving too quickly where that thing might be cemented for a full year as the product roadmap grows.

[00:06:28] **Nad:** I think about this as almost like a deficit. And so I think about quality, as debt. I'm never thinking about quality being this bar that needs to be met. It's more so this, this almost this, uh, deficit of this feeling that can go up and down.

[00:06:42] for sure there's features that go out where, we're in debt, um, and so we need to pay off that debt in future. yeah, but I, I see this, this sort of living thing where, um, we create debt and we pay it off and it's just this constant, this constant moving cycle. it also means that we can translate those conversations internally to things like technical debt.

[00:06:58] And it becomes very, very easy to then [00:07:00] advocate for, paying off some of this design debt alongside, uh, technical debt.


## [00:07:03] Advice for founding designers

[00:07:03] **Ridd:** You've done the founding designer role multiple times now. So before we get like into the weeds of how you work at Lovable, I kind of want to stay a little bit higher level and tap into your perspective as someone who has been in this situation multiple times. And at least for me, every time I start with kind of the blank canvas as the first designer, it's like this opportunity to take everything that I've learned, all my past experiences and figure out the right things that I want to tweak or the ways that I wanna do differently.

[00:07:31] And I'm, I'm curious if that resonates and if there are certain ways that you're taking advantage of this blank slate As a designer at Lovable.

[00:07:39] **Nad:** I really love working with founders and so like, founders are great because I. I think it takes a lot of conviction to sort of go from something just never existing or not existing at all to like, okay, this is actually gonna, exist out in the world.

[00:07:51] And as a first designer, I think you sit in this intersection of founders and the market. [00:08:00] And so what you're doing is you're sort of trying to tap into this raw ambition, raw conviction, and kind of make it understandable for everyone else. and there should be this sort of healthy push pull of, you know, there's things that just exist because that was in the original vision of the team or individual people or whatever.

[00:08:17] And there's other things where you get completely led by the market and it's more so about, oh, we were completely wrong about this. but here's these, all these other amazing things that, take you by surprise. I think what I find repeatedly interesting is, is sitting between these two and like, and having its healthy push pull between them.


## [00:08:32] Advice for Aspiring Startup Designers

[00:08:32] **Ridd:** Any advice for someone who's interested in designing at startups that they could kind of pull from or, or tap into some of your learnings for how to succeed in that environment where you're sitting in between kind of the market and the founder and everything's moving so quickly?

[00:08:45] **Nad:** be insanely curious. learn extremely quickly. don't fall in love with your ideas because they're gonna be wrong. and just iterate and every single startup trick you've heard of, like talk to your users, talk to your customers. Build what [00:09:00] people want, just do that like on repeat and like every, everything else will kind of fall out of it.

[00:09:04] I think the biggest enabler for me has been, constant learning. learning both about, uh, users, the market, like how your product's doing, where it's failing, but also learning about people as well. I think designers actually have such a superpower in, well, anyone that has any kind of research discipline. the fact that we get taught and we learn how to, talk to people, decode them into goals, desires, fears, just apply those research superpowers to absolutely everything.

[00:09:30] Like apply it to, talking to a finance person about how their finance operations are going, or the reporting process is like whatever. But just go around the entire team or the entire org, and just pretend it's a user research problem. if you do that on repeat, I think there's actually almost nothing that can't be solved.

[00:09:46] **Ridd:** I love that 'cause it's even great advice for how to interface with a founder too. treating them like a research project, helping them navigate the weeds of their own mind and all of the ideas and untangling things. something that I've kind of picked up from a lot of these conversations is that a [00:10:00] trait of a great first designer is being an effective thought partner for that founder and, and helping them even sequence and think through all of the ideas, you know, 'cause there's a million ideas, all of them are good.

[00:10:11] Okay, well, how do we make sense of the right ones in the right order and what good ideas to ignore in the early stages.

[00:10:17] **Nad:** I think it comes with time, but I think once you have a good amount of trust and a good amount of gel, you start to build a bit of like intuition around what are the really noisy ideas where these are probably just never gonna work.

[00:10:27] Versus like, what are the ones that we should entertain a little bit? Because there's probably one aspect or one shade of it that, could have a completely outsized impact if this works. 

[00:10:35] **Ridd:** can we double click on that piece? Because you're in an interesting place now where, yeah, that's like a universal part of being a startup designer, but you're also designing in a space where you're kind of just betting on a massive amount of technological breakthrough, which will like change the entire industry.

[00:10:51] And so my sense is you're probably kind of straddling these two worlds of what's possible today versus where this all might go, and how does that [00:11:00] impact the way that you explore and test out different ideas, even in conversation with a founder.

[00:11:06] **Nad:** I think it, again, like it all comes down to learning. what I think about and what we think about as a team a lot is just how, how do we maximize our learning in, the shortest scale possible? what that means is like lots of rapid, scrappy experimentation, lots of, you know, being willing to be wrong.

[00:11:20] and just putting things out there to, to kind of see what sticks. where we have failed actually has been when we've tried to be too visionary. And so there's been a couple of projects or a couple of angles where we've worked on a problem and we've thought oh, okay, the models are gonna do this in like six months time.

[00:11:36] And actually in some cases you've listened too much to the foundation model providers where they've kind of said like, oh, these things are on the horizon, so therefore you should be thinking about building in this way for like nine months time or whatever. Whenever we've gone down that route, we've had suboptimal results.

[00:11:50] whereas whenever we've. Really reduced our iteration cycles, really, you know, spoken deeply to our users, really shipped small, small pieces [00:12:00] first, and then, uh, kind of built iteratively from there. we've generally kind of come to a good outcome. I think that was true pre ai, that you should always be, scoping things down to the smallest version possible.

[00:12:09] I think it's still true. I think there's obviously gonna be still big bets and, you know, there's, especially when there's a huge step change in like model capability, like you need to be ready for that. but again, like even learning with a new model, I think you should, uh, you should approach that very iteratively of starting small and then building up, uh, slowly from there.


## [00:12:27] Exploring the new Visual Editing feature

[00:12:27] **Ridd:** I want to go really deep into how you work, and maybe we could use the visual edits feature that you just released as kinda a window into what day-to-day is and how you work through different ideas. maybe we could start all the way at the very beginning when. presumably you've identified this broad opportunity space.

[00:12:48] How were you then as a designer, exploring and bringing clarity to what that could be?

[00:12:53] **Nad:** we had this kind of deep, fundamental philosophical belief that, the best AI engineer, [00:13:00] or the best, product, of our kind of shape would almost feel like a wy big tool. It would be like instant feedback. The same way that if you, I don't know, draw a rectangle on a canvas in Figma, it's just there instantly at, I don't know, 120 frames per second if you, or whatever your like screen is refreshing at.

[00:13:17] And we wanted that to feel, we wanted our product to feel like as instant as that, like since day one we just sort of felt that it's gonna promote being able to build the best products. And some of our competitors didn't think like this at all.

[00:13:28] So like, obviously super famously like cognition launched Devon and they just went full blown agent of like, oh, actually LLMs can write code instead we're gonna visualize like a desktop and sort of, you're gonna fire something over to this engineer and it's gonna spend four hours processing things and then come back or whatever.

[00:13:45] there's obviously two extremes between a Wiz Week tool and that, but we were always trying to figure out like, where do we sit along this scale? And every single time we indexed more on, um, you know, back on like instant feedback, um, we never regretted it. since day one, um, we always wanted to have, the [00:14:00] core experience to be as rewarding as possible, as fast as possible.

[00:14:03] visual edits, they were never really, it's not like they were like a roadmap item that needed to be prioritized. they'd kind of just always been on the horizon since, since day one, because it just felt intuitive to us that you are always want to directly manipulate software.

[00:14:15] and so that's kind of why, why we did them. when we built them, I mean, we actually built two versions of them almost. So the very, very first version that we built the. Our kind of ingoing hypothesis was that design tools have solved a bunch of problems, and really what we're adding uniquely is the ability to collaborate with AI and manipulate the outcome, uh, in a known environment.

[00:14:39] the first version that we built, was actually like super familiar to anyone that is used, Photoshop Sketch, Figma insert design tool here over the last 20, 30 years. So we had a Layers panel where you could, you know, browse all of your layers. we had a properties panel where you could, inspect things and then manipulate them, all the good stuff.

[00:14:56] But we had this moment where we realized that actually these [00:15:00] things haven't really moved since the nineties. the very first version of Photoshop had a layers panel in like, I think 1992 And so we started to sort of ask ourselves from first principles, like, why, why haven't things evolved?

[00:15:12] And we thought there was a good reason for like previous shifts. Like, you know, if you look at like a desktop to web, it kind of makes sense. Like you're still at a desktop computer. So a desktop interface makes sense. but what we realized was that actually now, with ai, we think we can move forward, like genuinely forward rather than, iteratively.

[00:15:28] And so what we did is we actually, we deleted the layers panel because we realized that like, who cares about layers? I think the fact that there's even such a debate amongst designers about like who names

[00:15:40] **Ridd:** Naming or not? Yeah.

[00:15:41] **Nad:** it's like, it's, that's such a leading indicator that

[00:15:44] **Ridd:** Don't delete my group. 1,427.

[00:15:46] **Nad:** Yeah, exactly. so we, yeah, we built a layer panel. Uh, we got rid of it. Um, we built more styling. We got rid of it even down to, so I'm, I'm quite technical, so I, I don't know, I know Flexbox quite well, for example. And so in a tool like Webflow, [00:16:00] I'm quite at home if I want to be like, oh, use justify between at this responsive break point or whatever, it gives you more control.

[00:16:06] But we just had this revelation. We were like, who wants to learn Flexbox? Like who, who wants to sit down and be like, oh, I'm gonna ingest all of this crazy domain knowledge in order to, just create something that I like and create something that, I want other people to make. so we, we basically built this sort of design tool version first.

[00:16:25] had an existential breakdown, deleted half of it and then shipped this, uh, kind of simpler version afterwards. the simpler version, basically linchpins on. we're trying to find this tension where, like, when do you want to manipulate things directly versus when is it actually just better to use ai?

[00:16:41] And so we're trying to find, these moments or these key interactions where natural language is superior versus when natural language is inferior. most of the design process was indexing around, trying to find those lines.

[00:16:52] **Ridd:** Did you actually ship the full layer panels to even like a beta or was it just internally you had this sense that this is [00:17:00] not the direction that we should go?

[00:17:01] **Nad:** for that one specifically. That was internally, that was like we, we built it and we used it, and then we slept on it, and then we woke up the next day and we just like, no.

[00:17:09] **Ridd:** I want to keep going even deeper because even within this new, smaller, contained ballpark of like, okay, we don't want the full layers panel, but we still want to find the right level of affordances to give users, to make these more precision, changes. What were some of the things that you were wrestling with as a designer even figuring out how to implement that version?

[00:17:32] **Nad:** the, the word that the team got really, bored of hearing from me was progressive disclosure. And so we were, um, we were basically just trying to figure out what do we show and when and how do we do it progressively? where, where we landed was basically a single panel where, first of all, the feature is like almost invisible.

[00:17:48] if you're not a designer and you are never gonna care about, like, manually setting a color palette for your app or whatever, you probably wouldn't even notice that the button exists in our, in our interface. And that was very [00:18:00] deliberate because that actually, not everyone is a designer as well.

[00:18:02] And so, and a lot of our users as well, are people building apps for the first time. first of all, the entire feature is completely hidden. , and secondly. it gets more progressively complex once you drill down into more advanced properties. and so that was most of the work was figuring out okay, like how should we be progressive over time?

[00:18:19] **Ridd:** Do you have any thoughts on where this could go, or are you viewing visual edits as a building block for any future explorations? How are you thinking about that?

[00:18:30] **Nad:** the eventual goal will be to have something where you have as fine grained pixel level control as you can get from a fully fledge design tool.

[00:18:37] Where I'm less certain is will the shape be design tools as we know it, I think there's an opportunity to declare a lot of what we've got used to as legacy. that's I think where we'll probably, uh, experiment a lot more. It's where we'll probably, get a few things more wrong before we get things, more, right.

[00:18:53] Uh, it's where perhaps people might feel a bit more frustrated because this thing's just plainly missing. Like, if you do want to name a layer, you can't [00:19:00] just, you know, one click go. but I think with maybe like a one or two year view, I think it's the right thing to do. Like, rather than just sleep, walking into, you know, assuming that we need the tools of the past in the future.


## [00:19:11] How much to pay attention to competitors 

[00:19:11] **Ridd:** it's not just the tools of the past though. Like you're in a really fascinating space and I basically never ask about competitors on this show, but I think I am going to ask you if that's okay, because I mean, you're just in this unprecedented little. Collection of companies where you're not the only young rocket ship, even everything's moving so fast.

[00:19:31] All eyes are on this suite of products. So how do you think about the right level to even pay attention to what's happening around you as a designer at one of these companies?

[00:19:40] **Nad:** it's really fun as in like working in tech in this space right now is as fun as, you know, if I, I, I feel as energized as I did when I was a kid, like doing this for the very, very first time. So that's really, really great. what's less great is it can be super distracting.

[00:19:57] Like even just, I don't know, even [00:20:00] just, uh, scrolling over Twitter whilst having a coffee or like, whatever there is, like, there are thousands of things that can suck you in. that's a bit of a personal battle. So I've had to like up my I don't know, my phone lives on like, do not disturb 24 7 because it, my life is better that way.

[00:20:16] uh, I try to time box a lot for, for anything that could be a distraction. But it's, it's super energizing honestly. **It's, it's, it's, it feels like, **and I can only say this with hindsight, but it, it felt like, things got a little bit stagnant. Like we kind of had mobile and obviously that was a huge shift.

[00:20:32] And then, you know, as a designer, I then, then we started to think about, designing cross platform and things like design ops, but we kind of understood SaaS. It was like, of course there was gonna be new SaaS companies, but it was what it was. It's like, okay, deliver some value, charge people for it on a recurring basis, like, like more or less.

[00:20:50] and now everything's changing. And I think that's awesome. And so like, yeah, ultimately it's, it's a super fun, super energizing.


## [00:20:57] The Future of Design Tooling

[00:20:57] **Ridd:** Do you have any beliefs or hypotheses about the [00:21:00] future of the state of design tooling that you're kind of working backwards from as a designer?

[00:21:04] **Nad:** I think the same way that developers have their own development environments. Like if you look at ides, like the, I stands for independent. And the reason why every development environment can be independent is because code is interoperable, right?

[00:21:16] It's like you can have your source code, store it somewhere. Developers can pick and choose how they wanna work individually, per device even. And everything just works. I think the future of design will be really, really similar. I think there's gonna be multiple winners. Like, I don't really see, there being like, there'll be one AI design tool that will win.

[00:21:34] Likewise, I don't even see it that, the incumbents are like the best positioned. I could imagine almost niche tools for niche purposes. Like depending on whether it's motion or doing more detailed color work or using shaders or like, whatever it might be. But I think now with lms, like code can be the source of truth rather than design files.

[00:21:51] Um, and I think that's, uh, that's gonna enable this interoperability and therefore, design tools, being able to work independently but contribute to the same [00:22:00] source.

[00:22:00] **Ridd:** I think it even goes back to some of the. Emphasis on, on learning and curiosity that you were talking about earlier. Like it's the first time in so long that there's a, a real fracturing of the market and, and maybe we're inning one and I think we are, but gosh, I mean, all we talked about was Figma for a long time, like many years.

[00:22:18] And I do believe that they're going to make some kind of a play. And you know, we have config here in a couple months and everyone has their ideas of what that could look like. But the fact is there are a lot of really interesting niche tools and a lot of different ways that designers can visualize their ideas now, which is very exciting.

[00:22:34] **Nad:** And I think also, niche tools should be like stellar, braided. Like I think in, I think in tech, especially in venture capital, like the, the name of the game is always like, who's gonna win? And it's always like, who can get like majority market share? But especially now with ai, now that we can write software cheaper, I think we should be celebrating the fact that we can create sort of more like single purpose tools that can focus on one problem and doing that really, really well.

[00:22:58] Have you played with Unicorn [00:23:00] Studio? Uh, outta curiosity, like that's like the perfect example of a niche tool for me where it's like, no code WebGL and there's not that many people tinkering with it, but the people that are are, are just making the most incredible output on Twitter is obviously like where I'm seeing it and it just, I look at something like that and I'm like, man, I'm so excited for the long tail of tooling.

[00:23:20] so I haven't played around with it. So for the uneducated, like what's the, like, what is it? And like, what, what should I do? Like what should the first thing I do be if I, if I play around with it?

[00:23:28] **Ridd:** So that's the thing is it's like, it's so art forward because it's just open-ended WebGL where you can create these. Really, really detailed 3D motion effects. And then it exports a format that you can embed as like a framer component for instance. And so, like one of the things I helped with is like making this 3D moving orb, but it's all controlled in code.

[00:23:52] You know, it's not a video file. And so it just, it raises the ceiling for what you can do with like these kind of crazy visual details. Maybe in a similar way [00:24:00] that something like rive would for animation, I dunno. I just get, I'm a tooling nerd, so this is just like a fun time to be someone who does spend too much time scrolling on Twitter, getting distracted.

[00:24:08] **Nad:** Cool.

[00:24:11] **Ridd:** Speaking of distractions, actually, I do want to get nerdy for a second here because I was looking at your roadmap and I saw MCP in the next up column, which is one of those kind of buzzwords that you're seeing all the time on Twitter now, and I don't know, I'm sure other people that have come across it feel the same FOMO that I do.

[00:24:31] So do you have the ability to explain what that might mean or what it might unlock for designers in the future?


## [00:24:39] Understanding MCP for designers

[00:24:39] **Nad:** MCP stands for Model Context Protocol, and in typical computer scientist fashion, it's a terrible name. we are terrible at naming things generally. all it is is it's just a standardized way for models to talk to other things. if you're building with ai, um, you'll be able to integrate A MCP and anything else that integrates MCP, we will just be able to interoperate.

[00:24:59] [00:25:00] And so we're using MCP right now, um, something that we're cooking up at Lovable, where, we'll be integrating with MCP servers on things like Stripe, as well as things like web scrapers as well as, uh, superb base, which we use for, uh, building full stack applications. Because we've done one integration with MCP, lovable will just interoperate with all of these things really, really well.

[00:25:21] And so what we'll see is we'll go from this world of like, I don't know, LLMs being little silos where they have their own history, their own knowledge, and that's kind of self-contained. And separately, one particular SAS platform being its own silo over there as well to just all of these things, being able to talk to each other.

[00:25:38] so that's the dream, that's the pitch. pretty bleeding edge though. And I think there's also, um, a lot of promises being made that actually maybe aren't quite being met yet. And so, uh, we'll see where this goes, but, um, but it's super exciting.

[00:25:51] **Ridd:** can we talk about the super base piece for a second? Because that was actually my aha moment with lovable was when I could just connect it to [00:26:00] a database, talk to the database and make changes without having to get into the schemas or really understand how anything's actually working behind the scenes.

[00:26:07] What was that like designing that integration and even more broadly, creating interactions that try to simplify and demystify some of the technical things that are happening behind the scenes. How do you figure out where that line of abstraction versus control exists for users?

[00:26:25] **Nad:** we integrated superb base because we wanted to enable people to create full stack applications. 


## [00:26:29] The Birth of Lovable: Overcoming Initial Challenges

[00:26:37] **Nad:** And so before Lovable existed, there was like multiple options to create, like a landing page, a static website or whatever, super difficult, to create like a real working application.

[00:26:39] we, we looked at a bunch of different options, um, and we really, really liked what Super based was doing. And so it was a bit of a no brainer to use that, um, or to enable people to able to use that for a backend. in terms of how we designed it, we basically shipped the simplest, smallest version of it that we could, and then we did two different things after that.

[00:26:57] So the first thing is we added to it very, [00:27:00] very slowly, with a bunch of like user onboarding calls. we had it in private beta for a while, and then we would onboard people into it one by one. and then just simply just like classic iterative product development. 


## [00:27:10] Empowering Users Through Self-Education

[00:27:10] **Nad:** One thing that really surprised us actually with, with all of this was that, people are really willing to go on a, like, quite a long self-education journey, um, with these tools.

[00:27:18] And so I think like classical thinking has been, this whole sort of, don't make me think and sort of like reduce friction, reduce friction. but what we're seeing is that, people are very stimulated people can do things that they never could do before. They're doing things that they could never even imagine before.

[00:27:32] And actually what's happening is that as soon as people get a taste of like, wow, I can actually do this for myself. They're willing to go on this entire, self-education journey of let me learn. What about databases? Even like, I don't know what one is. Like I'm gonna Google what is a database and then I'm gonna sit on YouTube for like two hours learning about what like a managed backend is or whatever it might be.

[00:27:53] in terms of where we landed, we had these early indicators that, people felt very empowered by being able to create full stack. and we also had this early [00:28:00] indication that people were willing to educate. 


## [00:28:01] Balancing Technicality and Accessibility

[00:28:01] **Nad:** And so in the end we actually cared less about like, what is the technical abstraction and like, what is jargon?

[00:28:09] Because jargon is quite individually dependent, depending on your domain knowledge. And so I think we've struck, struck an okay balance so far of kind of just explaining what it is and the value of it and then trying to hold your hand at sort of key moments. but I think we can do a lot more. we're kind of right riding the middle at the moment of just like try to be a little bit technical but not too technical.


## [00:28:27] The Joy of Creating and Learning

[00:28:27] **Ridd:** It makes sense what you're saying about like the getting a little taste because that's was my experience. Even reflecting back on the journey. It's like you get. So much value and you're, you're so interested in that first like 10 seconds, like the first time you generate anything, you're like, holy smokes, that was crazy.

[00:28:43] Let's do it again. And right away you're very motivated to keep going, I guess. And, and I don't know, like I blinked and the next thing I'm like reading Twilio docs 'cause I want to hook up the API, you know, like I had no intention of doing this, but it's addicting, you know, it's, it's just fun to try to solve the next problem.

[00:28:59] And then the next problem, the [00:29:00] next problem.

[00:29:00] **Nad:** I think fun is the word. Like we, we think a lot about flow. as designers we know this, right? Like, you know, when you're in flow and you know, when like, um, you almost lose all, you know, concept of time. 


## [00:29:10] Promoting Flow and Clock Speed

[00:29:10] **Nad:** our, one of our kind of driving philosophies is just trying to figure out what promotes and what detracts flow.

[00:29:15] when we think about things that way, it's actually quite surprising. how many technical concepts or how many technical abstractions, you know, might initially seem like they're, they're quite domain specific, but if they're promoting flow and if they're empowering you as you build, um, it's still super fun.

[00:29:29] and so that feels like a good outcome for us.

[00:29:31] **Ridd:** You've talked about promoting flow speed to feedback. It's clear that you do have these philosophies as this team that are guiding you, and so are there any other that we have not talked about that are kinda serving as like a North Star for you as a designer?

[00:29:45] **Nad:** one thing we talk about a lot is clock speed or this idea of clock speed. we think that we build the best product by learning as much as possible always. And we think we learn as much as possible by kind of having an uncomfortably high clock speed, like [00:30:00] individually and as a team.

[00:30:01] And so we try to challenge ourselves on, how long do we take to make a specific decision or does communication need to take as long? Like, rather than, you know, arriving at a conclusion and being like, let me sense, check that with someone else and put in a meeting for next week. Like, what stops you from making a, like a ten second version of that decision on the spot, instead.

[00:30:20] And so we challenge ourselves on clock speed a lot, I think that's paid dividends when it comes to our, like, overall learning on our like capabilities and like what we can build. It comes with the, the kind of trade off that, you know, sometimes that can come in the face, that scrappiness can come in the face of quality.

[00:30:35] but, uh, so far, I mean that's basically given us, a super powerful product that people love, with really, really great fit. Where I'd rather have the sort of quality challenge of like, quality can always be better than and, with some fit rather than the other way around.

[00:30:48] **Ridd:** Is there an example where you've prioritized clock speed and just pulled the trigger on a decision versus turning it into this debate internally?

[00:30:55] **Nad:** Honestly, probably every major feature that we shipped. [00:31:00] So like the, um, like the visual edits for example. I mean, for sure we had this philosophical, , debate on like layers panels and like, let, let's see if we have a shot at making these legacy. But it was also like, okay, there's, there's one path where we simmer on this for, you know, days to weeks more.

[00:31:16] There's another path where we just remove it from the conversation and we can get new feedback uncomfortably fast. And so I, I guess we're trying to embrace that uncomfortable part of uncomfortably fast.

[00:31:28] **Ridd:** I feel some conviction because I've been using the word simmer a lot lately as I work on a new product. let's talk about your personal process a little bit more. When are you reaching for lovable in your own design journey?

[00:31:41] **Nad:** So in general with, with design, like I, I always start kind of big to small, and so I'm very much like, okay, like hierarchy first information within that, and then content design. And then once I'm happy with content, then lay it out. And so in terms of my design process, I, I try to ask the big questions first.

[00:31:59] I try to figure out what I [00:32:00] want from a content perspective. and then depending on what the feature is, I'll either reach for Figma to figure out the best way to lay out the information, or if it's interactive. Like these days I just, go straight for lovable. I think where I was getting frustrated by design tools was just the whole pool noodling of like needing 500 artboards with like the most perfect sort of orchestration in order to, you know, build what I wanted.

[00:32:23] Whereas now I just generally will design maybe the first state in Figma, and then punch out to lovable, uh, and then just make an interactive from there. And so I'll kind of jam with, the AI to, work through like live prototypes.


## [00:32:36] Designing with AI: A Creative Partnership

[00:32:36] **Ridd:** Can you talk a little bit about what jamming with the AI looks like for you, and any lessons or tips that you've picked up along the way to help designers become better at prompting?

[00:32:44] **Nad:** I would say treat, uh, AI as a creative partner. It's surprisingly good. in any of the creative discipline, like experimentation is always good. Like actually a lack of structure is where you find, um, you know, where you find novel solutions. And so [00:33:00] rather than thinking, okay, I need to have the perfect.

[00:33:03] Structure and the perfect idea, and I need to sort of translate that for this AI to then execute on what I think is in my head. Just be like, super open and like just jam with it the same way. I dunno if you're like a musician and you're just jamming with someone, like just, just go for it. And like things, things will just happen.

[00:33:17] like a photographer doesn't try to manipulate light perfectly. They set up a shot and the the shot is in the right direction, but you know, nature provides some light and you know, the photons bounce around in an unexpected way. And then, you know, at some point something beautiful happens and like that's when you're like, okay, I've got it.

[00:33:32] And just treat, designing with AI the exact same way. I'd say like, obviously you need to exercise your own taste and you need to apply your own filter on everything that happens. But I'd say don't expect it to be perfect and don't try to be perfect. Just, uh, just go with it.

[00:33:45] **Ridd:** Do you have an example of when collaborating with AI took you to a place that was a little bit unexpected, but it turned out pretty awesome.

[00:33:51] **Nad:** Happens all the time with, um, content design, I'd say. And like sometimes the hallucinations are actually really, really great for this as well, especially with [00:34:00] like naming features. So, definitely more on the content design front. I'm trying to think if there's anything interesting on the visual or interaction side. Yeah, actually one, one thing that I'd really recommend like anyone to do is pick up a, uh, pick up like an AI powered, uh, design tool, like, or a tool like lovable and actually just feed it different art styles. build a UI that you like. It's gonna look probably a little bit vanilla to begin with, but as soon as you start to think about adding personality, like actually just ask it to style things for you and almost act like an artistic creative director and go crazy because these models are trained on the entirety of human knowledge.

[00:34:36] And so if you say something like, make it more art deco, or make it more Bauhaus or whatever, like, don't stick to the UI styles that you see on like Twitter of like, I don't know, glass morphic or like whatever, like think of anything visual. And they do a surprisingly good job. just treating it as a creative collaborator, not just on the functional pots, but everything else, it can be super rewarding.

[00:34:58] **Ridd:** I love that. [00:35:00] You're totally right. There's a lexicon of adjectives that relate to ui, and I almost exclusively use those when I'm interfacing with AI about like a set of visuals. I. That's such a great piece of advice just breaking out. Like I can say anything. I can say anything and it's gonna generate something, so I might as well use that as a way to break out of the box of what I'm capable of Imagining.

[00:35:21] **Nad:** when we were working on, we didn't ship any of this, but when we were working on like auto generating color scales, like I was feeding in a lot of, I'm a big like, cinematography nerd, so I was feeding in like a lot of stills from some of my favorite films and some of my favorite cinematographers.

[00:35:35] And so you could even be like, I don't know, like build a UI and then be like, Hey, like here's a shot from like, like my favorite, like Wes Anderson flick and like, let's make this feel more Anderson. And like it does a surprisingly good job. 

[00:35:47] **Ridd:** How much of a role as a designer at Lovable are you playing in shaping the interactions that users are having with the ai? The specific words that are coming out? Any like system prompt stuff versus the interface itself? Is that part of the role for [00:36:00] you?

[00:36:00] **Nad:** I started out on the interface side, so of course like the first problem to solve was like, let, let's put together like our UI that people are gonna interact with. but you've kind of quickly realized that I don't know, setting the line height of the AI response isn't really designing ai, like what people do with it.

[00:36:16] Um, kind of is. So, yeah, for sure. Like we have, um, we have a, it's pretty, I'd say it's pretty meritocratic internally in terms of the way that we build our ai. Everybody in the company can edit like how it thinks and how it works. actually most people in the company contribute to it and even non-engineers.

[00:36:34] And so one of the people who works on our support, like they're contributing to the core AI like all of the time and they're sort of closing the loop from, what would typically be a customer service problem to just, you know, feeding back to the AI to just improve things like on the spot.

[00:36:49] And we have that feedback loop there as well.

[00:36:50] **Ridd:** It's not the first time I've heard it where people on like support or growth teams are contributing back to like the core system prompts. And I think it's a really interesting [00:37:00] trend where, I was kind of mentioning this earlier, companies fall into two buckets right now. You have companies that are adapting to AI and you have companies that have been birthed from ai and AI and its capabilities are at the center of how they work and how they operate, how they think.


## [00:37:15] The Future of Design and AI Integration

[00:37:15] **Ridd:** I'm wondering how much that resonates and if there are other examples where you can kind of point to the way that the org operates at Lovable that is distinct and and unique from what you've experienced in the past. 

[00:37:27] **Nad:** Every bit of kind of people infrastructure that we've got used to creating, like I think it's up for challenging, like in general. And like, I don't, I don't mean to be like too alarmist with that. It's just the, like, the reality of kind of what, what I'm seeing and not, not just across lovable as well, by the way.

[00:37:40] Like there's other companies also much larger that are kind of doing, this sort of AI first pivot, um, and kind of seeing this as well. So like in Europe, like Klarna quite famously is doing this. and also Intercom as well have been pretty public about, about doing this kind of pivot. I think entire functions can collapse and merge, uh, which is [00:38:00] really interesting.

[00:38:00] at my last company we had, so many people that sat between product and customers where they were almost just different flavors of the same problem. So we would have product managers and researchers and solutions architects and pre-sales engineers and account managers, and this kind of laundry list of people where the job was like, know the product and know the customer, but solve a different part of, different parts of this flow.

[00:38:24] And so like, that's like a really good example of like, okay, you could collapse almost all of that down to, either one function or like very few people. And I'm seeing that across the board, like entirely. And so we have the benefit as a new company of like, rather than having to pivot, to the new world, we can just start.

[00:38:41] but I for sure think it's the, the future and kind of where things are going.

[00:38:44] **Ridd:** How does the value proposition of design shift in that new world?

[00:38:48] **Nad:** I mean the, the obvious thing that everyone says is, is that, you know, like taste is gonna be paramount. I think that's a hundred percent true. The other thing that I, I find really interesting, and I've, I've thought about this for years and I'd love to get your perspective as [00:39:00] well, is I find it interesting when different industries use the term design in different ways.

[00:39:05] for example, I'm a huge Formula one nut, and I love like motorsports. I also love like aerospace the chief most engineer, in those industries is the chief designer. And so like why is it that all of these other industries, like being a designer is just so fundamentally different to being, you know, what we call a designer in tech.

[00:39:23] And so I think we'll see more of those, more of that merger. And so I think design and engineering is quite an obvious one that actually I. in a lot of ways I think they are two sides of the same coin. And so now with the ADV event of ai, um, I think, that can merge in sort of very, very new and exciting ways.

[00:39:41] as well as, you know, cross-functionally in other ways like say design and product management. Uh, for sure.

[00:39:45] **Ridd:** That was the piece that I was gonna add on where even going back to what you were talking about in the very beginning, where you're sitting in between the founder and the market that's designed at a very high level, it's positioning as design. You know, how do I want to design the shape of the [00:40:00] entire product offering and how does that fit into the different opportunities that I'm seeing?

[00:40:05] And I'm excited in a world where, yeah, we can even further increase the speed of iteration and more people are capable of, of shipping and getting something out the door. That part of design is exciting to me too, where it's like the very strategic product level design, market level design. It's exciting to think about.

[00:40:23] **Nad:** Yeah, a hundred percent. And I, I think it's all to play for as well at the moment. it's maybe like easy to forget that tech is quite young. Like we've literally gone from like, static websites in the nineties to like Web 2.0 to like, here we are. there's a lot of like management practices or a lot of like company structure things that we just sort of made organically.

[00:40:43] the way we've arrived at organically isn't because it's the most optimal design. It's just because it's kind of just what happened incidentally. And I think the other thing that's really easy to forget is that, one of the reasons why I love tech is that there's almost no barriers to what you can do.

[00:40:56] The other side of that is that we also end up with bad [00:41:00] managers. Like, frankly, like we end up with people who are like, not trained or they maybe like shouldn't be in that position. And this also extends to founders in a lot of ways as well. And so it means that we build functions and entire companies, around quite imperfect or suboptimal structures as well.

[00:41:16] I think all of it's up for play at the moment. whatever we've considered like traditionally of like product design and engineering and these, formal lines between them, like I think we can, blur if not eradicate as much as possible.

[00:41:27] **Ridd:** Can we speak to someone who's listening, who is excited? By everything you're saying Conceptually it makes sense, and yet there's still this chasm that they're having to cross to. Figure out like how does a tool like lovable fit into my everyday workflow at working at a company that you know isn't pushing the boundaries of ai?

[00:41:45] They're probably still working on that SaaS, and it's like, okay, like, but, but where does a tool like lovable sit into my process and how can I even think about using it to push my craft forward?

[00:41:56] **Nad:** there's also the reality that it, it might not, might just not be the fit as well. [00:42:00] So, there are other tools. So for example, we don't support, uh, importing. If you have an existing application, you can't bring that in and then edit it. But what I would say is coming back to this idea of like constant learning.


## [00:42:10] Encouraging Experimentation and Learning

[00:42:10] **Nad:** you learn so much by shipping, end to end. And so if you are non-technical, as in you're not an engineer who can, develop, build, deploy, maintain full stack applications, you can do that now for anything you want. and so just even the sheer act of, you know, solving something that feels like a small problem to you, you can build it, you can ship it, you can give it to people, and you can learn from it.

[00:42:36] And like that in itself, I think is incredibly rewarding you're gonna learn things and you're gonna reveal more about yourself even. I would encourage people to play with it from that perspective. It's just, and don't I, even if you're not, I don't know, commercially minded, even if you're not thinking like, oh, I want to.

[00:42:50] start my own startup, or I wanna do X, Y, and Z. just do it for fun, like the same way that you would, I don't know, make a loved one, like a home cooked meal. just make, make a loved one, an app and [00:43:00] just to see what happens.

[00:43:00] **Ridd:** I started making birthday cards in lovable. I like made one for my dad, where it's like I, I can deliver it. I print, I make a QR code, and like, that's the card. And then you scan the card, and then it's a custom website with like little fun little animations and, uh, it's like, why not? It's fun.

[00:43:16] **Nad:** do they like them as well?

[00:43:17] **Ridd:** Oh yeah, it's great. It's totally unique. Totally unique. It doesn't even take that much time, you know, but it's just a fun way to be creative. I, I've started lowering the bar basically for what I can make, and I, I, I made like a, my first foray into super base was a Super Bowl. game where I asked like 20 questions for the most popular Super Bowl prop bets.

[00:43:39] And then everyone filled it out and then it would generate like an A dynamic leaderboard and you could see who got the most questions right. And we could all watch together and refresh on the page. And it's like, it was amazing. Like I would've never been able to do that before. It took me probably two and a half hours, and it was some of the most fun I've had in months.

[00:43:55] **Nad:** And I love, I love those two examples as well because, um, I'd actually blocked this [00:44:00] outta my memory, but, going back almost like 10, 15 years, I used to send greeting cards online to people because that was a dumb thing. But they were always riddled with ads. They were horrible.

[00:44:09] And so, like, it's so good that now you can just build something completely bespoke. It's yours, and we just don't have to think about that.

[00:44:17] **Ridd:** All right. So we were touching on some of the like AI native org. Everything's up for grabs. How are you then reacting to that as someone who's, you know, you kind of have this blank slate of a design org to assemble. How does that impact the types of designers you're looking for? The traits that you wanna prioritize, and even the way that you dream about how you all might work in the future?


## [00:44:41] Building a High-Agency Team

[00:44:41] **Nad:** So I think one of the things that's unique at Lovable is that we hire, probably more generalists than companies do generally. we actually, most of the team, well, maybe not most of the team, a good portion of the team is ex founders. I'd say one thing that the entire team has in common is that everyone's really high agency.

[00:44:56] And so generally people have had like, I don't know, [00:45:00] slightly unusual backgrounds in, in some way, shape or form. And so for example, Henrik, who runs our social media accounts. He kind of got into social media because he used to run a, uh, an Instagram account for the office, like the US office that went completely viral, hundreds of thousands of followers.

[00:45:17] He started like monetizing it as like a teenager with like merchandise and stuff like that. And so he just like really deeply understand, social media and has this kind of maverick streak about him. on the design side, like we're, we're basically thinking about things the same way of like hiring people who are like generalists.

[00:45:36] very high agency. don't necessarily think too much about here's the constraint of the box that I fit into. and also in some way have this kind of maverick streak of, just figuring things out for themselves.

[00:45:47] **Ridd:** I love the culture of former founders. Like that's about as fun as it gets in terms of just like generalists. Everybody's wearing all the hats. We're all just figuring this out together. I gotta imagine this probably makes for a fun place to work.

[00:45:58] **Nad:** the nice thing is, is that especially as a [00:46:00] designer, design is not waterfall here, so it's not like, here's the perfect designs. I've thought through every single edge case, like, here you go. it means that we can collaborate and, and calibrate on kind of the most important parts, which is, you know, what problems are we solving and why, and like, what's the overall philosophy and really like, sort of nail out more of the happy paths together.

[00:46:18] So that's, that's super rewarding in itself. but also just working with, a lot of high agency individuals. Like, everyone's just super smart and like super driven. And so, the opportunity again for learning is just huge. Um, which is great.


## [00:46:31] Challenges and Considerations in AI Product Design

[00:46:31] **Ridd:** Any other challenges or considerations that you are experiencing when designing for AI products specifically that maybe someone who's not in this type of field would be unaware of.

[00:46:42] **Nad:** Yeah. So I think one of the things that really, really surprised me is that there's a completely kind of symbiotic relationship between, the end user. The models, the context that the models have, and also how you build around the models, like with the actual architecture of your own application as well.

[00:46:58] And this needs to work really, [00:47:00] really well across the whole stack. And so for like lovable users if you're trying to add a new feature to your app. the way that we handle that is through like one entire code path and one entire model path, which is really different to if you're trying to fix a bug.

[00:47:12] one failure would be if we treated these things as like technical problems where it's more like, oh, the AI engineers are gonna figure out what what context the AI models will have in these specific instances. And wherever we've succeeded, it's actually been a user experience problem.

[00:47:26] It's been okay, like what is the user trying to do in that exact moment? What is their goal even before they launch the app? Like, how, how are they breaking down, tasks in terms of how big they are or how small they are and like, how are they navigating through that? And I think the best AI products that I've, that I've used or the best solutions, really, really nail this sort of marriage of, uh, user goals, to the individual implementations.

[00:47:51] And so I was really surprised at how symbiotic all of that is. And so actually whilst we had a wait list, so we had a wait list for around. [00:48:00] Six to nine months before we did our kind of big public launch, we did like three major re-architectures where we almost deleted the entire app and started out again.

[00:48:10] And it's because we weren't kind of happy with, the core user flow this sort of core flow that users were going through as they were iterating on their apps. and we couldn't just edit the UX on one hand and think about AI on the other. We had to think about these things, um, completely together.


## [00:48:23] Final Thoughts and Inspirations

[00:48:23] **Ridd:** we've covered a lot of ground. Any parting, uh, ideas or advice or learnings that you wanna leave people with who are interested in, how you all are working as a team, or even just what it's like to start to tinker and explore with ai?

[00:48:39] **Nad:** I'd actually love to learn from others as well. And so I think there's so much up for grabs right now that there's, few key products out there that are doing like, really amazing work. And I'd love to sort of figure out which are the best AI products out there right now?

[00:48:52] And like what is getting everyone else excited? Anything where there's like an interesting intersection of like, users can actually behave in a different way now, thanks [00:49:00] to, products existing, would love to hear about 

[00:49:01] **Ridd:** Anything that's already on your list that you're taking inspiration from?

[00:49:04] **Nad:** I think granola is, um, a really, like a really, really interesting one. 'cause the, the thing I love about granola as well is that the UX is so minimal, it's, it's like four or five small, small decisions made really, really well. and then that just empowers like a bunch of different use cases and it also forces you to change in a lot of ways. Like granola's turned how I think about note taking, like upside down.

[00:49:26] And I think actually historically, like we've always said, like reduce friction and sort of meet users where they are. Whereas with AI, we kind of need to invert that. And it's not about meeting people where they are, it's about giving them superpowers. And so, granola is one of those tools where, um, you know, I feel in a lot of ways, like I have superpowers.

[00:49:42] **Ridd:** Well, I've definitely felt that about lovable too. I mean, even just like using the mobile site in a cafe, like it just, it's become the new game that I play on my phone. So I appreciate all of the work that's went into it. And for you taking the time to share a little behind the scenes with us today.

[00:49:57] **Nad:** [00:50:00] Great.

