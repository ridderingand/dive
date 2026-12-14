---
schema: 1
ip: dive-club
show: club
type: transcript
youtube_id: t73m5uW8-Ng
slug: 2023-12-07-figma-prototyping
source_type: descript
source: "https://web.descript.com/3cc4a6ab-b605-476f-8ef9-ec8dc4d16109/15dc8 (project "Figma Prototyping" in Deep Dives/Season 3, composition "Figma Prototyping" 15dc892f-19de-4c3b-bcfb-edc07c3fc013)"
guest: Nikolas Klein + Garrett Miller
host: Ridd
title: "Figma prototyping masterclass"
published: 2023-12-07
duration_min: 48
generated: 2026-12-14
generator: dive-club-ideas
---

Speaker labels in Descript are already names: **Niko = Nikolas "Niko" Klein (guest, designer on Figma's prototyping team)**, **Garrett = Garrett Miller (guest, PM on Figma's prototyping team)** and **Ridd (host)**. The last line, "[00:47:49] for having us.", carries no speaker label. Labels and ASR spellings are NOT corrected here (see digest Summary for name notes). Markdown export 2026-12-14 via the Descript connector (export_transcript: format markdown, speaker labels on speaker change, markers on, timecodes at every paragraph / speaker change / marker + every 60 s).

Composition check: the project "Figma Prototyping" (3cc4a6ab-b605-476f-8ef9-ec8dc4d16109, Deep Dives/Season 3, created 2023-12-04) has the full-length composition "Figma Prototyping" (15dc892f-…, 47:50 = 2,870.1 s) plus five titled clip compositions and a "🪝 Hook" composition, which were not used. Content is the Config 2023 advanced-prototyping episode with Niko and Garrett (the YouTube intro names Nico Klein the designer and Garrett Miller the PM on the prototyping team). Note: the project's source media files are named "Ridd Garrett Miller Shannon Toliver video Nov 30" — Shannon Toliver does not speak in this composition. YouTube t73m5uW8-Ng is 48:55 = 2,935 s.

Timecodes are Descript edit-time. **YouTube = Descript + offset**, measured by matching unique 6-word windows against yt-dlp auto-captions (en-orig), then spot-checked. Offset: **about +1:04** for the whole episode (per-minute medians +1:02 to +1:06). **Confirmed** with spot checks: "I think in June 6th, 2022, which was" at D 00:00:00 = YT 01:04.8 (+64.8); "about it is actually, not nearly that does" at D 00:25:00 = YT 26:02.8 (+62.8); "every single day. So thank you. You're welcome." at D 00:47:45 = YT 48:48.4 (+63.2). The YouTube chapters are a flat +60 s from the Descript markers.

YouTube-only material: cold open (Niko on the bell-curve meme "just build what you need", from D ~00:36:32) and Ridd's welcome (YT 00:00–01:04). No sponsor block or mid-roll was found.

## [00:00:00] Backstory to Config 2023

[00:00:00] **Niko:** I think in June 6th, 2022, which was pretty much exactly a year before the, , 2023 config, we actually had an internal presentation at our, like all hands, our Fignation, where we shared out, here's our plan for prototyping of what we're going to ship next year at config.

[00:00:19] And we talked about the story of, of, of aiming to reduce the. Noodle messes, the pasta pictures that we've seen so many people have, imagining what it does look like.

[00:00:30] Once you get away from the entire canvas being filled with noodles to a prototype, being something manageable, something you can like. See and read and so we knew it a year ago and that story started, I would say, around six months earlier, where basically we were being asked from show.

[00:00:51] And our leadership team on how we can like make a bigger jump in prototyping over the years before this, we've [00:01:00] always worked on improving it step by step, right? We've, we've, we've made things like interactive components and smart animate, but it felt like there was this looming thing of like, okay, we need to find a way to reduce the number of noodles for slightly more complex prototypes.

[00:01:15] But getting started on this and understanding that that is the right direction to focus on over so many of the other things we could do that, I would say the whole research and design process took about six months and ended with this June presentation.

[00:01:30] **Ridd:** Can you talk a little bit more about the research component? How did you go about structuring that research and what are some of the key takeaways that informed the higher level vision for what prototyping could become?

[00:01:41] **Niko:** The great thing for us essentially was basically that the ask from leadership was very open ended. It was like. Where could prototyping go, right? How can we make bigger steps within the prototyping space? And so the research was ultimately that we interviewed, I think up to 20 people, , [00:02:00] from all kinds of like, like skill levels.

[00:02:02] We've interviewed like novice users and try to look at how they are using prototyping for the first time. We'd try to understand why do people not prototype today? And we try to essentially. See what people do, , when they prototype in Figma successfully and what their problems are and understand what other tools they're using.

[00:02:24] , if Figma can't fulfill their prototyping needs. And so the interesting thing really was that there are. Like broad, broad ways for using prototyping. , for one side being you want to demo something, you want to show something, you want to kind of like convince something that this is a good idea or communicate a specific animation detail to your developers, or you want to validate.

[00:02:47] A product direction, does your idea fulfill the needs of your customers, and those two are relatively separate prototypes. And we've seen them, people are using, , amazing tools for these, like more one off high [00:03:00] fidelity micro interaction prototypes, but. We've seen that the pain that people have for building these more realistic prototypes is so much bigger in Figma because you can kind of do it if you put enough work in it, right? Like you can create a checkout flow if you create 400 screen combinations that are all just tiny different. And some people did, and that was the wild part for us because we realized that They are doing this in Figma, but it is incredibly painful for them. And that I think is a perfect opportunity for a big feature break. Because you're essentially solving this, this true pain that people experience within your product. You don't need to convince them to come in. They're already there. They're getting to that level of fidelity and we are providing them a better way to do so now.


