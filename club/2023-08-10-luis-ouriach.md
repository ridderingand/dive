---
schema: 1
ip: dive-club
show: club
type: transcript
youtube_id: ehlD_PUzExI
slug: 2023-08-10-luis-ouriach
source_type: descript
source: "https://web.descript.com/acb53b7c-0ed9-4fce-94fe-e4f361f1f13b/e0025 (project " Luis" in Deep Dives/Season 2, composition " Luis" e00257f5-12c4-498b-8c09-5fa58acf8829)"
guest: Luis Ouriach
host: Ridd
title: "Strategies for using variables in Figma"
published: 2023-08-10
duration_min: 43
generated: 2026-12-14
generator: dive-club-ideas
---

Speaker labels in Descript are already names: **Luis = Luis Ouriach (guest, designer advocate at Figma)** and **Ridd (host)**. Labels and ASR spellings are NOT corrected here (see digest Summary for name notes). Markdown export 2026-12-14 via the Descript connector (export_transcript: format markdown, speaker labels on speaker change, markers on, timecodes at every paragraph / speaker change / marker + every 60 s).

Composition check: getProject shows the project " Luis" (acb53b7c-0ed9-4fce-94fe-e4f361f1f13b, Deep Dives/Season 2, created 2023-07-31) has exactly one composition, " Luis" (e00257f5-…, 43:21 = 2,601.0 s). Its content is the 2023 variables episode (Luis opens on joining Figma in June 2020 and unveiling variables on stage at Config), not the later 2026-03-10 Luis Ouriach episode. YouTube ehlD_PUzExI is 43:13 = 2,593 s.

Timecodes are Descript edit-time. **YouTube = Descript + offset**, measured by matching unique 6-word windows against yt-dlp auto-captions (en-orig), then spot-checked. **This episode does not have one clean offset: the YouTube cut removes material that is still in the Descript composition, and the offset drifts.** Measured segments:

- **+1:05** (00:00:00 through 00:06:13). Spot checks: "I started in Figma in June 2020" at D 00:00:00 = YT 01:05.4; "the more this phrase keeps coming" at D 00:01:00 = YT 02:05.3; "said, the responses that I get" at D 00:04:59.75 = YT 06:04.0.
- **about +0:52, drifting down to about +0:41** (00:06:27 through 00:26:59). At D 00:06:27 ("One of the challenges of being someone…") the offset drops from about +1:05 to about +0:52: the Descript cut has a ~13–16 s pause/section gap between 00:06:13 ("…unless you spend the time to figure it out.") and the marker at 00:06:29 that YouTube does not have (YouTube goes straight from "figure it out" to "one of the challenges"). After that the offset keeps shrinking gradually (about +0:50 around D 10:00–15:00, about +0:42 around D 20:00–26:00), i.e. small trims spread through this stretch. Spot checks: "words on the three lines and it breaks" at D 00:10:00 = YT 10:51.0 (+51.0); "Some of them might not. We've already introduced" at D 00:20:00 = YT 20:41.8 (+41.8); "why I needed to define a token that" at D 00:26:00 = YT 26:41.8 (+41.8).
- **about −0:04, drifting down to about −0:09** (00:27:08 to the end). YouTube cuts Luis's first attempt at answering Ridd's naming-syntax question: in Descript, Luis says "Yeah, my, my ultimate goal is to think about simplicity and comprehension…" (00:26:21), then "…Hang on, let me think this" (00:26:44) and Ridd says "You're good. Yeah." (00:26:59); on YouTube Ridd's question is followed directly by "yeah so what I do think that that structure does do…" (YT 27:01.7). Spot checks: "which is on something else. To then cascade" at D 00:28:00 = YT 27:55.6 (−4.4); "in a negative way. I want my designer" at D 00:30:00 = YT 29:56.1 (−3.9); "No problem. Thank you very much." at D 00:43:17 = YT 43:08.1 (−8.9).

Caution: the YouTube chapter list for this video is offset a flat +60 s from the Descript markers (e.g. marker "Future role of AI in Figma" D 00:34:59 → chapter 35:59), but the captions show the spoken audio is about 4–9 s *earlier* than Descript in the second half. The chapters do not reflect the cuts, so do not use them for clip timing. Remap every quote individually against the captions before any public clip list.

YouTube-only material: cold open (Luis on teams "mostly copying publicly available systems", taken from D ~00:05:32) and Ridd's welcome (YT 00:00–01:05). No sponsor block or mid-roll was found in the captions.

## [00:00:00] Active learning for best-practice advice

[00:00:00] **Luis:** I started in Figma in June 2020. I had also originally been on the Figma professional plan before joining.

[00:00:08] So I joined. I'm joining customer calls, everybody's on the organization plan, which I'd never seen before. They're all talking about design systems at scale, which again, was kind of alien to me. At that moment, I knew that something needed to change. And that meant that really knuckling down on just learning components inside out. Fast forward maybe a year or so, there's more people using, firstly using Figma, but secondly, way more interested in design systems. And that to me was a, an opportunity for knuckling down even further. 

