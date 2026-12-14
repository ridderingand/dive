---
schema: 1
ip: dive-club
show: club
type: transcript
youtube_id: Y0n6F9VlLVc
slug: 2026-01-19-stephen-haney
source_type: descript
source: https://web.descript.com/e3b2febe-29d6-41ad-ba91-8ecdcebf2bac/d8ab6 (project "Stephen Haney" in Deep Dives/Winter 2025, created 2026-01-12, composition "Stephen Haney" d8ab67c4-369b-4aaf-819a-21fa803a7c7d)
guest: Stephen Haney
host: Ridd
title: "The 2026 AI Design Field Report (tools, process, and what's working)"
published: 2026-01-19
duration_min: 45
generated: 2026-12-14
generator: dive-club-ideas
---

Speaker labels in Descript are diarization labels, not names, and are kept verbatim here. **Speaker 5 = Stephen Haney (guest, founder of Paper)**: he is the one who has "been talking to designers at Atlassian, at Shopify…" and built the continuum chart "in paper". **Speaker** and **Speaker 3 = Ridd (host)** ("love it." at 00:02:33, "Very cool." at 00:08:31, "Probably better." at 00:38:39 are Ridd backchannels under Speaker 3). **Speaker 6** is a single "Yeah," at 00:16:41, right after Ridd's "Yeah. Shopify, Atlassian are, are working differently."; the speaker is unclear. ASR spellings are NOT corrected here (see the digest for name-slip flags; e.g. "Kari"/"Cari" for Karri, "or Cell"/"VL" for Vercel, "Rept" for Replit). Markdown export 2026-12-14 via the Descript connector (export_transcript: format markdown, speaker labels on speaker change, markers on, timecodes on paragraphs / speakers / markers + every 60 s).

Composition choice: the project "Stephen Haney" (`e3b2febe-29d6-41ad-ba91-8ecdcebf2bac`, Deep Dives/Winter 2025, created 2026-01-12) is the January 2026 field-report episode. The Spring 2025 Stephen Haney project belongs to the cataloged 2025-05-16 episode and was not used. This export is the main composition **"Stephen Haney"** (d8ab67c4-369b-4aaf-819a-21fa803a7c7d, 44:56 = 2,696.4 s; the export runs 00:00:00-00:44:52). It opens on "it's pretty fun to have like a new version of Should designers code", which is where the YouTube interview starts (YT 01:02.8, YouTube chapter "The new version of 'should designers code?'"), and its Descript markers match the post-Intro YouTube chapter titles in order (field report, Localhost, Tailwind partnership).

Timecodes are Descript edit-time; **YouTube = Descript + offset**, measured by matching unique 6-word windows starting at Descript paragraph timestamps against yt-dlp auto-captions (en-orig), then confirmed with spot checks. All three offsets are **confirmed** against captions. Offsets: **+1:03** (00:00:00 through 00:03:59; spot check: "it's pretty fun to have like a new version" at D 00:00:00 = YT 01:02.8; 15 paragraph matches have median +1:03.3, range +62.7 to +64.7 s; the YouTube chapter at 1:02) / **+2:19** (00:04:01 through 00:19:41, after the Framer and Mobbin ads; spot checks: "you better believe I'm not jumping" at D 00:04:25 = YT 06:44, +138.6 s; D 00:19:41 +140.3 s; 63 paragraph matches have median +2:18.9) / **+2:49** (from 00:19:48 to the end, after the Dive Talent Network read; spot checks: "the last few design deliverables that" at D 00:19:48 = YT 22:37.3; D 00:44:52 = YT 47:42.9; 100 paragraph matches have median +2:49.2).

YouTube-only inserts (not in this transcript): (1) Ridd's cold open ("There's been a heck of a debate around the future of coding and design tools lately…") with Stephen clips ("I've been talking to designers at Atlassian, at Shopify, or Notion…"), plus Ridd's welcome introducing "Stephen Haney, who's the founder of a new design tool called Paper", YT 00:00-01:02; (2) Ridd's Framer custom-domain read and Mobbin read, YT 05:03-06:13, spliced between D 00:03:59 and D 00:04:01; (3) the Dive Talent Network read, YT 22:05-22:37, spliced between D 00:19:41 and D 00:19:48; (4) Ridd's "my stack" end card, YT 47:43 onward. The YouTube video is 48:30 (2,910 s). Remap individual quotes against the captions before any public clip list.

[00:00:00] 


## [00:00:00] The new version of "should designers code?"

[00:00:00] **Speaker 5:** it's pretty fun to have like a new version of Should designers code and it's like the AI era version of it. it's a little bit more like should designer ship or, or should designers like build and as always the answer is like, yes, if you want to.

[00:00:11] And, the more skills you have, you know, the more powerful you can be. Of course. I really enjoyed it. I thought, you know, a lot of great points on both sides. I think when we started paper, paper is a design tool. We love design. , We started paper because we love design and it's what we want to work on.

[00:00:24] so we're maybe a little bit biased towards the craft side of things, you know, and, and, uh, you know, a lot of things that Kari was saying are very. Much the same way that I think about how design works and, and how building things works. but I think that clearly AI is like an amazing tool, for, especially like stateful prototyping, interactive prototyping.

[00:00:42] I don't know if you've noticed this, but prototyping and Figma is not the best experience in the world. You know, like drawing noodles and you have, when you want multiple versions of things, , it takes a really long time. It's kinda limited in what you can do. And so I think very clearly to me, like prompting, the explosion of Claude Code over the holidays was really cool to see, like [00:01:00] everyone was trying it.

[00:01:00] so I think like lean into that stuff, especially if you need to make stateful things, you know, things that have state, like when you click something, something else happens and then you, you want to show where the focus goes or, or what pops up or how the data loading state should work.

[00:01:13] Uh, it's amazing, amazing for that stuff. I think very clearly to me also, design and engineering are not the same thing. That was like one of the claims I saw on Twitter. and I think I, you know, I posted, actually, I got. Let me pull up this tweet. this is actually the same thing. Uh, so Ryan at one point said, uh, it's the same thing.

[00:01:26] So we put them back together in cursor and I think like a core philosophy that we have is. sure we should, we should all be building, of course. And if you wanna do both design and engineering, great. You should. It's great to do both. And, uh, a lot of them highest performing people do both. but I think that fundamentally, the reason design exists as a, as a specialty, and the reason engineering exists as a specialty are different and spec, you know, specialization is good.

[00:01:48] I think design is very much an expansion of, of problem space. It's exploring the problem space. I think, uh, Kari posted design as a search. And, uh, I hadn't thought about it that way, but I think I agree. it's, what should we [00:02:00] do? you gotta study prior art. You need to experiment visually.

[00:02:02] You gotta try 10 versions right next to each other. You need to communicate. A big reason that Figma won was, how much they helped us show, you know, collaboration, being important and not sharing, you know, final, final at Square V two and Dropbox. an interesting thing is like, we've actually lost that when you go to local dev and you're using Cloud code or you're using Cursor, we are actually now back in local space, it's actually a little more friction to share things again, to talk a little bit more later.