## [00:03:50] Building on top of variables work

[00:03:50] **Ridd:** It's cool to hear how green pasture it was at the beginning stages of the project. And I'd love to get a little bit more clarity around [00:04:00] when did variables come into the picture? Like when you were first thinking about what this could become were variables. As they more or less exist today, always part of that vision.

[00:04:10] Were they an unlock that came later down the road? How did you get alignment on that being the high level way to execute against this vision?

[00:04:20] **Niko:** Variables came into play as we understood the different use cases that I talked about, right. And we started sketching out what kind of features we would need to have to solve these problems.

[00:04:31] Yeah. Yeah. Yeah. And variables is an obvious, solution in this space, because if you look at these hundreds of screens, the differences in between those screens are tiny. And it is about the relation between the global state in a program or in a, in a prototype essentially, and how that relates to which exact variants of a button are shown, that that was the thing that once we would find a way to abstract that particular [00:05:00] aspect of these prototypes into variables, we would be able to remove the need for all of those redundant screens. 


## [00:05:07] How the design team collaborated

[00:05:07] **Ridd:** so, let's say you've just kind of gotten buy in on the fact that, okay, we're going to, we're going to do this. We're going to make a real move in advanced prototyping. We're going to build on top of variables. Can you talk to me a little bit about what collaboration looked like at a team level? Because to me it feels a little bit complex, right?

[00:05:27] Like as the prototyping team, you're building on this foundation that my assumption is a whole other team is working on for design systems and variables as tokens. So how did you stay aligned? Throughout the project, especially in the early days. And what did that collaboration look like?

[00:05:43] **Niko:** It was ultimately relatively clear to us from the beginning that those are similar concepts. Tokens hold individual pieces of value, right? And, and, and variables hold and hold individual pieces of value. So ultimately , there was a question, which [00:06:00] is. Can we do this together? So it was a lucky.

[00:06:03] lucky moment in the end for us that like the design systems team wasn't super far along. We weren't super far along and we just realized, Hey, we need to work together on this. We should work together on this. , of course there's struggles , because design systems, variables, design system, tokens need to be able to capture users that have thousands of tokens and for prototyping, often a couple, of variables are enough. So of course there are some differences in how they, are viewed and edited, but ultimately for, for us as Figma, we knew that we needed to build one underlying system.

[00:06:41] We wouldn't maintain technically two different systems that are kind of the same and kind of different. And if you try to explain this to users that are not super well versed in all of those terms, how are they supposed to understand this? If we are already arguing about, 


## [00:06:56] Garrett joining Figma

[00:06:56] **Garrett:** this is around the time I think I came in. So this is roughly the end of summer of, , [00:07:00] 2022. , I had actually been talking to Figma previously about some product manager roles. , but at the time I was, I was really focused on, on doing my own thing. , I had been an engineer at Slack for a number of years.

[00:07:11] And I left Slack because I was, I was really focused on kind of the space between design and engineering is something that was, that was really important to me, having been an engineer, having been a designer, I knew that there was a lot of nuance, , in the space between when you're coming up with an idea and when you're trying to hand it off.

[00:07:24] And I always had this idea that, Wouldn't it be nice if the rectangles that were being created by designers were also the rectangles that were being poked by the users? I've been working on design systems as well at Slack and, , was really deeply invested in like, If we could just solve some of these, , Central collaborative points and come up with better abstractions that make sense to both sides to designers to engineers, then we could all be moving a lot faster.

[00:07:48] , so I've been working on a startup, , focused on some of those pieces, , and over time, I think what I realized is that's a huge, vast, , more than industry wide problem to solve and maybe a startup isn't the best way to solve some of that. , [00:08:00] and I think the timing was really fortunate because, , this is roughly when I started talking to Nico and to show cool motto or VP of product at Figma again, , where they're like, well, you know.

[00:08:09] We're doing some things with prototyping. We can't say what yet, but, you know, we'll talk to you in a couple weeks about it. and it was, it was then that I learned more about these plans for advanced prototyping and I was like, oh, wow. So there's like, there's this Venn diagram between what I was really trying to solve and trying to focus on and what Figma now is saying that it wants to focus on.

[00:08:26] And I think prototyping is an interesting, , kind of Trojan horse for a lot of these problems because the inherent nature and definition of a prototype means you're allowed to be a little bit mushier, you're allowed to be a little, like, take, you know, cut corners in order to achieve something that you want to achieve sooner.

[00:08:42] , and I think , there's a benefit to that because it means that you're not exactly trying to build a production fidelity experience. You're trying to build something that's, that's close enough. and I think that's some of the nuance that, that Nico's kind of capturing with variables here, which is that.

[00:08:55] , in a design systems world, a variable is almost, it's, it's a source of truth. [00:09:00] There's a token of truth that has to be consistent across all of these different services, across all of these different people, it holds an intrinsic value that can change. But the benefit of it is that it doesn't need to change.

[00:09:09] It can be shared across all these things. And you take that same core object and you put into prototyping and it's like, it's almost the opposite. It's like, yes, I have this little thing that can store data, but I want to do all sorts of things to it. I want to mush it into here. I want to modify it. I want to run expressions on it.

[00:09:22] I want to try to use it to hold the state. of this frame. , but yeah, I came in, to, , Fill the product manager role and help with some of this coordination. , and I think like very like on the ground week by week, process for this was us meeting with design systems. So our engineers were going to their weeklies. , they would often attend ours where, when we're all touching variables.

