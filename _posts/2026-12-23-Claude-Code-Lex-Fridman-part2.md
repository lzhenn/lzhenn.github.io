---
layout: post
title: "莱克斯对谈 Claude Code 与平台团队负责人（二）一个人能同时照看多少个 Claude？"
categories: podcast
tags: [AI, programming, thinking]
author: LZN
description: "从早晨醒来到晚上睡下，两位嘉宾讲述了工程师怎样安排并行任务、审查代码、把新功能交到用户手里。鲍里斯还讲了一个智能灯泡的故事。"
---

_书童按：本篇是《莱克斯·弗里德曼播客》第 507 期《Anthropic、Claude、Claude Code、AI 智能体与编程的未来》中英对照采访实录。鲍里斯·切尔尼（Boris Cherny）是 Claude Code 的创始人和负责人，凯特琳·莱斯（Katelyn Lesse）负责 Anthropic 的 Claude 平台工程团队。主持人莱克斯·弗里德曼（Lex Fridman）是人工智能研究者，常在这档长访谈节目中与科学家和工程师对谈。从早晨醒来到晚上睡下，两位嘉宾讲述了工程师怎样安排并行任务、审查代码、把新功能交到用户手里。鲍里斯还讲了一个智能灯泡的故事。本稿由 Luna 初译，Gemini Helium（Medium）校审，Codex 统稿。全文分五篇，此为第二篇，以飨诸君。_