[00:02:25] so I, I kind of always have this thought of. Building projects is kind of a continuum. And so I made this, uh, real quick little continuum chart in paper.

[00:02:33] **Speaker 3:** love it.


## [00:02:34] Stephen's continuum for building products

[00:02:34] **Speaker 5:** and, on one side of this is, is kind of like a very low fidelity.

[00:02:38] Like, we should do something. We, we have this idea how to make a better product, how to help people more. Here's an idea that we should do and it's gonna work. And that's oftentimes a visionary role, like a, a founder, CEO pm, And then as you proceed through the project, through time, you know, you have to answer all these questions of like, how are we gonna do this?

[00:02:54] Uh, why are we doing it? How should it work? you know, what's the flow? And that's traditionally been like more of a product design, uh, [00:03:00] role. as you define some of those things, then typically you do start getting into building and then you start thinking about, you know, like there's pixel precision and, and hover animations.

[00:03:08] And that's kinda like, you know, we've seen design engineering become more of a role, as you go through this, the project, you actually get like more information and more fidelity. So you might start with wire frames, and then you have, um, stateless design and figma, and, and then you start building it and, and, you know, you have an actual prototype you can play with and that has more information about how things click through and, and flows.

[00:03:29] and then you, you really start getting very specific. You're like, the backend is gonna use Redis instead of the database for these scalability reasons. And, In mobile safari at 368 pixels, it's gonna work this way. And so it's like really dialed in now. And then of course at the far end, you, you gotta keep it up and then you see have like, you start wearing pagers and stuff.

[00:03:46] this is a continuum. I think design and engineering are, obviously there's lots of mix in the middle and, and uh, you know, handoff is, is still a thing that we're dealing with. but when you start to see You know, what, what is AI helping designers with? Designers aren't gonna start wearing pagers, right.

[00:03:59] I don't think they should. [00:04:00] I think it's a different job.

[00:04:01] **Speaker:** I read the design search and Kari's articles and I guess I kind of agreed with both sides in different ways. And here's my lens and you can kind of tell me how you, you think about it because. I look at this full spectrum that you have up here going all the way from like the visionary to the reliability, and sometimes I am operating on that entire spectrum as a designer, and when I do.

[00:04:25] You better believe I'm not jumping into code. Sometimes I'm just sketching in my book, you know? Or a lot of times it's just me typing on a canvas. I really like words as a way to think. So most of my early stage exploration is words and then arrows to connect words. And I create these little like word maps, and that's my favorite way to work. But. A decent percentage. Dare I say, like at least half of the design work I do actually does have a pretty clearly defined problem because it's not greenfield. In fact, it might just be me operating on top of something that is already shipped, and it's like, Hey, we shipped this thing and we learned this thing.

[00:04:58] Let's make it better. Or we need to add [00:05:00] this thing. I do find myself skipping some of the vector tools and and exploration processes because I'm already kind of narrowed in and I never talk about double diamond ever Kari did. So I feel permission to talk about the double diamond, but I kind of, in reflecting on it was like, you know, I think I actually do a decent amount of my work in the second diamond only.

[00:05:20] Like I, it's not uncommon for me to jump to the second diamond and when I do, I don't mind just opening up code code. If I am operating in that first diamond, there is no way that I'm going to start in clawed code. It doesn't make sense, at least for my practice. I'm kind of curious how that resonates and maybe how it meshes up with what you're seeing.

[00:05:37] **Speaker 5:** it was funny when, when Cari dropped the double diamond, uh, our, the paper slack actually lit up. People were like, he did the double diamond. Like we, it's, it's come out.

[00:05:46] **Speaker:** I did not think it was gonna show its face, but it made sense.

[00:05:48] **Speaker 5:** Uh, you know, and I think there's, you know, obviously there's problems with any visual depiction of how projects work. I'm kind of partial to Hill charts, so from, you know, the Basecamp group and I

[00:05:57] **Speaker:** camp. I love the base camp pill chart. Yeah.

[00:05:59] **Speaker 5:** we don't [00:06:00] actually use Basecamp, but I find Shape Up is like such a great project management tool.

[00:06:02] If you haven't checked it out, it's their, their book, I guess it's, it's online, you can check it out. Uh, how they do project management and it's terrific. I kind of agree and that was, that was almost part of my point in, in my, in my initial post was, AI and, and cursor and cloud code are giving these us these new tools for a specific part of design.

[00:06:18] Basically my take is any, any tool that like removes constraints, , that lets you be more free and explore more rapidly and explore the problem. Space is good for a design and I think AI is good. Uh, for interactive prototyping, it's easier to do interactive prototyping. Clearly it's easier to start from your production app where your production app is and just ask for a change.

[00:06:38] That's so much better than drawing pictures of it I see people taking screenshots of their production app all the time and pasting them in Figma and drawing on top. Clearly, , prompting is, is like nicer, , than that.

[00:06:48] I was talking to a designer at Shopify.

[00:06:51] Who's using, cursor quite a bit. And he was saying like, gosh, I didn't realize like when you open new mods, the focus is always going to the wrong place in our app. And now I can [00:07:00] show the engineers like where it should go, like very easily. I think stuff like that is, is great. Like that's really cool.

[00:07:04] 'cause the designers, the person who cares and can see it and can understand it 

[00:07:07] **Speaker:** what you're describing is ux. But historically, as a product of our tools and capabilities, we haven't included it in the set of deliverables, even though it's so clearly key to the user experience.

[00:07:18] **Speaker 5:** Oh, a hundred percent agree. A hundred percent agree. And that's been a tooling limitation, right? Like the designers always cared and has always probably seen it in prod and tried to like write a note or something. So, I'm really excited about that. Particular area of ai

[00:07:30] At the same time, the hype and the FOMO of the Twitter and the, you know, doing podcasts like we're doing here is, is to say things like, you know, uh, visual tools are dead. We don't need them anymore. Canvas tools are gone. Or the, you know, engineering designer did the same thing and so just use, use cursor.

[00:07:44] I don't think that's true at all. I think that's like. Excitement about the current moment and the new capabilities we have, which is, which is fair. we can get into this more later, but I, our vision for the future is basically, agents are going to be doing a lot of the work, especially on building.

[00:07:58] And you're gonna have different tools that are kind [00:08:00] of like different input methods , to the coding agents. So if you want to prompt the agent, use text, if you want to fine tune, edit the code, use an IDE if you wanna draw a picture for the agent to look at, use a Canvas tool. and so I think that you're going to have these different input tools.

[00:08:16] Two, it's kind of like a centralized agent probably, which is gonna look like cloud code, at least, you know, in the next few years. Who knows after that? and so that's kind of what we're, how we're gonna start moving paper is, , we're gonna build a desktop app, so that it has a local file system access and it'll still have realtime multiplayer all synced to the