[00:00:40] My attitude immediately to become way more component focused, give practical advice, guides, structures, organizations based off the year of stuff I've just done. So that pivoted massively into just providing resources endlessly. Publish, publish, publish, publish, publish every single day. 

[00:00:55] Then, as more people become interested in design systems and the more people I talk to about [00:01:00] design systems, the more this phrase keeps coming up, tokens. 

[00:01:04] Another thing that I really didn't know much about are new styles in Figma and arguably not too dissimilar in concept. But that was my next biggest rock to climb.

[00:01:16] So I started to just pay attention. Ask every single person I spoke to what they're doing. 

[00:01:22] What tokens are you implementing? 

[00:01:24] Are they synchronized across design development?

[00:01:26] What's your naming architecture?

[00:01:28] Do you how many levels of aliasing do you use? 

[00:01:31] Really drilling in to understand what the largest customers or companies in the world are doing just to let that sit in my brain 

[00:01:38] And then I need to be confident advising other people about it. We had our conference, Config, and we started to get really close to people giving best practice advice on what to do in this space. As that conference finished, we knew what the next year's releases were likely to be, which included [00:02:00] variables, or tokens as we would have called it then.

[00:02:02] Well, I've got this, like, two and a half years of really knuckling down on systems architecture, components, all these guides that I've been doing.

[00:02:12] People are now kind of expecting that something needs to come out of my mouth that tells them how to approach this topic. So I signed up to an internal project, which was to prepare the assets for the conference. That allowed me to dedicate a lot of time to scoping this out really applying some of the key principles. I'd spent two and a half years absorbing and Then put it to everybody in the crowd at a live Biggest conference I've ever seen in my entire life, 

[00:02:41] and then I got asked if I wanted to talk about it myself And that meant like really hibernating nobody saw me for a couple of months and I dove really deep into practical applications of token slash variables in Figma and just shared and try to fail as much as possible [00:03:00] internally and externally.

[00:03:02] And then that kind of ended up with me being on stage in front of 4, 000 people talking about something that I technically didn't know about very much, 3, 6, 9, 12 months before, but felt confident to do it because of those two and a half years of absorption mode.


## [00:03:18] Continual sharing and feedback

[00:03:18] **Ridd:** It's, it's cool to hear you talk about the like, sharing and hitting publish, publish, publish. Because one of my favorite places to learn about variables right now is you and what you put on Twitter.

[00:03:29] And I think a lot of that is because you can see that you are actively learning. You're just hungry to learn and you put something out there and inevitably somebody on Twitter Comments and like well, what about this?

[00:03:40] Why'd you do this and your responses to those comments? I think it's like the best place to learn about tokens or variables on the internet right now You are a learner who's a couple steps further along in the journey And that's kind of how you portray yourself, which I appreciate

[00:03:56] **Luis:** Yeah, what I really want to do is take this exposure that I have. [00:04:00] of three months arguably ahead of people seeing something and knowing that they're going to hit the same roadblocks, hit the same walls I hit as I was trying to learn about it, and just open that door as wide as possible to then talk with people in public transparently.

[00:04:19] But I also think it's really important to not really necessarily be attached to this perception of being right or wrong. I will try to preface as much as possible that I am still figuring it out and try to share. If I come across a really good resource, I'll share it for sure. 

[00:04:38] So it's a combination of... Constantly sharing, asking for feedback by sharing, and then sharing other people's resources which means that you're just creating this like loop, feedback loop of share, feedback, share, feedback, publish. And before you know it, you've just created loads of stuff without even really realizing.

[00:04:59] And like you said, [00:05:00] the responses that I get... Uh, because I have this platform, whereas people who are doing really, really good work don't necessarily get that response back either. And I feel like that's my responsibility to share what they're doing around as well.


## [00:05:17] How big companies are handling tokens

[00:05:17] **Ridd:** When you were originally Just kind of positioning yourself as a sponge and trying to soak up as much of like what's working and what different companies are doing How much variance were you seeing between how these different big established companies were handling tokens?

[00:05:32] **Luis:** The common thread that I do see is people mostly copying publicly available systems, which is great, but also kind of problematic because they have figured it out for their company. And what applies to one company doesn't necessarily apply to another. There are some really good foundational pieces of work out there that allow you to Get to grips with something or at least something like a naming convention pretty quick. But it's also going to have loads of [00:06:00] variants according to your implementation as a design team. So really it is go and play around. Take your existing work and try to retrospectively build the variables to support it. 

[00:06:13] That will force you into realizing what you need to support based off what you don't currently have. No other company is going to be able to provide you with the answer to those questions unless you spend the time to figure it out.


