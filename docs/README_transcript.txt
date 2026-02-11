https://www.youtube.com/watch?v=mZzhfPle9QU&t=9s


This is my 50 Claude Code tips from 6 months of daily use personally and at Meta as a Staff Software Engineer. I've been coding with Claude Code basically 12 hours a day really trying to understand what makes Claude Code tik. Here's everything I wish I knew when I started, from foundations to advanced parallel workflows.

⏱️ TIMESTAMPS
0:00 - Intro
1:04 - ACT 1: Foundations (Tips 1-25)
1:18 - Tip 1: Run from root directory
1:56 - Tip 2: Run /init immediately
2:54 - Tip 3: CLAUDE.md is hierarchical
3:27 - Tip 4: Keep CLAUDE.md concise
3:58 - Tip 5: Structure: What, Domain, Validation
5:36 - Keyboard Shortcuts
5:58 - Tip 6: Shift+Tab toggles modes
6:40 - Tip 7: Escape interrupts
7:43 - Tip 8: Double Escape clears input
7:59 - Tip 9: Double Escape on empty = rewind
8:29 - Tip 10: Screenshot and drag
8:44 - Tip 11: Add context to screenshots
9:09 - Essential Commands
9:41 - Tip 12: /clear resets context
10:13 - Tip 13: /context shows token usage
11:42 - Tip 14: Let auto-compaction work
12:23 - Tip 15: /model switches models
12:49 - Tip 16: /resume recovers sessions
13:21 - Tip 17: /mcp shows MCP status
14:19 - Tip 18: /help shows all commands
14:33 - Tip 19: Git is your safety net
15:24 - CLAUDE.md Deep Dive
15:52 - Tip 20: Add a Critical Rules section
17:08 - Tip 21: Ask Claude to update rules
17:46 - Tip 22: Use workflow triggers
18:27 - Tip 23: Commit CLAUDE.md to git
19:34 - Tip 24: dangerously-skip for throwaway envs
20:39 - Tip 25: Combine skip with allowlists
20:59 - ACT 2: Daily Workflow (Tips 26-32)
21:38 - Tip 26: Start features in Plan Mode
23:46 - Tip 27: Fresh context beats bloated
24:29 - Tip 28: Persist before ending sessions
25:03 - Tip 29: Lazy load context
26:09 - Tip 30: Give verification commands
27:32 - Tip 31: Consider Opus for complex work
28:18 - Tip 32: Read thinking blocks
29:01 - ACT 3: Power User (Tips 33-40)
29:34 - Tip 33: Four composability primitives
29:54 - Tip 34: Skills = recurring workflows
31:33 - Tip 35: Commands = quick shorthand
32:18 - Tip 36: Never create commands manually
33:02 - Tip 37: MCPs = external service docs
33:52 - Tip 38: Ask Claude to install MCPs
34:15 - Tip 39: Subagents = isolated context
37:10 - Tip 40: Avoid instruction overload
37:48 - ACT 4: Advanced (Tips 41-50)
38:02 - Tip 41: Run multiple instances
39:06 - Tip 42: iTerm split panes
40:33 - Tip 43: Enable notifications
41:10 - Tip 44: Git worktrees for isolation
41:40 - Tip 45: /chrome connects browser
43:17 - Tip 46: Powerful for debugging
43:28 - Hooks & Automation
43:41 - Tip 47: Hooks intercept actions
44:10 - Tip 48: Auto-format with PostToolUse
44:24 - Tip 49: Block dangerous commands
44:43 - Tip 50: Explore the plugin ecosystem
45:32 - Context is King (Outro)



In this video



Chapters