[00:08:31] **Speaker 3:** Very cool.

[00:08:31] **Speaker 5:** you can do offline files if you want, but then that's a different thing. it'll have built in MCP. , And the reason for this is, imagine you have cursor open, you have paper open, you have terminal with cloud code, whatever you wanna do, and they can all talk to each other and they can all see what's in the other screen.

[00:08:44] And so you can, if you need to draw something, you can do it in paper and then just tell Claude, Hey, can you look at what I just did in paper? And, and do that. I think it's a really powerful workflow. And then if you need to edit the code, you can use your IDE to edit the code that it did, review the code.

[00:08:55] so I think increasingly ides, uh, development environments are going to become for code [00:09:00] review and, and in reviewing what the agent did. They're really good at that. but I think we need this tool, this freeform expressive drawing tool, that has just the right amount of structure. You know, like, like a Figma sketch amount of structure is really good for, for this type of stuff, um, that the agent can talk to and the agent can see.

[00:09:14] and then it still needs to be able to do multiplayer, real time collaboration, all these things that we learned from the Figma era that are really good. so I'm excited about this. This is like what we're building. I think it's become like very clear in the last few weeks even how. These workflows are gonna work in the future and kind of the battlegrounds between different tools and, you know, everyone's kind of posturing now because I think we can all start to see how it's gonna benefit, uh, people who are building software.

[00:09:35] one of the cool things about, you know, making a tool like paper.


## [00:09:38] What Stephen has learned researching today's top design teams

[00:09:38] **Speaker 5:** Is everyone will talk to me. Everyone wants to get on a call , and tell me about what they're doing or or to see if Paper can help them. And so I've been talking to designers at Atlassian, at Shopify or Cell Notion like all these companies, and I kind of like, I've come to you to share what I've learned. Uh, it's kinda like a field report because I think there's a ton of hype and fomo and people saying things on Twitter. And what I see these companies [00:10:00] actually doing, is not necessarily matching up to what you'll read on Twitter. Right? and I think as a designer, as you think about what should you skill up in, how should you invest your skill points and your time, you know, optimizing for the things that these companies are actually finding useful is probably a good idea.

[00:10:13] **Speaker:** Okay, so I want to dig into some of your research then. What are some of the main signals that you've noticed that you've latched onto that have kind of informed some of the strategy that you're talking about?

[00:10:23] **Speaker 5:** Again, there's so much stuff happening on Twitter and the hype and the fomo that I would just wanted to get ground truth.

[00:10:28] Um, as a product maker, I can't make decisions based off the, the hype on Twitter because I'll make the wrong thing. It's not real. It's not true. And so I just wanted to talk to like these executives at these companies, these designers, that these companies that are actually using AI and getting benefit from.

[00:10:41] and I, this is all anonymous, so I'm not gonna say any specific company is doing any specific thing. Of course, I don't wanna do that, but this is kind of my takeaway and what I saw was actually companies are all pretty much doing the same thing. so I think this is like, if you're looking to work at a top company, you should probably think start skilling up in, in a way that fits into this world.

[00:10:58] the first big takeaway is that AI usage [00:11:00] is being mandated in performance reviews for designers. full stop. A hundred percent of designers need to use a cloud code, a cursor in their work. And I think this is because companies wanna encourage exploration. You know, you're used to how you do things and how you've gotten things done in the past.

[00:11:14] And learning a new tool takes time. And maybe you have to ship something next week and you don't have time to like learn something new. Um, and so I think companies are mandating it because they, they wanna remove that friction. that's a very real thing that's like brand new that wasn't happening a year ago at all.

[00:11:26] Uh, and so, you know, that's, that's a, that's a world we're in. we talked about this a bit like stateful and interactive prototyping. That's the big unlock that companies are getting and it's because it hasn't been great in Figma in the past. Figma sketch are great at design that doesn't have any state.

[00:11:39] They're not so great for, for explaining state or focus, you know, or, or things like this. Hover states, you gotta draw three copies of something to explain and then you can't really show animation or transitions. Right. So prompting is great for this and it's how these companies are using it is they're taking their production app.

[00:11:53] They're actually forking it. Pretty universally what I'm seeing is nobody is pring to prod. Designers at these [00:12:00] kind of companies are not pring to prod. AI is not suddenly people are like coding and building and shipping. Uh, at these kind of companies, it's, no, it's, it's that they've actually created designer copies of their repos, for designers to, it is like a designer playground The reason for that is that there's a lot of problems if you're actually just like trying to design in a code base. There's like have this frame about new friction, like environment variables and local databases and linting and deploys, and they sometimes the build fails and like none of that is useful for design,

[00:12:28] So that's why they're creating these designer playgrounds and these, these forks of the code base. 

[00:12:31] **Speaker:** Can I ask a clarifying question here? Because you talked about the. AI mandate and you talked about tools like Cursor cloud code, the forks of the code base. When I read forks of the code base, I basically do just tie that to like Cursor cloud code. How much are you seeing more of these like isolated prototyping tools, like make lovable, that kind of a thing?


## [00:12:52] Claude Code/Cursor vs. AI prototyping tools

[00:12:52] **Speaker:** Like is there a trend that you're noticing between the types of AI exploration because Like it's very different which path you [00:13:00] take, but a lot of times they just kinda get looped together in the same conversation.

[00:13:03] **Speaker 5:** I'm seeing a lot more, uh, cloud code and cursor than lovable Rept V zero. I think that the one company I talked to is using Rept. and it was the, when I heard it, I was like, oh, wow. Like that's the first time I've heard that actually. rep I think is maybe trying a little bit harder than some of the others to court enterprise and to court bringing your existing design system in.

[00:13:22] the big difference though, really the big difference between closer cloud code, local development, local prompting versus these cloud hosted with the solutions. Is when you're local, you're using your actual code base or you're using a fork of your code base. And so that, that starting place that you get, and I keep hearing everyone's using the word starting place when I talk to them.

[00:13:39] That starting place that you get is your real app. It's your real app. It's like you don't have to recreate the screen that you had before 'cause it's already there in your app and you can just ask to change it. Whereas if you use a lovable V zero replicate whatever, repli is doing a nice job of like cloning your design into replicate components.

[00:13:55] But you still need to, like, it doesn't have your real app in there, so you still need to rebuild screens from scratch. You're kind [00:14:00] of, you're starting more from scratch on on those flows. And that's not a knock it replicate. That's just kind of like what I, how I see it working. people are working on things with like GitHub integrations.

[00:14:07] We're working on something like this to kind of like pull your design into the tool, which is great too. but that's the big difference of local dev. It's one of the reasons we're making a desktop app is to have, just have access to your repo 'cause I think it just empowers like all new types of flows.