[00:09:43] We actually are still continuing to have like weekly meetings in which we talk to design systems, , using variables as kind of the bridge core topic, but there's a lot of, of shared real estate there between. components, variables, handoff, , and everything in between. And I think a lot of the trickiest conversations have been us figuring out how we can [00:10:00] use them in the different ways that we want to use them, , while still, making them make sense to our users. 


## [00:10:05] The design process for text variables in prototypes

[00:10:05] **Ridd:** I want to drill into that last point as a way to kind of learn more about what actually does the prototyping design and product team look like at Figma. And how are you exploring ideas and reaching decisions because. One of the components of this project that I think is really fascinating and a huge unlock, but probably wasn't super obvious is this idea of using text strings to manipulate a component state.

[00:10:35] I think it's my favorite part of the entire. release. And yet surely that wasn't like super obvious in the beginning. So how do you take something like that and work together to arrive at like, yes, this is the way to do it. And now we can get people bought in on this idea.

[00:10:53] **Niko:** That one was funny. I think primarily because it points a little bit to what Garrett had said, where it's like, It doesn't need to be perfect. iT needs [00:11:00] to be something that enables designers to be more creative in a, in a faster way, in a more approachable way, and it doesn't need to necessarily make perfect, technically scalable sense that variant binding, as we call it also works in both directions, like you can change it from the outside and if the interactive component changes, it also changes the applied variant. That might not be the perfect production way to build an application, but it is a directly understandable way of how to use it. And that's the same thing with these text strings, right? It's like, Oh yeah. But if you use a text string, then what happens if you change it to something that doesn't has a variant state underneath it?

[00:11:40] And it's like, yeah, then it just doesn't work. Right. It's like, Oh, but like, it would be nice if you could make it work in such a way that the users never run into that particular kind of problem. That's true. But then I think that comes back with a different kind of cost. Right? Because now have that state that you want to control on that [00:12:00] component, and now you need to create a different kind of variable. And if you all set this up correctly, you'll never run into the issue that it's the wrong, like variable name and the wrong state, and it comes at such a complexity cost that.

[00:12:15] We ultimately realized, Hey, this is a super powerful functionality. It is an easy way to define not micro, but like slightly bigger changes inside of an application where it's like, Oh, the state changes from this to this. If I click on this, like those kinds of same screen interactions are relatively easily achievable with us. And we just realized once we tried it out, it's like, yeah, this is, this is good enough, interestingly, designers that. Did not came from a coding background, had no problem to adopt this in our beta, user testing flows. I'm just like, Oh yeah, of course this is how it works. Designers with much more of a development background were a little bit like.

[00:12:59] I don't think this [00:13:00] should work. Like, why is this working? And, and I think that actually shows some of this like difference where it really isn't about the technical perfectness of these models that we have in prototyping. It is about intuitive abstractions that, that make creating of interactive ideas easier and faster and the technical perfection can come in later.


## [00:13:20] How Figma beta tests new features

[00:13:20] **Ridd:** Can you talk a little bit more about that beta program? At what point did you start to loop users in and. How are you learning and figuring out whether or not what you're doing is working.

[00:13:30] **Niko:** So I think generally at Figma, when working on editor features, it can be like, It's either incredibly easy to run a beta program because it's a feature that changes maybe some of the editing behaviors, right? And then in those cases, you can just turn on a feature flag for a couple of users. You contact them and you gather some feedback from them with something like this.

[00:13:53] It's very different because if you think about this, it's a new kind of like behavior and data that users [00:14:00] can create. And since Figma is just so entirely multiplayer, if I'm on the feature flag and you're not. I'm adding things to the document that you have no, not the capability to read, 

[00:14:10] so we have to be careful and essentially I think add all like an entire organization at once. and so we started with earlier just like usability testing behaviors where we basically just had a set of uh, example cases that we wanted to run users through, but we did end up, kind of like inviting entire organizations, right, Garrett?

[00:14:32] **Garrett:** Yeah, so we worked, we were closely with product marketing on this one. And I think, as Nico said, each beta for us is a different flavor, depending on the feature set, the scope of it, especially with one where you're kind of changing some of the underlying foundations or functionality of Figma in such a way like variables, you know, variables go across all files in all states.

[00:14:51] And so, , you can't just. Turn that on in a, in a more bespoke way, like in a way that you may have around the layout, a layout, like feature or something that is, that is contained [00:15:00] within a certain sandbox within the editor itself. , so that was something that we struggled with because we had that epiphany of like, oh, okay.

[00:15:05] Dang, we can't actually go and like, just turn this on for these three people within this much larger team. And that inherently means that like, okay, we can't, we can't beta test this with really large customers right now. Cause we don't want to bring 400 people in and potentially like disrupt things, especially early stage with some of the, the earlier months where we were fairly sure that the features wouldn't corrupt files, but we weren't positive, right?

[00:15:27] So we, it really limited us to smaller teams. Which we had, like, we, Figma had, had good working relationships with, or past histories with folks that we know could recognize the benefits, but also recognize that, like, there are some, some risks to using these things, , or, , Very specific individuals and teams of 1, essentially people who you wouldn't need to be collaborating within their own Figma team.

[00:15:48] And I think There's the use cases that Nico talks about where we see people building hundreds of frames across these massive files and, you know, just to drag the canvas, it stutters 

[00:15:58] But then there's also , the people who, [00:16:00] I use this metaphor of like, If you have a goldfish and you put it in any aquarium, the goldfish will always grow to the size of its aquarium. And you put it in a bigger aquarium, the goldfish will then grow bigger.

[00:16:09] And we definitely have users that, that see Figma as a challenge to that effect, right? They'll like figure out ways to use that same functionality to do things that even we hadn't considered. and so we pulled in a few of those users too because There's no better stress test for a system than someone who's trying to find an escape, they'll push this to whatever limit that we don't know about. 

