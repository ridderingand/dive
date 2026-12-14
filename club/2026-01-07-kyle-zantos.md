---
schema: 1
ip: dive-club
show: club
type: transcript
youtube_id: HcLz3ikw-n0
slug: 2026-01-07-kyle-zantos
source_type: descript
source: https://web.descript.com/c95b8a20-39c0-4e28-a449-def92c3c4cae/9c546 (project "Kyle Zantos II" in Deep Dives/Winter 2025, composition "Kyle Zantos II" 9c546aea-2a54-467d-8162-bb106ac3f6fa)
guest: Kyle Zantos
host: Ridd
title: "Designer's toolkit for Claude Code"
published: 2026-01-07
duration_min: 44
generated: 2026-12-14
generator: dive-club-ideas
---

Speaker labels in Descript are diarization labels, not names, and are kept verbatim here. **Speaker 3 = Kyle Zantos (guest)**: he opens "you know, last time I was on here we were talking about warp", and Ridd addresses him "Kyle, for coming on" at 00:43:43. **Speaker 5 = Ridd (host)**. **Speaker 2** ("Mm-hmm." at 00:10:12 and 00:29:56, "Hmm." at 00:14:25) and **Speaker 6** ("it's so cool." at 00:08:51, "how" at 00:10:04) are brief backchannels, most likely Ridd's, but the speaker is not certain. ASR spellings are NOT corrected here (see the digest for name-slip flags; e.g. "cloud code"/"Quad code" for Claude Code, "Jaka"/"Jacob"/"Jakob" for Jakub, "leave a" for Leva). Markdown export 2026-12-14 via the Descript connector (export_transcript: format markdown, speaker labels on speaker change, markers on, timecodes on paragraphs / speakers / markers + every 60 s).