[00:14:20] So at these kind of style companies, so here, here's the big disclaimer, right? At startups, designers probably are already coding, like already shipping startups or like, you know, seed stage startups are a whole different ballgame. At these kind of companies where you get this kind of specialization because the jobs are so big that you need to have, you know, multiple people working on it.

[00:14:37] they are using local cloud code cursor much more than the cloud hosted stuff.

[00:14:42] Another big thing is like, it's still handoff. I've seen some claims, like handoff is dead. you know, designers can code now. I'm not seeing that at all. Um, these are still specs. They are specs with a lot more information inside of them, and that's a good thing, you know? Um, but, but designers are still sitting down with developers and they're still, here's, here's how it should work.

[00:14:59] And I, I drew [00:15:00] this prototype for you. there's some exceptions to this of course, but I'm really not seeing much PR into production, and I'm not even seeing designers wanting to pr to production. Like when I ask like, do you, do you want it? And they're like, yeah. Like, maybe it'd be nice to like change a color or.

[00:15:12] Change some copy, you know, like minor tweaks. But, but again, as a designer, do you wanna start wearing a pager? You're like, of course not. Like, that's not your job. And you need to be thinking about all the things that are your job. Uh, and so pr into production comes with maintenance burdens. It comes with a different type of accountability for making sure that you didn't break something else.

[00:15:28] You know? And, and I think maybe over time we'll see that breakdown, you know, as AI empowers people to do more and more. But this isn't a tooling problem once you're deploying something live and you're wearing the pager and you're making sure it stays up, it's just a different job.

[00:15:40] There's a job friction or specialization there that had nothing to do with tooling. And so I don't think tooling's gonna change it. Does that, what, what do you think about that? Does that make sense to you? Uh,


## [00:15:47] An example of designers shipping at startups

[00:15:47] **Speaker:** I mean, I'm biased. I'm biased. I'm literally like the seed stage startup, and I'm my own boss, so I can do whatever the hell I want and I want to build and own a lot of the things. And so like a a, a flow that is typical for me [00:16:00] is I will do more of the greenfield exploration on a canvas. It's very traditional handoff with annotations and like engineer will wire something up and it'll look pretty good.

[00:16:13] But in the past where I would then have, you know, maybe a bunch of GitHub comments or linear tickets of all the little things that like are not quite right, I don't make any of those anymore. I just make a PR and I fix all of them and then like tighten up whatever we just shipped. And then what it ends up in, like the final state is what I made in code.

[00:16:32] With the disclaimer being like small team.

[00:16:34] **Speaker 5:** Yeah, a hundred percent. I mean, and again, this is like big companies with teams that are specialized. I

[00:16:38] **Speaker:** Yeah. Shopify, Atlassian are, are working differently.

[00:16:41] **Speaker 6:** Yeah, 

[00:16:43] **Speaker 5:** I mean, and, and a paper like everyone Codes, everyone ships, uh, people whose title is designer, they, they're opening prs, but they would've done that before AI too, right?

[00:16:50] So like there's, I think, and probably same for you, right? Like you were probably already wanting to own that stuff, pre ai, right? I might make some people, uh, mad. I, I think working at a startup is harder than working at a big [00:17:00] company. they're harder in different ways. Of course. Uh, yeah, yeah, yeah. But

[00:17:02] **Speaker:** hot take deed.

[00:17:03] **Speaker 5:** you have to do a lot more, you have to do it a lot more quickly, and you, you have to wear more hats and, and you have to be like more horizontal and, that's a good thing.

[00:17:10] I think I, well, if you like it, I like the challenge of it. and so I encourage people to like lean in and do multiple things. Like Yeah, do the engineering. Yeah, do the design. You know, like, go ahead, do the reliability if you, if you want to, uh, get into databases. you know, I think the most fun people to follow on Twitter are they blog about stuff.

[00:17:25] They'll blog about a shader and then they'll blog about like how databases work the next day. You know? Don't, don't get locked into. Thinking you can only do one part of this, this, uh, this piece.


## [00:17:33] The new Localhost problem

[00:17:33] **Speaker:** Really granular question is, I'm interested in this trend that you're seeing where designers have their own forks of the code base to play around with and make a mess with, because there's, I, I find so much value in being able to just start on top of whatever's in production, because I have been that person that's been taking screenshots and then whining things out and making, it's just horrible.

[00:17:53] Right? As code has kind of run away with ai. The amount of time that I've spent trying to just like [00:18:00] catch up and work with something that feels at least close enough to a source of truth is incredibly annoying. That being said, I'm somewhat technical and the idea of figuring out how to like fork a co base and make my own sandbox, like that kind of goes beyond me. So is it, are you seeing Teams that are empowering designers and setting this up for them, like is this an intentional top down investment that companies have to make?

[00:18:24] **Speaker 5:** yes, a hundred percent. And it, it reminds me of how we've all been maintaining two copies of our design system, like one in Figma and one Code for, for many years. And now it's like, well now we're gonna maintain two copies of our app, like the real copy and then the designer copy.

[00:18:35] And that one might fall outta date. Or like, we gotta, somebody's gotta maintain it. Um, so a hundred percent. So one of the things I was looking at is like, what are the new problems? 'cause we've solved some stuff, for prototyping, but We've also given up some things from the, from the previous era.

[00:18:48] we moved away from local design for a reason, right? Like the, the benefits of sharing or for design are so huge. Collaboration. Part of your job is making sure stakeholders are signed off or, you know, engineers know what to do. And so, having [00:19:00] your file in the cloud is really helpful for that.

[00:19:01] And having real time cursors is really helpful for that. when you're prototyping with like a cloud code. , If you're forking your, your repo, like you have to set up your local environment, right? And like, that's not helpful. We talked about this. Linting is something I keep hearing about. Like, people are like, oh, I just don't care.

[00:19:14] It's got a squiggly, but like, it works. Like why do I have to fix this thing? And that's like an engineering problem, right? It's for long-term maintainability of the code base. It's not useful for prototyping. sharing is really painful. There's no real time collaboration and, and companies are building I don't know if they're, they've talked about this publicly, so I won't say who, but like, one of the companies is, has built this entire like, vibe code sharing platform where designers can literally, it's like an FTP server. Like they drag and drop their files from the GitHub repo into this FTP server, and then like it deploys a preview for them.

[00:19:41] So a hundred percent companies are building, tooling around these flows but somebody has to build that, right? Like that's a cost that they're, they're investing in and maintaining. 

[00:19:48] **Speaker:** the last few design deliverables that I've had, have been more in this iteration second diamond and. I don't actually really know how to share them. Like it seems so silly, but it's like, do I really gotta sit here and wait [00:20:00] for this like VL deployment link?

[00:20:01] And then which of the three links in that modal do I actually share? You know, it's like, it's just, it's not built for me. You know? It's like not a flow that is built for me, and I've definitely been feeling that frustration lately.