[00:16:26] **Niko:** I think there were two people who rebuilt an entire CPU and were able to like compile machine code. I don't, I don't even know how this works. You end up at a point where you build a system and people build stuff on top of this. And we're just sitting in Slack and we're like, how,

[00:16:45] **Ridd:** It had to be fun watching it all come out because it was almost like a 

[00:16:47] **Niko:** it's amazing. 

[00:16:48] **Ridd:** Twitter too. Cause like everyone wanted to be the first one to create some kind of a novel pattern. And I remember like thinking, wow, I think someone just built a full keyboard within like 45 minutes of the feature, even being [00:17:00] released.

[00:17:00] And it's like, well, what is happening here? 

[00:17:02] **Niko:** It's the most rewarding thing, to me every time, like people ask is like, how is it designing Figma and Figma? And it's like, it can be really boring because you have to think about so many edge cases and so many functionalities and so many other things that also happen. And then the engineers DM you and it's like, Oh, what, what happens if this case is copied out of version history and paste it into a file that isn't in the same org?

[00:17:25] I don't know. That's a constructed use case, but like stuff like this. Happens a lot. And so you focus on all of these tiny, tiny details of what this building block and all the edges of this building blocks looks like, that you don't necessarily see what people can do if they just put those building blocks together.

[00:17:43] And then you, take a step back and you're like, oh, wow, you built like an entire. Like life sized Lego sculptures of our building blocks. I know every single building block here. I would have never guessed you would build a life sized Lego figure out of those things. And that is incredibly rewarding [00:18:00] because it feels like you've helped more creativity come to life. And that's cool. 


## [00:18:06] How Figma keeps track of edge cases

[00:18:06] **Ridd:** Let's talk a little bit more about that actually, because I'm always fascinated to hear from. Product teams, how they keep track of all of the nasty edge cases and points of contention between the different features and how they play together. And to me, this is a behemoth of, you know, bucket of edge cases.

[00:18:29] There's a million different States that you'd have to keep track of. How do you tackle something like that as a product team? 

[00:18:35] **Niko:** Garrett, do you know,

[00:18:37] **Garrett:** Yeah, right. Yeah, we've joked in the past, actually, that we have created a machine that creates nothing but edge cases, right? But we do have good processes. I think both within Figma and within the prototyping team that help with this. And 1 of the things that's honestly most useful , is probably the most simplistic to, which is just bug bashes that we do when we get our features to a certain point, especially these features where, you know, Figma, we, we prototype, but we don't [00:19:00] prototype nearly at the level of some of our customers.

[00:19:02] And we can't reliably say, like. To the folks who are prototyping inside Figma. Hey, we've also done this other feature. So stop what you're doing today to go like test this out and find any bugs for us. So, um, our engineering culture and engineering teams are really good about, , essentially putting together files of test cases and problems and user stories and challenges and saying, go and try to do all of these things using this functionality.

[00:19:24] And honestly, that's kind of our, you know, one of our main insurance policies, because we always find bugs. We always find weird, weird idiosyncrasies. Sometimes we discover bugs in other parts of Figma at the same time. But those have been one of our most reliable ways, especially in these tricky times when beta testing is either hard to do or a bad idea or not, you know, not quite right.


## [00:19:45] How Niko collaborates with engineers

[00:19:45] **Niko:** And from a designer's perspective, it really is the case where it's like. I do not know all of the edge cases. I do not design all of the edge cases. It's not even a question that like, I'm going to do this. We work so closely with our engineering [00:20:00] partners that, for example, in the way we built the expression builder, I'm designing a couple of states.

[00:20:05] I'm designing a little overview, maybe a mini prototype here for a simple flow, but. I think the main work that I do then as a designer is to integrate in this, in this case, it was, it was John, the engineer, integrate them to a point that John cares about the quality of the experience much more than it is for me prescribing every single thing myself. If the engineer you work with cares about the quality of the experience and understands what kind of user flows people might go through, what kind of examples they would build. So many problems I just don't have to design. So it's, in a way, it's a lazy way of like not defining everything, but in a way, it's just a nicer way of working and a more efficient way of working.

[00:20:50] and it's fun because it pulls in people on the engineering side who sometimes don't necessarily have that much, exposure to these like [00:21:00] products slash design. Empathy kind of ways of building a product. If they care, it's just going to be so much better. 


## [00:21:10] Designing a powerful expression builder (while keeping it simple)

[00:21:10] **Ridd:** Let's talk about that expression builder a little bit, because I think a big part of this project is you're kind of teaching designers how to think like engineers which can be a bit daunting for people. So can you talk about that part of the design process a little bit more and maybe even more broadly, how you think about striking this balance between power and simplicity in the product?

[00:21:36] **Niko:** I think the expression builder is an interesting case because the like range of, of, of users needing to be comfortable in the spaces is pretty large, right? You want to be able to have a, the classic saying low floor, high ceiling. . But ultimately you want to be able to, to. allow people to start playing with it that don't [00:22:00] necessarily know how, what you would imagine to fill in here, they need to somehow find a way to do it. An empty text box is, is incredibly daunting. Cause it's like, what the fuck should I write? So that was one thing where it was like, okay, we need to find a way to make it kind of clickable. And that's like one thing where it's like, how do you make a textbox clickable? But then on the other end of the spectrum, right. You have people who are like, Oh, this is an expression builder.

[00:22:26] It's basically like a mini code editor. And like, I can just write and I can like use double end end sign to do conditional connections , and, and like the double pipe sign for, or, and they just know this stuff and they just want to type. And so you have these like kind of opposite ends of interacting with this product.

