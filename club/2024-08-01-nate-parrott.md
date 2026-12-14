---
schema: 1
ip: dive-club
show: club
type: transcript
youtube_id: kUNm-iB1Cwc
slug: 2024-08-01-nate-parrott
source_type: descript
source: https://web.descript.com/118544c1-f691-461c-a7cb-386189e89b8f/ca5bd (project "Nate Parrott" in Deep Dives/Season 7, composition "Nate Parrot" ca5bd0e0-7bdc-4131-8a8f-ed2251f38fb5)
guest: Nate Parrott
host: Ridd
title: "Going from engineer to founding designer of Arc"
published: 2024-08-01
duration_min: 49
generated: 2026-12-14
generator: dive-club-ideas
---

Speaker labels in Descript are mapped to names in this project: **Nate = Nate Parrott (guest)** and **Ridd (host)**. A few short backchannels carry no label and are resolved by context. Labels and ASR spellings are NOT corrected here (see the digest Summary for name-slip flags). Markdown export 2026-12-14 via the Descript connector (export_transcript: format markdown, speaker labels on speaker change, markers on, timecodes on paragraphs / speakers / markers + every 60 s).

Composition choice: the project "Nate Parrott" (`118544c1-f691-461c-a7cb-386189e89b8f`, Deep Dives/Season 7) is the August 2024 episode. This export is its main full-length composition **"Nate Parrot"** (ca5bd0e0-7bdc-4131-8a8f-ed2251f38fb5, 2,965.6 s = 49:26; the YouTube video is 3,146 s = 52:26). It opens on Nate's "Snap was really fun", where the YouTube interview starts (YT 01:54, YouTube chapter "Nate's background at Snap" at 1:55), and its 11 Descript markers match the 11 post-Intro YouTube chapter titles. The separate project "Nate Parrott (2)" is the 2026 episode and was not used. Clip, hook and short compositions were not used.

Timecodes are Descript edit-time; **YouTube = Descript + offset**, measured by matching unique 6-word windows against yt-dlp auto-captions (en-orig), per segment, then confirmed with spot checks. Offsets: **+1:56 (+115.9 s)** from 00:00:00 through 00:39:08 (segment median +115.9 s over 7,107 anchor matches) / **+2:44 (+163.6 s)** from 00:39:09 to the end, after the Framer / Jitter / Raycast sponsor read that YouTube inserts at YT 41:06–41:51 (segment median +163.6 s over 1,994 matches). Spot checks, first segment: "torn about leaving" at D 00:00:00–00:00:17 = YT 01:57 (+115); "novelty budget" at D 00:17:40–00:17:54 = YT 19:48 (+116); "browse for me" at D 00:25:31–00:25:46 = YT 27:36 (+116); "and if an AI can give me tips" at D 00:39:06 = YT 41:02 (+116, last words before the ad). Spot checks, second segment: "Another feature I want to talk about" at D 00:39:09 = YT 41:52 (+163); "split view" at D 00:39:09–00:39:20 = YT 41:54; "just start" at D 00:48:38–00:48:48 = YT 51:30 (+164); "wonderful chatting" at D 00:49:23 = YT 52:06 (+163). The YouTube chapter "Iterating on the split view" at 41:04 is stamped before the sponsor read (+115 from D 00:39:09), so it is misleading for the section itself. The YouTube video has a Figma Academy pre-roll (0:00–0:45), an intro with a cold open (Nate on fingerprints, from D ~00:14:25), and Ridd's newsletter plug at YT 52:06–52:22. None of these are in Descript.

## [00:00:00] Nate's background at Snap

[00:00:00] **Nate:** Snap was really fun. I really enjoyed it, uh, and was really torn about leaving. I joined as an iOS engineer right out of school, and I was on the Snap Map team, which is this kind of separate team out in New York that works on, you know, if you haven't used it, it's like a Bitmoji style map that shows you where your friends are and does a bunch of fun things.

[00:00:17] Like, you know, if you, if your friend's at the airport, their avatar will be holding luggage. And if they're in a boat, their avatar will be in a boat. and so I joined there and, uh, Really just enjoyed, like, kind of messing around with stuff. Like, I worked on, you know, real production projects.

[00:00:29] But, some of the favorite things that I did are, like, they let me ship this thing where when you tap on somebody's emoji and they're in a place where it's raining, it'll like rain down on the screen. There's a little particle effect, 

[00:00:40] um, or it'll snow. And so like I had a ton of fun just building these random whimsical little things into the product.

[00:00:46] and after a while I was like, this is, this is actually what I want to do. And so I transitioned away from this role as a production engineer to more of a prototyper, and I started working really closely with the design team. at Snap, it was basically super high fidelity prototyping. So [00:01:00] designers would have mocks or they would just have ideas and you would start by taking the actual like iOS code base and we would fork it.

[00:01:06] And then we would just hack our, those features into the build. And they would put out like a special build for the product team and the designers that just had really hacky versions of all of these ideas that people were working on because with something like snap, you're dealing with, you know, interpersonal communication.

[00:01:22] And so it's really hard to mock up, like, it's really hard to tell in a design, like, Oh, are you actually going to reach for this feature when you're sending somebody a snap when you're, you know, out for drinks on a Friday night. And so really the only way to tell with a lot of these things is to build it for real and have people actually use them and be able to actually communicate with their, their friends who work at the company and really feel it out.

[00:01:44] **Ridd:** It's interesting because I was just talking with Gavin Nelson, he's now working on the linear mobile app. And he was explaining how, like, so much of the design is the interaction

[00:01:56] **Nate:** Yeah.

[00:01:56] **Ridd:** what he's working on, you know? And like when a design is the [00:02:00] interaction. It's only so far you can push it in Figma.

[00:02:01] Like you got to just get into Swift UI or whatever and make a thing and be able to like ship it, like send out a preview build. , so it's, there's definitely a theme that I'm catching on to here at these companies.

[00:02:12] **Nate:** Yeah, I mean, we have a saying at ARC, like you can't just think really hard and design a browser because the web is so messy and the way people use the web is so, so messy that you can, you can try as hard as you want to mock something up in Figma, but you're never going to know until it's built and you can actually use it day to day.


## [00:02:30] How Nate became the founding designer at the Browser Company

[00:02:30] **Ridd:** Okay. So then let's, let's make the jump. So how did you go from engineer at snap? Never having had a like traditional design role to becoming the founding designer at the browser company.

[00:02:45] **Nate:** I mean, I have no idea why Josh and Hersh took a chance on me, honestly. Maybe it was my website, because it's kind of fun, I don't