[00:20:10] **Speaker 5:** Exactly like that flow is built for like engineering, right? And so there's just parts of it that are not helpful for design that I think will shave off over time. versel preview links, by the way, are like the class of engineering preview sharing. Like that's the best it gets, for sharing repo previews.

[00:20:26] but it just doesn't compare to being in a canvas. Like, I can send you this URL right now, you can hop in here and edit it. Right? Like, that's just a different modality of sharing. So we need to, we need to find a way to bring this back is kinda my takeaway to prototyping flows. one of the things we didn't talk about is people are prompting their own tools in real time, which is really cool. So like they will prompt, a version picker into the lower left hand corner, like, Claude, please make me a ver because I, I have two different versions I want my stakeholder to see and I can make a little control, like live.

[00:20:51] Uh, one person I talked to, they prompted, can you make a markdown file that just lists all the permutations of my state of this dialogue as, as a handoff? So they're like [00:21:00] prompting a handoff tool. Then, so smart. He was like, can, can you make this markdown file control the state of my app, of my prototype?

[00:21:06] And so that now he's like editing the markdown file to actually like change the, which is funny 'cause at some point you start like reinventing your own design tool in the prototype. But it's really cool. You can kind of like real time load these tools. Whatever you need. the flip side of that is everyone's like prompting the same tools over and over, and prompting takes time and money.

[00:21:23] and so people are spending a lot of time making these version pickers, making these, these ways to like, share that are more inherent to the way we've been doing design in the past. and then we talked about the, you know, maintaining a designer fork of the code bases. Somebody's gotta do it and it's again, take time away from somebody else.

[00:21:38] 


## [00:21:38] Is AI prototyping actually faster?

[00:21:38] **Speaker 5:** I think there's one more thing here too, which nobody's talking about this. This is kind of my. Takeaway, where a designer at one of these big companies might have just spent four weeks building a prototype that's like really dialed in and has a lot of information about it.

[00:21:49] was that actually faster than the old way? not sure. Not sure. And I think there's a lot of excitement and people are, you know, able to do these new capabilities and, and, executives are getting rewarded if they get their teams to use [00:22:00] ai. And so they're forcing their teams to use ai. And then, uh, everyone's really excited if it's kind of, if it looks like it's working, which is good.

[00:22:05] and I think because we have all this exploration, we will find new flows that work and are actually advantageous. something I've noticed and something people, a couple people have mentioned to me is like. is the software that's being produced actually better, like higher quality and is it actually being produced quicker?

[00:22:19] And I don't think that anyone is like sure about that yet. I haven't seen that. And I feel that myself too. Like I use. Opus. I use Claude all the time. I'm not sure that I'm actually faster. It's certainly easier. but you know, in an app like paper, there's so much complexity that, that you get into that you have to review all the code.

[00:22:35] You can't just trust it, right? You're not, we're not vibe coding paper. And so, is it actually faster? Like, eh, I don't know. We're not, we're not a hundred percent sure about that yet. So these are kind of like the new problems. I mean, what's your take on that, Have you sped up, uh, you know, doing these, the new ways that you're working?

[00:22:48] **Speaker:** I have so many takes. I'll give two of them that are parallel to each other. One is I have definitely fallen into the trap of [00:23:00] chasing the shiny thing for the sake of tinkering and exploration, which I do think is a good thing. In general. If you figure out the way that you shouldn't do it again, great.

[00:23:07] You learn something. But I have spent, two full days, like full working days on a fully interactive prototype, like in lovable. This was like before I was even using Claude code, for instance, and it was amazing. And it felt like I was shooting electricity out of my fingertips. And when I zoom out to like a two month time span, I wasn't even solving the right problem.

[00:23:33] So there's like, I feel a lot of, uh, Kari's pushback for instance was, you know, we're just compressing the process, but. We don't want to compress the thinking part just because we can jump right to execution. That type of logic makes a heck of a lot of sense to me, and I'm trying to be a little bit more sensitive to it. 

[00:23:52] **Speaker 5:** I think Tommy yesterday tweeted, uh, I forget, I'm gonna bot botch it a little bit, but

[00:23:58] **Speaker:** Hold on. Pause. I'm gonna get this [00:24:00] tweet 'cause I think it's so funny.

[00:24:01] **Speaker 5:** It's so good.

[00:24:02] **Speaker:** And we're gonna read it exactly. He says,

[00:24:05] working with designers is way more fun than working with AI to. But working with AI to code is way more fun than working with engineers.

[00:24:16] **Speaker 5:** I love it. I was just like, yeah. And I'm, you know, I'm an engineer, right? I, I, I do both, but like most of my background's in engineering, so as an engineer, I fully agree. That's probably not gonna change. Uh, we're working really hard to make it more fun to work with AI and design, you know, that's kind of what paper's working on, but, uh, there's something inherent there that's not about tooling, that's more about solving the right problems and how you solve the right problems.

[00:24:38] the philosophy of building things that I think's really interesting. Sorry, 0.2.


## [00:24:42] The network effects of AI

[00:24:42] **Speaker:** Okay. Yeah, this is my second take that is kind of a little bit separate, but it's something I'm thinking a lot about and you know, we have so many different tech stacks. Me working on a new B2B startup. My experience is so different than somebody working on like legacy banking [00:25:00] infrastructure. We're both writing a lot of code and solving interface level problems, but like it's pretty different, right?

[00:25:06] That gap is about to increase by an order of magnitude where it will almost feel like a different profession, and I think we're already seeing that just a little bit. my engineer said something to me last night that. kind of shook me a little bit. He's like, your last pr I just played with it.

[00:25:26] Like I knew there weren't gonna be any massive infrastructure level changes. All I did was play with it. It felt good, and then I approved it. That was it. And it's solely because he trusts Opus way more than the last models. Like that feels like a step change. And it really is only possible because we're doing the typical TypeScript tailwinds super base next, like that kind of thing.

[00:25:50] And there's such a network effect happening right now around that modern. Web stack because the models are so good at it, [00:26:00] which makes more people want to go to it, which makes the models better. I, I think that flywheel is about to spin outta control, where if you are building in that bubble, the way teams operate, the way software is built will look so incredibly different than what we're used to because I think it's on its own kind of trajectory.

[00:26:17] Curious if you have a take on there. That's something I've been thinking a lot about.

[00:26:20] **Speaker 5:** I don't remember who tweeted this yesterday too, they were talking about, um, is this peak library. You know, are we never gonna make more libraries? Because the libraries that exist right now are kind of like, the network effects are just like locking them in, right?

[00:26:31] Tailwind, Radis maybe Base UI will be able to get in with Radis. I don't know. these libraries are just gonna like lock in everyone's building with them. And because everyone's building with them, the AI trains on them more. It gets better at them. it'll be really interesting. I don't know how that's gonna shake out.

[00:26:43] my take is like, yeah, it looks like they're gonna lock in and we're not gonna probably get new primitives. Some of that is that the primitives are good enough now, that they actually are letting AI do this. And so what's really, if you really wanna think about it, is like, why did the primitives get good enough just in time for AI to arrive too?