## [00:06:29] Variables through the lense of a product owner

[00:06:29] **Ridd:** One of the challenges of being someone who is looked to for advice on this topic is. It varies so much between the size and how well established a given team is.

[00:06:40] What are like the lenses that a product owner should have when they're evaluating what makes sense for their team specifically.

[00:06:49] **Luis:** Firstly, you need to ask yourself if you need to be doing it. You need to really think, is this going to have a positive impact on the business? Right away. If the, if the answer is no, [00:07:00] let's deprioritize it for now and come back to it when it makes sense. There is a real hard problem of giving advice to different sizes of team, different sizes of business, different platforms different industries, but I do genuinely think that there is a baseline level of advice that everybody can get. I generally give similar advice to people regardless of their industry, team size, scale. It's just the amount that you might be doing and the amount of process that surrounds it. So you might have more people involved making or helping to make that decision about the name of your variable.

[00:07:42] But you still need to name it and you could still rely on a strong foundation that I could hopefully help you figure out. I think a UI kit would be way more successful if it gave you some sort of foundation rather than the answer. 


## [00:07:55] Variables & primitives as a startup

[00:07:55] **Ridd:** What about for startups specifically? Is there a line [00:08:00] where you feel like it doesn't make sense to cross? Should, how much should teams that are just starting out even be thinking about variables and primitives? So how do you think about the right level of adoption when a team is just starting out?

[00:08:15] **Luis:** Yeah, you're right in that you're going to need that product market fit before you introduce levels of complexity that... And maybe, uh, larger company things to think about. But you can still be efficient, and efficiency is at the core, I think, of any designer's job. Where, if you can reduce margin of error, you're doing a really good job.

[00:08:37] And that might mean introducing border radius variables to ensure that when it goes to dev, they're all consistent. Introducing spacing variables in your auto layout containers means that you can predict what something's going to look like. When it gets used and when it gets implemented by your developers, they're massive wins and that's something you couldn't do six months ago.

[00:08:59] So [00:09:00] if we can improve the consistency of our design, we're going to be way happier because we have to fix less things that go wrong in production. And of course you can get around that with More communication, it's just a dream, dream state to have a really over communicative team. And sometimes we have to rely on the pixels to make that happen.

[00:09:21] So implementing those more simplistic variable structures means you can sprint towards less errors in your production environment, which is hugely beneficial to a business.


## [00:09:33] Practical advice with regarding to texturing variables

[00:09:33] **Ridd:** I love the texturing example. It brings back a very specific memory where just a few months ago I was working on a project at Maven. It was so copy heavy and the copy was very educational in nature and I could throw the ball as far as I could, but like, I was not going to be the person that owned that copy and I tried all these different ways of like, I tried making them an editor and figma.

[00:09:54] I had a notion document that we were referencing and then you get all of these like hanging single [00:10:00] words on the three lines and it breaks the UI. And I feel like I dropped the ball on the entire process, honestly, where Text strings are something that's very, very interesting to me because I'm using these same strings in lots of different places and having that source of truth and having it live more closely to Figma rather than me being responsible for referencing Notion at the end of each week.

[00:10:24] It's something that I'm excited about and I feel like I have barely scratched the surface of, obviously.

[00:10:30] **Luis:** Yeah, there is some very practical advice that we probably want to talk about with regards to things like texturing variables. It's very easy to think of them as a content database. And they could be, but that's not necessarily how it should be used or what it was initially designed for. It's great for testing things out 

[00:10:48] on a sort of where do they live question as well, I would look at them as being as close to the design as possible, unless they need to be used globally, in which case they might not even need to [00:11:00] exist.

[00:11:00] It's great for testing out in, in the context of what you're doing. However, you might have a global text string database of translations for a button or something like that, in which case that does deserve to live more globally. So there's a decision about, in general, where variables should live. It's all about application in the same way that you'd have that advice for components. Does this component live in one file, three files, or every single file? And that would impact where it gets stored. Similar way to a string variable.


## [00:11:31] Difference between primitive semantics & component-level tokens

[00:11:31] **Ridd:** I'd love to get into the weeds and variables even more and maybe we can kind of create this separation between More blank, um, more green pasture. You're just starting off. There's less constraints. How would you kind of do it from scratch? And then separately we can kind of talk about, okay, you probably have this existing system.

[00:11:51] How can we think about like a transition plan and chunking that out into milestones? So let's start with the former. And maybe just as [00:12:00] like a really quick primer just to make sure that everyone listening is On the same page. Can you give us like a little rundown around just the difference between primitive semantics and even component level tokens?

[00:12:13] **Luis:** Sure, the primitive level is the, call it what it looks like. So it is the green slash 300, or green strong, or however you're defining those, but it's still green. It's the green color that you have in your system, that's probably been provided by the brand team, or the external agency that you got to provide your style guide.