Transcript
Search in video
Intro
0:00
Hello. Hello there. How's it going everybody? Today we're going to go over my 50 cloud code tips. I've been working
0:06
with cloud code basically every day for about 6 months now. And I feel like I've
0:11
learned a ton of things. And yes, I am one of those engineers that are basically not writing code anymore. I'm
0:18
still in cloud code like 12 hours a day actively pair programming with cloud
0:23
code basically and reviewing a ton of code. I still read every single line of code. That's actually my biggest
0:29
bottleneck right now, the reviewing of the code. But I thought it would be great to show you kind of the best tips
0:36
that I've learned along the way. And these are kind of tips that I wish I knew when I was first getting started.
0:41
We're going to start off with some foundation stuff like setting up very quick setup stuff, a little bit about like cloud.md rules, like what you
0:49
should put in, what you should think about, and kind of some of the advanced stuff for later. But without further
0:55
ado, let's dive into 50 cloud code tips. So, I got my terminal here and I just
1:00
have some slides behind to uh tell you guys what I'm doing. So, here is the
ACT 1: Foundations (Tips 1-25)
1:05
foundations that I mentioned. We're going to cover getting started, keyboard shortcuts, some essential like slash
1:11
commands, and a little bit of a deep dive into the claw.md. So, let's get started. All right. So, for tip number
Tip 1: Run from root directory
1:19
one, you want to run cloud code in your root directory of whatever project you're working on. So, for example, I
1:26
have this Pomodoro app that I'm like kind of been working on. So, I'll type in like claude here. And that's
1:31
essentially how you get started. And you really want to do this because uh later we'll talk about this, but if you have
1:37
rule files or any kind of setup, the initial root directory is where Claude
1:43
is going to zip up the context into that first token. So, if you ever wonder why you had a bunch of tokens used even
1:49
though you just opened up Cloud, this is probably the reason why. is because Claude's getting your project ready. All
1:54
right. So, one of the first things that you want to do is run slashinit like that. And what this does is claude
Tip 2: Run /init immediately
2:02
will go and look at your codebase and do an analysis of your codebase and then create that initial claw.md file in the
2:09
cloud directory of your codebase. Now, there is like different directories that
2:15
you could source from like you could have a global one or like this one. But yeah, at a high level, what this is
2:21
doing right now is just it's just looking at the codebase, looking for the architecture and then basically it's
2:27
creating that claw.md. All right, so it just finished. It does take some time and as you can see, it's kind of going
2:34
and saying, oh, this is this is like a nextjs 15 app. It's like a portfolio
2:40
site. Yeah, it's just going over highlevel things about this particular project. uh and then you could just
2:46
essentially hit yes to commit that to your doclaw. So this is like really
2:51
important for new projects. So I highly recommend you to run it. All right. So the tip number two is that claw.md file
Tip 3: CLAUDE.md is hierarchical
2:58
that we just created. It kind of runs on a hierarchy. So if you go to memory/memory,
3:04
you could kind of see right here that there is a checked in memory which is the current root directory and then
3:09
there's a user memory. This is like your global one. So that's like in your tilda.claw. claude/cloud.
3:16
So you could kind of choose between it, but it's it's really there so you can know what the core rule that the cloud
3:23
code is operating on right now. Looking at the cloud.md that claw just created like this is a pretty good one to get
Tip 4: Keep CLAUDE.md concise
3:29
started, right? It it just has like you you don't want it to be too large. It's like very small, right? I I think around
3:35
300 lines is about a decent place that you want to aim for. And to be honest,
3:41
going larger is fine, but just remember that every time you increase that initial context window, you're going to
3:47
use more tokens first of all, but also the more bloat you have in your context, the less likely the AI will do exactly
3:55
what you're trying to do. All right, so for structure and what you should be thinking about putting into your cloud.
Tip 5: Structure: What, Domain, Validation
4:01
MD, I just opened another project. This one is my anime Pomodoro. This is an iOS
4:08
app. So I wanted to show you a little bit more examples but basically the things I like to put is like highle
4:14
technical architecture and the requirements you know like what is the project like that's kind of important
4:20
and then you want to give it like some domain context right like oh it's using swift UI and I probably would add highle
4:29
architecture and like kind of the file path and things like that and just some of the highle design patterns like
4:35
you'll see like all of that should go in here and And then one of the important thing is kind of having your build flow
4:42
like your validation flow. And this is like kind of where my build and validation is. So you can see that I'll
4:49
like build the Xcode and then build the project, make sure things compile. Just having this loop of validation is so
4:56
amazing because the AI will just be able to self-improve and keep going until it
5:02
fixes itself. So like if you were ever in a situation where you just like ask
5:07
cursor to do something or ask some AI code agent to do something and it just doesn't work a lot of that gets resolved
5:14
when you fix the validation. And validation, I think as a side tip, is probably one of the most important
5:20
topics that you should really think about when you're thinking about trying to build good AI agentic like coding
5:27
systems or any workflows is really what is the validation loop because that will
5:33
dramatically improve how good your AI will be. All right, so let's go to some
Keyboard Shortcuts
5:38
keyboard shortcuts. And the reason why I even have this entire section for this is because if you're going to be in
5:45
cloud code all day every day, like if you're an engineer, you're just going to
5:50
be on this workhorse for quite a while. So you should learn how to actually use
5:56
most useful hotkeys. And there's essentially shift tab toggle modes is
Tip 6: Shift+Tab toggles modes
6:02
pretty useful. And that's just like hitting shift and tab. And then you can see right here that we're switching from
6:08
accept edits to plan mode. I actually use plan mode quite heavily. I I think I
6:13
use plan mode almost exclusively whenever I start a new feature. It's rare that I start in edit mode. I always
6:21
just want to verify and double check that my assumptions about the codebase that I'm working on and the the
6:26
direction that I'm trying to go with is the best option. So, I usually start in
6:32
plan mode and I spend a decent amount of time before I go to accept and just like start execution. All right, escape
6:39
interrupts. Let me just get something started here. Tell me a good way to plan a live activity for when I background
Tip 7: Escape interrupts
6:47
the app. Okay, so I'm going to let this go to show you guys what escaping the interrupts is. But you can see that
6:54
Claude is like thinking here and it's like going through and doing things. Sometimes if especially during plan
7:01
mode, you want to kind of like look at this and look at the thinking and see if it's going off track. If it is, you just
7:08
hit escape and then it interrupts. Now, a lot of people might be like kind of like scared to interrupt it, but you can
7:14
just like hit up and then go right back to where you're doing or you could just interrupt it and tell it something else.
7:21
The whole point is Claude Code has a really good way of like dduping and
7:26
entering prompts in a nice queue. it like it logically knows what to do. So
7:31
you don't have to be so scared to like enter more than one prompt and also like
7:36
escaping early and interrupting and changing course like it's actually recommended to do that. Tip number eight
7:42
is if you ever had something like really big or you copy pasted something and you're like oh I don't want to delete
Tip 8: Double Escape clears input
7:48
everything. A handy shortcut here is just double tap escape and it'll clear the input. There's also a vim mode if
7:55
you're into that, but I use this all the time. Another thing is when you're on a empty input, if you double tap escape,
Tip 9: Double Escape on empty = rewind
8:02
you'll see that you can rewind to like a previous point uh and then restore that
8:08
context point. This is kind of common with clock code, but a lot of the tools I feel like is really built to manage
8:14
your context and context engineering. And then there's just like an agent that is wrapped around the orchestration. But
8:21
a lot of the like slash commands and stuff that we'll be going over, I feel like it's it's really to manage that
8:27
context window. All right, screenshots is obviously a pretty common thing to do. There's a lot of ways to do it, but
Tip 10: Screenshot and drag
8:34
you can essentially take a screenshot and then drag it over and just drop it in. And then obviously another good tip
8:42
is to add context. This is a cool picture of the Clock mascot. Do
Tip 11: Add context to screenshots
8:47
something with it. I don't know. But yeah, so that's a really good example of like taking a screenshot and bringing it
8:54
over. If you are doing any kind of UI work, you'll definitely use this workflow. I also highly recommend
9:00
finding like a Figma MCP or some form of MCP that works really good with the
9:06
specific validation that you're trying to do. All right, moving on to essential commands and this is slash commands.
Essential Commands
9:13
Before I end on the keyboard shortcuts, there's a lot more keyboard shortcuts, things that I don't use all the time.
9:18
And if you just go to like /help, you'll be able to see a bunch of them. But the ones that I covered, I use all the time
9:24
every day. So definitely just memorize it. I think it'll be really useful. Now, essential commands is like the slash
9:31
commands that I think you should know about. There's way more slash commands and you could like make your own slash
9:37
commands, but these are the ones that I think is useful. All right, so slashcle
Tip 12: /clear resets context
9:43
is basically a way to clear the context. Now, you could actually do this by just
9:48
creating another instance of Claude, right? That's basically the same thing. But if you don't want to like do that,
9:55
you could just clear the context. And this is really good if you want to start a new feature and you're completely done
10:01
with the old task and you don't want the old context to blow up the new context
10:06
and influence the new project that you're doing. All right, so I just loaded some stuff. Let's uh go into
10:12
slashcontext. What this does is it will give you like a visual representation of the current
Tip 13: /context shows token usage
10:18
context that cloud code is operating in. Now why is this useful? So the main
10:25
reason why this is useful is because it gives you an opportunity to reason about
10:31
the context that cloud code is making assumptions on on your codebase. Now, I
10:37
always say context is best served fresh and condensed. And you really want to take a look at this from time to time.
10:44
If you ever felt like cloud code has regressed and like things are not working the way it is or your like cost
10:50
and usage like bill is going up, you really want to look at this and then see which are like the most biggest
10:57
offenders, right? You just want to like audit it. Like MCPs are one of those
11:02
very common things that blows up your tokens. I mean like look at all of this Xcode related MCPS and every time it
11:09
runs it like I mean these are not a lot because I haven't been doing that much in this particular workflow but you
11:14
could just imagine that once I start doing those iteration cycles this like
11:20
usage will like blow up but yeah so if you look at this and you're like oh this MCP is using so much then you could
11:25
remove it or just disable it for this directory. So slash context is something that you probably should not ignore.
11:31
Again, I think cloud code, all of the tools is really there to manage a lot of the context and doing really good
11:38
context engineering. So, this is a good uh slash command. All right. So, in terms of compaction, like if you use
Tip 14: Let auto-compaction work
11:44
cloud code at all, if you had a long session, it will start autoco compacting at some point. All auto compaction does
11:51
is just takes your current context window like context that you created and then it will just summarize it and then
11:56
it does a pretty good job. For my projects, I usually just let the autoco compaction work. But if you really want
12:02
to compact what you have right now, you could just compact. But I I rarely use
12:08
this. The only time I use this is if I want to save some version of my context
12:13
into like my local like second brain. If you haven't seen that video, go and check it out. But I have this second
12:19
brain concept when I work on projects and that's where that goes. So for slashmodels, this is like very useful. I
Tip 15: /model switches models
12:26
think if you have unlimited tokens, like if you're doing this at work, for me, I usually just uh default it to Opus 4.5,
12:34
but if you're very like cost sensitive and you know certain workflows work well in Sonnet or like I coup, then you could
12:41
just go and change that. Um, keeping at default is fine too, but I would try to use Opus as much as possible. All right,
12:48
so slashresentally like lost your instance. Let's say you
Tip 16: /resume recovers sessions
12:54
created another one and then you accidentally killed it or something like that, right? Oh, you killed the wrong
13:01
one or something. Then when you go back into claw code, you could do slash resume
13:06
like so. And then it'll give you kind of the old context and then you could like
13:11
recover your context so that you don't lose the all the work that you did in
13:16
building up that context window. All right. slashmcp is really about um
Tip 17: /mcp shows MCP status
13:22
showing the MCPS that you have installed. If I have to be honest, I try very very hard to not use MCPS because I
13:31
think they blow up your context window. So I only install ones that are needed for that very specific project and I try
13:39
to just leverage cloud code and write scripts and like these kind of things manually like myself to do the
13:46
validations and things like that. But some projects you just do need MCPs like this Xcode one, you kind of need it. And
13:53
for other projects like my Nex.js apps, I have like a whole set of MCPS for that. But just be careful with MCPS. But
14:00
it's a really fantastic way to teach Claude how to do certain things, especially with like third-party
14:06
software and things like that. You know, it's a protocol, right? Model context protocol. So, it's basically used
14:12
everywhere, but again, it's known to blow up your token usage and your context window. So just be careful. All
14:18
right. So slashhelp is the last thing I'm going to teach you. You know, teach a man how to fish. So this like little
Tip 18: /help shows all commands
14:23
wizard here will just teach you what they are and give you like descriptions of everything. So just go ahead and like
14:29
try these out and just take a look and you know explore. All right. So the next thing is around git. So you could ask
Tip 19: Git is your safety net
14:35
cloud code to manage your git. I think there's a bunch of like skills you could download to cloud code to manage all
14:41
your git. And I think that's something that you should do. Like I write a lot of my summaries and test plans all using
14:47
like cloud code. Now obviously I have my own templates that I wrote. So claude kind of sounds more like me and is not
14:55
too verbose and things like that. So I highly recommend you to use git as a safety net. There is actually a rewind
15:01
feature like I think I told you where you could restore the code and the conversation but this is a little
15:06
confusing to me like git is just better. I use this as like a last resort if I didn't have git for a certain
15:13
checkpoint. So now that you know how to just navigate around cloud code and things like that and just kind of
15:20
highlevel important like commands and things like that, I think it's a good time to deep dive into the claw.md file.
CLAUDE.md Deep Dive
15:28
I think for most people, most users, like 80% of users, if you just have a
15:36
really good claw.md file for your project, you could get really, really
15:41
far without learning like all the advanced stuff. Just having a really good rules file will save you a lot of
15:48
headaches. Let's kind of dive a little bit deep into this. Okay. So, one of the most important things in the claw.md
Tip 20: Add a Critical Rules section
15:56
files is first of all, it's like it actually reads top to bottom and it keeps the priority from top to bottom. I
16:02
think that's like a very small nuance. I'm pretty sure that's true. I think I read that somewhere, but it Yeah. So,
16:07
you want to go top to bottom as like important to least important. And you want to add things that are like never
16:14
do something, but always do this. and then have like clear snippets of examples I think is really good and I
16:21
don't have that many on this particular project because it's stock swift UI but
16:26
the context here is that you should really think about how unique is your project how many things about your
16:32
project is like homegrown and essentially like the AI may have never seen like remember a lot of this code is
16:39
like basically a lot of the AI like coding is basically just an accumulation
16:45
of like the s code that the AI is trained on. So, it might not know your
16:51
like super special DSL language that you created or like some random archaic
16:58
patterns that your company has. And that's where you'll be like, "Oh, why is the AI never doing this?" So, whenever
17:04
you run into something like that, you want to fix it manually and then you just update your claw.md rules so that
Tip 21: Ask Claude to update rules
17:12
it never does that mistake again. Think of it as like lint files kind of. And then when you ask claw to update the
17:19
rules, you shouldn't ever do it manually. You should just go here into
17:24
claw and and say, "Hey, can you update that rule for me so we never do it again?" Something like that. Like as
17:30
simple as that will go and update your claw.md files. You see how it's trying
17:36
to do it? Obviously, there's nothing that I just did. So, this has nothing to add, but yeah. Okay. it it added
17:42
something that I thought but you get the point. All right, so this next one is really around using like keywords to
Tip 22: Use workflow triggers
17:50
trigger your skills. So basically I have these like build commands inside of my rules. So when I say hey use my Xcode
17:58
MCP to build it will try to build the app for example. Use my Xcode MCP to
18:04
build the app. Okay, my whisper stuff is like failing a
18:09
little bit, but maybe it'll get the gist of it from build the app. And as you can see, it's it's asking if I can use the
18:16
XCO build MCP. So that's kind of the high level of like using skills and like
18:21
trigger words to be able to trigger certain behavior. This next one is something called like compound
Tip 23: Commit CLAUDE.md to git
18:27
engineering. That's like kind of a new term that is being discussed, but it's
18:32
essentially to take your claw.md and start like committing it into the
18:39
codebase. Now, obviously, you need to get rid of anything that's like generic for your code like file path and things
18:46
like that. And you also want to be mindful of how large this file becomes,
18:51
right? Because like I said, every time someone hits claude in that directory or
18:56
claude is trying to read that directory, it will load that claw.md file. So you
19:02
don't want to blow up other people's context windows. So you really want to be have this be like a high bar when
19:08
you're committing it. But the nice thing is once that's in, you essentially make that AI coding experience better for
19:14
your teammates. But you just need to make sure that whatever you're landing is actually helping. There's a lot of school of thoughts around this right
19:20
now. I don't think it's like completely solved, but there's got to be some form of evaluations here. And a lot of people
19:26
are just using like vibes. So, you just like test it for like a few weeks and then you just try to land it and then
19:32
ask for feedback essentially. So, dangerously skip is essentially like
Tip 24: dangerously-skip for throwaway envs
19:38
claw code in yolo mode. Um, you know, like just basically if you use claw
19:43
code, it will ask you to accept a bunch of stuff. It could get really annoying. So a lot of people they use you know
19:49
claude and then dash dangerously skip. Okay. So it's dash dangerously skip
19:57
permissions. And when you run this cloud code will no longer ask you essentially
20:04
to accept that. I think it will completely just ignore it except for like anything you put into your slash
20:10
permissions which we'll talk about. But you only really want to do this in in
20:15
environments that you can kind of throw away and you're doing specific work that
20:20
is not like super dangerous. Like if you're going to start touching the OS and stuff like that, you could really
20:25
mess it up. I've messed up some of my Linux machines because I was just going too aggressive and I was just testing it
20:31
out and I was trying to set up some of my Linux stuff using claw code and then like I had to reflash the entire thing.
20:37
Like I said, you can use slashpermissions here to kind of like uh
Tip 25: Combine skip with allowlists
20:42
tell which ones are like you still want to accept. So it does, you know, like
20:48
rm-rf or something like don't do that or Yeah, just like mutations like just be
20:54
careful with mutations like deletion mutations, right? Um, all right. The
ACT 2: Daily Workflow (Tips 26-32)
20:59
next big one I think now that we talked a little bit about the cloudmd rule files, I think we should talk about
21:06
workflows because I have a very specific way I like to work and I've actually
21:12
refactored my entire work so that it's works with cloud code. You know, I used
21:18
to use cursor or like Android Studios mostly and VS Code to do a lot of coding
21:23
and stuff like that. But I dropped basically all of that and I use just iTerms. Now, um, some people use
21:30
obviously Vim, but I think iTerms is fine. So, I'm going to show you guys a few things. So,
Tip 26: Start features in Plan Mode
21:38
like I said, I always start with plan mode. Let's go and like plan like a little feature for this Pomodoro app
21:45
that I've been like kind of working on. I don't know. I actually need to remove a bunch of audio stuff. So, let's just
21:50
say audit my codebase and make sure that we're removing all of the audio playback
21:56
and references to the audio of part of the Pomodoro app. I'll always start with
22:02
plan mode and I'm like iterating with Claude code. I'm arguing with it. I'm
22:08
having a conversation with it. You know, Cloud Code, you're so beautiful. You're so amazing.
22:13
No, but like I'm really treating it as like another like just good engineer that I'm like working with and I never
22:20
just like purely accept the first answers that it gives to me. I always
22:25
kind of challenging it and I spend a lot of time and put a lot of effort at this stage of the development because I feel
22:33
like once cloud code builds up that context and have good execution specs,
22:39
the generation of the code is actually the easy part. And I I do want to take a moment and talk about like kind of the
22:45
news cycle about people saying, "Oh, like people are no longer writing code."
22:51
I think like the creator of NO.js said like the era of like people writing code
22:57
by hand is essentially over. And I actually truly believe that. And the thing is I love like being in the zone
23:03
and writing code. At least I used to. The thing is it's really hard to get back into that mode. It's like very
23:10
different levels of abstractions of the way you're working. And right now I'm just doing one instance of it. But you
23:17
could imagine um just having like multiple clawed instances like this and
23:23
and and then you're just actively working on a bunch of different things at the same time because you have this
23:29
like new superpower. The new next level of engineering is really like jumping
23:35
between clawed instances and and really context engineering that instance and
23:41
then getting it good enough to start executing. And I keep talking about this like context, right? And this tip is
Tip 27: Fresh context beats bloated
23:48
really around like fresh context beats like bloated context. I think I kind of cover this throughout this, but that's
23:55
why you want to start with plan mode. make sure it's good and then just go and execute instead of like having a bunch
24:02
of like try this and then try that and then try this and then try that. Like that will just bloat that context and
24:08
then the AI will get really confused at some point because it it can't remember what what part of what was good and not
24:16
good. So that's why you want to spend the time in the beginning building up the good context. have a good plan dog.
24:22
So, it always has something that initially was good to reference and then it builds little by little. All right.
24:28
So, this next one is really around um persisting that context. Uh I have a
Tip 28: Persist before ending sessions
24:34
full video on this about like the second brain concept. So, I'll link it here.
24:39
But the idea here is that let's say you finished something, you could just say save this to my local claw.md in my
24:46
projects directory. Save the work that we just did. So you you could say something like that and then um I I
24:53
essentially have a full workflow for this to manage this. But yeah, you could do that load my context from my local
Tip 29: Lazy load context
25:03
projects. So once you have that second brain concept, you could say a command like this and it will pull that context
25:12
and then load it for your new session. So here's a good example. I like to do a lot of my todos inside of cloud code
25:19
itself. These are kind of the highle things that I still need to do for this next feature that I'm working on. So I'm
25:25
like working on a widget for this Pomodoro app and I have like a live activity for example and I'm also like
25:31
deleting all the music stuff because I don't think it adds value. So I have a bunch of stuff that I'm tracking but
25:37
because I keep all the to-dos in my local index like that I'm lazy loading.
25:42
I don't always load it. I only lazy load it when I ask for it. It allows me to like context switch from project to
25:48
project without like carrying around like complex I don't know a sauna boards or whatever. I just keep it all in here
25:54
and it's this is this works because it's my own project. But you can technically do this with like an MCP with a sauna or
26:02
I don't know Jira or whatever as long as you can whatever project management that you can think of. All right. So, I think
26:08
we covered this a little bit, but really think about the build cycle. Like,
Tip 30: Give verification commands
26:13
obviously, if you're mobile, think about Xcode, building the Xcode, but there's a
26:19
lot of other workflows that you could think of. Like, for example, you could ask Cloud Code to like let's say you're
26:24
debugging something that's like kind of tricky, has like race conditions or things like that. You could ask Cloud Code to like add debug logs for example,
26:32
and then run the app and then have Cloud Code control the emulator. You could
26:37
just ask it to do that and then like do the actions that you're trying to do and then read the logs through a tail log or
26:44
something and then debug that way. Or you could use like peretto or something like that. So for kind of performance
26:50
things you could hook into peretto mcps do a run and then have it read the
26:55
traces and then see if it can find jenk just from like the timings, right? There's just so many validation loops
27:01
that you could think of. Like for web, you could do like puppeteer and have claude navigate it using a /chrome
27:08
command and then just actually do the navigation or have it write just test or have like integration end to end
27:14
integration test. You know, there's there's a lot of things that clock could do and it really is up to your
27:19
imagination, but it's the single most important thing in my opinion if you want to have a more automated loop that
27:27
like generates good code on like the first try. So going back to the slashmodels really just consider using
Tip 31: Consider Opus for complex work
27:34
Opus if you can afford it. It's just the best way. All of these are a little bit slower but because the way I work is I
27:42
have multiple cloud instances. Obviously it's like very small right in here but I
27:47
have multiple cloud instances running at all times and then the way I work is
27:53
basically just juggling these cloud instances. So even if one of them takes a long time, it doesn't matter because
27:59
I'm like I gave the command and I go to the next one. I'm building the context.
28:04
I give a command and I go to the other one and then I give a command. So So
28:10
like you end up like still can get into the zone, but it's like a different style. So, I talked a little bit about
28:16
interrupting earlier, but you really want to like look out for like
Tip 32: Read thinking blocks
28:22
assumptions or the key words are like, "Oh, I'm not really sure." Or you'll see like errors happening. I'm having a hard
28:28
time like getting it to do this in this example, but um just just know that like
28:35
when you go and look for the best ways to delete an app. I don't know.
28:43
I I'm just giving it a random prompt to try to make it go off course. But if you
28:49
see it going and making assumptions about certain things, okay, this time it didn't even really because it's just
28:55
new. But you should just interrupt it like that, you know, and then and then just course correct it. So don't worry
29:00
about course correcting. Okay, so the next section is around power users. I I don't really like to say power users,
ACT 3: Power User (Tips 33-40)
29:06
but most people that I've talked to don't really know like the differences between a slash command or a skill.
29:14
They're they're kind of interchangeable now. And MCPs, sub aents, you know, post hooks, pre- hooks, like these kind of
29:20
primitives that cloud code is like known for and kind of like invented. And we're
29:25
going to cover some of that and and how this these are all like composable in nature. Okay, so I call it the
29:32
composability framework, but it's I just really wanted to highlight that these are composable more than anything. But
Tip 33: Four composability primitives
29:38
there's four primitive like composable things. All the slash commands are technically composable with each other,
29:45
not directly each other, but anyways, so we're going to just go over the fact that like how these are composable.
29:52
Okay, so let's first talk about skills. All a skill is is like you do a
Tip 34: Skills = recurring workflows
29:59
workflow. So let's say that um I tell claude go and fetch hacker news for
30:05
latest iOS news. So let's say I tell it to go and fetch
30:11
hacker news for the latest iOS news and then and then I tell it to save that.
30:17
Okay. and then save um a summary to my
30:23
local uh claude.md claw directory.
30:31
Okay, I misspelled that. But basically, let's say that it went and found some and then it's save it into my local
30:38
directory. Let's say I wanted to build a skill around that. So, you just saw me do two things. One is fetch something
30:44
from a source like hackernews and then save that thing to my local directory.
30:50
That's technically a workflow. So all you have to say do is save what we just did into a new skill called fetch
30:58
hackernews. And that's basically it to create a skill. It's basically a recurring workflow that you can just
31:06
tell Claude to remember. And behind the scenes, it's actually just an MD file as
31:11
you can see right here. Oops. And as you can see here, it's literally just a
31:16
system prompt. It's an MD file, but Claude has specific directories that is
31:23
looking for skills and will be able to infer this next time I say go fetch something from hackernews or use my
31:30
hackernew skill to fetch articles. Yeah. And then commands is basically now interchangeable. It's it's a pretty
Tip 35: Commands = quick shorthand
31:36
recent change, but you can see that um skills is written into the skills
31:41
documentary and it there's also now a slash command called slashfetch hackernews. This is a very recent change
31:48
from anthropic where they kind of like combined uh commands and skills. But yeah, so now you can just do slhacker
31:55
news and then now it'll rerun that system prompt. For example, it added like an additional like assumption
32:02
thing. That's pretty cool. It's not exactly what I did, but it kind of inferred that I would probably want that. So, those are the little cool
32:08
things. And the thing is you could update these anytime you want. You know, you could just ask clot to do do
32:15
something else. All right. So, like I said, you never want to manually create these kind of
Tip 36: Never create commands manually
32:21
stuff. You want to get in the habit of asking Claude to update and manage these
32:28
skills. So we could say why don't you extend this fetch hacker news to fetch Twitter or Apple news for example. Now
32:36
sometimes it won't work 100% exactly right. Okay. So you see this it doesn't
32:41
have Twitter authentication access. So it's trying to just do some other ways.
32:48
Yeah. Multiple sources. So you can see how it's all updating that system problem that we wrote, right? and then
32:55
fetch hacker news and so forth. You you get the idea. All right. So, MCPs, I
Tip 37: MCPs = external service docs
33:02
think we covered it a little bit during the the rules, but basically MCPs, you
33:09
just want to find MCPS like this, right? Like they're just model contextes. But
33:14
kind of a hack is like you don't actually need to search the web for an MCP. You could just be like, "Find me a
33:22
good Figma MCP." you could just ask Claude to find it for you and then most
33:27
of the time it does a good job. The only thing is like uh sometimes it's outdated
33:34
so it'll it'll like know of one that's like was popular a little while ago rather than doing a web search. So you
33:40
just have to be mindful and that's why I'm saying like for certain actions you want to read how what it's doing and
33:46
look at the thinking and then cancel it if you want to. And you could have Claude also install the MCP. So you
Tip 38: Ask Claude to install MCPs
33:52
don't have to like manage like the configs and stuff yourself like you had to with cursor. Yeah. So you could ask
33:59
Claude to install the MCPS. So like right here it says go and do this, right? But instead I could just be like
34:05
why don't you just install this for me for example? And then it will just go and install it for you. All right. So in
34:13
terms of sub agents, I don't know if I have one for this. I might have like
Tip 39: Subagents = isolated context
34:19
an iOS I might have one like an iOS like context scattering or like architecture
34:26
agent. Let me try it. So spawn a iOS architecture
34:32
agent sub agent and do some investigation on and on my codebase and
34:37
see if it's actually good or not. Um, so you can build sub agents just
34:44
like you can with uh slash commands and skills. All you do is just ask it to
34:49
make a sub agent after you do the work once. The main reason why you want to
34:56
create a sub agent is really to do parallel work, but also it's to protect
35:02
your context window. So like I said, one of the key features of cloud code is to
35:08
manage your context and do context engineering. And sub agent is a huge way. And I think a lot of people are
35:14
using sub aents incorrectly because they do things like this where you have like
35:19
an iOS sub agent, right? By the way, it's not triggering the sub agent. I'll just make one after it creates it and
35:26
show you guys what it looks like. It like highlights it in like a different color. But a lot of them have this like
35:32
workflow where they'll tell it to go do something that does the context gathering and then they ask to like
35:39
bring it back but that part that portion of the context that's bring brings back from the sub agent it's only like the
35:46
output it's not like how it got there so it doesn't have the full context. So for
35:51
those kind of works I usually just keep it within the context window because those are the things that are really
35:57
good. use what we just did to create a iOS architecture sub agent. But yeah, so
36:04
so often times people mistake that you want to like have a validator agent, you
36:10
want to have like a testing agent and all these kind of things. But I try to keep the all the things that need that
36:18
context to do its work within the same cloud code session because like a good
36:23
testing agent needs to know about the code that it wrote most of the time. in my opinion. Of course, sometimes things
36:30
could live in isolation. So, what are really good things for sub agents is
36:35
really just like things that are atomic in nature that you want to just have it run as side effects and just go and do.
36:42
But yeah, so that's what I use sub agents for. I don't use sub agents that often. I know some people like love
36:47
using them, but one of the most common like clowny kind of use cases that I've seen is like CEO agent, product agent,
36:55
design agent, and stuff like that. And I don't really believe in that particular workflow. Like you really want to have
37:01
this concept of bringing the work to the context rather than trying to spread out the context that's gets created. All
37:07
right. So, and this kind of ties into it like you want to avoid like having a lot
Tip 40: Avoid instruction overload
37:13
of instructions and overloading the context all the time. You want to keep your context condensed and fresh. So
37:21
that watch my video on the second brain and you like that's it'll teach you a lot about like lazy loading and then
37:27
having this like ongoing project domain thing that builds over time and you want
37:32
to essentially use that as your rag system to build like a good context and
37:38
then be able to just have fresh and good context all the time for your AI to
37:44
execute on. All right. So, here is some interesting like advanced workflows. And
ACT 4: Advanced (Tips 41-50)
37:50
I really think that the big game changer in my opinion for cloud code and why I
37:57
think cloud code is just so amazing is that you can do a lot of parallel development. This is why I had to like
Tip 41: Run multiple instances
38:03
fully change how I work using like terminal and stuff because you could run
38:08
multiple instances. And I already kind of showed you guys this, but you could just swap between these and just have
38:15
like multiple things running at the same time. So I could say start working on my
38:22
live activities feature. So I could just have that. Obviously I would do it in plan mode, but I'm just showing you
38:27
guys. And then over here I could just say all right let's test out this iOS architecture and and then just spawn a
38:34
sub agent. So as you can see I'm doing some investigation on one side and then I'm doing live code editing. But the
38:41
thing is I could always just create another one go to like a different project like this and then now I could
38:48
be saying hey I want to work on a new newsletter for example. So I could be doing a bunch
38:55
of stuff all at the same time. So that's like a really so understanding how to
39:00
juggle this and doing it effectively I think is like the next step function change and I just want to kind of shout
Tip 42: iTerm split panes
39:08
out it terms I think it's like really good um because you know you could do command D to create new instances like
39:15
this right and then you could juggle between uh the terminals using command
39:21
um uh the left bracket and right bracket like ignore this like slash it's like
39:26
I'm just saying, oh, it's left bracket or right bracket like slash, right? But
39:31
yeah, so and you could do that. You could also, if you have multiple tabs like this, you can actually swap between
39:37
it. And at work, what I do is I rename like what I'm doing in here. Like I'll
39:43
say local and maybe here I'll say like remote SSH or something like that. And
39:48
then from the remote SSH, I could have claude like running like this. And I could spawn a more, you know, and then
39:57
and then I could just be going back and forth here. So, it really feels like I'm playing Starcraft to some degree, right?
40:04
And all of these I'm just doing with uh my keyboard. And when I'm home, I'll just like be in Whisper using Whisper,
40:12
which is like this voice little thing that you see right here. And it just translates speech to text really
40:17
quickly. Sometimes it's not that accurate, but so I'm just like switching switching and I'm just basically talking
40:22
to it, you know, just literally working as in multiple projects all at the same
40:28
time. I think my bottleneck right now is really how much context switching I can do in my head. So yeah, another thing is
Tip 43: Enable notifications
40:34
enabling notifications. You could tell clock code to change the notifications, right? Uh you could just say change the
40:40
notification to ring a little sound when you finish execution, for example. And
40:45
then when is now it will basically ring like a little notification and you could
40:51
do a lot of things. At one point I had like um text to speech where it like
40:56
reads a summary of uh one of wherever it finish it will read a summary. So I
41:02
could be like okay I got to go back to tab two and then go do something. Um but that was too much so I disabled it. Gig
41:09
work trees is another way to do multiple code execution. So, one of the
Tip 44: Git worktrees for isolation
41:14
bottlenecks that you'll see is if you have these kind of like bunch of multiple instances, you'll soon realize if you're doing local development, you
41:20
won't be able to make code edits the same project unless you use git work trees. And I'll add some descriptions on
41:27
how to use git work trees. But basically, it's it's a way to like clone multiple instances of your codebase and
41:33
have like different forking branches. So, you could have like you could work on like code like executions in the same
41:39
project. Uh, slashchrome is actually a really cool tool in my opinion. So, the
Tip 45: /chrome connects browser
41:44
way you get to it is by just doing slashchrome like this and then it'll go
41:50
to like /chrome and then it'll open this thing. You can't see it here, but there's like a little button and it just
41:56
opens it and you could actually navigate the browser. So, go to tip number 46.
42:07
So what it does is it will look at the website and and you could approve the plan. You could allow the action. So
42:12
basically it will create the plan and then it will like do it. Okay. It doesn't it doesn't really know how to do
42:18
it. So um I'll say
42:23
hit let's just try YouTube. I think YouTube might be easier.
42:28
Okay. So we'll we'll open YouTube and it'll say find a video on
42:35
cooking for example. Yep.
42:43
So you can see that it like takes a screenshot. It will like click it'll type cooking and then it will like find
42:50
cooking videos for example. And then so I use this whenever I don't have API
42:55
access to certain things but I can get there via my web and and because you
43:00
could control it via slashchrome you can have it as part like I mentioned that
43:07
all of these are composable so you could have a command that goes to Chrome scrapes a bunch of stuff and comes back
43:14
to you with the data. Okay, so moving on. Like I mentioned, it's really good for powerful like debugging, right? You
Tip 46: Powerful for debugging
43:21
can navigate the web with it. Uh that's also part of the validation thing that I was talking about. You can fill out
43:26
forms and stuff. All right, hooks and automation is really just like kind of the cherry on top. And this is very
Hooks & Automation
43:33
similar to like GitHub's pre hooks and GitHubs like post like commit stuff like
43:39
recommit stuff. So basically these are hooks and as you can tell it's just like
Tip 47: Hooks intercept actions
43:46
something to do before you start executing or after executing and after
43:51
executing fails. Like there's all these things that you can do and you shouldn't manually do this. You should just ask
43:57
claude to like add these for you. You know like go back to that principle that
44:02
you're no longer m manually maintaining your work environment. And a good example on what to put here for the post
Tip 48: Auto-format with PostToolUse
44:10
uh tool use is like you know things like uh our like linting and and formatting
44:17
your code and things like that. And I'm not really using this yet but basically uh this is really good if you want to
44:23
block like removing your entire like database or something like that. It's
Tip 49: Block dangerous commands
44:28
just like good good to prevent very destructive things. I haven't really set it up because you know I have like
44:35
remote backups and also this is like side projects but for real work you probably want something. And finally
44:41
with that I think you got the vast majority of like the best tips that I
Tip 50: Explore the plugin ecosystem
44:48
know for clock code. Um the last thing I'll leave it with you is to explore the like the plug-in ecosystem. All a
44:54
plug-in is is a just a combination of any of these composable things that I
45:00
talked about like a skill that triggers an MCP that triggers like sub agents or something like that or maybe there's
45:06
like a bash script that's attached to a skill that can all be turned into a plugin and then a lot of people share
45:13
their plugins online. So this is like a really good example. You know, Anthropic has their own like plugins like
45:19
structure and they have a bunch of plugins here that you could download. for example, um like colon ISP and
45:27
things like that. So that's basically it. And the last thing I want to say is context is king. You got to keep it
Context is King (Outro)
45:35
fresh, keep it relevant. You essentially need to give Claude the context that it
45:41
needs and nothing more. But yeah, so go and build something
45:47
amazing. I hope this was valuable to you. I hope you learned something. go and build something amazing. And if
45:53
you're interested in this kind of video on cog code, I did a whole video on like
45:59
kind of the highle thought process of like AI coding and and also talked a
46:04
little bit about my second brain thing. Those two videos are right here. So go and check it out. But yeah, until I see
46:10
you guys on the next video. Bye.