[00:26:57] It's kind of this like convergence of like, you know, tailwind and these, [00:27:00] these un styled component libraries and, it, it worked out pretty well, right? So, I do think that's true. And then I think the teams that are working this way are going to look. The tooling is gonna look different. Or the, the job titles, that's really interesting.

[00:27:10] The job titles are gonna look a lot different than if you're working on some legacy app where you can't use these, uh, these tools. I kind of get excited about what, what can we do that's new and, and, and so I, I like leaning into the new world. I also think that as a tool builder. A lot of people are like, you can't build stuff for old flows because people have solved them. Even if there's like pain in those flows, they feel like they're solved. Enough jobs have been created, people have been hired to do certain jobs, and so in a way they're solved. An example of this is maintaining design systems and Figma. A big thing that I think is really cool in paper is that we can render real react components.

[00:27:41] And so you don't have to like, maintain two copies of your design system. I thought this was gonna be like, I thought I'd be in sales calls and people would be like, no way. That's amazing. And everyone's just kinda like, yeah, cool. Um, we, we got, we got a team that does that though. You know, like we already have a team that does that.

[00:27:52] So it's like not really a problem. that's an example of like, you can't fix old flows necessarily. You need to like lean in and build new stuff that is just like. A totally new [00:28:00] flow that works better. so that's why I, I kind of spend more of my time thinking about what can we do in this new world, I

[00:28:05] 


## [00:28:05] How Paper's product strategy has evolved

[00:28:05] **Speaker:** Let's talk a little bit about that then. Like where do you point. Given 'cause I can't remember how long it's been since we talked, it's like under a year, and yet it feels like a lifetime given how much has changed. And so I'm really interested in hearing how your views on your own product strategy have evolved just based off of the rate of change and these things that you're learning from research.

[00:28:25] **Speaker 5:** we started paper, it's only been about 14, 15 months now. , And when we did it, like what I could see was, everyone's in Figma. Figma is the dominant player, Some of their technical choices they had to make eight years ago with like using a WebGL canvas, are gonna start looking constraining in the age of ai because AI is really good at code.

[00:28:42] It's not really good at like drawings that are a proprietary Figma API. And so I think, you know, you see people struggling a bit with the Figma MCP server and it's like, why isn't it working better? and I think part of that is that the data and Figma just isn't code. It's, it's like they're, you know, it's a made up.

[00:28:55] Data format. and at the time they had to do that for performance and the, I mean, God, I'm glad they did 'cause they've done so [00:29:00] much for the design community, but we, we saw like, wow, they're gonna have some technical constraints. I think they're going, they, they went public, you know, pretty recently. So they're getting a lot more, corporate themselves and, and a little more enterprise focused.

[00:29:09] And so we just wanted to come in as like a tool for designers. That's just, we all love design. We're super focused on design. We wanna make the tool that we want. I didn't know exactly how, you know, I was like, I, I know we wanna do this. I know Figma is gonna start looking a little old soon, and I don't know exactly how or what or is the next thing yet.

[00:29:27] And, uh, so let's do, let's get in the game. Let's start building a great tool. And like, I'm gonna be talking to people every day and I'm gonna learn from it. And yeah, like I said, over the last few months and even the last few weeks, it's really crystallized like this new flow. I was very anti MCP at first.

[00:29:39] Yeah. I was like, this is such a hype thing. Like no one's using it. I actually think the need for MCP is real, whether it's MCP or something else. the idea that your tools can see each other, see into each other. you know, Figma is a walled garden, very much like, uh, they, they lean into that. , We wanna make paper very open and very like programmable and everything's an API.

[00:29:57] Like A frame can be an API if you want a script against it. [00:30:00] A frame can be an API if you want your coding agent to script against it, which is gonna happen. That's actually what's gonna happen. so we're gonna build this desktop app and, and it'll be, you know, it'll sync to the cloud just like any of our files do.

[00:30:10] So you'll have the realtime multiplayer, your coding agent, you'll be able to prompt to Claude in the terminal and be. You know, if I have this selected and I go to to Claude and Terminal and I'm like, Hey, can you just grab this text that I have selected? Like, that's all you're gonna have to say. And it's gonna be able to go into paper and pull it out and use it in your, in your design.

[00:30:26] And so I see in the future, again, I see like, maybe it's a terminal, maybe it's not whatever, but that coding agent is gonna kind of be this central orchestration. And then you're gonna have these tools that are different input methods to talk to it. And building a canvas is really hard.

[00:30:39] it's like very hard to make this canvas that does all these things in a, in a great way. and so I think that this is something that's like one of the input methods we will have, um, to these, to these AI agents. Uh, and another one will be an IDE, and May, may, the terminal is currently the, the other input method to them.

[00:30:53] I think this is gonna be like really fun. I think it's gonna be so cool to just have your drawing tool to have your IDE, to have your agent and they can all talk to [00:31:00] each other and they can all see each other. And if you need. To talk to your agent in a drawing where you can like alt drag to clone.

[00:31:06] you can do that. And if you wanna talk to your agent in code, if you wanna write it, a quick example, you can do that in your IDE. So it's like whatever you need to do in that moment, you'll have the right tool to like talk to your coding agent. 

[00:31:15] **Speaker:** And the coding agent in this situation, just so I can be super clear, is that. Are you talking about Claude Code or whatever that becomes

[00:31:24] **Speaker 5:** Yeah, so I think right now we're gonna use MCP because that lets us kind of, whatever agent you're using that can use MCP, we'll be able to talk to, to paper. we're also building, uh, an agent in paper, so I'm just gonna like, you know, so it'll be like the, probably replacing the layer tree, if you wanna go into agent mode, it'll replace the layer tree.

[00:31:40] 'cause you're not, probably not gonna be using your layers as much. And then you can prompt, A canvas aware agent so that agent's gonna be able to see all of the things on your canvas, your colors, any, you could paste in a reference design, you'll be able to get context into the agent like super easily.

[00:31:55] One of the things that canvas holes are so great for is. Having a bunch of context in one [00:32:00] place. And so I think paper will also become this context management tool. Maybe you're pasting in videos and, and gifs and, and text and colors and design system stuff. the agent you're prompting can just like reference all of it really easily.

[00:32:10] So it'll be this communication method for you to get information into the agent. You know, a terminal's not so great for that.

[00:32:16] Like, I don't know how agents are gonna look in terms of like, is it gonna be in the terminal for a long time? I'm not sure. but I think making a tool that's like programmable and open and like what, however agents. Themselves shake out and whichever agent you prefer, , you will have this canvas input method to it.

[00:32:30] This way to draw pictures for your, for your agent, whichever agent you want to use, is kind of the, the vision there. And then I think there's this other layer too, of this starting place. And that's, We're going to add, uh, stateful prototyping, so in, into paper. and because you can bring in your actual repo and your actual code components, you can get that starting place.