[00:12:34] Green, purple, yellow, orange. This is the list of colors that you probably have stored somewhere. You may have those in Figma at the moment as styles. But, in the world of semantics, we would prefer not to use the token or variable as it's, as it's called, that it's looked like. So the green would be, in the semantic world, something like background success.

[00:12:59] Or it might be border [00:13:00] success, text success, something like that. It might even be more semantic in its background, uh, positive. It might be border positive, text positive. However, there's still that translation. So you've got the primitive layer, which is what does it look like? That might also be on a sizing level, something like size 4 for 4 pixels, size 4 green 100.

[00:13:23] You know exactly what you're going to get. You then alias those into the semantic layer. Separate collection in Figma. Maybe even a separate file in Figma. We can talk about that a bit later. Primitive goes aliased into semantic. You've got your background success. You've got your size compact. Which might be aliasing that primitive size for.

[00:13:48] So you've got a layer in between, which is the alias. primitive goes into semantic. Now the argument about component tokens is contentious. People don't necessarily align with [00:14:00] it as an industry because it can easily be seen as creating more work that is not necessarily required. is more common in the sort of engineering space but not necessarily exposed.

[00:14:13] So you might have component level tokens for example Input background might be something that you have because all the inputs share the same background color in the default state. But that could also just be handled at the semantic level. The default state of the input could be background inactive. You see it's less specific but more global in its intention. The component for the input field which has input background might be something you create because you might need a fork which allows you to do versioning in a different way. So you might need to version a specific component in a different way.

[00:14:49] release, in which case pointing another level down in the aliasing system means you can version that real specific component instead of versioning everything in the semantic level. [00:15:00] So if you need to go down to that level, component tokens might make sense. If you don't, the semantic level is probably more what you need.

[00:15:08] **Ridd:** Do you think it's safe to say that for the vast majority of designers who are starting off on a new system, they can safely ignore component level tokens?

[00:15:15] **Luis:** That should be my answer, but I really like it. I find it really valuable. to know that an input background is an input background. If I am going to create a new screen and I'm creating a new type of input field, I'm probably going to search input in my style picker. I'm probably not going to instinctively think background inactive.

[00:15:40] Is that the right token? Is that what I should be searching? So, personally, I really like them, but I totally understand how there could be an interpretation where it's... Too much work. You're creating too many variables to support. We don't need to go to that level. If I was to advise somebody though, I would say maybe consider having [00:16:00] primitive at the top always, but that might get split in a fork so you support semantic and component at the same level.

[00:16:06] Instead of going primitive down to semantic down to component, you might have primitive into semantic and primitive into component. That way you're supporting component and primitive at the same level. But very different specificities That's what I would probably advise somebody to do if they really wanted to go to that level But as I said The industry is kind of aligned on semantic layer being the only one you need


## [00:16:34] Core primitives for a designer starting from scratch

[00:16:34] **Ridd:** So if you're starting from scratch, what are the core primitives that you think designers should be thinking about?

[00:16:41] **Luis:** So if you're starting brand new, Firstly, do you have a product market fit on what you're trying to do? And do you need to start using variables? If you do, figure out the least amount of variables that you need to support the most amount of cases. So that would just be relying on that semantic [00:17:00] layer. So that is a case of taking one of your screens, and if you're in a team, run a workshop. Ask people what they would call every single color that you have on that screen.

[00:17:10] And then try to do some sort of grouping of the themes that you're finding in the results that people are giving you because that's going to be incredibly important for adoption. You're going to need to know that people can actually find the variables that you've created. In the search panel, if they can't, we have a big problem.

[00:17:27] And this is where design teams would often find themselves with those adoption problems, because that piece of research internally hasn't happened. Maybe you've aligned with an external third party system or something, which isn't the way your team works. So my example of background success might be that it needs to be called background positive in your team.

[00:17:49] So that abstraction of what does this mean for our team is incredibly important for what then you go and name anything in your system, let alone the variables that are powering the whole [00:18:00] thing.


## [00:18:01] Red flags in your design system

[00:18:01] **Ridd:** What are some of the red flags or signals that might indicate that you're over architecting your system and arriving at a level of specificity that's actually doing more harm than good?

[00:18:14] **Luis:** It would be loads of variables that have the same value. Either that is a really good thing or a really bad thing because it could mean that you are building for a future that never exists or your, your current reality is that loads of people have different names for the same thing. 

[00:18:35] The biggest red flag that even I have done when I've been playing around is predicting variables that I end up never needing. Does every single variable need a hover focus disabled state, or do you want to build those when you need them? So, as I said, just figure out, based off a screen, for example, what variables you need to support right now, and just build them and release them as they come up.[00:19:00] 

[00:19:00] Instead of spending months in the corner figuring out something that maybe you don't need yet.


## [00:19:06] Semantic naming system 

[00:19:06] **Ridd:** If you were in your own Figma file and you're building this new system for a startup, what is your semantic naming system? And how would you even think about the number of variables that you would need to create?