[00:02:53] know. But the story is, I've actually been really interested in browsers for a really long time. Ever since [00:03:00] college, I saw people make fancy email apps and fancy notes apps, and I was always like, why is nobody making a fancy browser?

[00:03:07] Like, this is a tool that I use every day. Way more than any of those other tools. Like, why is nobody making the like mailbox of web browsers? And so in my spare time, I was actually like prototyping a web browser on my own. And I was doing it in SwiftUI in like 2019 when SwiftUI had just come out and it was terrible and really rough, but I had like a really basic sidebar and you could load pages and it was totally unusable, but I was excited about the idea.

[00:03:33] And. I had friends who knew I was into web browsers, and occasionally I would hear from them, Oh, like, there's this VC guy who's starting a browser company, you should talk to him. And eventually I did. He said, Josh invited me to get breakfast, and we chatted, uh, and he seemed cool.

[00:03:49] But what really sold me on wanting to actually work there was, Josh, we were talking about the browser that I had made, and he was talking about the browser that they were working on, and he's like, oh, you guys, you have a sidebar in yours. [00:04:00] Well, what side is your sidebar on? And I was like, well, well, it's on the left.

[00:04:03] Duh, like, that's where sidebars go. And Josh was like, well, actually, ours is on the right, because we've thought about this a ton, and web apps put their sidebars on the left, and so you want to balance it, and you want to put your sidebar on the right. And he was wrong, in retrospect. but I was like, Oh wow, like you could think about this all day, like this is a really deep problem and like I'm doing this in my spare time, I'm not engaging at this level, but I could and so I was like, like that was a moment where I was like, no, this would be a really interesting thing to dig into.

[00:04:31] **Ridd:** I love that, like knowing where you actually ship now because it is in fact on the left, so at some point you definitely won that argument.

[00:04:39] **Nate:** Well, I mean, I don't know if I was talking, but we've tried it, and it's actually really interesting. The thing you notice when you put the sidebar on the right is that you just spend a lot of time moving your mouse across the middle of the screen and you like notice it. You're like, I am spending a lot of time dragging my mouse across too many pixels.

[00:04:56] Like it just like the little nitty gritty details of like how you [00:05:00] interact with something, uh, really, really show up with a tool like the browser that you're using all the time. But that's, so that's . That's kind of where we, where we ended up. But, uh, to continue the story of how I, how I got there.

[00:05:09] so I met with Josh. Uh, I was excited about the project. They had me do a couple really short interviews, and then they were basically like, you're, you're hired. and, and I wasn't sure if I was gonna take it. And I met with Josh and I think, I think, and I was like, I don't, I don't know any of these people.

[00:05:23] I didn't know Josh. I didn't know Hirsch. I didn't know Samir, who was the other, the founding engineer. . But I just got to know them and I sort of realized, yeah, they're good people. Uh, I should work with these people. Josh told me about his time at the white house and how proud he was about like running a baby diaper distribution program.

[00:05:37] And I was like, this seems like, this seems like a good guy. , and I feel like now is the time of my life to take a chance on an ambitious startup. And so I did like, like two months before COVID I joined and it was the browser company of New York. And we were going to be totally in person and work in the office every day.

[00:05:55] And that didn't really work out, but, you know, the rest of the company sort of did.

[00:05:58] **Ridd:** All right. So then let's talk [00:06:00] about the early days, because I think it's like one of the more unique environments to inherit as a designer where, you know, you're not really responding to this clear set of problem statements. You just have this belief that browsing can be better. And not only that, the browser is a massive piece of software.

[00:06:17] So you can't build like an MVP, like what's an MVP of the browser, you know? So given that starting line. 


## [00:06:24] Early days prototyping

[00:06:24] **Ridd:** What are those first few months look like as the first designer?

[00:06:28] **Nate:** I mean, it was a lot of just, we were prototyping, we were trying to build MVPs, and we knew we couldn't build an MVP for the world, but we could build an MVP for ourselves, and we could put in all the features that we needed to use a browser day to day, even though we knew it was going to be bad, and it was going to be missing a ton of things.

[00:06:45] And so We started off, when I joined, the way they had been working was they were going to do a different prototype each week or each two weeks or something like that. And they would just name them and they would iterate. And so like one week we'd be doing a prototype where [00:07:00] there was a sidebar on the left or a sidebar on the right.

[00:07:03] The first one I worked on was this hierarchical tab system where you had When you open one tab, it would be nested underneath its parent tab, which was kind of cool, but not that useful ultimately. , and we just did a ton of these, like we had versions where you could switch spaces and versions where you could have tabs at the top, but there were only five of them.

[00:07:20] , and we just like really rapidly iterated and tried to, to see like, okay, you know, what. Like we, we kind of had no shortage of ideas. We just needed a really fast process to try them. and so Hirsh and Samir built this foundation of a browser. They could iterate on an electron. It was horrendously slow.

[00:07:36] It was not very reliable, but you could get a sense of, like, you could put tabs wherever you wanted them. You could put the command bar wherever you wanted it. You could add various different screens really easily. And so you could really get a sense of what was useful and what wasn't. And so we spent like six months trying stuff.

[00:07:52] , And the vast majority of it did not work out at all. But we were like, cool, we still had like a ton of ideas and a ton of like, [00:08:00] excitement. And, you know, it was COVID, so we had nothing else to do. And eventually we hit on a couple ideas that we kind of liked. And so we took those and formed that into the first version of ARC.

[00:08:08] **Ridd:** Can you talk a little bit about the role of external user feedback in the early stages? Like how much even was that a thing? Because, you know, I don't know. I've never seen someone like complain about their browser, really. Like historically we haven't cared that much about the browser. And so talk to me a little bit about this balance between feedback and then just exploring and trusting your gut.

[00:08:29] Yeah. 

[00:08:29] **Nate:** In the early stages, we were kind of lucky in that we were building for ourselves, you know, people who spent a lot of time in the browser, reasonably tech savvy, but not everyone engineers.

[00:08:39] And so, we were kind of lucky in that if we built something, it was pretty obvious to ourselves whether it was useful or not. You know, you can try to build a feature into the browser and use it day to day, but, You know, you have to use this tool for work, and so you can't really kid yourself about what works and what doesn't.

[00:08:55] And so we actually had, I think our superpower in the first six months or so [00:09:00] was that we were the audience, and we were the daily users, and we were using this tool, and we were fully dependent on it for so much that like, we didn't really need to do user research or focus grouping or anything like that.

[00:09:12] We would hear from, from ourselves and from folks on the team. And later, you know, of course we, we branched out and we've gotten a lot better at doing UX research and expanding and getting the perspectives of people outside our team. But in the very early days, it was very much just like, we are the customer.