[00:22:45] Where it's like, Oh, just by clicking, I need to find out what this works. And just by typing, I need to be able to like complete these things quickly. So that's kind of like what we try to marry together here , we call it the operator drawer I don't know if that name makes total [00:23:00] sense, but it's where the variables pop up, it's where, the opera operators pop up, you can click on them and then it fills it in, and then shows you the next operator.

[00:23:08] So you actually can just click together all of your expressions, but we needed to do that in a way that still allows you to type and allows you to smoothly type. And when we talk about typing, it's always like, oh, an input field, like, you know, how hard could it be? And it's like, oh yeah, but you have all these tiny, I don't even want to call them micro interactions. You have these like tiny interactions that are built in and expected in an input field. So the typing case was the case that was much harder in terms of edge cases. It's easy to build a kind of like a click together kind of thing, but it, it actually ended up being really hard to make something where typing feels smooth. And so we needed to do it in a way that like feels. Great for both and doesn't slow down more expert users and allows an [00:24:00] easier entrance, , for more novice users. 


## [00:24:02] A surprise addition to the project

[00:24:02] **Ridd:** I think it's probably safe to assume that when you're dealing with a project of this size and this level of complexity, that everything probably didn't go exactly according to plan and probably wasn't like this super linear path to config day. And here's all of our work. So can you talk to us a little bit about a time where maybe you ended up going a direction that you didn't anticipate from the beginning?

[00:24:28] **Garrett:** We've been talking a lot about advanced prototyping, but the other, , big flagship and temple feature that we were launching at config, was the inline preview, which is a little, , inline viewer that pops up by you still in the editor environment, and I think this is important, . Both like structurally and philosophically about like bringing the prototyping closer to where you're editing it and like offering the space, which says, Hey, it's not just for like packaging up this final product. This is the thing that can happen. While you're editing, you can open it and close it.

[00:24:53] It's supposed to be designed to be semi ephemeral, right? It's a quick preview and then to close again. , but the way that we came [00:25:00] about it is actually, , not nearly that does not nearly have that level of foresight to it, which is essentially that another part of the house. The dev mode side, they had actually explored this prototype. They prototyped this little, , inline preview. I think they built it in about a week, as part of like kind of the handoff process.

[00:25:14] Like, hey, what if part of, you know, handing off this design was also making it really easy to quickly preview the prototypes? It's a great idea. , and they're like, uh, you know, it's not quite right for our use cases here. We can see how it could work, but it's not, it wasn't the most important thing. And they kind of just, they tucked it to the side of the table.

[00:25:28] And then we were sitting over on the other side of the table saying like, are you going to finish that? And so we kind of like, well, you know, what, what if we did the inline preview then if you're not interested in doing it and, It was really interesting because, the way that they built it, , for the prototype ended up actually being the thing that we shipped, , in a large part.

[00:25:44] Obviously, we, we did months of improvements and tweaks and, um, changes to make it both, , perform better, but also be, you know, behave more holistically. , that's where most of the polish was, was like, you know, 90 percent prototype, get it functioning. The last 10 percent is actually the 90 percent of just like doing all the things you need to do to [00:26:00] make it work.

[00:26:01] It didn't start as one of our tent-pole features, but, it certainly helps, tell a more cohesive story about what we're trying to do with prototyping and Figma, which is it's not just improving the functionality.

[00:26:09] It's making prototyping a more deliberate part of the design process. , and well, we didn't arrive there in what might be the right way we did kind of take advantage of the experimentation and exploration that other parts of the company are doing. And honestly, like that. More than anything else in other companies I've worked at, like, that's one of the things that makes Figma, I think, particularly special, which is that you do have this environment that Nico describes where engineers are stakeholders in the success and quality and implementation of a product, but you also have, , a company that really leans into, , turning its experiments into actual features.

[00:26:43] And there's a very real energy for doing so in a way that you might not see in other companies where they're, You know, we actively have these maker weeks, which are essentially, you know, make whatever you want within Figma or around Figma within the space. And many of those, , experiments become features here.

[00:26:58] So inlinePuby is a good example of [00:27:00] that. 

[00:27:00] **Ridd:** I love maker week as a Twitter observer, 

[00:27:03] because it means that my feed is going to be filled with all of these 

[00:27:05] cool prototypes. And, you know, it's interesting to see like what actually sticks and inline previews, like one of my 

[00:27:10] favorite features that you ship. So it's kind of funny to see that, you kind of stumbled into it a little bit.

[00:27:17] **Garrett:** Yeah, we did. It's, it honestly was really validating for us is like, you know, we turned it on for ourselves that, that week that we decided to pick it up. We all turned it on for ourselves internally. And I think it was like two or three days later, I messaged Nico, we had to turn the flag off for a day cause it broke something and I messaged Nico.

[00:27:32] I'm like, I'm so, I'm so pissed right now. I can't use inline preview. This is so annoying that I have to like open a new tab. So we felt it right away.

[00:27:40] **Niko:** It's so funny how some of those things are just. They just happen. Like in the preview, like the idea of having an in context preview, we've wanted this for years. And we often like somewhat overthought how we built this, how we design it and everything. And it's like, plop an iframe in there [00:28:00] and show the prototyping view and then that gets you like halfway there and you're like, Oh, wow, this feels so good.

[00:28:05] , and that I think was kind of like the point where in a way, that's a little mini story about prototyping. Prototyping. That you get to feel something and you're like, oh, this is actually really valuable. This is worth it. 


## [00:28:16] Figma's vision for prototyping