[00:19:19] **Luis:** I would break, break down things into, I focus a lot on color, so I'd break down into different types or application. Background, text, icon, and border. Then take an example of our screen and just apply, or split I should say, up a screen into the different color types. Then think about the different states of those different color types.

[00:19:43] Then think about the different modes of the states of the different color types that we have. So, we've got four different color types. The background, the border, the text, and the icon. Some of those might need a hover. Some of those might need a focus. Some of those might be fixed values across light and dark mode.[00:20:00] 

[00:20:00] Some of them might not. We've already introduced tons of complexity and I've been talking for 30 seconds about it. So, what we need to do is nail down a mode. If you work in light mode or dark mode as default, nail that down. And make sure we've got that primitive layer feeding into all those different variables that we have in an example screen. Duplicate the screen, create another mode for dark, flip it over to dark mode, and start to pick apart each individual variable, and change the value so that firstly the color contrast works, when you're pulling in a primitive, and that the pairs work, and that all those fixed values, maybe you have white text that should always be white text.

[00:20:42] Make sure that also works in the reverse. It might mean you need to create more variables, it might mean you need to create less variables, but the practical application of them as you're building them, so you're kind of doing this side by side dance of variables, panels, screen, quick, back and forth, back and forth, you'll know very quickly whether something's working or not. [00:21:00] But importantly, you've got the primitives being fed down, which you can choose a different value if it needs to be different across different modes. For example, your background success might be way lighter in dark mode than the darkness it is in light mode. That's totally fine if you're feeding it in from a primitive color ramp.

[00:21:20] As long as you've got those pairs and those relationships set up, you can decide the visual differences in different themes based off the color contrast you want to achieve. So fundamentally, you've got this goal underneath of people being able to use it, minimum amount of variables, and different states that you want to cover.

[00:21:37] And that's a lot of work in itself to go and keep yourself busy for a while. Sure.


## [00:21:41] Stratey for structuring libraries with variables 

[00:21:41] **Ridd:** Can you tell us a little bit about your strategy for structuring libraries with variables and maybe a bit of the ways that that can really differ across different sizes and maturity levels of teams?

[00:21:54] **Luis:** The, the reality is if you're a one person team, you might not even need to go down to the [00:22:00] primitive semantic layer. That might be totally fine, because you just need to ship, you need to ship really fast. As you start to get into a more complex area of business and design team structure, you might need to introduce firstly more collections, but you may also need to introduce more files. The way that I'm looking at it at the moment, is that as long as we have that split, of primitive semantic in at least a different collection, you should be fine.

[00:22:26] Because ultimately, if you have those levels of complexity, you do not want to expose primitives to any file that is going to be created. You only want to be able to use the ones that are describing the intention, not what they look like. There's a way to get around that by prefixing an entire collection with an underscore or a period or full stop. But that seems a little bit fragile to me. So what I want to do is predict a future where maybe we need to move things around. We might need to split files. Something might happen where we have a new brand that we want to support or a new product we want to develop, in which [00:23:00] case we might need two semantic layers.

[00:23:02] To me that is going to be a really challenging project of splitting one file into two, at least. and piecing back everything back together. So what I'm thinking at the moment is primitives in a separate file, semantics in a separate file. Just split them up so that you know there's a relationship, but they can live wherever you want.

[00:23:23] You can invite specific people to the file, manage permissions in a different way, you can lock it down, you can do whatever you need to, you can create separate work streams entirely in different files. You just know there's that security, that if you need to move things around, if you need to rename things in different ways, you can have different release cycles, you can create as many different semantic files as you need, an alias back and forth between different collections and different files, and you're kind of protecting yourself from that future that...

[00:23:53] Every business wants, which is multiple products, multiple brands, multiple themes and you know you've set [00:24:00] yourself up for success. The argument might be that we're creating a world that may never exist. We're introducing these layers of complexity which are arguably redundant in that early phase. And this is where you need to make a call. How often do you want to release either of these things? Primitives arguably don't change that much. semantics you might need to change very often. Putting them in the same place increases the margin for error of somebody accidentally doing a release on something they shouldn't be doing. And that's where as you start to grow as a team you want to reduce any sort of design linting problem.

[00:24:36] And to me that means split, split it up. Just split the stuff up. Just like I would prefer to know that my developers are looking at a particular Part of a design file which is finished for them. We might be continuing to work somewhere else But this part is totally locked down just like I prefer to know my variables are locked down And there's not gonna be any accidental changes in there [00:25:00] So if you think about colors and sizes and widths and booleans and text strings that may end up in a bunch of different files but because we need to manage releases of each individual library separately and It makes logical sense to me to have them with their very own intentional location. But fundamentally, we've got primitives in one place, semantics in another.