[00:09:26] **Ridd:** You know, something else that's unique about arc and, and really has been since even like the beta is, you obviously sweat the details, but it's, it's more than that. Like there's a soul and a

[00:09:38] **Nate:** Mm 

[00:09:39] **Ridd:** that you can feel in the product and, you know, elements that maybe a lot of other product teams would view as unnecessary.

[00:09:45] Something like the onboarding cards that you had, you know? So can you talk to us a little bit about, How the visual language for Arc came to be.

[00:09:54] **Nate:** Yeah. I mean, it's funny that you mentioned the, um, like the onboarding screen, cause that was one of the first projects. Once we had a couple [00:10:00] other designers on the team, uh, Carla Cole and, and Christina. Varshavskaya, um, they joined and they, and Omar Elfenek, and they built this incredible onboarding screen.

[00:10:10] And this is the first big project that I was kind of not involved in. , and it's funny, I think that Josh hired me because I was at Snap and he's like, oh, you're going to make all these cool, whimsical things for the browser. And I was coming in and I was like, this is my first design job and this is a serious piece of software.

[00:10:23] So I have to make this really efficient and usable. And I kind of just like, didn't think about the feeling. very much for the first year or so of my time there. Uh, I think Josh at a certain point was like, we're going to give this project to other people who can actually do this stuff. , and eventually I sort of, you know, came around and was like, actually, you know, it's not all about the utility, 

[00:10:41] , But, you know, we, we sort of, I was like showing this firsthand, you know, we built this onboarding flow, which is just, a series of forms at the end of the day, and we got people raving about it on Twitter and people would, open it up and start the onboarding process and go, whoa. in a way that like, you very rarely hear people go, whoa, when they look at something on their [00:11:00] computer screen.

[00:11:00] , and so to me, the lesson was very much like, you have to make people feel something. You have to make people, excited, , and there's not really a lot of places where it's wrong to do that. , and it doesn't even matter so much, like, what the actual identity is. I think as a team, we've kind of coalesced around, like, what is our vibe?

[00:11:17] What are the feelings we want to evoke? . But I think really it comes from the people who worked on that project, who just like, had this idea of what they wanted to build, and they brought it to life, and it evoked a feeling. It's almost like, kind of like, you know, like art, where it's like, there's no right answer for what it should be.

[00:11:31] Make people feel something, 

[00:11:32] **Ridd:** reminds me of something else you said to me, which is people at Arc leave their fingerprints on the things that they ship. So maybe we could zoom in on that period of time where You're kind of coming to this idea where it's like, okay, I want to actually inject more feeling and go beyond utility.

[00:11:53] What is an example of something where you designed it and you're like, yeah, like I can see my fingerprints on this [00:12:00] feature or this interaction.

[00:12:01] **Nate:** Yeah, I think a good one is, the first version of our mobile app. So we've had two mobile apps. ArcSearch is the most recent one. It's like a full fledged browser. And before that we had this companion app, which just showed you your tabs from your sidebar and you could add things to it.

[00:12:16] And it was very much just like a stopgap solution before we could build out a real mobile browser. , but what's cool about it is because it was basically just like a list for you and a share extension. There was so much room to like. really add a bunch of detail and a bunch of joy to it. And so I spent like a lot of time going really deep on what I would make a mobile app look like if I wasn't using the system UI kit or really borrowing from anyone and landed on this really fun skeuomorphic design with like, , a bunch of, you know, gradients and bright colors and soft text labels.

[00:12:49] And, , I think I spent like, Three or four days on this one like button component that you'd use when you wanted to add something to your sidebar or also to sign in Where it was like this big 3d [00:13:00] thing and push down on it It would animate down and there'd be two haptics one for when you push down and one for when you push up And a bunch of shadows and all this crazy stuff and they built that all in SwiftUI and it was very much For me, it was just like kind of self indulgent.

[00:13:12] It was like a good time. But I think that's kind of what the, that's how you get the best work out of a team like this. Is like, people go off and they do what they're inspired to do and they leave their own fingerprints on it. And if you empower people to do that and you don't let them get too far afield, I think you wind up with just like labors of love.

[00:13:31] I put a lot of like labors of love into that app and hopefully it's shown through. 

[00:13:36] **Ridd:** you say labor of love because. As someone who just kind of is observing from Twitter, something that really stands out to me about ARC and just the way that you celebrate labors of love is. Every single release sites, the specific designers and engineers that worked on that thing. And you can see how this like flywheel of soul just keeps spinning where you, yeah, [00:14:00] you're like really incentivized to make something awesome.

[00:14:02] Cause you know, your name's going to be put on it. And how many designers get their name put on a feature that's released at a big company today?

[00:14:08] **Nate:** Yeah, very few. I think that, I mean, it's, it's, it's funny because I think a lot of the like best practice for a design team is like the team should behave as one. There should be this very cohesive design system. Everyone should be producing work that is extremely consistent, that looks the same, that feels the same.

[00:14:25] Same that has the same voice, and I don't know whether that's right or wrong, but I know I've really enjoyed being at a team that kind of bucks that trend for better or worse. I don't think this is a deliberate thing. I don't know if you know, Dustin, our design lead would say, like, he's like, tried to foster this environment, but I think through deliberate actions and non deliberate actions, we've kind of wound up in this place where it's like, no, everyone does have a fingerprint.

[00:14:47] There is kind of an editorial voice. I don't know much about filmmaking, but like everyone at BrowserCo likes to talk about A24. And one of the things that I've been told is very special about A24 is that they let the filmmakers, they give them an [00:15:00] enormous amount of creative freedom. They're not like other studios where they're like, you know, there's a bunch of people in a room being like, here's how we can make a marketable film.

[00:15:07] They give filmmakers with a very strong voice, a lot of freedom, just go out and do what they want. And that's how they wind up with the kind of stuff they put out. And. Browser company in a way feels a lot like that, where it's like, yeah, you have a company and you do have a brand and a voice that we all share, but there's individual craftspeople with individual voices who are being allowed to shine through.

[00:15:29] **Ridd:** Can we talk a little bit more about your personal process? Like once you have your eyes set on some kind of an opportunity, like what are you doing to push that forward and, and figure out what something can become? And then how does your engineering background play into that too?

[00:15:44] **Nate:** Yeah, I mean it really depends on what the project is, but a lot of the time the first thing I do is just open up Xcode and try something out, particularly with, with, you know, some of the recent AI stuff we've been doing where so much of what, you know, the feeling of something depends on the feeling you're going to get back , [00:16:00] from a language model or something like that, or the kind of data you'll get back from the web.