[00:28:16] **Ridd:** you said it's something interesting about this higher level vision of making prototype a more deliberate part of the design process and. It's interesting to hear you say that because, man, we're like not that many years removed from prototyping, very much so being constrained to the end of the design process where I remember like making something and it's like, okay, I have enough of this figured out.

[00:28:38] It's time to export this to prototype or principle or something like that and. Now that the vast majority of design teams are doing pretty much all of their prototyping inside of Figma. How do you think that can impact the broader design process? And in what ways are you trying to like [00:29:00] level up design teams as Figma, you know, the keeper of the tool.

[00:29:04] **Garrett:** I think a Good example I have is actually I was talking to a customer. A few months ago, and they actually, told me that designers had found, and I think this is really about kind of prototyping impact on on the larger, like.

[00:29:17] relationship between product design and engineering. But they had felt that, , oftentimes when they're, when you're getting to a stakeholder decision point, when you're getting to a point where you need to tell a stakeholder, we want to go this direction or that one. It was often engineers that actually had the biggest lever to pull in the situations because oftentimes they could go and they could make something that behaved more realistically or actually does, you know, pull in real data.

[00:29:37] And there's no better way to convince a stakeholder than by showing them. , your vision with their data, , with their context, and that prototyping as we've introduced these new features has actually helped them , have a larger say in how this goes because suddenly, , with, you know, no offense intended to the engineers listening to this, but it gives designers the opportunity to do more without them.

[00:29:56] It gives them a chance to push their vision further. , and, [00:30:00] you know, as humans, we, we all share the same characteristic of being distractible by shiny objects. I think that is like, that is just a true belief. It's like, it's easier to understand something when it behaves more like what you'd expect, when it feels real, when it feels tangible.

[00:30:14] , and so, what a lot of people have discovered, is that if I do this, if I make this more convincing, then I'm more likely to get to the outcome, and that's focused on, like, the very specific use case of, like, handoff, of getting stakeholder buy in, but I think a lot of what it means is that it intrinsically, we're, we're giving Design a larger seat at the table, like by enabling it to do more.

[00:30:34] , and then I think the longer term tale of this is if designers are doing more engineering shaped work and engineers are getting into Figma to understand, you know, the design vision and structure of these things, then inherently we're starting to talk more about those shared artifacts. And so in different ways, we're getting closer to, you know, ultimately what I was really focused on as, like, as an individual, it's like, man, it'd be great if, The way that designers and engineers collaborate.

[00:30:57] Is over , the exploration and [00:31:00] articulation of the thing that they're trying to build together. And I think that's what prototyping is, , is really kind of cheating around the edges. And when you're getting, when you get to a gap, being able to just lay a board down and walk over it, knowing that at some point when you do this, right, you're going to have to fix that.

[00:31:14] , but getting to that validation and getting to that, that more sophisticated level of like agreement and understanding. 


## [00:31:19] Traits of the best prototyping cultures

[00:31:19] **Ridd:** I think doing research and talking to customers, like you're explaining. Yeah, it's a good way to find problems, but also it allows you to be able to articulate and point at like what good looks like. And so you use this phrase prototyping culture. I'm wondering if you can expand a little bit on that.

[00:31:38] what are some of the 

[00:31:39] traits that you're seeing in some of the teams that you think a lot of other designers all over the world could learn from and emulate?

[00:31:48] **Garrett:** , in my mind, it's really about, like, Kind of pushing ideas farther than what you might have expected. Like, I think a lot of times the role may have been like, I need to get this crafted in such a point that it's at least easily understandable [00:32:00] for the person who actually does have to go and build this.

[00:32:02] And I think in my, my prototyping culture is saying like, no, my job doesn't stop there. My job is actually to get closer to the users who will be using this thing and better understand how they want to use something outside of. What I perceive to be the way we use it, you know, when I hear designers within Figma talking about, it's like, it's, it's brain melting to design Figma within Figma sometimes, because you're inherently thinking about the Chrome around the thing you're designing in as the problem.

[00:32:24] And like, how do I make this better for people? , but I think prototyping cultures is ultimately about, continuing to close that empathy gap of , understanding what a user is trying to do and if this is the right solution for that problem.

[00:32:35] **Niko:** Yeah, exactly. I think that like, that's the immediate impact to the designer, right? Because , if you prototype more, , you can validate your ideas with the people you're building it for. You can give it to them and be like, try it out, like, what do you think? Which also, of course, comes with a sense of, Vulnerability that by doing that, you might actually end up with the result of like, Oh, this isn't good. [00:33:00] My design isn't good. I'm not a good designer. Right. You need to overcome that of course, because in the other context where it's like, Oh, I share this to my design review stakeholders, I share this with my engineers, so many people could have said something right, but they built it.

[00:33:15] And then they realized that in the end, that it's bad once it's shipped. Suddenly it's everyone's responsibility. If you're doing usability testing with a prototype you've built, it kind of is a little bit more your fault. But I don't mean that in a bad way. I mean that in an opportunity to grow and improve and iterate and find better ideas.

[00:33:33] After that, and I think that's kind of like what prototyping culture means at the individual level. I do think though that step by step, there is a question on what this means on the larger organizational level, Like the teams that we see that are successful, I would say as, as, as prototyping cultures have ways to. A uplevel people into becoming prototypers, becoming more advanced [00:34:00] prototypers, some sort of internal programs, finding ways to, give designers time, understand and try it out and fail and make mistakes , and learn it and get better at prototyping. And then the other hand, it's setting expectation that this is something that.

[00:34:16] You'd want to see from designers that product reviews are great if they include results from the prototypes that you've built. And ideally you don't build the prototype the night before so you could actually test it before you have your review, right? , I'm definitely guilty of that one as well. So, I'm not sitting.