Composition choice: the project "Kyle Zantos II" (`c95b8a20-39c0-4e28-a449-def92c3c4cae`, Deep Dives/Winter 2025, created 2026-01-05) is the January 2026 toolkit episode. This export is its main composition **"Kyle Zantos II"** (9c546aea-2a54-467d-8162-bb106ac3f6fa, 43:49 = 2,629.4 s; the export runs 00:00:00-00:43:47 and ends on Kyle's "For sure. Thanks for having me, man."). Its eight Descript markers ("Tinkering with Cursor's new updates" … "Kyle's personal system for learning") match the eight post-intro YouTube chapters exactly, in order, and it opens with Kyle's reference to his previous appearance ("last time I was on here we were talking about warp"). The unused Fall 2025 project "Kyle Zantos" (ded389c1) was not used, and the catalog's 2026-08-11 Kyle Zantos episode comes from "Kyle Zantos (2)". Not ambiguous: the chapter match and the Granola note "Editing Kyle Zantos pt 2" (2026-01-06) confirm this is the Jan 2026 episode.

Timecodes are Descript edit-time; **YouTube = Descript + offset**, measured by matching unique 6-word windows starting at Descript paragraph timestamps against yt-dlp auto-captions (en-orig), then confirmed with spot checks. All three offsets are **confirmed** against captions. Offsets: **+1:26** (00:00:00 through 00:02:52; spot checks: "you know, last time I was on here" at D 00:00:00 = YT 01:25.9; "so I think it does matter" at D 00:02:52 = YT 04:18.4; the YouTube chapter "Tinkering with Cursor's new updates" at 1:26) / **+2:48** (00:03:09 through 00:21:48, after the Granola and Lovable ads; spot checks: "is it enough though for you" at D 00:03:09 = YT 05:56.7; D 00:21:48 = YT 24:35.9; 61 paragraph matches have median +2:48.5) / **+3:30** (from 00:22:09 to the end, after the Inflight ad; spot checks: "I find it really encouraging again" at D 00:22:09 = YT 25:38.6; "So I appreciate you as always" at D 00:43:43 = YT 47:13.0). One single-window outlier at D 00:32:05 (+3:34.0) sits inside the last segment.

YouTube-only inserts (not in this transcript): (1) the cold open montage (Ridd's "My goal for 2026 is to fully transition into a builder with AI…", Kyle's "Everybody's going to start having their own workbench…", "Claude code is just cla[ude] computer") plus Ridd's welcome introducing "Kyle Zantos, who's leading the new UX Tools Labs", YT 00:00-01:26; (2) Ridd's Granola read and Lovable connectors read, about YT 04:32-05:56, spliced between D 00:02:52 and D 00:03:09; (3) Ridd's Inflight ad ("So I'm building the product I've always wanted and it's called Inflight"), about YT 24:54-25:38, spliced between D 00:21:48 and D 00:22:09; (4) Ridd's "my stack" end card, YT 47:16 onward. The YouTube video is 48:03 (2,883 s). Remap individual quotes against the captions before any public clip list.


## [00:00:00] Tinkering with Cursor's new updates

[00:00:00] **Speaker 3:** you know, last time I was on here we were talking about warp and using cloud code inside of Warp and stuff. And that is still a great way to go, but. Cursor, they have an in-app browser, which is cool. what they added recently was this visual editor, and this got a lot of people talking.

[00:00:20] There was a big debate about it. that was spawned essentially from cursor's positioning, was like, Hey, look at all these tools. Aren't these familiar to you? as a Figma user, and isn't it cool that we have these, there shouldn't really be a, divide essentially between like design and engineering and stuff.

[00:00:38] And so I, I started experimenting with it we didn't just get Figma. But for code, that's still not, still not happening. But when you're doing tweaks and stuff and want to just play with like spacing or arrangements or something like that, it's a pretty easy win because this is an app, uh, that I made for my friends and I, we've had a [00:01:00] longstanding NFL pick them pool.

[00:01:02] We used to use Excel spreadsheets and then we were using the Yahoo Fantasy app, this year they were like, could you maybe make one for us?

[00:01:11] And I said, why don't we try? So I did , and we've used it all season and it's great.

[00:01:16] But I might want to tweak like this has some extra padding that seems unnecessary. I might not know the exact value that I want to change, for that. So it's nice to just be able to do subtle tweaks, kind of go like, yeah, that's a little better. Maybe I could like, bring it in a little bit. Okay, okay. You know, so I can, I can do little tweaks like that. Um, like that's terrible.

[00:01:49] **Speaker 5:** That was terrible, but also really cool to be able to do that in the ui.

[00:01:53] **Speaker 3:** Exactly. So it's bad, uh, bad design decision, but nice to [00:02:00] just throw it in there and see it immediately. Right. And so it's, it's keeping you out of the prompt loop that I think designers can get stuck in or annoyed by, self included. And it lets you play and experiment quickly, right? And then once you dial those in and you can go like, as nerdy and as engineer deep as you want in here, you know, with both the design and the CSS.

[00:02:23] and then you just hit apply over here to have the, the cursor agent. So I still don't even pay for cursor right now. It just still isn't my, like, desired ai. but from an inner foot face standpoint, I'm using cloud code in a regular terminal in here, in Cursor again, and I'm using the crap out of the, the in-app browser and the visual editor to just kind of imagine, tweak, experiment and get it in, in real time.

[00:02:52] So I think it does matter to designers from that. Let me do some, some tweaking and some kind of [00:03:00] experimentation, but it's not. Oh, this isn't the full, like Figma is dead and vectors are dead moment if there ever will be.

[00:03:09] **Speaker 5:** Is it enough, though, for you to confidently say to a designer who hasn't adopted any of these tools yet? Hey, cursor probably is that first real code editing tool working with production. ' cause it's kind of, at least for me, like I'm in Warp right now. Like I left Cursor to. Use Warp with Claude Code.

[00:03:29] And now I'm looking at this like, man, I got some fomo. I'm not gonna

[00:03:32] **Speaker 3:** Yeah. you probably should have FOMO because it's pretty convenient. There are other ways to do this kind of, but as an entryway cursor as an app, like even on the free plan. You know what, this is the other reason that I'd say it is a good.

[00:03:48] This is my tool for using cloud code and, and other CLI as a designer starting out. This is the other reason that I'd say that,

[00:03:56] there is something to be said. I still like spinning up, [00:04:00] cloud code or, or Droid or Codex or whatever in the CII think it works the best, but from a stuff can be scary standpoint. the cloud code extension, it's the VS. Code extensions, which again, codex factory and Cloud code all have, those are all the CLI based, AI agents that I use for coding. they have these, Interfaces essentially, via these extensions that might feel a little bit more friendly to designers that are getting started.

[00:04:29] And you can do all the same stuff, and you just get it in a layout that is a little bit more friendly, uh, for folks that are still a little bit scared of the terminal. Plus the other thing is that, you know, if you have a bunch of texts and stuff in the terminal, you can only use your keyboard to navigate.

[00:04:45] in here I can

[00:04:48] **Speaker 5:** it's a big deal actually.

[00:04:49] **Speaker 3:** And, and so amazingly that's kind of a huge deal.

[00:04:53] even, I still go back and forth. Like, I kind of feel like, like even certain plugins or [00:05:00] workflows still have a few things that only work well. Or do what it's supposed to do in the, in the true terminal CLI version as opposed to the extension.

[00:05:10] But if you're starting out, I think that it's perfectly fine to use the extensions and give yourself a more friendly UI for a, for a designer to get used to.

[00:05:18] **Speaker 5:** Okay. So I want to keep tapping into your perspective as somebody who is a serial tinkerer and you're always like playing with different workflows and trying these tools and you're just learning a lot that I think designers can benefit from. So I kind of asked you to come to the table with just some of these little experiments and lessons and insights.

[00:05:38] And really the goal, at least for me, is to try to help designers who maybe feel a little bit overwhelmed by the amount of stuff going on, stay up to date with what actually matters, and come out of this with some practical tactics that they can immediately start incorporating into their own workflows.

[00:05:56] So given that, what are some of the things that [00:06:00] you've been adding to your own toolkit lately?

[00:06:02] **Speaker 3:** Yeah. And I gotta be honest too, like I play around with tools. I tinker a good amount, but I've figured out how to limit myself better, and that's been important because. I really, I'm, I'm skill building right now. so much of my time is spent trying to fill gaps that I have in my knowledge to become closer and closer to being able to call myself a design engineer, you know, exploring micro animations and things like that.

[00:06:33] And just learning code things in general, right? So like, there's so many tools and we're gonna be in a tool explosion right now. So there's a lot that you can ignore. the stuff that I have today is more, 'cause I tried to not be uber specific about this tool and this tool and this tool and more like a, a philosophy and approach in a way that if you kind of are thinking this way, you can just keep [00:07:00] applying it to your set of tools.

[00:07:02] 'cause I think everybody's gonna start having their own. Workbench and that, and that wall of tools at the workbench is gonna be a little bit different for everyone, and that's fine. you can spend too much time getting to like what exactly is the right setup. one of those things, is something that's come up on your show a few times recently from, um, MDS, a little bit further back.

[00:07:26] Nick Patterson was mentioning they're doing this and you're, you're starting to see this a lot more around, but if, if you haven't started doing this, I really recommend it, which is make a playground for yourself whenever you have something in your mind that you want to execute in your design and you can't find the existing version of it.


## [00:07:48] Building an audio animation tool

[00:07:48] **Speaker 3:** For my personal site that I am slowly but surely actually building. , I have this like, you know, this kind of retro, futuristic world that I've been building and like AI [00:08:00] imagery and video and stuff. it's sort of a little nod of like this, this alien material that's arrived that I'm exploring.

[00:08:08] Um, and so, so I have this hover video, right? And I wanted to put some music to it. And I finally found like the, the, I found an old sample chop that I did that, that I thought would work nicely with it. but I couldn't find, so you see how I have like my sort of ghosted buttons over here? I, I knew I wanted to put the wave form, like sound on, sound off thing, probably in the bottom right, but I couldn't find an animated, like, version of it that I liked.

[00:08:40] And so I just ended up building a studio basically that gave me a bunch of options to play around with. so this, I can actually try this.

[00:08:51] **Speaker 6:** it's so cool.

[00:08:51] **Speaker 3:** So then once I find my active state in my muted state that feel good to me, I can just grab this code and then bring it in and [00:09:00] tell claw code. This is the functionality that I want tied to , my waveform component, and this is the design and behavior that I want. , And so like this is something that once I, there's a few things I need to tweak, but like I'll just go put this out publicly and other people can play around in here too, and, get their own version and, and just paste that in, right?

[00:09:21] Like, I built in these different effects. This is all, you know, trying to fit with my sort of like imaginary, retro, futuristic world thing. But it's just, it's, it's fun. It's useful. I've already built all this out so you know, what I can do now is not make this limited to just waveforms. I can keep all these effects, right?

[00:09:41] 'cause I might want to use more of these, in other places in my personal site while I'm doing this sort of, branding, world building thing. I could just bring in other icons or even honestly, I could make it accept images and stuff

[00:09:52] **Speaker 5:** Yeah, you could do almost anything.

[00:09:54] **Speaker 3:** Yeah. Like I, another thing that I made for the same reason was a, a, a hologram projector.

[00:09:59] that I can [00:10:00] upload videos into and, and displays in a cool, interesting 3D way.

[00:10:04] **Speaker 6:** how 

[00:10:05] **Speaker 5:** are you coming up with some of the language, even for these different types of prompts? Because I'm looking at these effects. They're beautiful.

[00:10:12] **Speaker 2:** Mm-hmm.

[00:10:12] **Speaker 5:** I have no idea how to describe some of these things, and so I, I can feel myself wanting to recreate it, and yet I'm like, oh gosh, that, blinking cursor feels a little bit more intimidating than normal when I'm trying to describe things that I have no language for.

[00:10:26] So how'd you even get to a place like this?

[00:10:29] **Speaker 3:** there's kind of, there's two answers to that in my mind. One is. learn the language of code and the sort of like typical developer nomenclature for it too. So you can learn descriptor adjectives that you see like other devs using to describe certain things because the likelihood that the LLMs were trained on some of those words and stuff as the translations for in natural language, we're calling this effect, glitchy [00:11:00] CRT scan lines and it knows the code translation of that.

[00:11:05] Right? So, that's one version of that answer. The other version of that answer is something I've started doing a lot more recently, which just go,


## [00:11:17] Using external inspiration inside of Claude

[00:11:17] **Speaker 3:** if you find a source of something you think is really cool, tell Claude Code to go figure out how to do it and then you can learn it as a skill or just apply it to that app right away, you know, whatever.

[00:11:30] So case in point, I saw, a tweet from, uh, James McDonald referencing this, multi-layered shadow technique, and I clicked through it and I just looked briefly at it and I was like, oh my God, this speaks to me.

[00:11:46] It is like subtlety that is obvious if you know, to look, and it's sort of one of those like before afters. basically the idea is instead of literally applying a [00:12:00] border on your shape or your container or something, instead put on a few layers, in his case, he usually references three, three different shadows that are layered with different opacities and spreads and values and stuff, and they create.

[00:12:18] A border effect, but it's so much more subtle and it feels so much more elevated, figuratively and literally. the aesthetic, I just, I love, so like I did it to, a mobile app that, uh, a set of games that I built for my son who's a toddler. And these are all like games that help him learn, um, you know, numbers and letters and sounds.

[00:12:42] He, uh, like me, actually, I feel like he's surpassed me in his NFL fandom. he's obsessed. he can do all 32 of these no problem. but just like, look, look at how nice these borders are. And I just, I just, I just told Claude code while I [00:13:00] was in this, repo I dropped in this, uh, URL and I said, this technique is awesome.

[00:13:07] I want it applied to our components. Go do that. And it literally just went, looked at it, figured out the technique, ripped the snippets, and then applied it to, to my design. I even kind of started to experiment. Like you can see I contained the app in a, you know, phone like container while you view it on desktop. And so even there, like these are three layers to create that border effect. But if you want a stronger border effect, I was like, okay, take the same theory but make it stronger.

[00:13:38] Maybe do like five layers. That's how I got a differentiation in this phone container border effect that feels different than this one. So you can take the theory of, hey, some layers of different values of shadows to make hybrid border slash border and elevation effect. [00:14:00] but then you can just keep, again, with the same philosophy, which Claude code is kind of like hip to now that I fed it, that URL, we could keep extrapolating it and using it differently in different places.

[00:14:11] Again, for example, these buttons have, I think four layers instead of three. And so it's that slight differentiation.

[00:14:19] **Speaker 5:** I'm chuckling to myself because I did the exact same thing with Derrick Brigg's tweet

[00:14:25] **Speaker 2:** Hmm.

[00:14:26] **Speaker 5:** when he was working on campsite. And I know that him and James have collaborated on that technique as well. And so it's like definitely a through line, but I took a full tweet thread and an image and I fed it to Claude code while I was working on the in-flight UI kit.

[00:14:40] And I was like, don't copy this as exactly, scan through it and figure out like where are the nice easy wins based off of this tweet thread? 'cause I wanna steal some of the best parts of this style. And it just worked. And to this day, my buttons look so much better in code than they do in Figma because I haven't taken the time to go through and do all the [00:15:00] shadows and the negative spreads and I probably never will.

[00:15:02] **Speaker 3:** Yeah, that's totally fair. I was so excited by doing this and how well it worked. I had done this before, but it, it just really came through for me on this and, and I started exploring Jakob's articles more and realized again from this sort of like, we're talking about theory right now, right?

[00:15:18] Like it's literal, but it's also philosophy and approach and theoretical and stuff. And, , one of the other people. That, I mean, since the beginning of me getting, starting to explore coding and designing and code and stuff, Jay Tompkins is, you know, one of the top people that I've been aware of, he's just so clever with what he does, but he's so, minimalistic in the actual code.

[00:15:43] He's so surgical with how he uses everything and everything has a purpose. And it's also slim. It's like, it's such a, it's such an admirable philosophy, right? And so to pull the thread further of, essentially [00:16:00] referencing slash stealing, uh, but referencing really great designers, both literal applications of techniques and philosophy, I sent Claude code on a mission to create a new skill and agent that embody the philosophies and the techniques of Jakob and Jay.


## [00:16:21] Creating a design engineering skill in Claude

[00:16:21] **Speaker 3:** So what I did was I really like using, the compound engineering plugin for cloud code that is in the every marketplace, created by Kirin Clawson. It's a really powerful plugin. It can be overkill, I think, for some folks, but it's actually quite a bit more approachable and easy to use than you might think at first.

[00:16:43] But regardless, it has, it has a skill that sets you up really well for creating skills for yourself of, of your own. And so I used that skill that it has, and I said, I love these guys. I, I pulled together probably like [00:17:00] 15 to 20 code pens and some like tweets from Jay scan through all all of Jacob's site scan through these, you know, collection of, of J'S code pens.

[00:17:11] Look through what's happening in there, gather what's useful from there from a literal sense. And also process this philosophically I want a skill that can do that well. So how should I do that? And basically what it said was. We're gonna make an agent that uses a skill that has a bunch of reference points.

[00:17:29] basically I used them to make a, like visual design interaction design auditor that is invoked with this skill basically. And that launches the custom Claude code subagent. So now what I can do I think I actually did this on, on the lunar lander game recreation that we will we'll see later.

[00:17:51] I had it where it was, and then I sent the agent go do a, audit on all the visual and interaction design of [00:18:00] this app. this is the, the literal skill.md. It has these other pieces of the agents like knowledge base that are helping guide it through the audit.

[00:18:13] **Speaker 5:** This is so good. I'm really under utilizing skills is what I'm realizing. Just looking at this.

[00:18:19] **Speaker 3:** dude, I gotta tell you, like the skills thing, I still kind of struggle with it. I, I get it now mo mostly because of creating this, subagent skills, are they that different? I, I feel like I could do what skills can do with subagents and so honestly the easiest way for me to get past that was to use the compounding engineering plugins, create a new skill skill.

[00:18:45] To build this out for me because I, I wouldn't have known to go this multilayered, but I can tell you that having used it, I understand now why layering like this and having both the skill, these [00:19:00] other docs and the agent all referencing each other and stuff, uh, makes a lot of sense. But yeah, I, I send this out.

[00:19:08] It gives me an audit and recommendations of what I could change to make it feel better from the collective philosophy that Claude Code kind of amalgamated about what it observed from Jay and from Jakob's stuff that I sent it to, to learn about.

[00:19:27] **Speaker 5:** it's so good. I mean, I'm already so glad that we're doing this episode because this is incredibly practical for me because I've been doing this manually. For me, I, I look at those guys. I look at Emil Kowalski's, I look at a lot of his stuff. So the amount of times that I've fed tweet threads or articles or snippets of his course into cloud code, and then basically was just like, Hey, just read this and try to find things that we can do better.

[00:19:51] I've done that so manually, at least 25 times, and I never thought of investing into a system like this, [00:20:00] but it makes so much sense, and it's such an easy way to elevate what I'm able to bring to the table as somebody who's a designer who's like tinkering in code, but definitely not a design engineer yet.

[00:20:10] **Speaker 3:** that's what I loved about. A, using the compound engineering skill to make this skill for me finally made me make sense of all of it more. So, again, heavily recommend all this stuff is free, which is mind blowing

[00:20:24] **Speaker 5:** We will put that in the show notes too for someone who's listening. 'cause I also haven't been there yet, so I will be clicking that link later as well.

[00:20:30] **Speaker 3:** he should have an, a whole episode about compounding engineering. 'cause it as a philosophy is really powerful. I'm trying to work it in more and more to my stuff. what I really loved about it too is that now that I have this agent and this skill and this whole like folder I can add to it. So I did this not as like, this is my end all, be all of my guys, and this is it. It was just like, I know I really like these guys. Let's see if we can do this and make it work.

[00:20:55] And it, and it does. So now I can collect more and just [00:21:00] be like, Hey, I want to iterate on this skill and agent and this whole situation. Here's a bunch more links of stuff I like.

[00:21:07] **Speaker 5:** So

[00:21:07] **Speaker 3:** Reassess and add it in and just like, like, and, and it's cool 'cause you can kind of make it, think about it again, so you already had these kind of, these two perspectives from Jaka and, and Jay.

[00:21:19] let's add in a meals with like 20 links or something, right? as opposed to now add Emil's perspective. You could almost like think about everything together now. So yes, we'll have Jay's perspective, Jakob's and Emils, but now think about like, tell Claude code to zoom out yet again, back to the source material and think about what the general philosophy becomes with the three layers of perspective instead of the two.

[00:21:48] And so instead of just adding one layer to the cake. You're changing the whole construction of the cake when you add this other ingredient into, or you can if you want to. And in [00:22:00] my mind, that's where I want to go. 'cause then it's refining more and more this amalgamation of techniques and philosophies and stuff that I find really compelling.

[00:22:09] **Speaker 5:** I find it really encouraging. Again, as someone who I, I kind of want to be more of a design engineer, you know, all day. Today I have not really made that much in Figma. I've mostly been in cloud code because I'm iterating on something that I already designed in Figma and had built with an engineer. So. I want to, I wanna grow that muscle, right?

[00:22:27] Like I wanna be more of a design engineer. I have no interest in really getting into the intricacies of syntax. I do think I have decent taste, you know? And honestly, I think you kind of do too. Like we're obviously looking at the same types of people for inspiration. Those are who I would consider the best of the best, for sure.

[00:22:43] This creates that very clear, tangible mechanic that I can use to act on my taste, right? It's like, I know this is good and now I can actually use it, instead of just pointing at it and saying that it's good. What a fun [00:23:00] set of next steps. I'm really excited about this.

[00:23:02] **Speaker 3:** the amount of just amazing, like lessons and knowledge out there for free is, is staggering. so finding ways to actually leverage that, it's that like AI doing that 10 x thing, that you have to start thinking that way to get the full 10 x out of the potential of the 10 x.

[00:23:22] Otherwise you could end up at like two still, which is, uh, great still, but you gotta start thinking in that Systematizing collecting. Now you can get big bloat too and end up like with nothing usable. Also, like don't, don't create one skill that is every designer you've ever thought was cool, you know, like, don't do that.

[00:23:42] cause that'll be useless. Like you do, you do wanna be somewhat surgical and intentional and stuff. And as I go along, like when I use this skill and stuff, more it can be overly conservative on, how obvious the effect should be because it has that subtlety influence [00:24:00] from processing Jay and Jakob's stuff.

[00:24:02] But like, I don't always want everything to be super subtle. Sometimes you want it to be like big but done in a, reasonable, tasteful way. Right? So I might say at some point, take it out of our general philosophy that like everything needs to be subtle, change it more to. Is this the type of animation that might be something you want the user to kind of grab onto?

[00:24:25] Or is this a little tasty, a little background for the, if you know, you know, crowd that should take that, that really subtle approach to it. Right. And so you can just keep iterating, create the thing, and then over time give it your feedback of your taste of what to do with the taste. It sort of ingested from these reference points.

[00:24:48] **Speaker 5:** Let's keep the train moving in here. What are some of the other things that you think more designers can have in their toolkit for 2026?

[00:24:55] **Speaker 3:** Yeah. So aside, from making your own like full tool [00:25:00] studio thing, that has the parameters and stuff. and I know you were saying you just were doing this yesterday. and I had seen this before, but it was a, a conversation I had with Will King, shout out Will.

[00:25:11] He just was like, dude, this is such an easy win. 'cause honestly what I was talking to him about was how do I become more of a design engineer than just a designer that's learning some code? And one of the things he said is like, dude, this easy win. Is bring in this control panel. The one that I'm using is called Leva.


## [00:25:33] Using Leva control panels

[00:25:33] **Speaker 3:** That's LEVA. another popular one I think is Tweak Pain, but Leva, uh, seems to just work really well with Next Js and React and all those things. And you can just tell Quad Code. I want you to incorporate a leva control panel and literally every parameter on here is up to you. It needs to go set it up for you and, and assign variables and things like that.

[00:25:58] But it gives [00:26:00] you the, the, you know, again, what designers feel like they can be missing when they're designing code is nailing those details, especially in like interaction design and stuff. so this is, this is also for my personal site. This is gonna be like a, throwaway is kind of the wrong word, but kind of, I'm just gonna house this in this little like, retro futuristic like tablet thing that I've made.

[00:26:19] it's a game. I recreated the lunar lander game. It was my dad's favorite game way back in the day. And when we were young, like killing time in the car or something, he was, my dad was an early adopter, so he was like a, a palm pilot person and, and they had the lunar lander game and we, we would totally just, sink 45 minutes into that with the, with the stylus and everything, you know. So I went and was like, oh, this fits thematically. And it's kind of a nod to my dad and my past and stuff. And I'm just making this as a little like bonus Easter egg in my personal site. but it's fully functional. Like all of this is real. so I've got the, [00:27:00] rocket here and I've got the lander.

[00:27:02] eventually santos.co. Will will have the fruition of all. You've seen some of the other images I've shown you, some of the visual language of that I've been creating around this imaginary world that now also have to incorporate my son into, because he saw me working with it for mine, uh, he's three and a half and he was like, can I see myself in space too?

[00:27:26] And I was like, yeah, gimme, gimme a little bit. , I've basically become a creative studio for my toddler. That's straight up. What's, what's happening now? I, I make

[00:27:36] **Speaker 5:** the best way to learn.

[00:27:37] **Speaker 3:** of I tru. Truly though, truly it is building for yourself and the people immediately in your orbit is how I've learned almost everything about.

[00:27:49] Coding and building and doing all that stuff. , So if you notice here, I've got these corners sitting on all of the cards and the hover state [00:28:00] draws them from the corner to the middle. So they start from each corner and they animate to meet in the middle. Now, I might want that to be a little bit snappier.

[00:28:19] So I made the transition shorter or a little bit more luxurious. And there's that last, like, it, it kind of joins the initial line and then there's a following that's like the edge tracer that comes after it.

[00:28:34] So the triggering of when that secondary. Tracer comes in. I can, I can tweak here. 

[00:28:41] **Speaker 5:** What does it take to spin up Leva like this? Because I actually haven't used this. I've, anytime I need a control, I actually like just custom build it. But this is way better than anything. I've vibe coded quickly.

[00:28:52] **Speaker 3:** no. seriously, like nothing. Like just tell, tell Claude code. I want to use leave. This is the stuff I wanna be able to [00:29:00] control. Make a plan.

[00:29:01] **Speaker 5:** Geez, man, I've been doing this all wrong.

[00:29:03] **Speaker 3:** this is why we do this. and again, yeah, shout out, shout out will for, reminding me of this, like, I just, I'd seen some folks do it before, but reminding me of just the incredible power of it with total simplicity.

[00:29:15] For your coding agents to set up for you, and you can tell it in your human terms. Like, I even, you know, described in natural language how I wanted these corners to exist and draw themselves to each other on hover. That was on natural language. So even when it came to getting the controls around it, I still was just like, I want it to be able to tweak stuff around that effect. Like that. It, it's, you know, it's like not even, it's not even that much more detailed than that. You could just say all the things around the hover states for the cards in the level selector

[00:29:49] **Speaker 5:** that's what I did yesterday. I, I had a pulsing like animation for an idle stake because I was trying to communicate that you can slide something.

[00:29:56] **Speaker 2:** Mm-hmm.

[00:29:57] **Speaker 5:** And I just knew, I knew I needed some movement, but I had no [00:30:00] idea like, should I use react motion? What kind of easing curve or spring? Like, I just didn't even know.

[00:30:05] So I kind of just had to throw something and then my prompt was, and give me knobs for all of the relevant controls that I might want. Like I didn't even know what they could be. And it worked. It worked. It wasn't as good as this. I should totally use LE next time, but it's

[00:30:20] **Speaker 3:** but it's, but it's still that simple too. it's basically what you did, but to make it a little better, you just need to know Oh yeah. The leave a control panel,

[00:30:28] which is awesome. And this is again, where it's just like collect those knowledge chunks as you're on Twitter and as you're on the web and like, be careful of amassing too much that you'll never use, but stuff that you find that's like, oh my God, that's a like no brainer.

[00:30:43] Another thing that you could do. specifically for cloud code, you can go into your global user settings. So I could open up a cloud code session, be like, Hey, put in my global, Claude MD essentially. So that's known to Claude Code In any project or session you do. Whenever I say [00:31:00] give me controls to tweak something about ui, when I say that you should know to go grab the leva component, bring it into our app, and ask many clarifying questions you have about exactly what things, even from a natural language perspective, I wanna be able to tweak with in, in the control panel so it sets up the right parameters.


## [00:31:25] The strategy for your global Claude guideline file

[00:31:25] **Speaker 5:** Okay. Let's dig into that for a second, because this is another area that I know that I'm under utilizing. So are there other easy wins or no-brainers that you think designers should do to invest in that top level Claude MD file? 

[00:31:39] **Speaker 3:** Globally, be slim. Only put stuff in your global one that is like truly universal to what you use Quad code for in general too. Even at your project level, Claude, md, it's tempting to use it as your tome, [00:32:00] like your journal of everything that you do to your app and how everything works and all that.

[00:32:05] That becomes inefficient because cla.md and Agents md, if you're using, um, factory droid or Codex, they're per persistent memory. So there's plenty of stuff that Claude Code doesn't need to know all of the time, even if it's critical about your app. Like if I'm messing with UI stuff in my, in my NFL pick app, I don't really need it to know everything about what the API is doing while I'm working on something on the front end.

[00:32:36] And if, and having that in there bloats, its context making, it's memory worse. So in general, what I found is be slimmer on your cloud MDs, both global and local project level. And even further, you can make Claude MD files. In individual sub directories [00:33:00] that just pertain to your documentation or your backend stuff.

[00:33:04] Or your components and stuff. So being a bit more surgical about that is really helpful for, I know I wanna work around the, the components and make our tokens and our design system more robust and stuff. And then you can have that Cloud MD for just that. But then it's not staying in its persistent memory for like, if you're working at the top level and working on the whole app in general.

[00:33:25] the reason this is a hard one to answer definitively is because go look on Twitter, YouTube, Google, whatever, and the philosophies around this stuff is a huge spectrum, right?

[00:33:37] And I've spent so much time previously reading and following everyone's advice of, set up your things this way. Do your flow exactly this way. Use this new MCP that does this and this and, and you can learn from that. And there, I'm not poo-pooing that entirely, but what I did find was it's easy to get caught up 'cause that stuff [00:34:00] changes so fast.

[00:34:01] Like the recommendations from four months ago almost certainly are not ones you should follow today if it was made literally four months ago, unless it's a philosophical thing. And that's where I'm like, learn the philosophy and the approach and the ethos of all of this more than the literal way to direct your AI to be better because.

[00:34:27] They level up themselves so often. I can't tell you how many times I've built little tools for myself in the past. More in my, my earlier days, GLY CLO code itself just like sent out as an update like two months later that I sunk, you know, 20 hours into making this little tool.

[00:34:44] And it's just like, yeah, that's not necessary. and keep in mind that all of these people, they're content creators. they get views from 10 x your cloud code production by doing these three things, right? they're not the authority on all this. They, there's still plenty to learn.

[00:34:59] I'm not, [00:35:00] again, I'm not. out on all of this entirely, but I think you're better off understanding the philosophy and the theory of most of this, figuring out how to implement it. Sometimes experimenting, you know, again, that compound engineering plugin is one of those things that I'd say that's one of 'em that's like, no, do, do, try that, but you also just download the plugin and kinda learn how to do the slash uh, plan slash workflow slash review.

[00:35:24] but it's not a whole big setup that you see that has 10 steps on a YouTube video or something. it's kind of a vague answer for like what to put in there and what not to

[00:35:32] **Speaker 5:** , I respect the answer a lot actually. And you've made

[00:35:35] **Speaker 3:** there's no great answer.

[00:35:37] **Speaker 5:** that. Yeah. You, that's, and, and, and the reality is we're filming this video. It's going to be very helpful. And even though you're making a point of staying at a philosophical level, certain things are going to be outdated.

[00:35:48] You know,

[00:35:49] **Speaker 3:** This is not evergreen content.

[00:35:50] **Speaker 5:** yeah. It's just they keep leap froing each other. And so, especially as designers who are. not as technical. And at least for myself, if I get a piece of advice, [00:36:00] I, I kind of follow it to the letter because I don't have the first principles knowledge to deviate as well, or to know what little bits and pieces to take.

[00:36:08] And so keeping that more levelheaded approach, I think is a good, it's something that I'm glad to have in this video, I guess.

[00:36:15] **Speaker 3:** anybody who's watching or listening or whatever, like, you know, plays guitar or something like how many pedals and amps and guitars and pickups and everything are there that like. There is no answer to what's the best setup, right? Like, we're basically in that territory with AI tools same way with guitars. Like you're always gonna get a better sound out of a tube amp if you don't specifically want the solid state sound that, you know, metal players want and things like that. so there's basic tenets like that, plan before you execute with your agents. That's like finally all the tools have built that in as like more of the standard, but that's like, that's been true for a while and it just keeps being true.

[00:36:55] but aside from that, when it's all these different setups and stuff like play around, you're gonna keep [00:37:00] evolving. You're gonna keep learning. You're gonna keep, you know, figuring out what works for you and then talk to people. Read, learn, absorb new philosophies. Try that philosophy out, see how it works for you.

[00:37:12] We're, we're in a really. Magellan, like exploratory era with all this stuff. nobody really has definitive answers outside of some of those big core tenets of this is the best way to do this, this, and this. feel it out. find what you like to make sure that you're following and looking at people doing that kind of thing.

[00:37:34] And then go play around and follow your passion there you'll learn a lot, a lot quicker that way. And become less susceptible to the loop of optimize, optimize, optimize, optimize and spending more time on like your, your system and your setup than doing the actual thing.


## [00:37:51] How to think about your tool stack

[00:37:51] **Speaker 5:** The importance of experimentation comes up a lot. I totally agree. That's like the era that we're in. The reality is like not everybody has this [00:38:00] blank credit card that is the, you know, the corporate brex that they get to just point at anything.

[00:38:06] And so there is some strategy, especially as someone who's like charting a learning path for themselves this year, but they don't have unlimited funds. Like how do you think about the right way to invest in these tools in a way that makes sense for like an individual who just wants to grow, who doesn't have this unlimited budget?

[00:38:25] **Speaker 3:** free trials are awesome. Use them. at the UX tools lab stuff, we're gonna be trying to put out ways for you to really condense, like, should I care about this?

[00:38:36] Do I need to pay attention to this? Because there's way too many and there's so much noise. and there's gonna be plenty of overlap and stuff. So, you know, we're, we're talking about, setting up all your tools and your workbench and all that kind of thing, and figuring out combos for those. Can be really good in, in stretching your dollars. So let's say, you know, someone asked me a question about, I hit my cloud code limits on my $20 plan [00:39:00] quickly, regularly, and then it kind of breaks my flow.

[00:39:03] 'cause I'm like exploring and I'm doing stuff and stuff's working and it's like, you've hit your limit now and you won't be, your limit will reset at 2:00 PM and it's like 11:00 AM and it's just like, it's such a frustrating wall to hit. so like one thing that I like to do is combine, a Claude Coat subscription and I have a factory droid $20 subscription.

[00:39:25] And factory is nice because it's like cursor in that most of the, major LLMs that you'd wanna be using for, for coding, are available in there. Gemini three Pro is great for, for, um, UI generation. I'll go do stuff with Gemini three Pro through factory to go execute that stuff, then hop over to Claude code, the regular cloud code to be doing bigger things, even though Claude Code also exists in factory.

[00:39:55] But either way, I could bounce one direction or the other if I'm running outta my tokens [00:40:00] in factory or if I've hit my limit in Claude code. you can do a add factory or add, cursor, add that $20 of one of those, and then theoretically you could be doing a fair amount for $40. what I would say is if you're spending a decent amount of time in cloud code, that a hundred dollars tier is, I I use it.

[00:40:19] I, that's what I have. I almost never hit the limits, and I, I hit it pretty hard a lot of the time. So it feels like a lot. But you just gotta like zoom out a little bit and think about what you're doing with Claude Code. 'cause keep in mind, like I'm not just building with Claude code, like I sent you, you know, the obsidian doc of some of the things that we are thinking about talking about today.

[00:40:45] And that's this. I have my Claude code sitting on top of my obsidian vault and it helps me structure all this stuff. I can interact with linear just through Claude code to linear and just kind of like, ah, clean [00:41:00] out these issues and let's optimize these and if these are in this kind of state, put it on hold and blah, blah blah.

[00:41:05] So like Claude Code can be so many things that aren't coding. Claude Code is just Claude computer.

[00:41:15] **Speaker 5:** That's another one of those categories where I'm like, I know there's something there for me and it just kind of keeps getting knocked down the totem pole a little bit. But I see some of these workflows that people are stringing together using cloud code way outside of like the context of an IDE that are really, really compelling.


## [00:41:33] Kyle's personal system for learning

[00:41:33] **Speaker 3:** that actually gives me a, a good reminder of a thought that I had in, in that experimentation realm. if you can block out at least a half day if it needs to be on a weekend, fine. If it's during the weekend, you can do that with your schedule. Great. I've started to do what I'm calling tuneup days, and it's specifically for, I'm not allowed to actually be productive in like a project.

[00:41:59] I can [00:42:00] only. Enhance my setup. Finally bring in that workflow that people have been talking about. Finally install that plugin and try out the compending engineering. And finally clean up my folder structures of this and that. Like a lot of those finally things. I have, um, content sections of it. So education stuff.

[00:42:22] If there was an interview I'd really been wanting to, thoughtfully consume for a while, I'll do that on a tuneup day or an article that I wanna be thoughtful about. playground stuff too. Like go, go do something that has no, like stuff for my toddler. I, I just, I just experiment with stuff all the time.

[00:42:39] like right now I'm adding to his games app. Basically an an app within that for drawing on the iPad, both for like coloring and tracing letters to learn how to write his letters. that's a playground e kind of thing. And, and giving yourself the time to play is a really good way to give yourself the license to go [00:43:00] grab that tool, go sign up for that trial, give it a shot.

[00:43:02] I've been hearing about this thing a million times. Let's actually figure out what that does and does this matter for me and stuff. so when it comes to the experimentation stuff and the overwhelm of all of that, I keep a running list of things that I'll want to do for my next tuneup day. And then when it gets to that day, I'll sort of like, all right, I'll pick out this one and this and this and this, and then I go do those.

[00:43:21] **Speaker 5:** Well I feel like this entire episode has been a tuneup day for me, and thank you for giving me, I, I have like a handful of like very practical next steps. It's corny to say, but I literally wrote out on my own intentions for this year, like I wanna be more of a design engineer.

[00:43:37] **Speaker 3:** Yes,

[00:43:37] **Speaker 5:** just got me excited, you know, like this got me energized and gave me some very practical next steps that I can take.

[00:43:43] So I appreciate you as always, Kyle, for coming on. It's been fun.

[00:43:47] **Speaker 3:** For sure. Thanks for having me, man.