[00:16:04] And so a lot of my process really is just starting with that. prototypes at a very functional level and often they'll be like really rough and they won't have the feelings or the vibe that you would expect, or, or the usability. But I'll start just like trying to get products I can live on as quickly as possible.

[00:16:21] and so a lot of my work recently has been, in just kind of continuing what I did at Snap, where we had a separate build of the app that people were just living on day to day, but was very easy for designers to iterate on. so now we have this. We have a version of Arc, uh, and we have a lot of prototypes that are like hacked directly into Arc behind feature flags.

[00:16:39] And then we have various other prototype browsers that other folks on the team have built that are just recreations of a basic browser where you can feel out various different features or various different UIs or changes. and so a lot of it is just like based around this idea that like, you can't think really hard, you can't spend too much time in Figma, just get [00:17:00] something functional in front of you.

[00:17:01] **Ridd:** I saw some questions from Twitter and view from Coinbase had one that really resonated with me, which. Kind of gets at this feeling that I think a lot of designers have, where there's this tension between capitalizing on what is familiar versus, you know, we all have this desire to create something that is novel and the world hasn't seen before and a lot of the patterns that you're shipping, I do believe are quite innovative and also you're designing for a surface that really hasn't changed in decades.


## [00:17:28] How to balance familiarity vs. novelty

[00:17:28] **Ridd:** So how do you as a designer go past just building something that is like functional and really identify. Ways to raise the ceiling for what a given feature or interaction can be.

[00:17:40] **Nate:** Yeah, I think the first thing is you have to decide whether you should do that. I think there's a lot of places in a product where you should, where it's perfectly reasonable to say, I am going to do exactly what the user expects here. We talk about this a lot, like, like what's our novelty budget in a product?

[00:17:54] How much are we willing to make people encounter something new? And are we doing that for the [00:18:00] right things? Uh, so an example of that would be, You know, in ArcSearch we have like an incognito mode, and it doesn't work like normal incognito modes, where you like, you kind of go into the tab switcher and switch your whole browser to incognito.

[00:18:12] We put a little button in the search box where you can toggle on or off incognito, because the idea is the moment you realize you want to do something, And I'm going to be doing a search and you want to be like, Hey, what's this thing on my foot growing? And it's like, at that moment, you're like, Oh, I need to be an incognito.

[00:18:27] And so of course, we're going to put the entry point in the search box. And I'm actually not sure if that was the right decision in retrospect. There's a lot of people who are like, Oh, I couldn't figure out incognito. I don't know what this weird icon is. And we spent a long time trying to find an icon that means not incognito, but not in a creepy way.

[00:18:43] , And so it's like, you really have to be very deliberate about when you actually want to change something, , and whether you have a good reason for it. And then once you do it, I mean, really, it's just, it just comes down to like, being generative and like, taking the wildest ideas and giving them the time of day.

[00:18:58] We've never really had a [00:19:00] Problem with having ideas at Browser Co. I think we just have a lot of folks in the team who have a lot of ideas. And, you know, we, we listened to people, , and on Twitter and various other places who like tell us their ideas and people will often, you know, suggest quite good ideas.

[00:19:14] And so we haven't really ever had a problem with that. when you're using a tool every day and living in it, it becomes obvious what the pain points are and when things could be better. , so I think it really is just for us, a prioritization thing of like, what should we actually do differently? 

[00:19:26] **Ridd:** Mean, it's definitely clear as an outsider that you do have a lot of ideas because I see a lot of prototypes floating out in the wild and, you know, maybe Twitter or Reddit or wherever. I would imagine that you have a pretty extensive graveyard of prototypes as a result of all of these ideas. So. What has to happen for the team to look at a prototype and get to the point where they're just like, yeah, like this has to get into the product.

[00:19:50] **Nate:** Even with a team like ours that is like very motivated to try our own stuff, you know, because it is a browser like it can be pretty clear when you put something in the product and it's not useful [00:20:00] that it's fine and we don't need to ship it.

[00:20:02] , so one thing we will do sometimes is we'll have something in. The internal browser behind a feature flag. And we'll just kind of turn it off for people and see if anyone notices. And if nobody notices, then we're like, great. That means that this was not an important part of the experience. And we, it's not worth shipping.

[00:20:18] , our bar has raised and lowered at various points for like how much we want to really blow ourselves away before we ship something.

[00:20:25] **Ridd:** Is there an example where the bar was really high where you just like, you did kind of want to blow yourself away before releasing something to the public?

[00:20:34] **Nate:** One is the AI product that we worked on a while back. We built like 20 or 30 prototypes internally, and we had like a whole idea for the kind of problem we wanted to solve. Because we were just playing around with this Play Doh, and we said, hey, you know, we're going to go into this project, we know that we have this new technology available for us.

[00:20:53] Let's build something new and let's not, like, let's kind of go out and try to find problems to solve, which in most [00:21:00] cases I think is a pretty bad thing to do, but when you have a brand new technology that can solve a lot of problems and you feel conviction around it, I don't think it's a terrible idea to go around and say, 

[00:21:08] like, I have this hammer. Let me go find some nails. And so we had, , One idea that we really, really wanted to nail, which was this idea of like, let's help you discover more websites. You're on a website, let's show you something related to that. That's really interesting and engaging.

[00:21:25] Almost like, you know, the TikTok, like how you swipe down on TikTok and you find something that's new and exciting every time you do it. , and we like pushed on this for a long time. We tried like 20 or 30 ideas. , and eventually at the end of the day, we were kind of like, yeah, you know, we, we, we put some in the build and, and we use them occasionally and we were kind of enthused when we use them, but, but at the end of the day, we were like, Hey, you know, we know we, we really love this idea instruction, but like, we just can't ship anything like this.

[00:21:51] It doesn't feel like it is wildly meeting. Our own needs as, as people. Like, it doesn't feel like it really has a reason to exist. And so we actually, [00:22:00] like, totally went back to the drawing board and said, Okay, what are other things we can use this technology for? Uh, and we landed on something totally different, which was, like, really small interactions in tiny parts of the product.

[00:22:10] Like, you, you, you, you, you, you, you. pin a tab and we take the name and we tidy it up a little bit. Or you're using Command F to find something and you can't find it. And so we say, hey, you want to ask a language model if they can find what you're looking for in this document. So like really, really small incremental things.

[00:22:25] And we use those and we're like, yeah, these just feel like they're powering up our experience in a way that like is very much warranted. and so that's, that's typically how a lot of our explorations will go. We'll like try a bunch of stuff, we'll really be interested in a theme, like discovery on the internet, and we'll push on it really hard.