[00:25:25] **Ridd:** really speaks to the value of pre planning, effectively, specifically with this new variables feature. Like, if you're listening and you're like, well, my first step is like, I'm just going to start creating some variables. It's like, no, no, no, no, no, like make a map in FigJam, put even 15 minutes of thought into where this might end up going, 

[00:25:43] I remember about five years ago, it was my first time working on a very big open source design system, multi brand. And it kind of just threw me into the deep end. And I can transport myself back to this very specific conversation where a developer was sitting across from me and he was making the case for [00:26:00] why I needed to define a token that was on material.

[00:26:05] And at the time it just sounded like Portuguese. Like I had no idea why or what the heck he was talking about. And I've noticed a few times now on Twitter you've actively tried to avoid that syntax. Can you share a little bit about why?

[00:26:21] **Luis:** Yeah, my, my ultimate goal is to think about simplicity and comprehension when it comes to naming things. That naming convention is simple. You can't deny that. You read it, it says exactly what it is. But it introduces complexity in the architecture of that structure from a naming perspective, which I think can be simpler.

[00:26:44] I don't necessarily think we can be... I don't necessarily think we should introduce words to make something more... Simple if we can rely on architecture. Hang on, let me think this

[00:26:59] **Ridd:** You're good. [00:27:00] Yeah.

[00:27:08] **Luis:** So what I do think that that structure does do is make something way more simple. You read it, you know exactly what's going to happen. But I think it's too simple. And I think that we're crowbarring in words to get around a system that maybe hasn't been structured in a way that is comprehensible to our team.

[00:27:28] And we're... Not necessarily also working in the same way that I think our development team would prefer to work. Because of the way that CSS would work, I would prefer my theming to be defined by the parent or the container of something, rather than a specific element within it. I want to set the body to be dark theme.

[00:27:50] I just want everything inside to know that it's going to switch over. I don't want to drill down to a text element that is decided to be on something else, which is on something else, [00:28:00] which is on something else. To then cascade backwards up, I want to go top down. And to me, we need to abstract a little bit further away from adding in words for comprehension and thinking about the architecture itself. I still don't think I answered the question.

[00:28:17] **Ridd:** No, I mean, it makes sense. It maps to how Figma has thought about the feature itself. The feature set itself, too. This idea of inheriting it from the parent level. And it's almost always going to make sense to make that theming change as high up as you possibly can. And so, I hadn't thought about how that would trickle into taxonomy specifics.

[00:28:43] But I think I buy it.

[00:28:45] **Luis:** What I think is important for us to think about is are we introducing new variables? And what is the purpose of introducing these new variables? Is it to get us effectively a get out of jail free card when somebody needs to do something that deviates from the system? [00:29:00] Or, does a system need to work harder to support many different applications of things? Another argument about this is where you have fixed values for variables or tokens, which have the same hex value in different themes or different modes. Some people might be horrified by that idea. we definitely need those situations. If you think about a, on a blog website where you've got a image with a black overlay on top, you've got white text that sits on top of that black overlay on the image, that is going to need to be white text, probably everywhere. Do you just call it white text? Is that going to help you comprehend exactly what's happening at every single different theme? Or, do you call it something like text on overlay? I don't know what overlay means. So I'm going to have to apply it to see what it means. And to me, that means we've got around the system [00:30:00] in a negative way.

[00:30:01] I want my designer team to search for text to know exactly what they're going to get from it. I don't need us to rely on these color pairs to understand the intention of a semantic variable.


## [00:30:15] Integrating new Figma features into an existing design system

[00:30:15] **Ridd:** Alright, so let's switch it up a little bit. Let's put ourselves in the shoes of a designer who has an existing system. They have a product. Maybe they're even using like Token Studio plugin and then all of a sudden they tune into config and variables drops. Can you share some advice for designers around how they should think about those first few steps and getting momentum and ultimately integrating this new feature set?

[00:30:43] **Luis:** The first thing you probably need to ask yourself is how complex is your existing setup? What level of detail and what level of investment have you put into this existing solution? And what's the amount of investment you'll need to migrate out, if that's what you want to do? [00:31:00] Some teams may still be using the plugin forever, because that just allows them to have the pipeline they need of tokens in, tokens out.

[00:31:07] If you are using the plugin to do things that are maybe not supported, natively yet, still use a plugin. Totally fine. What you can think about is what is the smallest amount of variables you can introduce to your system immediately. And that to me would be replacing what was not possible before. So the radiuses, the auto layout, padding, the gap auto layout property.

[00:31:30] Feeding those with variables will be a win. Consolidating your styles down from maybe two sets of styles, light, dark, maybe three, high contrast, into one collection set with three modes. Another massive win. But you still might need to support typography variables or token swapping via a plugin for the foreseeable future.

[00:31:52] You might still have a white label design system where you have different collections of tokens run through [00:32:00] the plugin which only get applied to certain library files because maybe you're working in a client. environment, and you don't want them to be exposed to different modes, you might still need to use the plugin.