[00:32:47] , And then do stateful interactive prototyping in an environment that's like multiplayer and like collaborative and automatically, if you wanna just send it to your pm you can just send them a link and they can come in and look at your prototype. Right? I think that's like trying [00:33:00] to combine the best parts of the new world and the, like that previous world

[00:33:02] **Speaker:** Which is a shift. It's a shift from the last time that we talked. 'cause I remember that was like an answer to what you were specifically. Deprioritizing.

[00:33:10] **Speaker 5:** a large part of it is like the, the core engine is much further along now. Like we have all of these things, uh, editing tools that we didn't have before. , You know, you can do like text wrap pretty, and if you're using a variable font, , we support variable fonts now.

[00:33:23] , There's a bunch of design tool table stakes that we needed to build to make a really great design tool. And this is by the way, stuff that will never exist in a terminal or will never exist in an IDE, right? They're not gonna build a variable font. It's very complicated. You need to be a designer to even know how to build this.

[00:33:36] so we, we post this build log, you can check it out, paper design slash build log. a big part of it is just like the core engine of paper is like getting more mature now. And so we have less work on the core engine and we have more ability now to start working on, AI flows and.

[00:33:49] Part of our strategy was like, when we get there, it'll be more obvious what to do with ai. And I think that's like, yeah, that's now that's happening. that's like, it's like, oh, don't, don't go too late. We know, like, [00:34:00] we need to move on it now.

[00:34:01] **Speaker:** I guess a part of this that's still a little bit hazy in my mind. I know you don't have all the answers, but I'm kind of just curious to hear you talk about it is if at least for some subset of users or use cases, paper is this kind of context layer that is powering maybe a separate coding agent. Are we, in all worlds racing towards this existence where design kind of does lag behind code as a source of truth, and maybe it's actually less of a prioritization to have this one-to-one match of what is in production on a canvas. Is that something that we're just gonna like go of? Is it solved in other ways?

[00:34:37] Are you gonna be like pulling stuff down from GitHub or are you still envisioning a world where like, yeah, actually, you know, most people aren't going to be. Just pulling context out and it is gonna be more like, you know, quote unquote polished designs that someone else would inherit. Like, talk to me a little bit about that relationship, because that's like one of the big question marks I have, you know, for years I put so much emphasis on keeping [00:35:00] Figma up to date and now I'm like, I just gave up.

[00:35:03] You know, I just gave up. I don't, it's not even a thing I think about anymore.


## [00:35:05] The changing role of design tools as the source of truth 

[00:35:05] **Speaker 5:** Totally, totally. When we were building modules, like my previous company, designers really felt, everyone felt like the source of truth of design was in Figma. And I just feel like no one thinks that anymore. maybe there's still some teams that maintain design systems or whatever, but like. Uh, designs, being disposable is like a good thing.

[00:35:19] You know, my paper, my notes from today's conversation, I'm gonna throw this in the trash after, right? I don't need it anymore. but I think also that LLMs, , they break down the, the differences between formats too. And so the ability to bring stuff back, where it is, like which tool it's in or what format it's in, is going to matter less in the future because the AI can translate between them really well.

[00:35:38] which I think is really good. So it'll allow you to be disposable. If you want to be disposable. It'll allow you to bring things back from production and work on them on top of them if you want to work on top of them. I think that like, that being really interchangeable, like production code versus in your design tool and everything's just like flowing between them is a little bit further out.

[00:35:55] I think that's on the order of years. Um, you know, where it's like really seamless. maybe, maybe we can [00:36:00] do it faster. I hope so. the coding agent is going to do translation, but it's going, you're gonna still feel a little bit of like a, a there, there's your canvas with things like colors and then there's your code with things like components that are like stateful.

[00:36:11] And I think it's that the thing we need to solve is getting the stateful components back into a canvas environment. That's like still a little muddy for everybody. So I think we're gonna get there though, . it's gonna feel so much more free flowing to be able to just like, take things from prod, get them onto a canvas, edit them, pr them, if you want to get them to an engineer, if you want to, like, the breakdown of formats is just going, it is like not gonna matter what format your, your thing is in anymore.

[00:36:33] , It's just like what information is contained inside of it and is it useful for the other tool to to use?


## [00:36:37] Paper's Tailwind partnership 

[00:36:37] **Speaker:** Can you talk to me a little bit about the Tailwind partnership? I saw the tweet, I saw what Adam wrote. It was one of those things where it was very clear to me like, okay, this is a big deal, but I also am not like entirely sure what it unlock. So help designers think a little bit about why that was something that you went after and how it could impact the way that we work.

[00:36:57] **Speaker 5:** Well, so. LMS use tailwind like a [00:37:00] hundred percent of the time.

[00:37:00] **Speaker:** Back to the network effects, like,

[00:37:02] **Speaker 5:** Yeah. Never we're gonna, yeah, tailwind's great. We use it. there's a lot of advantages to tailwind.

[00:37:07] There's a lot of technical benefits to using it too, on top of just like what it lets you do as a designer or an engineer. we just, I, I really like them. You know, we're, we're friends. We, we get along, we have some of the same philosophies and I think having them involved in paper is going to help make sure that the choices we make are really aligned with how Tailwind works and how, , front end engineering works and the feedback they give us.

[00:37:27] They get all of our early builds. one thing we're, we're shipping like this week is SVG editing of, of colors. 'cause like right now, a big limitation of paper. You can't edit colors in SVGs yet. And so we're gonna ship that they're, they're like hounding me. Adam's like, where is it?

[00:37:38] Where is it? Where is it? Right. So like, just, just having them be a part of like our inner circle is really, really helpful. we're discussing various ways of. Of building a tailwind to wear agent like, uh, agents that can build, using like tailwind as a source of, of design inspiration.

[00:37:52] And kind of like an idiomatic, you know, tailwind design agent is, uh, one thing where we're like hashing out. but then another big thing is just. Bringing Tailwind [00:38:00] in, uh, import and export idiomatic tailoring code. So like anything you build in paper is already, uh, a React component and you can copy it out as tailwind and you paste it and, get tailwind classes.

[00:38:11] this is great. And a lot of times what people are doing with this is they're actually just putting it into an LLM. Like they, they take this and then they paste it into cursor or paste it into Claude. but it's already like in Tailwind and it's, and you know, so we're gonna add like. Our theming and our tokens are gonna be based on the tailwind, ways of doing tokens and theming and things like this.

[00:38:27] And that's just because, like why have design and engineering be separate on these things? You know, why have a proprietary figma token system and then the engineering has like a token system that's just as good. In fact, engineering's token systems better. It's more

[00:38:39] **Speaker 3:** Probably better.

[00:38:39] **Speaker 5:** let's bring that into the design tool, but in a way that's like friendly, you know, for, for everyone to, to work with.