[00:22:41] But you can't force it. And I think we've done a fairly good job in the past of not forcing it in a lot of areas. So hopefully we continue that.

[00:22:48] **Ridd:** very much to agree for what it's worth. Like, I think that when the AI explosion first started, everyone was slapping on a chat bot everywhere you turned, you know, and you were kind of almost expecting you all to [00:23:00] do the same. And there was like this pretty significant delay. Like you were very much so a second mover.

[00:23:06] And then when you did release it felt like you were, you know, Fresh because it wasn't very open ended. You had these very pointed ways of introducing the AI to solve like very specific problems, which I think was a pretty unique entry point in the broader landscape.

[00:23:21] **Nate:** Yeah, we tried to like take what we learned from everyone else's products and work it in a useful way. But it was very much just the product of like 10, 000 wide explorations.


## [00:23:32] The story behind "browse for me"

[00:23:32] **Ridd:** Can we talk a little bit more about the explorations then? Because you keep bringing us back to this idea that like, there's no shortage of ideas. What can we learn from your own ideation process? Like how are you as a designer generating ideas and identifying the right problems to solve or opportunities to explore?

[00:23:51] **Nate:** That's a good question. I mean, I think to me, I've never been like much of an ideator. Like, I don't think I'm very productive when I, when I like try to make a [00:24:00] bunch of post its or make a big list of ideas. there's two things I do. The first is I just like to try to kind of try to increase my like idea surface area.

[00:24:10] Like I just try to like do a bunch of stuff that I think will help me generate ideas, randomly in the moment. Uh, and so a lot of what I do is just like f\*cking around and doing like random projects, , in the hopes that some of those will like eventually turn into useful and valuable ideas. And so one, big example of that is, I think this was like, maybe in March of last year, I was playing around with the OpenAI API, and I had this idea for, I realized that you could ask it to output HTML, and so I had this idea of like, what if I made a little web browser in SwiftUI on my phone, where I could type in a URL, and I just, rather than fetching it and displaying the HTML, I just asked a model to like, kind of hallucinate.

[00:24:50] the HTML And so you could type in, neat parrots cool website where I sell. knickknacks, , and it would just generate a plausible web [00:25:00] page for it. And I, of course, in the prompt, I was like, you know, make it feel like a GeoCities retro website, use a bunch of marquee tags and stuff like that. And it was this really fun thing where it's like, I built this little parallel web for myself and had a lot of fun doing it.

[00:25:13] And of course I wasn't thinking about like, Oh, this is going to like turn into a browser company product. , but it's funny because then about. Eight months later, we were thinking about this mobile app and I was like thinking about ideas for what to prototype for like, what would be the hook feature and I was like, Hey, that thing where I asked the computer to make a website was kind of cool.

[00:25:31] What if I could ask the computer to make a website, , but I gave it some web data so that it wasn't just making it up., and that's what kind of was the original spark for the idea behind browse for me, , which is our kind of like AI search summary feature where like the early prototypes.

[00:25:46] It was literally making a website and writing its own HTML. And now it doesn't do that. But it's like core idea of like the computer can make you a webpage personalized to exactly what you typed. It came out of that. And so I think one of the best things you can do is just like [00:26:00] follow your own curiosity and play around and like immerse yourself in the space and immerse yourself in what's possible and what's fun.

[00:26:07] What feels good. And then when it comes time to, like, get down to business and, like, build real stuff people want, like, you'll have a lot more ideas.

[00:26:14] **Ridd:** It's interesting that browse for me, which is many people's favorite feature. Now I use it so many times a day. It came out of you knowing what is possible with LLMs and tinkering more like the technical layer rather than exploring UI and Figma.

[00:26:32] **Nate:** Yeah, I really like that. And I've actually been really interested recently in, like, like, what we can do to make that more accessible to more designers. Because, you know, I think I have a Pretty technical background for a designer. And so I was able to like jump into these tools , and really feel it out.

[00:26:48] But there's so much you can do with generative UI and asking LLMs to, to output more than just like walls of text. , I think a lot of what we've been successful with the browser company so far is like, we're pretty good at that. , but there's [00:27:00] not really a good design tool that lets you immerse yourself in it without coding.

[00:27:04] So hopefully soon.

[00:27:05] **Ridd:** Hopefully soon. I'm a big believer. How has your thinking evolved in terms of. The best ways to create interfaces to help users interact with , 

[00:27:16] **Nate:** So I very much buy into this idea that more of our tools should almost feel like e bikes where it's like you are doing the thing and the computer is providing an assist to make you a little bit , more powerful. and so like I'm a big fan of GitHub co pilot and products that feel like that.

[00:27:30] But as I've started, building more of these things, the more I've actually been interested in this idea of anthropomorphizing the tools and that being a useful way to, to interact with them. I think As a profession, I think designers really don't want to anthropomorphize LLMs.

[00:27:45] They want to treat them as, like, machines that generate UI for you. , or like assistants that are specifically like do not have a personality and are like kind of omniscient and just like reflections of the software and it's like, that's great and that's [00:28:00] fine. But I actually think that putting like a name and a face and a set of personality traits on one of these language models actually is a great way to surface like what they do and how they behave and to remind people that they're, they're fallible.

[00:28:14] They're not always right. , they do have quirks. They do have things they're good at and they're bad at. They have biases. Just like, you know, we're not used to like software having biases and like now we have these LLMs which are useful but you have to remember they may not share your values, they may not be right, they may not be trustworthy, they may screw up and I think, you know, putting a, putting a name and a face on it actually really, really helps with 

[00:28:36] **Ridd:** We've kind of been orbiting around this idea of personality and design. And I want to go a little bit deeper. I'm going to try something here. So let's say hypothetically, you are prototyping a new feature. You have something it's functional. You can imagine yourself using it. It solves some kind of a problem or shortcoming in the existing product.

[00:28:56] And now. You are embarking on [00:29:00] this process to inject personality and soul and really make this thing come alive, what's your creative process look like to go from raw utility to something that is delightful


## [00:29:13] Where Nate finds inspiration

[00:29:13] **Nate:** A lot of it just comes down to like going out and finding your own inspiration. So like I have, you know, Figma boards that are just like 10, 000 little things that I've found from across the web that I really enjoy, that I've just collected here and I'm going to try, you know, borrowing inspiration from, or I'll build on the work of other designers on the team.

[00:29:28] **Ridd:** Can you talk a little bit more about your inspiration process? Like, where are you 

[00:29:32] **Nate:** very, 

[00:29:33] **Ridd:** inspiration?