[00:32:10] There's still definitely a use case for people to continue with their existing setup, either until the point where they don't need to, or they just continue to use it forever. If a design team relies on a plugin to store their JSON file, or to synchronize their JSON file back and forth between a server, Again, that might just be what you need to do.

[00:32:32] It's ultimately down to where you want to store these tokens, what level of complexity you have, and who needs to be exposed to them. Those questions should help you answer that, what do we do right now? However, you can still do those small wins I mentioned.

[00:32:47] **Ridd:** What is the future of styles in the product? Okay. We're just going to live in this world where it's just this object of gradients and that's it.

[00:32:54] **Luis:** Styles right now enable you to effectively do what we're calling composite tokens, [00:33:00] which is a bunch of tokens combined together. So if you think about A color that has another color on top, maybe it's a filter, or something with opacity. That's two values that need to be stored together. And you can currently do that by feeding in two variables into a style.

[00:33:19] A style is also something that you can have a composite series of effects, or... a bunch of different grids inside one place. So styles are still very valuable and still can be used extensively within your system. I would even, if you are currently using styles, I would advise you to continue using styles.

[00:33:37] Mostly because you've now got a mental model shift if you reject them and go in with variables. You might start referring to styles as variables to your design team who would say, I don't know what you're talking about. I would continue to use styles if you're using them already and just feed them with the variables that you've set up, which will enable you to continue on the path of [00:34:00] adoption within your design systems team and still use styles for what they're really good at, which is applying a value.

[00:34:07] You can still theme if you have styles with variables inside and as I said, they still make sense. In the long term, that might change, but we're not in the long term yet. And we think we might want to maybe think about what does our design system roadmap look like in 12 months? Is that a case where we're phasing out something, which might be phasing styles out and introducing variables entirely? But you can't really answer that question until the roadmap has been released and I would advise you to not necessarily pay attention to the Figma roadmap to decide what your design system is doing. out what you supported and you know that it's working and it's going to be strong and stable in that Six, nine, twelve month future of your roadmap.

[00:34:53] So continuous styles, feed them with variables, and everyone should be pretty happy.


## [00:34:59] Future role of AI in Figma 

[00:34:59] **Ridd:** You mentioned the [00:35:00] word Figma roadmap, which is going to make me transition just a little bit again, because without spilling the beans, can you give us a bit of your thoughts in terms of what the role of AI might look like in the core Figma product, maybe. 12 to 18 months from now, even.

[00:35:19] **Luis:** I get asked this semi regularly, and my perspective is that I would like to reduce inefficiency at all stages. I wouldn't like to replace ideation. What I mean by improve efficiency is, particularly on things like admin and member management and inviting the right people to the right file. If you are creating a file, And you frequently collaborate with three or four people.

[00:35:47] Should we manually go and invite those people to that file? Every single time? Or do we just know? Or suggest? Other things around that might be file organization. I would love to see a world where I don't [00:36:00] need to go and manually organize my frames on the canvas, make sure the order is in the right place, make sure the prototype is maybe connected in a way that makes sense.

[00:36:08] That is something that is manual, takes a long time. And for not much benefit other than visual polish. So those, those kind of optimizations, I think we could save designers a lot of time to go and focus on creating good stuff. 

[00:36:21] If we start thinking about systems, how can we make sure the right variable is applied to the right? Screen or the right element on the screen how can we make sure we're catching wrong implementations from the system?

[00:36:33] How do I know that that success color? Is the right shade on this example? Let's say a designer just applies a raw hex value to an element on the canvas Can we automatically match that to a variable from the system? And how much time could we save from somebody opening up, searching, applying, checking, checking the contrast, all these sorts of things, with running a [00:37:00] program over it and saying, hey, we've already done that for you.

[00:37:03] Go and enjoy the rest of your day.

[00:37:06] **Ridd:** I appreciate that because it's not the typical answer that you hear. Like whenever I answer that, whenever I ask that question, it's always, well, we'll be able to explore 10 times as many ideas and think about how efficiently we're going to be able to ideate. And you've kind of positioned AI as a potential auditor or linter even, which is contrarian to an extent.

[00:37:27] **Luis:** somebody to come and sweep the floors for you would be really useful. I know we like our robot vacuums, so maybe it's the designers equivalent of that.

[00:37:37] **Ridd:** I like it. I like it. Yeah. At the end of the day, all I really want are all of my frames to be 40 pixels apart on my canvas.

[00:37:44] **Luis:** Me too. Just 240, he said.


## [00:37:46] Underrated Figma plugin designers should check out

[00:37:46] **Ridd:** Yeah. Okay. Okay. Psycho. Uh. Um. Alright. Let's see. Let's see. Before we let you go here, I'm gonna throw some quick hitting questions your way. The first one is, what's an underrated Figma [00:38:00] plugin that designers should check out?