[00:38:44] that's kinda what we're going after and I think, over time you're just gonna see more and more benefits of that, that partnership and, and just having them in the room, uh, with us, helping us do design, design decisions.

[00:38:53] **Speaker:** What else? What haven't we talked about that's kind of rattling around in your brain based off of you spending. Probably [00:39:00] an inordinate amount of time just dreaming about the future and where this is all going and what your strategy is to navigate these waters.


## [00:39:06] Stephen's advice to designers

[00:39:06] **Speaker 5:** So we recently had a daughter or something like Father Mode now. So like Father Steven's advice to, to designers, Lean into it, have fun. Um, scale up, like a hundred percent scale up.

[00:39:14] Find time to go play with these tools. Even if you don't need to use 'em in your job yet, um, they are going to matter. Um, the, the ability to do interactive prototyping is certainly better than it ever has been before. You need, if the jobs are going to require that, so definitely lean into that. Don't buy into the hype too much.

[00:39:29] You know, you're probably not left behind. Everyone's exploring. No one has the answers right now. Like I, you know, we're trying to figure this out on the fly for the product we're building. Everyone's trying to figure this out on the fly. as a group, like all of our explorations are gonna uncover kind of new ways of working that are really cool.

[00:39:42] So like, just, just be part of that and, and enjoy it. and then also like watch out for people selling you stuff. You know, a lot of the fomo, a lot of the people that. Drive the hype cycles. They want you to use their product in particular. I'm sure we probably do some of that too. We want you to use paper, of course.

[00:39:55] , But always keep an eye out on like whenever you do see that FOMO stuff, um, who's in the replies? Like, [00:40:00] are, are the replies full of high quality craftspeople that have building, been building great stuff for years? Maybe listen to what that person's saying are the replies. A bunch of AI bots and like, you know, people maybe that they're just saying random stuff.

[00:40:10] you know, maybe you think that one might be more fomo. Uh, and so that's kind of how I try to. Sort the noise from, from signal I love the ability to, to do AI prototyping. It's so easy. the powers you get are limited, but the, what you do get until you hit those limits is just so effortless.

[00:40:26] And I think that's great for design that effortlessness to, to produce ideas, to explore. that's, that's great for design tooling. So, 

[00:40:32] **Speaker:** Building on top of that something that. I've seen, or at least maybe like a straw man that people create to not play and to not explore with these tools is they point at like some of the use cases where it just doesn't make any sense to do AI prototyping. I'm like, you are totally right. Like we're not taking an old, in my opinion, much more rigid, predictable process and totally replacing it with something new.

[00:40:56] It's just all of a sudden, a big part of my practice as a designer is. [00:41:00] Kind of at each new release or feature or project, however I'm working, is taking a second to think about what's my process for this initiative, because it might look completely different than the last thing I did versus the last thing I did, and I'm finding so much more diversity.

[00:41:17] In how I'm operating as a designer, and I'm having to put more thought into like what's my path for this thing that I'm trying to accomplish, and how is that different than the thing that I did last week? And that Delta is much, much, much larger than it was. A few years ago, like night and day, whereas before, I could have given a very straight answer when, you know, if, if you were interviewing me for a role, I'd be like, talk to me a little bit about your design process.

[00:41:41] I would've had a rehearsed answer that I just kind of run with little deviation, and now you'd ask me that question, I'd be like, shoot, I, I don't know. 

[00:41:52] **Speaker 5:** yeah. Well I think there's two ways to look at that and, and one is to see it as a lot of work and kind of like be a little curmudgeony about it and like, [00:42:00] I know my way and I'm gonna do it my way, By the way, there's gonna be tons of jobs that do things the way that they've been done forever.

[00:42:05] there's always those kind kind of jobs too. The other way to look at it is like, what can we do? Like let's explore, let's have fun. If we find new ways to do. Things that are useful. gosh, that's great. You know, and then we can share those, uh, with everybody. So I, I, I see it as a very exciting time.

[00:42:18] And I think where, where people are, you know, where people get into trouble is on either side of the extreme, like, design tools are dead. Everyone's gonna be prompting for design. probably not true. There's a lot, we've covered all the reasons why, uh, canvas tools are very useful. Papers still useful, pens are still useful.

[00:42:32] and then the other side of that is like, AI is very bad at visuals. I, I refuse to use it, you know, for very whatever reasons you have. And some of those things are true, but like, this is a new capability that we have. Like, let's explore it. Let's, let's see what, what works. And very much so the companies are doing that because I think companies are good at this.

[00:42:48] , They are saying, here's a new tool, let's explore it. And that's, that's where you start to see things like mandated and performance reviews. just make sure that we're exploring these things fully and Those are the times with the greatest opportunity times of change, , times where people can make a [00:43:00] name for themselves.

[00:43:00] They can, they can find things that the community really values and, they can do new workflows that are really valuable at work too. So, yeah, my advice is more to lean into it, um, but try not to like, you know, worry that you're missing out or anything like that. I saw a lot of tweets over the holidays, like I'm behind somebody.

[00:43:16] Not behind was tweeting. I feel this is more behind than I've ever felt in my life.

[00:43:19] **Speaker:** I know the tweet you're talking about, it was the, it's like the, the old, like VP of engineering at Tesla or something.

[00:43:27] **Speaker 5:** Oh, uh, Carpathy, um, yeah, yeah, exactly. He's like the least behind person in the entire world. , His mental models of AI are incredible. He's the only person on Twitter that I have, um, notifications turned on for when he

[00:43:40] **Speaker:** No way. Wow. That's high praise.

[00:43:42] **Speaker 5:** anybody.

[00:43:43] It's because his, his understanding of his mental models are just like, incredible for piercing the complexity of ai. and if he's saying he feels behind, like everyone feels that. So like, don't, you know, I think the flip side of that is just to try to find your excitement and your joy and exploration and, and building stuff.

[00:43:58] And I loved what I saw over the holidays with people [00:44:00] building, you know, synthesizers and games and, you know, that's a great way to explore and, and have fun

[00:44:05] **Speaker:** i've been sent three different test flights by designers who didn't write like hand, write a single line of code, and they built entire mobile apps over the Christmas break. And it's cool, man. You know, it's like, it's cool. Are there all kinds of pros and cons and a lack of nuance conversation? You bet.

[00:44:23] But it's undeniably cool and I'm appreciative of, you kind of coming in and honestly just kind of being an open book. You know, you have a lot of incentives to not share all of this and to come in and say like, no, no, I did all this research. This is what I learned and this is how I'm acting on it means a lot.

[00:44:39] **Speaker 5:** Yeah, a hundred percent. I mean, we want paper to be, like I said, an open platform. An open tool, and I also want to hear where I'm wrong. So if you, if I said something today that like you as a listener disagree with, like, shoot me a dm, my dms are open, , I wanna hear about how this is evolving too and, and be a part of it.

[00:44:52] So, , yeah, thanks is always weird. It's awesome to see you and great to catch up.