[00:29:33] **Nate:** it's very rough. So these days I will, let's see, I'll go through, sometimes I'll even go through Dribbble, which I know is super old school now. but I'll Google, I'll Google stuff and I'll be like, hey, you know, what, what do, you know, different onboarding flows look like?

[00:29:47] And I'll, I'll go back to, I have a couple apps that I feel like I touch on a lot that I'm very inspired by, like, like CoStar, the astrology app. I just love how it feels like so, so little like other apps. Zenly, which [00:30:00] is. Not around anymore, but it was this incredible location sharing tool that was acquired by Snap.

[00:30:05] And it's like, I feel like I go back to those touchstones a lot and just try to see, like, what I can learn. One I'm very inspired by is, , I'm going to totally forget the name of the person who did this talk, but you've probably seen it, about gaming and adding juice to video games. , how, you know, In every single interaction in a video game, like, you know, there, there's the actual interaction happening and it's being reflected on screen.

[00:30:28] And then there's just like 20 layers of like joy and excitement that happened there. , like, you know, you'll have a sound and you'll have a bounce and a reverb and the screen will light up in a different color and the ball will pop a little bit. , and so just like, I'm very inspired by stuff like that.

[00:30:46] Just like looking at, like, what are the layers of detail? on each of these things and how can I add my own little, like, accrete, like, these layers of detail and fidelity on top of whatever it is I'm building.


## [00:30:57] How Nate collaborates with engineers

[00:30:57] **Ridd:** Okay. Let's go back into technical land [00:31:00] here. So I want to learn a little bit about how you work with engineers on arc. So maybe we could talk about boosts for a second. What did collaboration look like on that project?

[00:31:10] **Nate:** Yeah, Boost was really fun because it was, it was also, like, a very deeply technical project. You know, our idea was we wanted to let people kind of edit the web with guardrails, and without knowing anything about how to code. , , the way it worked in the beginning, actually, was I was working with a designer named Patrick Moberg, who's this incredible prototyper, engineer, designer, and he was basically, like, he just sort of screwed around, uh, in code for, for a couple weeks, trying to figure out, like, what are really good primitives for editing the web, , and so one of the, my favorite things he came up with was this idea of, like, find and replacing colors.

[00:31:44] on a web page, , because like if you're trying to re theme a website, there's so many colors. As a human being, you can't possibly re color every element, but what if you could do like a kind of fuzzy find and replace across the element, the colors on a page? and he figured out how to implement this in a really like [00:32:00] rough, hacky, JavaScript way, where he iterated over all the elements and looked at their colors, and it was not very efficient.

[00:32:05] , and so when we sat down and we wanted to, to actually build this, um, Uh, I sat down with the engineering production team, which was a couple folks, uh, Darren Fisher, who was one of the early folks on Chrome, and then Victoria Kirst, who also worked on Chrome and a bunch of like very deeply technical, parts of the project.

[00:32:23] And I said, Hey, you know, Patrick built this really hacky color replacement thing. Can you figure out how to make it work for real and make it work well? We sat down and Darren like actually went into the Chromium code and we were talking over video call and he was going into the Chromium code and trying to figure out if there was a way where he could do this.

[00:32:41] And he couldn't figure it out. And so eventually he comes back to me and he's like, you know, Nate, we can't actually do this. What if instead you could apply these various color filters. And he came back with this whole other system of like, you know, here's what Chromium will let you do. , and then I spent, I went off on my own and I tried to do a little prototype of like, can I retheme a website using these [00:33:00] controls that Darren has given me.

[00:33:01] , and I was prototyping and building on top of Patrick's stuff. And I came back and I realized I could do it. Uh, and so I went back to Darren and I was like, great, we can do this. , and so he went and went off and implemented it. Meanwhile, he's also implementing all the UI and everything like that. , and so in that particular project, I mean, because it was such like an interdisciplinary thing where we were kind of building a design tool, , but we were doing it like, you know, deeply within the bowels of, of chromium. Um, so it was very much a lot of like me and Darren and Victoria talking back and forth, , pretty frequently and I going off and doing prototypes and handing them code and them telling me.

[00:33:34] This code is not efficient and we can't implement it. , or this won't actually work in these cases. , and me going back and trying to figure out how to do it better and then providing ideas and suggestions. And so it was actually, it was almost like not design hinge collaboration as much as like, you know, they were the engineers in charge of one part.

[00:33:49] And I was kind of like an engineer operating at a different level than them. , we were exchanging code samples and just like mocks and designs and all sorts of artifacts. And it was [00:34:00] very, very kind of ad hoc.

[00:34:01] **Ridd:** How much are you actually working in Figma?

[00:34:03] **Nate:** A decent amount. Typically my process will be, I'll start off like, I can't sketch and draw on paper. I wish I could. 

[00:34:09] If I did that, I would probably spend a lot more time doing that. But, so I'll do wireframes and rough mocks in Figma, and then jump into code to see if we can actually implement them and make them work well, and then jump back into Figma to try to iterate and see what looks good visually.

[00:34:25] , so I would say about, it's about 50 50 right now. For, for interaction questions, I'll do it in code. For visual questions, I'll do it in Figma. When I want to go really wide, I'll do it in Figma. And then I'll write a bunch of little sticky notes on there talking about how the interactions might work. Um, so I'd say it's about 50 50.

[00:34:41] I

[00:34:43] **Ridd:** now that the team has grown, I would imagine you're doing more collaborating with other designers who maybe don't have similar engineering backgrounds. And so I was wondering if maybe you were even being pulled a little bit more into Figma as of late.

[00:34:54] **Nate:** mean, not really. I think that one of the things that we've done really well as a company, back to your point on [00:35:00] like everyone having their own fingerprints, is that a lot of designers on the team have their own way of working. And a lot of engineers on the team have their own way of working.

[00:35:07] And so, you know, often we will do very traditional, like somebody will make a mock and they will hand it off to an engineer and then they will, you know, annotate the implementation in Figma and be like, hey, please change these things. And often somebody will go to an engineer and be like, Hey, I, you know, I trust your product sense to do a first pass on this, do it.

[00:35:25] Let's just talk about it. , All the way up to somebody who is technical, who is a designer, like just going into the code and making the changes because it's a little quicker to do that than to do the back and forth. So it's like, it's very, very fluid. Um, we do handoff the traditional way. We do handoff like in very non traditional ways.

[00:35:42] But I think it's like, and I, the nice thing about being on this team is that everyone's role is super, super fluid.

[00:35:47] **Ridd:** makes me want to ask another question then, because You know, again, this is your first traditional design role. I would imagine you're doing a lots of things for the first time. And now all of a sudden you're surrounded by, I mean, really, really [00:36:00] incredible designers who I guess are all kind of, to an extent, doing things their own way.