[00:38:04] **Luis:** There is a plugin called Foundation Icon Scaler, which, if you're an icon designer, and you very quickly realize that you don't have the right sizes or scaling isn't working, it spins up icons in loads of different variations as a variant set in different sizes for you. So that could actually take you a ton of time, but this allows you to do it really quickly.

[00:38:24] Something that I do use all the time, and this is about organization, is a plugin called Organizer, which a good friend Luke Built after I kindly asked him to do it and I use it every single day to organize the frames on the canvas and it sets them in the right layer order.

[00:38:38] So I can then tab through in the right order all the frames that I've presented in a file. Love it.

[00:38:46] **Ridd:** You say you don't use a lot of plugins because I think I have the same answer. Actually. I don't use that many plugins. All the time people are DMing me and be like, can you give us a list of all of your favorite plugins?

[00:38:56] I'm like, I don't really have that many. Like I kind of [00:39:00] just get in there and move things around myself. I don't know.

[00:39:03] **Luis:** Yeah, it's more keyboard shortcuts and power moves, I think, rather than plugins. When I started using Figma, for sure, plugins all over the place. But I think as you start to... Learn all the intricacies of the native features. They kind of get pushed to the side, and you rely on muscle memory for doing lots of different things.


## [00:39:24] Power move that designers should commit to muscle memory

[00:39:24] **Ridd:** What's a power move that you think more designers should commit to muscle memory?

[00:39:29] **Luis:** Uh, Shift, Enter, and Enter for navigating up and down in a layer tree. Enter drills down into layers and Shift, Enter goes back. And you can very quickly, let's say you've got a big variant set, you can very quickly edit loads of different things at the same time. Combine Enter, Shift, Enter with Command or Control R to batch rename.

[00:39:50] You're in, you're having a fun time when you start to do that because you can create variants very quickly, you can rename things very quickly. You can create things very quickly. You combine that with a [00:40:00] plugin like Styler or something, you can generate loads and loads of different color styles immediately by navigating up and down, quickly, renaming them, running a plugin, using your keyboard shortcut to put up the quick actions panel, and you're generating all this different stuff, just navigating a few different keyboard shortcuts.


## [00:40:17] Cool use case for variables in a prototype

[00:40:17] **Ridd:** And I'll also sprinkle in a lot of option L to close the folders as well. So I'm like constantly flying around just opening and closing folders in the layers panel. Another question. What's the coolest use case for variables in a prototype that you've seen so far?

[00:40:34] **Luis:** Uh, I saw somebody make Flappy Bird using variables, which is. It's just way beyond my level of understanding, honestly. The games that come out very quickly are always an indication that people can push this stuff in ways you'd never even think about. 


## [00:40:51] Luis's most proud Figma file

[00:40:51] **Ridd:** I, I saw the, the GIF of the Floppy Bird one on Twitter and I just immediately was just like, Yeah, I'm not trying to get, I'm not going to figure that one out. Like, I'm just going to let that one be. [00:41:00] I, I have no interest in understanding how that was built. It's a level of complexity that is beyond me. 

[00:41:06] Last question. You know, as the not self proclaimed token guru of, of Twitter at the moment, uh, What? What is a Figma file on your community profile that if someone's going to check out one thing that you've done, what are you most proud of? Where would you point people?

[00:41:29] **Luis:** The design systems structure megafile is... the result of a lot of absorption I spoke about earlier, listening to loads of people and figuring out, I hope, a solution regardless of the size of your team to organize your files. And I think that's boring and mundane, but the foundational organization of your files enables your success.

[00:41:58] **Ridd:** I saw a variable [00:42:00] boilerplate in the works. So maybe by the time people are listening to this, they can find that on your profile as well. No

[00:42:05] **Luis:** there's this exact thing is Spending months thinking and thinking and thinking Allowing it to bubble away, and then just jumping really fast into execution mode, and giving mostly foundational work that people can jump off from. I don't necessarily want to give you the answer, because it might not be your answer.

[00:42:25] I just want to be able to give you something to think about and spark a discussion internally. Why this variable boilerplate that I work on might not necessarily be something you need, but you can explore. 

[00:42:37] **Ridd:** Yeah, I think that's an important part. Sometimes the most valuable learning is what is not going to make sense and being able to see that in action and then that would trigger, well, that won't reason that won't work for X, Y, Z, but if I tweaked it in this way, then I could see it being valuable over here and you're right.

[00:42:53] Sometimes you just need something to react to. So on behalf of. The design community. Thank you for [00:43:00] taking the initiative and leading the charge on all of this educational material, because honestly, at the end of the day, variables are complex and it takes a lot of work. Like I can't even imagine the amount of work that you put into just learning all of this and ramping up so quickly.

[00:43:15] So thank you.

[00:43:17] **Luis:** No problem. Thank you very much.