[00:34:34] Is that, is that an idiom in English? Like sitting in a glasshouse?

[00:34:38] I'm sitting in that house for sure as well. But what I mean is that like the organization leadership, needs to establish a space in which a prototyping culture can grow and be nurtured over time.

[00:34:54] , because it is comparing it to the status quo. In a way asking [00:35:00] for more time. It's my design is not done when all the static artifacts are done. That's just one step. And so there needs to be a change in thinking at more senior levels as well. And those kinds of teams that don't necessarily prototype that much, that this is actually cheaper for you in the end.

[00:35:19] And you'll get to better product faster if more people in your organization prototype, and you'll ask more people off that and provide the space for teams to do that because then. More problems will be found faster. You don't spend unnecessary engineering cycles and you'll find better solutions. I think the third part is the one that like is the most interesting one for me, because once you know 15 things that don't work, you'll find the next one that works right.

[00:35:46] And that's maybe the one that like resonates with users the most. 

[00:35:50] **Ridd:** I think 


## [00:35:50] Strategies for fidelity levels in prototyping

[00:35:50] **Ridd:** It's interesting to think about the spectrum of complexity that a prototype can have because on one end you could just have two frames that are demonstrating like the most basic cover state and then you can have this really robust flow with all of this logic and complex states and everything like that.

[00:36:10] And we've talked a lot about different use cases for prototypes. You know, we've mentioned getting buy in for stakeholders and handoff and user tests. Can you help designers think about the level of fidelity that they should invest into their prototypes and how that changes depending on the use case and where they're at in the design process?

[00:36:32] **Niko:** I'm thinking about this meme with like the like bell curve and like in the beginning it's the like 

[00:36:37] just build what you need and in the end it's just build what you need and it's like in the middle it's like oh it always has to be the perfect prototype with all states all figured out and everything right I hate to say it but it just depends if you feel comfortable And you have like three hours left in front of a presentation and you want to demo something and you know, Oh, I can do this just by like duplicating screens and just changing things on one screen into the next screen to the next screen.

[00:36:59] And that's [00:37:00] the easier, more approachable way of working for you. Go ahead. Like if in the end, you're going to share this as a demo, as like a little like walkthrough that you are screen sharing, no one needs to know. How you build your prototype. And I think that's really the part is that like the effect is the thing that matters.

[00:37:22] And if you get to that effect by using variables, which allows you to create more maintainable, more realistic prototypes that you could iterate on in a longer period of time. For example, if you're doing like real life user tests. Where more paths need to work, right? Or if you're just demoing or showing something, the maintainability doesn't matter that much.

[00:37:43] And then in those moments, then a different kind of fidelity, like a single path fidelity might make sense because you know the story, right? You know, the story you're about to tell if you're demoing the prototype. That's ultimately the thing that matters the most, in my opinion, when you're [00:38:00] demoing a prototype.

[00:38:01] When you're demoing a prototype to any use case, to a developer, to designers, to stakeholders in a product review, even to users in like a, maybe a concept testing session, if you know the story of what you want to tell, Then it's closer to you building a presentation than to building a quote unquote prototype. And it still is a prototype, I would say, right? But you know exactly where to click. And that's a funny story. When I first started at Figma, close to six years ago, I had this , one presentation where I was working with an engineer and we were arguing a little bit about how it should work. And I was using some of the existing prototyping features.

[00:38:38] We were talking about scrolling back then, to how scrolling could be integrated into Figma. And I built it as a prototype and I had some little hacks here and there and made it work. And then I essentially presented it. I was like, wouldn't it be cool if it worked like this and that and that. And the engineer came to me afterwards and was like, You know, Nico, I don't like you kind of [00:39:00] like going across my back to another engineer getting this built so that you can demo it.

[00:39:06] And I'm like, I didn't go to any engineer. This thing wasn't working. this was a prototype here. I built this in six frames. I was just experimenting. And he, and he said, but you knew exactly where to click. And I'm like, yeah, that's my job. liKe, my job is to find a way to communicate the story on how this feature should feel. And I think that's one big part of what prototypes can be, helping you communicate a story. And there's this other part, where somebody else opens this thing, and you want to see what they do, what they play with, what they actually feel, and you need to somehow Find a way that this thing feels real, that this fourth wall in a way is kept up, that they are like, Oh, this is a real product, because at that moment, you get the realistic responses back to them.

[00:39:58] You get the [00:40:00] experience of like, Ooh, but I wanted this other setting here because this one now competes with some real life experience in my context. And I can't use this now. And for those cases, compared to those single path level of fidelity, you essentially need a multi path level of fidelity because you don't know yet which direction the user is going to pick because that's exactly the thing you want to test.

[00:40:24] So comparing it to the story kinds of fidelities and the multipath kinds of fidelities where you want to test which path users end up going into and which path users end up being stuck. I would say that like, if you land on something on the latter side, learning how variables work, how variant binding works and how it can help you set up those prototypes more efficiently is definitely helpful. But yeah, in the end like build what works for the cause you have and try it out in one case. And if that doesn't work, try out something else, , iterate essentially on the type of prototype you build as well. 


## [00:40:56] How to build scrappy prototypes with variables and local components

[00:40:56] **Ridd:** Let's expand on that a little bit, because I do think you can wrap [00:41:00] almost everything in this answer of it depends classic designer cop out great. But let's talk specifically to this person that is listening and they are comfortable prototyping in Figma. They haven't used variables yet at all. And maybe they even point at it and say, yeah, that's just over architecting things that's not necessary as this excuse for not tinkering and exploring. What are the. Clear signals or use cases where you can point out and say like, yeah, you probably should be experimenting with variables here.