## [00:36:05] What Nate has learned from Karla

[00:36:05] **Ridd:** So what's something that you've noticed in the way that another designer is working where you're like, ah, I like that. I'd like to incorporate that into my own practice.

[00:36:12] **Nate:** we have this one designer on the team, Carla Cole, who was previously at, at Facebook and what I've really, really admired about her is the way that she just steps out of like tech whenever she starts a project. Um, so like she will, she, she does a lot of our brand stuff, but also does a lot of our, our product design.

[00:36:31] And she's like the, the best person on our team in terms of like bringing feeling into a product. And the way she does it is like, she will. Find a vision board, or create a vision board of like 10 different like vibes that a product could have. Uh, and then tons of examples across culture, across, you know, movies, across TV, across fashion, across art, of like things that all kind of connect with a particular common thread.

[00:36:57] And then she'll find the way that that common [00:37:00] thread, shows up in software, uh, in a way that's really, really cool. And so like, I aspire to be the person who knows about, you know, fashion and filmmaking and culture and all this stuff. And I'm not, I don't know very much about it, but like that's an area where I'm like very much like that, that to me feels like the right way to do a lot of the stuff is to like forget about tech for a bit and go off and experience the world that people have created.

[00:37:23] **Ridd:** nodding my head in agreement cause I think I have a pretty similar experience where like, I was a more technical design designer. We brought in someone else, Yuan Wang, who was coming from Airbnb, who was like so much more skilled in that area. And I remember the first time she brought in like a mood board and it had like billboards from New York, , subway posters.

[00:37:43] And I'm like, Whoa. I would never have done that, but it ended up influencing this entire visual direction that we went for this project. And I'll never forget that moment of like, wow, that is way outside of my traditional operating box as a designer.

[00:37:58] **Nate:** It's funny to, , to connect [00:38:00] back to AI, it's like I feel like we, we live in this era now where it's like we have technology to do stuff that people in culture have been dreaming about and thinking about and envisioning for years and years and years and it's like, There's, you know, of course there's the movie Her and there's like a million other things.

[00:38:15] , and it's, it's funny because like we have like this enormous backlog of culture that can now be turned into software. And the lessons that they've learned in these invented worlds can be applied back to what we do. 

[00:38:27] **Ridd:** I relate also to your inability to sketch. Like I can't sketch. I never sketch. I can't draw anything. I'm jealous of the people that can,

[00:38:35] but now all of a sudden these generative tools are. Encouraging me to pay more attention basically to art direction because all of a sudden I kind of have the ability to hack art direction in a way that previously I would have been a hundred percent reliant on someone else for,

[00:38:50] **Nate:** Yeah, I haven't, I haven't done a ton of it. , I've always found the like generative art tools kind of like a little bit like, you don't, I don't really feel like I'm in control, , as much as I would like to. , [00:39:00] but, but still very much like I, I would love to go and learn how to, how to draw the, the old fashioned way.

[00:39:06] AI can give me tips on how to do that, it's something I would love.


## [00:39:09] Iterating on the split view

[00:39:09] **Ridd:** Another feature I want to talk about is the split view because man, you iterated on that a lot. So can you give us behind the scenes of the process and how you got to where you are today?

[00:39:20] **Nate:** Yeah, I mean, Splitview was one of the first features that we built in our, like, long journey through the desert trying to find useful browser features to build. , it was one of the first that we built that we actually really, really liked. and it's a pretty obvious feature. I don't think it's, Nothing particularly groundbreaking.

[00:39:36] But once we figured out like, oh, we want to have a split view, uh, we realized that the actual mechanics for how to do a split view are really, really complicated. You can have, you know, a single tab that has two different panes in it. You can have the ability to have two different tabs selected and show them both on screen.

[00:39:53] You could have one tab that's kind of docked as a sidebar and then, you know, freely switch other tabs. And [00:40:00] like, we had this problem of like, we all knew in our heads that we wanted, But we had to fill in the metaphor for how it actually worked and what the edge cases looked like. And so we started with one direction and we used it for a couple months and we were like, this is okay, but it feels really unintuitive.

[00:40:14] and so we tried another direction and we were like, this is great, but I feel like, you know, we, we made a lot of things better and a lot of things worse. , and so finally we said, okay, we have to solve this metaphor thing once and for all. We're literally going to get out and like do like basic designer problem solving.

[00:40:30] We're going to like sketch out all of the use cases that we have and how they would work in each of the like three metaphors that you could use for split view. And then we're going to go and survey people and we're going to be like, how common are each of these use cases? And then we're going to pick which ones we're going to make work really well.

[00:40:48] And which ones we're going to be okay with saying, these aren't going to work great. and then we're just going to implement that in the product. , and so it was like very methodical and very, uh, almost kind of data driven. But I think at the end [00:41:00] of the day, what it enabled us to do is meet the most humans where they were, , and introduce the minimum amount of friction possible.

[00:41:06] And it was like very much like, I feel like we're very intuition driven or feelings driven at browser code. And this is an example of a case where we actually We're able to get outside that and just like get down to brass tacks and be very analytical. And I think it worked out.

[00:41:21] **Ridd:** Yeah, it's interesting to hear the data story, because one of the key phrases I had written down was how Josh said that you all optimize for feelings over numbers, which is so rare. Like you never hear a CEO say that. 


## [00:41:34] Optimizing for numbers vs. feelings

[00:41:34] **Nate:** My take on this has always been like, the numbers are really important to tell you if you're kind of doing, if you're directionally correct, and user research is also very important on the other end to tell you if you're like, kind of, if you're at all building something that resonates with people.

[00:41:50] , But at the end of the day, I think you need a really strong opinion. You need really strong vision. Like what feeling do you want to evoke? What kind of product do you want to bring into the world? And you [00:42:00] can use data and you can use user research to update your mental model of like what the world is like and what people want and what people need and how people feel and what they do.

[00:42:09] But at the end of the day, the decider has to be like the designer and their vision. And that's kind of how we've, we've approached it so far.

[00:42:17] **Ridd:** your journey through the desert, were there other prototypes that you personally really liked that you hope resurface in the future?

[00:42:23] **Nate:** Ah, there were a bunch. , one that I really enjoyed and one like kind of idea that we've, we have a couple ideas that we like have come back to again and again and haven't been able to nail. One of them is, is multiplayer. , we've like always been fascinated with this idea of like, what if there was a multiplayer browser?

[00:42:38] And everyone's like, cool, what if there was a multiplayer browser? And then you're like, okay, well, what would you want your multiplayer browser to do? And they're like, I don't know. Um, and that's kind of where we're at with that. , but then the other one is, is like having a homepage, a home on the internet.