[原版视频](https://www.youtube.com/watch?v=Ghu6Od2nCuA) · [节目原页（2026 年 12 月 20 日）](https://lexfridman.com/boris-cherny-katelyn-lesse) · [英文文字稿](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript)。原节目、视频及文字稿版权归 Lex Fridman Podcast 及相关权利人所有。本中英文对照翻译稿件，仅作为交流学习之用。

时间戳和说话人沿用英文文字稿，时间与视频章节有偏移。未逐句核听音频。插图为编者选配。

## 工程师的一天

<!-- T088P01 -->
**莱克斯（00:29:15）** 我们刚才绕着这个聊了一点。能不能带我看看你们两位平常的一天？你们都是领导者，自己也是工程师，跟很多优秀工程师共事。比如 Anthropic 的工程师，或者你们周围的朋友，一天里怎么跟 Claude 互动？每天有多少小时花在跟 Claude 聊天上？

**Lex Fridman (00:29:15)** We talked around this a bit, but can you take me through a day in the life of both of you and just both of you are leaders, engineers yourself, so you work with a lot of great engineers. Like, what is the day in the life of an engineer at Anthropic or just friends of yours around look like in terms of interaction with Claude? It’s like how much of the hours in the day are spent talking to Claude?

<!-- T089P01 -->
**凯特琳（00:29:45）** 其实我觉得没那么多。还是刚才那个道理，你把智能体派出去干活。你可能会回应那些持续运行、需要你帮忙的智能体。但关键是，你不用把那么多小时花在具体的集成或实现细节上，就会花更多时间协调、跟其他团队合作。

**Katelyn Lesse (00:29:45)** Not actually that many, I would say. Again, because you’re running– you as a person are firing off agents to go do things. You’re maybe reacting to persistent agents that need you for something. But then I think the point is, because you’re not spending all of those hours on the in-the-weeds integration or implementation work, you end up spending more of your time on coordinating, collaborating with other teams.

<!-- T090P01 -->
**莱克斯（00:30:13）** 跟人。好。

**Lex Fridman (00:30:13)** Humans. Okay.

<!-- T091P01 -->
**凯特琳（00:30:15）** 跟人。

**Katelyn Lesse (00:30:15)** Humans.

<!-- T092P01 -->
**莱克斯（00:30:15）** 就是得——毕竟如今这个时代——

**Lex Fridman (00:30:15)** Just had– in this day and age-

<!-- T093P01 -->
**凯特琳（00:30:16）** 澄清得好。

**Katelyn Lesse (00:30:16)** Good clarification

<!-- T094P01 -->
**莱克斯（00:30:17）** ……澄清一下。

**Lex Fridman (00:30:17)** … just to clarify.

<!-- T095P01 -->
**凯特琳（00:30:18）** 对，没错。

**Katelyn Lesse (00:30:18)** Yeah, exactly.

<!-- T096P01 -->
**莱克斯（00:30:18）** 现在说到团队，我们得澄清一下。

**Lex Fridman (00:30:18)** With teams at this point, we have to clarify.

<!-- T097P01 -->
**凯特琳（00:30:21）** 对，没错。为了把东西做出来、发布出去，有些决定挺有意思，因为并非每个问题都有正确答案，你懂吧。有时候得优先考虑速度，有时候又得让用户用起来更舒服，或者别的什么。但这些都是需要人来做的判断，需要花时间思考、探索各种选择之类的。

**Katelyn Lesse (00:30:21)** Yeah, exactly. And the interesting thing about the decisions that have to get made to get stuff built and shipped is not every problem has a right answer, if that makes sense. You’re maybe saying you’re gonna optimize in one moment for speed, or in one moment you’re gonna optimize for a more beautiful user experience, or whatever it might be. But those are all kind of judgment decisions that humans need to make and spend time just, like, thinking and exploring options, and all of those sorts of things.

<!-- T098P01 -->
**凯特琳（00:30:51）** 所以没错，我们每天确实花很多时间跟 Claude 打交道，但我觉得，原来动手敲键盘、实现功能、写代码的时间，更多地转移到了跟别人交流、思考、琢磨该怎么设计解决方案上。

**Katelyn Lesse (00:30:51)** So yes, there’s obviously a ton of time spent interacting with Claude on any given day at any given moment, but I would say more of the balance has shifted towards replacing the time putting hands on keyboard, implementing and writing lines of code, to interacting with other humans, thinking, designing these types of problems instead.

<!-- T099P01 -->
**鲍里斯（00:31:12）** 不过我肯定有不少工程师……这话我得看着你说，鲍里斯，Anthropic 也有这样的人，他们花……因为你说的是，好，有个不错的工作生活平衡。不是，人与 AI 的平衡。凯特琳说得特别像“对，挺好的”。可与此同时，我敢说 Anthropic 有些工程师一天到晚都在跟 Claude 聊天。

**Boris Cherny (00:31:12)** But I’m sure there’s quite a few engineer… I’m gonna look at you, Boris, also at Anthropic who spend… ‘Cause you’re making it, okay, there’s a nice work-life balance. No, not work-life balance, but human-AI balance. Katelyn’s being very, like, “Yeah, it’s very nice.” And then meanwhile, I’m pretty sure there’s engineers at Anthropic that are like very high percentage of the day spent talking to Claude.

> 译注：原稿将这段话标作鲍里斯，但说话人正对着鲍里斯发问，又以第三人称提到凯特琳，按上下文推测可能是莱克斯。署名照录。

<!-- T100P01 -->
**凯特琳（00:31:38）** 哦，那当然。有些——

**Katelyn Lesse (00:31:38)** Oh, totally. There’s-

<!-- T101P01 -->
**鲍里斯（00:31:40）** 那，那就很像我，因为——

**Boris Cherny (00:31:40)** That, that’s like me for-

<!-- T102P01 -->
**凯特琳（00:31:41）** 对对对。当然，大家确实花很多时间跟 Claude 聊。不过我觉得，Claude 这些模型越来越擅长在更长的上下文里工作——所以能承担运行更久的任务。也就是说，像刚才说的，你可以比较含糊地说“去做这件事”，它们就自己跑起来。以前可能更需要人参与，来来回回地——

**Katelyn Lesse (00:31:41)** Yeah, yeah, yeah. I think it’s, of course, people are spending a lot of time talking to Claude. But again, I think because Claude, the models have gotten better at working for longer contexts- … they’ve therefore been able to take on longer running tasks, which means to the point earlier, you can give them kind of a more vague, “Go do this thing,” and they’ll go off and run. And so I think it used to be a little bit more human in the loop, like talking back and forth-

<!-- T103P01 -->
**凯特琳（00:32:07）** ……跟 Claude 交流才能做成事。现在越来越多事情转向这种更自主、运行更久的任务。当然你还是得进去引导、回应、帮它解决卡点，诸如此类，但次数少了。以前有个梗嘛，就是有人在好多终端之间来回切换，开着——

**Katelyn Lesse (00:32:07)** … to Claude in order to get something done, and I think more and more things have shifted towards these more autonomous long-running tasks. So again, you still have to get in there and steer or respond or unblock or whatever it might be, but it’s less, you know, there was kind of the meme of what we used to have, like, you know, someone like multiplexing terminals of like-

<!-- T104P01 -->
**凯特琳（00:32:26）** ……无数个 Claude 会话，每个都需要人参与。现在互动模式差别很大，因为你在 Slack 里工作，或者在别的地方工作，智能体在外面把事情做了，不会每一小步都来烦你。我们能做到这一点，是因为有自动模式这类工具。对我们来说，Claude 想执行操作或调用工具时，我们会让模型判断这件事是否合适、是否该放行，还是该找人帮忙。

**Katelyn Lesse (00:32:26)** … a million Claude sessions that were like human in the loop active Claude sessions. And now I think the interaction pattern is much different because you’re working in Slack, or you’re working wherever you are with your agents that are off getting work done, and they’re not, like, constantly bugging you for every single tiny step that they wanna be able to take. And we’ve been able to do that because of tools like auto mode that, which is for us, if Claude wants to take an action or call a tool, we’ll let the model decide if that is a good thing it should allow, or if it should ask a human for help.

<!-- T105P01 -->
**凯特琳（00:32:57）** 我觉得我们构建的就是这类工具，让大家的智能体能跑得更久。我可不想只挑好听的说，好像我们整天凑在一起聊天，合力解决有趣的问题，虽然我们确实常做这些事。我真觉得，这很大程度上得益于智能体能持续运行更久——不用一直找人帮忙也能把事做完。

**Katelyn Lesse (00:32:57)** And I think that these are the sorts of tools that we’re building so that people can let their agents run for longer. So definitely not trying to just paint this rosy picture that we’re all just hanging out with each other and solving interesting problems together, which we are doing a lot of. I really do think a lot of that is unblocked by the fact that agents can be more persistent and- … and get work done without needing human help all the time.

<!-- T106P01 -->
**鲍里斯（00:33:18）** 对，完全是。这些年变化很大。以前没有 Claude，我大概一天有 90% 的时间都坐在电脑前写代码，深入思考某个问题。后来……Claude 写代码开始变得很厉害时，我想大概还是那样，因为我绝对也是那种同时开一堆终端的人。你得跳来跳去，帮这个 Claude 扫清障碍，帮那个 Claude，再帮这个 Claude 回答问题，然后回到第一个 Claude。

**Boris Cherny (00:33:18)** Yeah, totally. It’s changed a lot over the years. Before Claude, I was, you know, at my computer coding, deeply thinking about some problem, probably like 90% of the day. With… When Claude started to get really good at coding, then I think it probably stayed that way, ’cause I was definitely one of these people multiplexing a bunch of terminals. You just have to, like, jump around and, you know, unblock this Claude, and help this Claude, and help this Claude answer this question, then go back to the first Claude.

<!-- T107P01 -->
**鲍里斯（00:33:47）** 你就一直到处转。我想这正是我们做的事，就是让 Claude 跑得更久。一部分靠模型训练，一部分靠更好的环境，让它在电脑合上时也有地方运行。另一部分就是自动模式。对，这个作用巨大。我想现在我一天大概 50% 的时间跟 Claude 聊，可能 50% 跟人聊，差不多吧。

**Boris Cherny (00:33:47)** You’re kinda always just kind of going around. And that’s, I think that’s exactly what we’ve done is, like, we’ve helped Claude run for longer, and that’s been part model training, part kinda better environment so that it has a place where it can run while the computer is closed. And the other part has been auto mode. Yeah, like that’s been huge. I think these days I probably spend 50% of my day talking to Claude, maybe 50% talking to people, something like that.

<!-- T108P01 -->
**凯特琳（00:34:17）** 嗯，这可能也跟你的职位、领导角色有关。因为你说 90%，我发现除了做播客之类的事，我——我这儿还是稳稳当当的 90%。什么都没变，只是方式不同了。因为同时管理多个终端时，需要人介入的地方越少，你能接的任务就越多。任务可以非常大。其实有时任务越大，互动反倒越少。但你可以……我是说，或许这只能说明我的生活有多乱，有那么多小问题要解决。我感觉有生以来第一次，我真的能把它们解决了。

**Katelyn Lesse (00:34:17)** Well, that might have to do also with your position in terms of your leadership role also. ‘Cause I as you say 90%, I find myself being outside of doing podcast type things. I- I’m pretty solidly at that 90%. Just nothing has changed. It’s just different. Because what happens in terms of multiplexing terminals, the less human in the loop is needed, the more tasks you can take on. And those tasks can be really big. In fact, sometimes the bigger the task, the less interaction is needed. But then you can s… I mean, maybe it just speaks to how much of a mess my life is, that there’s a lot of small problems to solve. And I feel like for the first time ever, I’m actually getting to solve them.

> 译注：原稿标作凯特琳，说话人却提到自己做播客，可能仍是莱克斯在追问。未核听音频，保留原署名。

<!-- T109P01 -->
**鲍里斯（00:35:07）** 有一点对我有帮助，就是往上一层看。如果我总是在重复做同类任务，或者有一堆小任务……但它们都跟踪记录在邮件之类的地方，我就试着提升一层，让 Claude 接管那个更高层次的事。这有点帮助。不过你看，我是工程师，整天都在写代码，我就是这么过的。但工程师从来就不只是写代码，对吧？我们还做一大堆别的事，比如调试、性能分析、读错误报告。我一直在跟用户交流，我们也希望团队里每个工程师都这样做。

**Boris Cherny (00:35:07)** The thing that’s helped me a bit is kinda going up a level. When I tend to do the same kinds of tasks over and over, or like a bunch of small tasks or… But it’s all tracked in email or something like that. I’ll try to go up a level and just have Claude own that higher level thing. And that helps a little bit. But I mean, look, I’m an engineer. I’m coding all day. So that’s what I’m doing. But the thing is like for engineers, it’s never just been writing code, right? There’s all this other stuff we do. We do like, we do debugging, we do performance profiling, we read through bug reports. I’m talking to users all the time, and this is something we expect every single engineer on the team to do.

<!-- T110P01 -->
**凯特琳（00:35:44）** 那么从你醒来到第一次跟 Claude 互动，是 30 秒左右？还是五分钟？

**Katelyn Lesse (00:35:44)** So from the moment you wake up to your first interaction Claude, is this like 30 seconds? Is it five minutes?

<!-- T111P01 -->
**鲍里斯（00:35:52）** 大概 30 秒。

**Boris Cherny (00:35:52)** Probably 30 seconds.

<!-- T112P01 -->
**凯特琳（00:35:53）** 好。那从你最后一次跟 Claude 互动到睡着，这个间隔是多少？也大概 30 秒？

**Katelyn Lesse (00:35:53)** Okay. All right. And what, so, and then the moment you fall asleep the delta, the time between your last interaction with Claude and the moment you fall asleep is what? Also 30 seconds, about?

<!-- T113P01 -->
**鲍里斯（00:36:07）** 五分钟左右。

**Boris Cherny (00:36:07)** Like five minutes.

<!-- T114P01 -->
**凯特琳（00:36:08）** 五分钟？那睡前你会尽量做什么？尽可能多启动一些任务？是不是知道自己已经启动了好多重大工作——就能安心睡觉了？

**Katelyn Lesse (00:36:08)** Five minutes? So what do you try to do before bed? Do you try to launch as many things as possible? Is there kind of this feeling where you can sleep easy knowing- … you’ve launched a lot of major efforts-

<!-- T115P01 -->
**鲍里斯（00:36:21）** 以前是那样。

**Boris Cherny (00:36:21)** That’s what it used to be

<!-- T116P01 -->
**凯特琳（00:36:22）** ……跑一整夜？

**Katelyn Lesse (00:36:22)** … into the night?

<!-- T117P01 -->
**鲍里斯（00:36:22）** 以前是那样。我……奇怪的是，模型进步得太快了，我用模型的方式也一直在变。比如六个月前，我可能会说，能启动多少个 Claude 就启动多少个，让它们跑一整夜，还会尽量把最大的工作安排进去。但现在 Claude 一直在做这些工作，所以我其实不常需要这样启动东西。有时我会安排任务过夜，但一天中任何时候，我都有几百、几千个智能体在外面做事，真不用留到晚上。

**Boris Cherny (00:36:22)** That’s what it used to be. I… The, again, the weird thing is the model gets better so quickly, the way that I use the model keeps changing as a result. So maybe six months ago, my answer would have been, I try to launch as many Claudes as I can so they run overnight. And I try to, like, schedule the biggest work. But now what’s happening is that Claude is just continuously doing this work. So I don’t really need to launch stuff like this very often. So sometimes I’ll launch something overnight, but at any moment of the day, I have hundreds, thousands of agents that are out and doing stuff, and I don’t really need to save this for overnight.

## 六个终端标签页之后

<!-- T118P01 -->
**莱克斯（00:36:56）** 能谈谈你和团队工程师的多任务处理能力吗？比如多少……我知道人与人差别很大，但人的脑子一次能管理多少项目和会话？你观察到的是什么情况？

**Lex Fridman (00:36:56)** Can you speak to your and the engineers and your team’s ability to multitask? So, like, how many… And I’m sure there’s a lot of differences between people, but how many, like, projects and sessions can the human mind manage at any one time? What do you find to be the case?

<!-- T119P01 -->
**鲍里斯（00:37:15）** 就终端标签页而言，我那时大概能管六个。

**Boris Cherny (00:37:15)** I think for terminal tabs, for me, it was six.

<!-- T120P01 -->
**莱克斯（00:37:18）** 六个？

**Lex Fridman (00:37:18)** Six?

<!-- T121P01 -->
**鲍里斯（00:37:19）** 老实说我觉得这是产品设计问题。因为有一阵子是这样的……我们推出 Claude Code，它在终端里运行，是一个你能跟它聊天的 Claude。那时模型没那么好，所以你得一直在场，得真跟它交流，参与对话。模型变好后，人们自然就开始这么做，好，等模型干活时就启动第二个 Claude，然后，唉，又得等这个干活，于是启动第三个，就这样不停启动。到某个时候，你就到了能启动的 Claude 数量上限，因为等你启动第六个，第一个就需要你关注了，你只好回去。

**Boris Cherny (00:37:19)** I think this was a product design problem, to be honest. ‘Cause for a while, what happened was… So we launched Claude Code. It runs in the terminal. It’s a Claude that you talk to, and back then the model wasn’t very good, so you had to really be there. You had to really talk to it and be in that conversation. And as the model got better, what people naturally started to do is, okay, you’re waiting for the model to work, so you start a second Claude, and then, ugh, you’re waiting for that one to work, so you start a third Claude, and you just, like, keep starting these Claudes. And then at some point, you kind of, like, launch the maximum number of Claudes because by the time you start the sixth one, the first one needs your attention, and so you go back.

<!-- T122P01 -->
**鲍里斯（00:37:56）** 我觉得我们无意中设计出一种像 TikTok 之类的产品体验。注意力被切碎了，就像刷信息流。上下文，好，换个上下文。这刚才说的是啥来着？哦对，是这个。这是这个 Claude 需要的。另一个是什么来着？好。然后你就不断在这些上下文里来回切，特别碎，感觉确实不好。所以我觉得 Projects 是一种解法，在 Slack 里 @Claude 是另一种。

**Boris Cherny (00:37:56)** And I think we accidentally designed this product experience where it feels like TikTok or something. Your attention is fragmented. It’s like scrolling through a feed. It’s like context, okay, new context. What was that about again? Oh, right, it’s this. Here’s the thing that Claude needs. What was the other one? Okay. And then you kind of keep going back through all this context, and it’s just very fragmented, and it honestly feels bad. So this is a place where I think projects are one of the answers. Tag is another one of the answers.

<!-- T123P01 -->
**鲍里斯（00:38:25）** 我们也在想很多办法，怎么减少这种注意力碎片化，让你感觉自己没有在一堆事情间跳来跳去，感觉 Claude 是个善于沟通、善于合作的伙伴。它需要什么时，会把必要的上下文告诉你。

**Boris Cherny (00:38:25)** And there’s a lot of ideas we’re thinking about in this space about how to reduce this attention fragmentation problem such that it doesn’t feel like you’re jumping around a bunch of stuff, and it feels like Claude is a good communicator, a good collaborator. It gives you the context it needs when it needs something.

<!-- T124P01 -->
**莱克斯（00:38:43）** 能解释一下 Projects 吗？能不能就这个方向一起发散想想？因为我自己确实也有这种体验，疯狂地在任务间切换，用有限的脑力持续掌握各件事的进度、知道哪里需要我，实在很难。你说到点子上了，这感觉就是个界面挑战，也许能解决。当然我们知道人的大脑这个界面有局限。考虑到这些局限，这几乎也是 Claude Code 要解决的用户体验挑战。

**Lex Fridman (00:38:43)** Can you explain projects, and can you actually just brainstorm about this space? Because I do find that to be my own experience, that there is a kind of a manic switching between tasks, and it’s very hard to use the limited brain to get a continued sense of the status of things, where I’m needed. It does feel, I think you put your finger on it, is like, it does feel like an interface challenge, like a… That’s maybe solvable. And by that we don’t mean there’s definitely limitations in this interface in the human brain. But, like, given those limitations, it’s also a UX almost challenge for Claude Code to solve.

<!-- T125P01 -->
**鲍里斯（00:39:30）** 有一种好感觉和一种坏感觉。好的感觉是专注和心流，进入某种心流状态。坏的感觉就是注意力彻底碎了，你不断跳来跳去，照看这些 Claude，试图弄清发生了什么。Projects 的思路，基本上就是把抽象层次往上提一级。你启动一个项目，它大致对应一个工作领域。比如项目可能是为……它是为一个应用，不是为一个功能。所以你总想往上一层走。你给 Claude 分配事情，在项目里跟它交谈，Claude 再启动其他 Claude 来做这些事。

**Boris Cherny (00:39:30)** There’s a good feeling and a bad feeling. I think the good feeling is focus and flow, getting into some kind of flow state. I think the bad feeling is this totally fragmented attention where you just keep jumping around and tending to the Claudes and trying to figure out what’s going on. So the idea with projects is essentially it’s one abstraction layer up. You start a project, and the idea is it’s kind of like one area of work. So a project might be for… It’s not for a feature, it’s for an app. So you kind of, you always want to go, like, one layer up. You give Claude stuff to do, and you talk to Claude in the project, and Claude will start other Claudes that will do this work.

<!-- T126P01 -->
**鲍里斯（00:40:10）** 其他 Claude 会互相交流，也会跟项目交流，只有需要你关注时，项目才把事情提出来。它会告诉你“这是我做的，这是我需要你帮忙的”。现在我交互的对象是项目，不再跟项目下面的 Claude 交互。挺有意思，这跟程序员一直做的事一样，同样是抽象，只不过现在我们把它应用到了用户界面和产品体验本身。

**Boris Cherny (00:40:10)** The other Claudes will talk to each other, they’ll talk to the project, and only when it needs your attention will it surface stuff. And it’ll tell you, “Here’s what I did. Here’s the help that I need.” And the thing that I interact with now is the project. I’m no longer interacting with the Claudes under the project. And it’s funny, this is the same thing that programmers have always done. It’s the same abstraction thing, but now we’re applying it to the UI and to the product experience itself.

<!-- T127P01 -->
**凯特琳（00:40:41）** 对，我想……我可能会说，想想做成一件事需要什么，比如做新功能、做应用、迭代系统的某部分，从究竟要做什么，到设计怎么做，再到实际实现，再到跟所有需要达成共识的相关方沟通，还有各种环节。现在好几个环节都快了很多，尤其是动手写代码这一环。这样一来，大家就能同时推进更多事情。

**Katelyn Lesse (00:40:41)** Yeah, I think it’s… One of the things that I’d maybe say is when you think about what it takes to get something done, like you’re building a new feature, you’re building an app, you’re iterating on some part of a system, there’s everything from what are we even gonna build to what is the design of how we’re gonna build it to now we’re gonna implement to I’m gonna talk to all the stakeholders who have to get aligned and, like, all of those different pieces. And I think the thing that we’ve enabled people to do now is because you’re so accelerated in especially the writing code implementation part, but also some of those other parts, you’re able to parallelize more of those things at once.

<!-- T128P01 -->
**凯特琳（00:41:21）** 再想想一个还负责维护系统的普通工程师，陆续有错误报告之类的事进来，你得打断心流去处理。我们也能让持续运行的智能体来处理更多这类事。以前这些事占着工程师的时间，你会说，好，一个工程团队应该有多少人，假设八个吧。以前工程师最讨厌同时接多个项目。

**Katelyn Lesse (00:41:21)** And then think about a typical engineer who’s also maintaining a system, and so bugs are coming in or whatever it might be that you have to go and break your flow and deal with. And we’ve also been able to get persistent agents running that deal with more of those parts of things. So all these things that used to take up an engineer’s time, you used to say, okay, an engineering team should be whatever, call it eight engineers, and engineers always used to hate if you took on more than one project at a time.

<!-- T129P01 -->
**凯特琳（00:41:51）** 他们总说“我在切换上下文”，那感觉很挫败。大家就一起把一个项目快点做完，再去做别的，抵住那种说“四个人做这个，四个人做那个”的诱惑。但现在我会说，每个工程师参与的项目数，我说的未必……我知道它可能跟 Claude Code 的项目一一对应，但我指的是工程团队为了改进系统而列进开发计划的项目。每个工程师可能同时参与几个。

**Katelyn Lesse (00:41:51)** They always used to say, “I’m context switching,” and it’s a frustrating feeling, and let’s just all, like, work together and get that one project done quicker and then go do something else and fight that temptation to say, like, “Well, four of you could do this and four of you could do that.” But now I would say per engineer, the number of projects, and I don’t necessarily mean… I know it could map one-to-one to a project in Claude Code, but I just mean, like, a project that an engineering team would put on a roadmap to evolve a system in some way. Each individual engineer is probably involved in a few at once.

<!-- T130P01 -->
**凯特琳（00:42:22）** 所以拿一个五人团队来说，同一时间可能有十个、二十个项目在推进。我觉得这就是工作方式的变化，大家花时间的方式很不一样。有些事仍然需要很长的实际时间，比如安全地向系统发布变更，你会说“先对百分之一的用户开启一天，确保没出问题，再慢慢扩大”。这些事还是得按那种慢节奏，实打实地等那么久。

**Katelyn Lesse (00:42:22)** And so the whole team is ultimately getting, you know, let’s call it a five-person engineering team. You might be talking about something like 10, 20, like, projects that are happening at any given time. So I think it’s just a working model change. I think people are just spending their time- in pretty different ways. And some of the things that still take a lot of wall clock time, like safely rolling out a change to a system or something like that, where you say, you know, “We’ll turn it on for one percent for a day and make sure nothing’s going wrong, and then we’ll slowly ramp it up.” These things still happen in that same kind of slow wall clock time sort of way.

<figure style="margin: 1.4em auto; max-width: 690px;">
  <a href="/uploads/2026/12/claude-lex/kanban.webp"><img src="/uploads/2026/12/claude-lex/kanban.webp" alt="软件看板上依次排着待办、编码、测试、验收等栏目" width="900" height="204" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>一张软件开发看板示例。写代码只是其中一栏。即使团队能同时推进十几个项目，测试和上线仍要花时间。 图源为 <a href="https://commons.wikimedia.org/wiki/File:Kanban_Board_for_software_development_teams.png">瑜珈熊</a>，<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>（转为 WebP）。</small></figcaption>
</figure>

<!-- T131P01 -->
**凯特琳（00:43:03）** 而在这段时间里，一个人能做的事更多了，同时还能避免那种谁都不喜欢的、来回换思路的别扭劲儿。

**Katelyn Lesse (00:43:03)** And there’s just more that somebody can be doing in that given time, even while avoiding the, the kind of like, you know, context switching, uncomfortable feeling that people don’t like.

<!-- T132P01 -->
**鲍里斯（00:43:14）** 我完全同意。工程师的工作里，有些环节从头到尾都已经自动化了。比如代码审查。以前一个工程师写了代码，通常要第二个工程师审查才能合入。现在完全自动化了。审查之后还得判断这个变更该不该合入，这一块现在也完全自动化了。维护代码呢，代码写完后确保错误修好、运行够快、足够可靠，还没完全自动化，但肯定在往那边走。优化代码、提升性能也是一样。

**Boris Cherny (00:43:14)** I totally agree. Like some parts of the, you know, like the thing of being an engineer, like the whole process we’ve fully automated. This is like code review. So when engine… when an one engineer writes code, traditionally you have a second engineer that reviews the code before it goes in. This is now fully automated. Then there’s another piece around figuring out should that change go in after it’s been reviewed. This is now fully automated. Maintaining the code. So after the code is written, making sure that bugs are fixed, making sure that it runs quickly, making sure it’s reliable. This is not yet fully automated, but we’re definitely on the way there. Same thing for optimizing code, kind of improving the performance of it.

<!-- T133P01 -->
**鲍里斯（00:43:55）** 我们还没真正自动化的是开发新功能、想出新点子，这恰好也是我觉得最好玩的部分，也是模型最不擅长的部分。所以现在工程师就把时间花在这上面。我觉得从团队能做多少事这个角度看很有意思。我也会从个人角度想，一个工程师的产出是多少？如今在 Anthropic，一个工程师做的工作，可能相当于几年前十个或一百个工程师。碰到某些任务，可能还不止这个数。但这大致是我们现在看到的范围，而且还在不断增长。

**Boris Cherny (00:43:55)** The thing that we haven’t really automated yet is building new features, coming up with new ideas, and that also happens to be the thing that’s the most fun for me, and the thing that the model was the worst at. So now that’s the way that engineers spend time. And when we think about, like, I think this like how many things a team can do is a really cool way to think about it. And I think about it at the individual level, like what is the output of one engineer? Nowadays at Anthropic, one engineer does the work of maybe ten or a hundred engineers a couple years ago. And for some kind of workloads, it’s maybe even more than that. But that’s typically the distribution that we’re seeing right now, and it’s just continuing to increase.

> 译注：十倍、百倍是鲍里斯对团队内部工作量的估计。此处没有给出统一的测量方法或可供比较的基准。

<!-- T134P01 -->
**鲍里斯（00:44:34）** 所以一个人的产出越来越高，这意味着一个人能负责越来越大的问题，对他们来说也更有趣、更有挑战。

**Boris Cherny (00:44:34)** So the output of one person just keeps getting higher and higher and higher, which means one person can own bigger and bigger problems, which is also more fun and more challenging for them.

## 从一个点子到代码上线

<!-- T135P01 -->
**莱克斯（00:44:43）** 能带我走一遍从想法到代码合并请求（PR）获准合入的全过程吗？比如在你自己的生活里，想象你坐着喝咖啡，或者什么，然后想到“哦，不知道能不能加这个功能”。从灵光一闪，到真正变成上线的代码。

**Lex Fridman (00:44:43)** Can you take me through the full journey from idea to a pull request being merged? Like, what is the, what is the process? Maybe in your own, in your own life, think like you’re sitting there sipping on coffee or, and you think, “Oh, I wonder if we can add this feature.” From that moment, like the light bulb going off to it becoming actual code that lives and is shipped.

<!-- T136P01 -->
**凯特琳（00:45:06）** 或者他对着手机嘟囔。

**Katelyn Lesse (00:45:06)** Or he mumbles into his phone.

<!-- T137P01 -->
**莱克斯（00:45:08）** 对，嘟囔。

**Lex Fridman (00:45:08)** Yeah, mumbles.

<!-- T138P01 -->
**鲍里斯（00:45:09）** 对，前几天有件挺好玩的事。我在一个反馈频道发消息说“嘿，有个功能太棒了。不管是谁写的，真是太好了。谢谢你做出来。”就是我们在桌面应用里内部测试的一个新功能。团队里另一个工程师回说“嘿，鲍里斯，我觉得是你做的。”我说“等等，什么？”于是我们去查，结果前一天——就是前一天晚上，我对机器人嘟囔了几句，它就写了这个功能。它把功能做出来了，正是我想要的东西。

**Boris Cherny (00:45:09)** Yeah. So this funny thing happened the other day. I posted in one of our feedback channels, and I was like, “Hey, there’s this feature and it’s amazing. Whoever wrote it, this is just like awesome. Thank you for building it.” And it was just like some new feature that we were testing in the desktop app internally. And a different engineer on the team commented back, and they were like, “Hey, Boris, I think it was you.” And I was like, “Wait, what?” And so we looked at it, and what happened is the day before- … like the night before, I mumbled something to my bot, and it wrote the feature. It built it. It was exactly the thing that I wanted.

<!-- T139P01 -->
**鲍里斯（00:45:42）** 它提交了代码，另一个 Claude 审查代码，再一个 Claude 扫描安全问题，再一个检查隐私问题。通过所有检查后，另一个 Claude 批准了，然后代码合入，进了员工使用的版本，我第二天就看到了。所以我觉得现在这其实挺典型的。通常我会记得是自己做的。

**Boris Cherny (00:45:42)** It put up the code. Another Claude reviewed the code. Another Claude scanned for security. Another Claude scanned for privacy stuff. It passed all these checks, and another Claude approved it, and then it landed, and then it went into the employee build, and I saw it the next day. And so this is, I think, actually fairly typical now. Usually, I remember that I did it.

<!-- T140P01 -->
**莱克斯（00:46:03）** 这次它——

**Lex Fridman (00:46:03)** In this case it-

<!-- T141P01 -->
**鲍里斯（00:46:04）** 这回就是几次嘟囔之间的一句嘟囔。

**Boris Cherny (00:46:04)** But this was just like a mumbling between the mumblings.

<!-- T142P01 -->
**莱克斯（00:46:07）** 你上一次长时间没跟 Claude 说话是什么时候？九十年代的某个时候？没有。

**Lex Fridman (00:46:07)** When was the last time you didn’t talk to Claude for a prolonged period of time? Was it in the nineties at some point? No.

<!-- T143P01 -->
**鲍里斯（00:46:19）** 挺有意思，这工作很奇怪，因为我作为程序员一直都会梦到工作。即使不工作，人在家里，我也会梦到问题，总在想问题。这一点很特别，因为我真的没法停止思考自己在做的问题。实在太好玩、太有意思了。不过几周前我确实彻底离线了，休了几天假。

**Boris Cherny (00:46:19)** It’s funny. This is a weird job because I, as a programmer, I’ve always dreamed about my work. Like even when I’m not working, you know, I’m at home, the– I dream about problems, and I always think about problems, and this is a unique thing because I literally cannot stop thinking about the problems that I work on. And it’s just so fun. It’s just so interesting. So actually, I did unplug a couple weeks ago. I took a few days off.

<!-- T144P01 -->
**莱克斯（00:46:47）** 什么感觉？

**Lex Fridman (00:46:47)** What did it feel like?

<!-- T145P01 -->
**鲍里斯（00:46:49）** 挺奇怪的。我脑子里有好多点子，就想让 Claude 去做。所以我把它们记下来，过几天再让 Claude 做。

**Boris Cherny (00:46:49)** It’s kind of weird. I had all these ideas, and I just wanted to have Claude do it. So I wrote them down instead and then had Claude do it a couple days later.

<!-- T146P01 -->
**莱克斯（00:47:01）** 我说的就是这个，离线录音。知道 Claude 不会立刻去做，你反而给自己留出了认真思考的空间，然后录下很长的消息。我想我录过长达好几个小时的提示，就是一直漫谈。挺酷的体验。

**Lex Fridman (00:47:01)** That’s what I’m telling you, the offline recording. When you know that Claude is not going to do it immediately, you actually give yourself space to really think and say like, record really long messages. Like I’ve recorded, I guess, like multi-hour long prompts where you’re just rambling. It’s a cool experience.

<!-- T147P01 -->
**鲍里斯（00:47:29）** 对对对。有时我会用双向语音模式。比如有一次真……前几天我开车去优胜美地，大概要三个小时车程。

**Boris Cherny (00:47:29)** Yeah, yeah, yeah. Sometimes I use the two-way voice mode for that. So in a really… I was driving to Yosemite the other day. It’s like a three-hour car ride.

<figure style="margin: 1.4em auto; max-width: 690px;">
  <a href="/uploads/2026/12/claude-lex/valley.webp"><img src="/uploads/2026/12/claude-lex/valley.webp" alt="从隧道观景点望向优胜美地山谷，两侧是花岗岩峭壁" width="1500" height="996" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>从隧道观景点望去的优胜美地。鲍里斯说，去那里的三个小时车程，正好够他和 Claude 一起琢磨新点子。 图源为 <a href="https://commons.wikimedia.org/wiki/File:Yosemite_Valley_from_Tunnel.jpg">Williamgayde</a>，<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>（转为 WebP）。</small></figcaption>
</figure>

<!-- T148P01 -->
**鲍里斯（00:47:38）** 我喜欢优胜美地，经常去。我一路都在跟 Claude 聊，就说“嘿”，然后我们一起琢磨点子，接着 Claude 就去干活。它会查询数据，再去 GitHub 上读东西、读代码，试做一些原型。我们开车的时候，它就在构建、测试。到地方时，它——我觉得最后结果挺不错。有意思的是，它就像个合作者，能做越来越多其实挺烦人的事。这样我就能专注于这些想法，这才是惊人的地方。

**Boris Cherny (00:47:38)** I love Yosemite. I go there all the time. And I was just talking to Claude the whole time, and I was like, “Hey,” like, and we were just kind of jamming on ideas, and then Claude would go off. It would do a data query, and then it would go off, and it would read GitHub and read the code for stuff, and it would try some prototypes. Like as we were driving, it was building the stuff and testing the stuff. And by the time we got there, it– I think we ended up at a pretty good place. But it’s interesting. It’s like a, it’s this collaborator, and it can just do more and more of the stuff that is actually kind of annoying. So I can focus on these ideas. That’s the amazing part.

## 给家里的灯泡写个应用

<!-- T149P01 -->
**莱克斯（00:48:14）** 你提到 Anthropic 很多工程师的生产力现在达到了原来的十倍、百倍。自然就会问，既然他们高效这么多，解决的问题越来越多，跳出来看看世界全貌，你觉得世上还有多少问题可以用这种办法解决？你觉得未来几年我们会把问题全解决，还是会一直有问题？能写出来改善人类体验的应用数量实在巨大。

**Lex Fridman (00:48:14)** So you mentioned that many of the engineers at Anthropic are now ten X-ing, hundred X-ing their productivity. So then the natural question is, if they’re that much more productive, they’re solving more and more problems, stepping out and looking at the big picture of the world, what do you think about the space of problems that are amenable to solution? Do you think- we’ll solve all the problems in the next couple years, or is it just going to continue? There’s just a huge number of applications that could be written that enhance human experience.

<!-- T150P01 -->
**鲍里斯（00:48:53）** 那我们想想，现存问题里有百分之多少今天已经用软件解决了。

**Boris Cherny (00:48:53)** So let’s think about the problems that exist and what percent of them are solved with software today.

<!-- T151P01 -->
**鲍里斯（00:48:59）** 大概问题很多，解决掉的没多少。我觉得原因其实是经济上的，因为今天用软件解决问题的是程序员，他们往往受雇于公司。对公司而言，解决问题有一定成本。如果从商业角度不划算，公司就不会做。如果不值得占用程序员的时间，就不会去做。但这正在改变，因为我们正进入一个人人都能构建软件的世界。这也是我们做的事、我能参与的工作里最让我兴奋的。以前懂得怎么构建软件的只有我们程序员。世界上有多少来着？

**Boris Cherny (00:48:59)** It’s probably there’s a lot of problems, not a lot of them are solved. And I think the reason is actually economic because the people that solve software problems today are programmers. They’re often employed by companies. And for a company, there’s a particular cost to solving a problem. If it doesn’t make business sense to solve it, they’re just not gonna pursue it. If it’s not worth a programmer’s time, you’re not gonna pursue it. But this is changing because now we’re entering a world where anyone is able to build software, and this is just the most exciting thing to me about kind of what we’re doing and, like, what I get to work on, is this knowledge of building software, it used to just be us programmers that knew how to do it. And, you know, there’s what?

<!-- T152P01 -->
**鲍里斯（00:49:44）** 大概五千万人。跟全世界人口相比并不多。但现在，只要会给 Claude 提示，任何人都能当场做出自己想要的软件，解决自己的问题，那种问题你知道，没有公司会花时间管。举个例子，前几天我买了个智能灯泡，在家装好，现在家里有几个这种灯泡，配的应用糟糕透了，我都不知道怎么用。于是我就让 Claude 搞清这些灯泡怎么工作。它看了我的 Wi-Fi，弄明白灯泡用的协议，给我做了个漂亮的应用。

**Boris Cherny (00:49:44)** Like fifty million of us in the world. There’s not that many compared to the number of people. But now we’re entering a world where anyone that can prompt Claude is able to build whatever software they want in the moment, and it can solve the problem that they have that, you know, no company would ever spend time on this. Like, for example, I had this smart light bulb that I got the other day, and I set it up at home, and we have a few of these, like, smart light bulbs now, and it comes with this app that’s absolutely terrible. I couldn’t figure out how to use it. And so I just had Claude figure out how these light bulbs work, and it looked at my Wi-Fi, and it figured out this, like, protocol that the light bulbs were using, and it built this beautiful app for me.

<!-- T153P01 -->
**鲍里斯（00:50:26）** 特别实用。我走来走去用着它，妻子看到了就问“嘿，我也能用吗？”我说“嘿，Claude，能给她也装上吗？”于是它从她的邮件里找到了邮箱地址，然后——设置了一个 TestFlight 账户，这事我好像从没手动做过。它用的是——用操作电脑的功能把这一切设置好，邀请她，把应用发过去，她就有了。她开始跟我提想加的功能，因为有了应用，总还有更多事能做。软件永远做不完。我就跟 Claude 说“嘿，能不能想个办法，让她直接提功能需求？”

**Boris Cherny (00:50:26)** And it was just very useful. I was, like, walking around. I was using it, and then my wife saw that I was using it, and she was like, “Hey, can I get it too?” And I was like, “Hey, Claude, can you give her that?” And so it found her email address from her email and- … it set up a TestFlight account, which I don’t think I’ve actually ever done by hand. But it used– computer used to set this up, and then it invited her and sent her this app, and she has the app. And she was asking me for features that she wanted to build ’cause, you know, there’s this app, but, you know, there’s always more stuff that you can do. Software never ends. And I told Claude, “Hey, can you build some way so she can just do feature requests?”

> 译注：原稿的 “computer used” 语句不完整，结合上下文理解为 Claude 操作电脑完成设置。

<!-- T154P01 -->
**鲍里斯（00:51:03）** 于是 Claude 做了个表单，她把东西填进去，发给 Claude。Claude 做出功能——在 TestFlight 发布新版本，三十分钟后，她手机上的应用就更新了。现在她可以对着手机嘟囔，完全不懂编程，应用就自动更新了，简直像魔法。我觉得这就是软件的未来。我觉得很快写软件最多的就不会是工程师了。非工程师写的软件量会远远超过工程师，而且这很快就会发生。

**Boris Cherny (00:51:03)** And so Claude built this form, and she puts stuff into the form. That goes to Claude. Claude builds the feature- … ships a new build on TestFlight, and thirty minutes later, it’s updated on her phone. And so now she has this thing where she can mumble into her phone without knowing how to code, and the app just automatically updates, and it’s like magic. And I think this is the future of software. I think the people that will write the most software very soon are not gonna be engineers. I think software written by non-engineers will vastly outnumber the amount of software written by engineers, and this is gonna happen really quick.

<!-- T155P01 -->
**鲍里斯（00:51:39）** 以后回头看，我们会说“哇，以前还得懂这些才能做，不能直接动手，真有意思。”我觉得设计系统、设计这些更高层次的东西、设计程序运行方式、整体架构和运作方式的人，仍然有其作用。但从软件数量来看，我觉得很快绝大部分都会来自非工程师。

**Boris Cherny (00:51:39)** And we’re gonna look back, and we’re gonna be like, “Wow, wasn’t that funny that you had to, like, know how to do this stuff, and you couldn’t just do it?” And I think there still can be a role for people that are designing the systems and these kind of like higher-level things and the way that these programs run, the higher-level architecture and the way this stuff operates. But I think if you look at the amount of software, it’s gonna be mostly non-engineers pretty soon.

<!-- T156P01 -->
**莱克斯（00:52:03）** 这个过程里有一种自我更新、自我改进的循环。比如你说的应用，可能某个体验让人很烦，系统收集数据后自动修复。那个应用就是针对你个人的体验写的。

**Lex Fridman (00:52:03)** There’s a self-updating, self-improving kinda loop that is part of that process. So, like, the app you’re mentioning, maybe there’s a some experience that’s a source of frustration, and the data is collected on that and automatically heals, and that app is written, that piece of software is written just for your own experience.

<!-- T157P01 -->
**鲍里斯（00:52:26）** 我也会想到世界上所有有问题要解决的人。我们隔一阵就办黑客松，每次发布模型都会办。大概六个月前发生了一件事，获胜者开始不再是工程师了。上次黑客松的赢家好像有医生、电工、木匠。你知道，这些人并不以写软件为职业。我想到世界上人们每天遇到的各种问题。我有个好朋友——他在非营利组织工作，有个工程团队，他们能处理的事毕竟有限。他也烦了，不想老找他们提需求，就开始发……

**Boris Cherny (00:52:26)** And I think about all the people in the world that have problems. We, we do these hackathons every once in a while, and you know, like every time we release a model, we have a hackathon. And something that happened about six months ago is the winners started to not be engineers anymore. The– I think the winner of the last hackathon was like a, there was like a doctor, an electrician, a carpenter. There was this… You know, like, these people, like, are not people that write software professionally. And I think about all the problems in the world that people have day-to-day. I have a good friend that is– he works at a nonprofit, and he has a engineering team, and, you know, they can only get to so many things, and he just got tired of asking them stuff, and he started sending-

<!-- T158P01 -->
**鲍里斯（00:53:04）** ……他开始自己动手改。起初工程团队说“嘿，你能不能别这么干？你会把一切都弄坏的。”但后来——现在代码审查自动化了，代码也没把一切弄坏，反而挺能用。模型越来越好，代码也越来越好。所以现在他完全没有技术背景，没有工程背景，却在写一大堆代码。我觉得这显然就是未来。

**Boris Cherny (00:53:04)** … he started just making the changes himself. And at first they were– his engineering team was like, “Hey, can you, like, not do that? ‘Cause you’re gonna, you’re gonna break everything.” But then the– now I think the code review is automated, and the code is not breaking everything. It’s actually just kinda working. And as the models got better, the code just got better and better. And so now he, he’s just completely not, you know, not technical. He doesn’t have engineering background, but he’s writing a bunch of code now. And I think this is just obviously the future.

<!-- T159P01 -->
**凯特琳（00:53:34）** 对。我想有——我们有时会画出模型能力的指数曲线，再在曲线下方画一条线，说大多数人、企业之类的都浮在这条较低的线上——

**Katelyn Lesse (00:53:34)** Yeah. I think there’s– We sometimes draw the exponential curve of model capabilities, and then we draw this kind of line somewhere below the exponential, and we say most people and businesses and things like this are floating somewhere on this lower line-

<!-- T160P01 -->
**凯特琳（00:53:52）** ……在模型能力指数曲线下方。也就是说，模型能解决你面对的问题，但我们没有充分利用这些能力去解决它们。我觉得这些离模型能力前沿还有一段距离、本来能解决的问题之所以没解决，原因有千千万万。现实世界很复杂，人很复杂，组织也很复杂，诸如此类。我想随着时间推移，我们整个社会会摸索出怎么解决更多问题，利用已经拥有的能力。我的团队现在大部分精力都花在排除障碍上，让人们面对最难的问题时，真正用足最前沿模型的能力。

**Katelyn Lesse (00:53:52)** … below the exponential curve of model capabilities, which is to say the problem you have, the models could solve, but, you know, we’re not taking full advantage of these model capabilities in order to solve them. And I think there’s a million reasons why this off-frontier set of problems that could be solved aren’t solved. I think the world is messy. You know, humans are messy, organizations are messy, all of these sorts of things. And I think over time we’ll figure out, you know, as a society, literally, how do we solve more of those problems and take advantage of the capabilities that we do have. Where my team is spending most of our energy is unblocking, getting people all the way up to, like, the true, true frontier for the hardest problems.

<!-- T161P01 -->
**凯特琳（00:54:39）** 我觉得在这里模型能力仍有提升空间，但也有一整套基础设施问题之类的事需要解决，好让智能体真正去解决那些难题。

**Katelyn Lesse (00:54:39)** And that’s where I think there’s still model capabilities to evolve, but I also think that there’s a whole set of infrastructure problems and things like this to unblock agents to really go and solve those hard problems.