[00:41:34] **Niko:** Hello listener, if you, if you land at a point where, where you feel yourself like, for example, duplicating a lot of screens, even for a simple little prototype, or you duplicate a screen and only make one tiny change, or you end up in a prototype. Where you click through and present it and preview it and you realize, Oh, but in this case, in this scenario, I forgot to change the animation in this case to something else because I had changed it in [00:42:00] this other place.

[00:42:01] You might run into these redundancy problems, where you've duplicated to a point that isn't helpful anymore, that makes it harder to maintain. And in those cases, try using one variable. My other favorite tip is, is a lot of local interactive components. Like, just create local components that's little interactive components constantly.

[00:42:24] My prototypes aren't just screens. There's sometimes screens and sometimes they have a little prototype, like little mini interactive component in them. Sometimes big interactive components in just one screen it helps. You being slightly faster, because I think the value is really, is like, once you do that more and more, once you use variables in a scrappy way as well, then you get to a point where editing something after the fact just becomes so much easier and doing the second, third, the fourth iteration, Is more fluent. 

[00:42:55] **Ridd:** I love the idea of using local components as a way to speed up your workflow [00:43:00] because I feel like a lot of people put components into this bucket of the thing that you do once you have the design figured out 

[00:43:07] and you're okay with it being more rigid when in reality you're just decreasing the number of knobs you have to turn to iterate more quickly.

[00:43:13] **Niko:** Oh yeah. All of those. I think all of the design system concepts we have used them as local and as scrappily as possible while you're designing and building prototypes. They're efficiency helpers. they're not just helpers for efficiency at scale. They also help us for efficiency in small, like scrappy exploration flows.


## [00:43:30] Translating prototyping vision into shipping


## [00:43:31] The potential future of prototyping in Figma

[00:43:31] **Ridd:** I'd like to wrap up by looking into the future a little bit, because Figma recently released this what if video that had everyone on Twitter kind of wondering what that could look like, regardless of Adobe acquisition or not. I'd like to know, what are your personal what ifs as it relates to prototyping?

[00:43:53] **Garrett:** wEll, I think , the elephant in the room, at least, , as it stands today with prototyping is certainly AI, machine learning, , large language [00:44:00] models, whatever flavor of term you want to apply, but the general idea being something that helps you move from, , a rough approximation of a behavior to an actual abstraction being created,

[00:44:10] and I think for us, , a lot of . The gaps that we think about, about what makes it hard to prototype in Figma or, you know, prototype more generally, , a lot of those gaps can be solved by features that help make that move more smoothly and, , more elegantly and connect more deeply with what the user is actually trying to do.

[00:44:27] And so, , I think for us, , the thing that's most exciting is like ways that we can. remove some of the tedious things that users have to do every day when creating prototypes, but then also take that a little bit further and help people who may not have ever gotten even close to creating this type of functionality, , do more to get closer to that and to build another entry point by which you can kind of work backwards from there.

[00:44:48] And so, , in my mind, I learned to code by using like Dreamweaver by using web editors where You know, a WYSIWYG. What you see is what you get, where you move this rectangle and you can [00:45:00] see it moving. But then I noticed, like, over here, the code is changing, too. And I think AI and machine learning, these, these generated things can serve that same kind of context, which is saying This is what I want to happen.

[00:45:11] Can you show me how that happens in this environment? And then in doing so, it can build context and you can work backwards from what's being created to actually do more there. When we think about like the future of Figma, I think a lot of it is about ways that we can make the process of creating these things, , feel more fluid and more intuitive.

[00:45:27] , and then by extension, , you can get closer to making them more powerful from there.

[00:45:31] **Niko:** I think, yeah, it's like AI is, is happening. I've just been baffled over the last weeks, months and year really what journey it has been. I just saw on Twitter that I think ChatGPT got released like a year ago 

[00:45:47] as a recording of this pretty much exactly.

[00:45:49] This is wild to me. 

[00:45:52] Absolutely. Well, 

[00:45:52] But I think what, what for Figma is going to be just interesting in the future as well as we've created this collaborative [00:46:00] space in, and we're continuing to increase the level of fidelity on the prototyping side. There are aspects that inside of those, uh, constructs we're variables, like expressions that definitely do feel there may be more quote unquote engineering, right? And the question is like, , should engineers support designers within the design process? , what happens if, if, if, if designers and engineers potentially work together in the same space to create a prototype, And could you learn from each other? Could this become a more collaborative space to build prototypes? Where you essentially feel more like you're going hand in hand, right? We've enabled this with multiplayer and as we're adding more power and more functionality into Figma, I think we're. Actually inviting more and more different folks and different roles to participate in this process of making things. Touchable, making things real, making things experienceable. At this point, like I'm super excited for [00:47:00] my birthday because my birthday is on June 26th and June 26 is the day we have our config. We of course can't say too much, but I'm very excited. I think last year's config in person it was absolutely exciting seeing everyone in like a big room.

[00:47:16] , I can't wait to have the same experience again. So yeah, config 2024, June 26th to June 27th. Hope

[00:47:24] to see you there. 

[00:47:25] **Ridd:** I will definitely, I already got my ticket. Can't wait. You guys have set a pretty 

[00:47:29] high bar, so I'm excited to see what you ship. And thank you Nico and Garrett for taking the time today. It's been really cool to just get the behind the scenes of what the heck it was like and what you're thinking and how you approach work at Figma, like this tool that we all use every single day.

[00:47:46] So thank you. 

[00:47:46] **Niko:** You're

[00:47:47] welcome. 

[00:47:48] **Garrett:** It was great to talk to

[00:47:49] **Niko:** Thank you. 

[00:47:49] for having us.