[00:42:52] , this is an idea that has come around again and again, in various products. Um, I think back to like iGoogle when I was a kid, like you'd be able to like set [00:43:00] up your own homepage on Google with widgets and various things. And of course, you know, the home screens and various OSs have like added and removed widgets like 16 times.

[00:43:09] , but I've always been very interested in this idea of a browser that gives you a personal homepage that is built for you with the content, or the media, or just the feeling that you want to feel. , so one of the prototypes we built at the very beginning was this like homepage idea. Where you could customize what you saw when you opened a new tab.

[00:43:29] You could just have a photo, or you could have a clock, or you could have a notepad, or you could like have this huge like dashboard of data with like your emails and your calendar and all of your most recent tabs. , and it felt really cool because it was really personal. , and it was also just like a genuinely new space that you could spend time in and it felt like, you know, the internet kind of has no center of gravity.

[00:43:50] For a lot of people, , and it felt like it kind of centered the internet in a way that you don't really see. So we tried that and we realized that the ideas and the vibe felt really good. [00:44:00] The positioning and the product felt wrong. You know, you shouldn't put it on the new tab page because When you open a new tab, you want a new tab.

[00:44:07] You don't want to be shown a bunch of content. , and so that felt wrong. But the, the like, idea behind it feels right. And I hope at some point we can bring something like that back. Because it felt very special.

[00:44:18] **Ridd:** Before I let you go, I want to ask a few more personal questions. One that I really like to ask a lot of people, and I'm particularly interested in your perspective. What's something that you personally believe about design that you think a lot of other designers might disagree with?

[00:44:33] **Nate:** A lot of like people, In like this era of design, really lionized like, like people like Steve Jobs.

[00:44:39] And it's like, you could, you could think that Steve Jobs made all of the technology that you really loved, but like it was people, there were people on the team, and like they as a company made a decision to not elevate any of those people besides him. , and one of the things that I think that, that BrowserCo, I've been, you know, really fortunate that BrowserCo has done, is we've been really good at letting the individual designers, speak up and have voices and, you know, come on podcasts.

[00:44:59] , [00:45:00] and talk about what we have built, , and like have individual styles for what we built. And like, I can look at something that anyone on the team has created and kind of know who made it, , without even like having, you know, known, being told, like I could just tell, , and I, and I like that. And there's a lot of fields where that's like very, very normal.

[00:45:17] And there's, for some reason in design, it's not. , and so it's not really the like status quo, but it's something that I very much value.

[00:45:25] **Ridd:** For what it's worth, I think a lot of companies are about to copy the style of working and showing the work, because I think you are seeing success for that reason. It's, it's fresh.

[00:45:34] **Nate:** I hope so.


## [00:45:35] Nate's RSS app

[00:45:35] **Ridd:** Can we talk a little bit about feed? Because, you know, I sourced these questions from Twitter and man, it is quite apparent that a lot of people really like your RSS app.

[00:45:45] **Nate:** I mean it's funny, it comes back to, it touches actually on, What I was saying about the homepage earlier, about people, you know, wanting to have a homepage in Arc. , I feel very much like the internet does not have a center of gravity right now. And maybe the browser should add it, or maybe it's another app.

[00:45:59] , [00:46:00] and, you know, over like in the middle of COVID, I was like, I realized that I was like opening Instagram. Many, many times a day and just like kind of mindlessly scrolling and then quitting the app and being like, I don't even know what I just watched. Like, I feel like I, I was just like, kind of like fed slop.

[00:46:15] , it's like, I mean, there's a lot of, there's a lot of great things on Instagram, but I feel like, I feel like I wanted to be a little more in control over what I was seeing. And so I said, well, let me build a news feed for myself that I'm totally in control and I can tweak all the dials and I can control exactly what is put in.

[00:46:32] And I can, you know, mix news through RSS and Twitter with, , you know, flashbacks of memories from my photo library and reminders when it's like contacts, birthdays, all the way up to like flashcards if I want to learn something new. And so the idea was basically like give myself a home on the internet that like.

[00:46:51] Brings me everything new that's happening in a way that I very much feel like I'm in control of my own media diet. So I built the app for myself, put it out there, , [00:47:00] people have been using it, people seem to enjoy it. It's so very much just like a passion project for myself, , but this idea of what if the internet felt a little bit more like Instagram in that you could follow things and you could build up, , a set of the internet that was pushed to you and brought to you each day in a way that you were very much like the boss of is an idea that I think is really, is really interesting. 

[00:47:20] **Ridd:** Yeah. That's, I mean, it's really compelling actually to hear you talk about it. last question before you go, you're in this first design role. Honestly, designing on a pretty big stage with a lot of really talented people on a product that so many people adore when you reflect on your own journey over the last few years, what's a way that you think you've grown as a designer while working at ARC?

[00:47:43] **Nate:** The first one I think is realizing that feeling does not just belong in apps like Snap. It belongs in a browser and even like in the most boring things like forms. , I've learned a lot about the value of really simple metaphors. I think early on as a designer, I was very much like trying to [00:48:00] come up with like the perfect system for everything.

[00:48:02] , And then I later realized that actually, no, you shouldn't try to come up with the perfect system for people. You should try to build really simple tools that people can understand and wield, based on their own judgment for them to do whatever it is they need to do. It's really easy to want to like think really hard about something and really intellectualize something, but it's often much better to just kind of wade in and start doing something. , I think finally I think that one of the bigger lessons I've learned is that like, , just kind of start doing things.

[00:48:29] , get your, get your body moving, get your, get your pencils, your pixels flowing, get your cursor moving. And that's generally the way forward. . Don't fret. , just sketch.

[00:48:38] **Ridd:** I love it. I love ending on weighed in as a challenge for anyone listening. Who's kind of just had this thing that they're considering, but haven't started. Like it's just, just start. I think it's

[00:48:48] **Nate:** Yeah. Also take the stupidest idea you can think of for a personal website and make that.

[00:48:52] **Ridd:** yes. Oh my gosh. Thank you. I almost forgot. I will put it in the show notes. If you haven't been on Nate's personal site, you have to [00:49:00] check it out.

[00:49:00] It is amazing. Easily the most unique portfolio that I've seen on the internet and definitely will extend the box of what you think of when you think of a personal website. So we will definitely put that in the show notes. Nate, this has been amazing, man. It's so great to hear your journey. Happy for you.

[00:49:17] You can even just hear in the way that you're talking that you're having a lot of fun. So I'm excited to see where you take this.

[00:49:23] **Nate:** Yeah, wonderful chatting. 

