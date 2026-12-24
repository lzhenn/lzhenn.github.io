---
layout: post
title: "莱克斯对谈 Claude Code 与平台团队负责人（一）放下亲手写代码这门手艺"
categories: podcast
tags: [AI, programming, thinking]
author: LZN
description: "鲍里斯从外公那一摞穿孔卡片讲到自己最后一次打开代码编辑器。三人接着聊起语音编程，以及哪些事值得亲手去做。"
---

_书童按：本篇是《莱克斯·弗里德曼播客》第 507 期《Anthropic、Claude、Claude Code、AI 智能体与编程的未来》中英对照采访实录。鲍里斯·切尔尼（Boris Cherny）是 Claude Code 的创始人和负责人，凯特琳·莱斯（Katelyn Lesse）负责 Anthropic 的 Claude 平台工程团队。主持人莱克斯·弗里德曼（Lex Fridman）是人工智能研究者，常在这档长访谈节目中与科学家和工程师对谈。鲍里斯从外公那一摞穿孔卡片讲到自己最后一次打开代码编辑器。三人接着聊起语音编程，以及哪些事值得亲手去做。本稿由 Luna 初译，Gemini Helium（Medium）校审，Codex 统稿。全文分五篇，此为第一篇，以飨诸君。_

[原版视频](https://www.youtube.com/watch?v=Ghu6Od2nCuA) · [节目原页（2026 年 12 月 20 日）](https://lexfridman.com/boris-cherny-katelyn-lesse) · [英文文字稿](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript)。原节目、视频及文字稿版权归 Lex Fridman Podcast 及相关权利人所有。本中英文对照翻译稿件，仅作为交流学习之用。

时间戳沿用英文文字稿，对应 YouTube 视频版。说话人已对照原片复核，少数重叠的简短插话按声音和上下文判断。插图为编者选配。

## 献给工程师的一期节目

<!-- T001P01 -->
**莱克斯（00:00:00）** 今天对话的嘉宾是鲍里斯·切尔尼和凯特琳·莱斯，他们是 Anthropic 的 Claude Code 和 Claude 平台工程团队的两位核心工程师。Anthropic 历年来创造了几个从根本上改变整个行业的 AI 系统，尤其是 2025 年 11 月推出的 Claude Opus 4.5，它开启了智能体 AI 时代，永远改变了编程。优秀的 AI 模型和公司有很多，从 Anthropic 自家的 Opus 和 Fable，到 OpenAI 的 Astra，再到 Google 的 Gemini、Neon，还有好多好多。竞争很激烈，很难说谁会赢，或者某个时刻谁正在领先。

**Lex Fridman (00:00:00)** The following is a conversation with Boris Cherny and Katelyn Lesse, two of the leading engineers behind Claude Code and Claude Platform Engineering at Anthropic. Throughout its history, Anthropic has created several AI systems that fundamentally transformed the entire industry, including especially with Claude Opus 4.5 in November 2025 that launched the agentic AI era and changed programming forever. There are a lot of great AI models and AI companies, from Anthropic’s own Opus and Fable to OpenAI’s Astra to Google’s Gemini, Neon, and many, many more. The competition is intense, and it’s hard to know who wins, who’s winning at any one time.

<!-- T002P01 -->
**莱克斯（00:00:48）** 追踪每周的赢家挺有意思，X 和 Reddit 上很多人都爱这么做，我得承认自己有时也忍不住。不过我最想向大家介绍的，是打造这些系统的工程师，不论他们在哪家公司。鲍里斯、凯特琳和他们的许多同事都是世界级工程师，值得大家为他们喝彩。容我稍微把视角拉远一点，聊聊我偶尔主持的这个播客。可惜最近没那么经常做了。我一直在寻找内心的答案，骑摩托车穿行美国，和各行各业的人聊天，尤其是在美国乡村地区。

**Lex Fridman (00:00:48)** And while it’s fun to track the winners of the week, as many on X and Reddit love to do, and I do have to admit I get tempted into doing as well on occasion, I’m most interested in simply celebrating the engineers who are building these systems, no matter the company. Boris and Katelyn and many of their colleagues are all world-class engineers who deserve to be celebrated. Allow me to perhaps zoom out a bit and make a quick comment about this very podcast that I host on occasion. Not as often these days, sadly. I’ve been doing some soul searching, traveling about the country on motorcycle, chatting with people from all walks of life, especially in rural parts of America.

<!-- T003P01 -->
**莱克斯（00:01:36）** 希望有一天我能发一些视频，让大家看看一路上遇到的那些人有多温暖、多善良，又有怎样的智慧。说回播客。你可能注意到我跟形形色色的人交谈。如果说我学到了什么，那就是我们彼此的相似之处远多于不同之处。至少在我看来，我们每个人都他妈特别有意思。有时我也采访 CEO 和世界领袖。我确实认为，理解他们的世界观很重要，当然也要事先做大量研究，该追问的敢追问，该分析的认真分析。但不要带着那种教条式的偏见和笃定，如今公共讨论里这种东西太多了。历史如果能教给我们什么，那就是教条式的笃定常常让我们走错路。

**Lex Fridman (00:01:36)** Hopefully, I eventually will publish some videos celebrating the humanity, the kindness, the wisdom of those folks that I’ve met along the way. Anyway, about the podcast. You may have noticed that I talk to a wide range of humans. And if I’ve learned anything, it’s that we are all much more alike than we’re different. And at least in my opinion, I think we’re all fucking fascinating. Sometimes I do talk to CEOs and world leaders. I do think it’s important to understand their worldview and to, of course, interrogate it and analyze it with rigor and backbone, with extensive research beforehand. But without the dogmatic bias certainty that too often dominates public discourse these days. If history teaches us anything, it’s that dogmatic certainty often leads us astray.

<!-- T004P01 -->
**莱克斯（00:02:29）** 不过我最喜欢的许多对话是和工程师进行的，比如鲍里斯和凯特琳，和那些真正动手创造东西、做出酷玩意儿、在这个难题层出不穷的世界里想办法解决问题的人。所以这次对话是献给工程、编程和创造的颂歌。优秀模型来了又去，但每个模型背后都有优秀工程师的故事。我追寻的、觉得重要的、永不过时的，就是这些人的故事。抱歉扯远了。爱你们。这里是莱克斯·弗里德曼播客。想支持节目，请看看简介里的赞助商，那里也有联系我、提问、反馈等链接。亲爱的朋友们，接下来有请鲍里斯和凯特琳。

**Lex Fridman (00:02:29)** But many of my favorite conversations are with engineers, like Boris and Katelyn, with people who actually build stuff, who build cool shit, who build solutions in a world full of problems. So this conversation is an ode to engineering, to programming, to building. Great models will come and go, but behind each one is a story of great engineers. That human story is the thing I’m after, the thing that is important to me, the thing that is timeless. Sorry for rambling. I love you all. This is the Lex Fridman Podcast. To support it, please check out our sponsors in the description, where you can also find links to contact me, ask questions, give feedback, and so on. And now, dear friends, here’s Boris Cherny and Katelyn Lesse.

## Claude Code 和 Claude 背后的工程团队

<!-- T005P01 -->
**莱克斯（00:03:18）** 鲍里斯，你负责 Claude Code。

**Lex Fridman (00:03:18)** Boris, you lead Claude Code.

<!-- T006P01 -->
**莱克斯（00:03:21）** 凯特琳，你负责 Claude 平台工程。我得问问，哪个团队更相信通用人工智能（AGI）就要来了？鲍里斯，你怎么看？哪个，呃，哪个团队对 AGI 更深信不疑？

**Lex Fridman (00:03:21)** Katelyn, you lead Claude Platform Engineering. I gotta ask, which team is more AGI-pilled? Boris, what would you say? What’s the, uh- Which team is more AGI-pilled?

<!-- T007P01 -->
**鲍里斯（00:03:31）** 我觉得我们两个团队大概都挺信这一套的。

**Boris Cherny (00:03:31)** I think we’re probably both pretty AGI-pilled.

<!-- T008P01 -->
**莱克斯（00:03:33）** 好吧。

**Lex Fridman (00:03:33)** Okay.

<!-- T009P01 -->
**鲍里斯（00:03:34）** 我觉得 Anthropic 招的就是这种人。不过我们写的代码很不一样，所以能做的事大概也不一样。用今天的模型和今天的 Claude Code，我们能自动化大部分产品开发和维护。平台方面大概也快做到了，但系统复杂得多。分布式系统就是难得多。

**Boris Cherny (00:03:34)** I think Anthropic selects for that. But I think we do work on pretty different kinds of code. So there’s probably different kinds of things that we’re able to do. So for the models of today, with the Claude Code product of today, we’re able to automate most of product development, most of product maintenance. I think for platform, it’s probably getting there, but the systems are much more complex. You know, like distributed systems are just much harder.

<!-- T010P01 -->
**莱克斯（00:04:03）** 你说的分布式系统就是 Claude Platform，神奇之处就在这一层。四面八方涌来的海量请求，形形色色，都是经由它跟 Claude 模型打交道的。

**Lex Fridman (00:04:03)** So the distributed systems you’re referring to is Claude Platform, which is the layer that makes all the magic happen of the huge number of different requests from all different kinds of directions that come through that actually talk to the Claude model.

<!-- T011P01 -->
**凯特琳（00:04:17）** 对。Claude 的所有 token 都经过平台，其中最关键的必经之路就是 Messages API。运行这个 API，就像鲍里斯说的，需要相当复杂的分布式系统。要在多家云服务商的许多区域处理这些请求，身份验证、模型上下文协议（MCP）以及一大堆其他服务都得随时运转。所以为 Claude 提供服务的系统相当复杂。

**Katelyn Lesse (00:04:17)** Yeah. So all Claude’s tokens run through the platform, and kind of the core choke point in there is the messages API. And running the API requires, to what Boris was kind of saying, relatively complex distributed system. We’re doing auth, we’re doing MCP, we’re doing a whole bunch of other things that are running at any given moment in order to serve those requests across all the clouds in many regions, things like this. So it’s a pretty complex system that is serving Claude.

## Claude Code 的代码，究竟有多少是 Claude 写的？

<!-- T012P01 -->
**莱克斯（00:04:48）** 好。鲍里斯，十月的时候——今年事情太多，日期都不好记了。十月我看到有人说 Claude Code 大约 90% 的代码由 Claude 写。现在是多少？哪些部分适合自动化，哪些还需要人用心去做？

**Lex Fridman (00:04:48)** Okay. Boris, in October– It’s hard to keep up dates ’cause so much has happened this year. But in October I saw a statement that Claude writes about 90% of Claude Code’s code. Where does it stand today, and which parts do you find are amenable to automation, and which part need the human love?

<!-- T013P01 -->
**鲍里斯（00:05:08）** 其实差不多一年来都是 100%。

**Boris Cherny (00:05:08)** It’s actually been 100% for about a year.

<!-- T014P01 -->
**莱克斯（00:05:12）** 什么？

**Lex Fridman (00:05:12)** What?

<!-- T015P01 -->
**鲍里斯（00:05:12）** 我们之前只是在想办法弄清最后那 10% 究竟是谁写的，这样说才准确。

**Boris Cherny (00:05:12)** We were just trying to attribute that last 10%- … so we could say it accurately.

<!-- T016P01 -->
**莱克斯（00:05:19）** 好吧。

**Lex Fridman (00:05:19)** Okay.

<!-- T017P01 -->
**鲍里斯（00:05:20）** 所以——

**Boris Cherny (00:05:20)** So-

<!-- T018P01 -->
**莱克斯（00:05:20）** 也就是说，Claude Code 的代码，真正落笔写的全是 AI。

**Lex Fridman (00:05:20)** So like, fundamentally, all of the actual code writing on Claude Code is done by AI.

<!-- T019P01 -->
**鲍里斯（00:05:28）** 转折出现在 2025 年底，Opus 4.5 发布的时候。那时我大部分代码还是用 IDE 写的。你知道，IDE 就是个高级文本编辑器。当时最先进的，或者说大家最常用的，就是按 Tab，模型给你补出下一行。

**Boris Cherny (00:05:28)** There’s this thing that happened in late 2025. This was Opus 4.5. And at the time, I was still using a IDE for most of my coding. And, you know, like a IDE is just a fancy text editor. And the state-of-the-art at the time was, you know, or the thing that most people were using is you, you press Tab and, you know, the model completes the next line.

<!-- T020P01 -->
**莱克斯（00:05:56）** 对，我记得那个时候。

**Lex Fridman (00:05:56)** Yeah, I remember those days. Yeah.

<!-- T021P01 -->
**鲍里斯（00:05:57）** 那太棒了，当时觉得特别酷。我记得第一次用，简直像魔法。

**Boris Cherny (00:05:57)** And it was amazing. It was so cool at the time. I remember using it for the first time and just, it was like magic.

<!-- T022P01 -->
**莱克斯（00:06:04）** 它怎么知道的？我一按 Tab，它就——它能读我的心。

**Lex Fridman (00:06:04)** How did it know? I pressed Tab, and it just- It can read my mind.

<!-- T023P01 -->
**鲍里斯（00:06:09）** 对对。它越来越聪明，对吧？先补一行，后来能补好几行。去年年底有一天我突然发现，自己差不多一个月没打开 IDE 了。

**Boris Cherny (00:06:09)** Yes, yes. And it got smarter and smarter, right? It started with one line, then it was able to do multiple lines. And at the end of last year, there was this moment where I realized I hadn’t opened my IDE in about a month.

<!-- T024P01 -->
**鲍里斯（00:06:24）** 因为我全用 Claude 写代码。而我其实算用得晚的。即使在 Claude Code 团队，我用 IDE 的时间也比大多数人长，可能比所有人都长。很多人已经转用 Claude 了，但我很在意代码，所以不太信任 Claude 能全部写好。当时我的工作方式是让 Claude 写个百分之九十，最后百分之十我打开 IDE 手工调整，因为我希望代码打磨得漂亮。我脑子里有个想法，也希望代码能体现它。

**Boris Cherny (00:06:24)** Because I was just using Claude for all the code. And I was actually kind of a late adopter. So even on the Claude code team, I was using an IDE longer than I think most people, maybe than anyone else. Like, a lot of people had switched over to Claude, but I really care about the code. And so I just didn’t trust Claude to fully write all of it. And my workflow back then was Claude would write maybe ninety percent, and then the last ten percent, I would go into an IDE, and I would hand-tune the code because I want it to be well-crafted. I had a idea in my head, and I wanted that idea to be in the code.

<!-- T025P01 -->
**鲍里斯（00:06:57）** 后来我发现 Claude 直接把所有代码都写了，写得跟我差不多好，那就让它写吧。再看看周围，团队里已经有不同的人采用类似的工作方式了。过去一年，Claude 写的代码越来越好，好到几乎它写的任何东西都比我自己写的好。大概是今年二月左右发生的吧。

**Boris Cherny (00:06:57)** And I realized that Claude was just writing all the code, and it was about as good as what I would have written, so I just let it write the code. And then I looked around and, you know, different people on the team already had similar workflows to that. And over the last year, what’s happened is the code that Claude produces has gotten better and better and better to the point where for pretty much anything it writes, it’s better than what I would have written. That happened maybe February of this year or something.

## 不再亲手写代码，会想念它吗？

<!-- T026P01 -->
**莱克斯（00:07:25）** 稍微岔开聊聊人的感受，这让你觉得怎么样？你写过一本讲 TypeScript 的书，能看见代码的美，欣赏——你是程序员，欣赏整洁、漂亮的代码。放下亲手写代码这门艺术是什么感觉？我不想把它说得太浪漫，不过你懂我的意思。

**Lex Fridman (00:07:25)** To take a little bit of a tangent on a human side of things, how does that make you feel? So, you know, you’re writing about TypeScript, you see the beauty in code, you appreciate- you’re a programmer, somebody who appreciates clean code, beautiful code. How does it feel to let go of that art form of writing code? Not to romanticize things too much, but, you know.

<!-- T027P01 -->
**鲍里斯（00:07:55）** 你跟程序员聊，很多人都会跟你说到代码的美。我觉得这是圈外人常常欣赏不到的。代码确实有美感。你说得完全对。Claude 出现以前，我记得好多夜晚都在做梦，梦里有个问题要解决。梦见怎么调试程序，或者怎么把它写得更漂亮。我记得自己一遍又一遍重写程序，就为了让它美一点。我的诗写得不好，水彩画也不怎么样。但对我来说，代码是表达自我的方式。

**Boris Cherny (00:07:55)** When you talk to programmers, I think you’re gonna hear from a lot of programmers about this beauty- … part of it. And I think that’s something that actually people outside of the field don’t appreciate often. There is a beauty to it. That’s totally right. Like before Claude, I remember spending so many nights dreaming about, here’s a problem I’m solving. Here’s, you know, this dream about debugging this program or, you know, a more beautiful way to write it. I remember rewriting a program over and over and over again, so it’s beautiful. Like, you know, my poetry and my watercolor is not very good. But to me, code is a way to express myself.

<!-- T028P01 -->
**鲍里斯（00:08:33）** 一直都是这样。所以我真觉得代码有种美，就像散文或者其他艺术一样。有意思的是，我们逐渐不再手写代码时，我却没有怀念手写。我以为会，但没有。我想可能是因为现在实在太好玩了。有个想法我就能把它做出来，瓶颈变成了我能想出多少点子。

**Boris Cherny (00:08:33)** That’s the way that it’s always been. And so I really do think that there’s this beauty to code, kind of like there is to prose or, you know, to other kinds of art. But it was interesting how as we moved away from writing code by hand, I didn’t miss writing code by hand. I thought I would, but I didn’t. And I think it might be because I’m just having so much fun. Now I have an idea, and I build it, and the thing that I’m bottlenecked on is how many ideas I can come up with.

<!-- T029P01 -->
**鲍里斯（00:09:06）** 就是这样。以前的瓶颈是我打字有多快，而我现在还用两根手指打字，所以不快。现在我能做更多了。还有一件事可能也有点帮助，至少对我如此。退远一点，从全局来看，编程究竟是什么？编程就是你可以输入这些咒语，把它们编码成软件，装进电脑内存，电脑就能处理它，替你做事。这本身也是个很新的想法，因为软件出现之前还有别的东西。软件之前我们就有电脑了。

**Boris Cherny (00:09:06)** That’s it. But before, the thing that I was bottlenecked on was how fast I could type, and I still type with two fingers, so it’s not very fast. So now I can just do more. You know, there’s this other thing that maybe that helps a bit, at least for me. Like if you zoom out and think about programming at this kinda ten-thousand foot view, like what is programming? Programming is the idea that you can type these incantations and encode them into software you load into a computer’s memory, and then the computer can process it, and it can do things for you. And this itself is a pretty new idea because before there was software, there was other stuff. You know, we had computers before software.

<!-- T030P01 -->
**鲍里斯（00:09:50）** 那时有机械开关，人们给它们编程，就像图灵用来破解恩尼格玛密码机的东西。形式多得很。当时的做法是把程序编码进电路。想要一种新程序，就得真的造一台新机器。机器非常大，价值几百万美元，有时占满整个房间。整个团队得花好多年才能造出来。后来有人想到，嘿，我们做的这一部分布线、这些电路，总是在重复。而另一部分却往往是新的，每个程序都不一样。

**Boris Cherny (00:09:50)** We had these mechanical switches that people programmed and, you know, that’s like what Turing used to crack the Enigma machine. There was many, many forms of this. And back then, the way that it worked is you took programs, and you encoded them in the circuits. So if you wanted a new kind of program, you had to build a new machine physically. These machines were very big. They cost millions of dollars. They sometimes took up entire rooms. It took entire teams of people many years to build this stuff. And at some point, someone had the idea that, hey, this one piece of the– this wiring that we’re doing, this circuitry that we’re doing, we’re tending to repeat it over and over. And then this other part tends to be new. It tends to be novel for every program.

<!-- T031P01 -->
**鲍里斯（00:10:32）** 那能不能把变化的部分拿出来，想办法编码，这样就不用每次重造电路了？于是有了穿孔卡片。你知道，我外公在苏联就是用这个编程的。他用穿孔卡片编程，真的是纸卡片，在上面打孔，对应机器码里的零和一。我妈妈跟我讲，她小时候外公回家带着一大摞卡片，她就拿蜡笔在卡片上到处画。

**Boris Cherny (00:10:32)** So what if what we do is we take the part that changes, and we figure out a way to encode it such that we don’t have to rebuild the circuits every time? And this was punch cards. And this is, you know– and this is what my grandpa programmed in the Soviet Union. He programmed punch cards, and it was literally these paper cards, and you would punch holes corresponding to ones and zeros, the machine code. And my mom would tell me stories about when she was a little girl, he would come home, and there was these big stacks of punch cards, and she would have her crayons, and she would draw all over the punch cards.

<!-- T032P01 -->
**莱克斯（00:11:03）** 嗯。

**Lex Fridman (00:11:03)** Mm-hmm.

<!-- T033P01 -->
**鲍里斯（00:11:03）** 那时候的程序，拿在手上是有分量的，跟今天的软件很不一样。但这是个巨大飞跃。其实我最近去了计算机历史博物馆，才知道穿孔卡片最初来自纺织制造。大概 19 世纪末，人们用穿孔卡给织机编程，把想织的图案编进卡片里。后来计算机科学家借用了它，因为他们发现这种技术可以推广到软件，跟纺织本身没关系。于是我们从硬件走到穿孔卡片，后来某个时候又发明了软件。

**Boris Cherny (00:11:03)** And it was this very physical thing. It’s very different than software of today. But it was a big leap. And actually, I went to the Computer History Museum recently, and I’ve learned that these punch cards, it actually came from textile manufacturing. This was like in the late 1800s, people used punch cards to program looms. So you would program kind of the pattern of the thing that you want to weave into these punch cards. And at some point, computer scientists repurposed it because they realized actually this technology can be generalized to software. It has nothing to do with textiles. And so we went from this hardware, then we went to punch cards, and then at some point, we came up with software.

> 译注：穿孔卡控制织机的历史还要早得多。曼彻斯特[科学与工业博物馆](https://blog.scienceandindustrymuseum.org.uk/jacquard-loom/)介绍，雅卡尔提花织机的设计可追溯到 1805 年。这里保留鲍里斯口述的年代。

<figure style="margin: 1.4em auto; max-width: 249px;">
  <a href="/uploads/2026/12/claude-lex/loom.webp"><img src="/uploads/2026/12/claude-lex/loom.webp" alt="提花织机上连成一串的穿孔卡" width="249" height="333" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>曼彻斯特科学与工业博物馆的提花织机。沿着这一串卡片读下去，织机就知道每一步该提起哪些经线。 图源为 <a href="https://commons.wikimedia.org/wiki/File:Jacquard.loom.cards.jpg">George H. Williams</a>，公有领域（转为 WebP）。</small></figcaption>
</figure>

<!-- T034P01 -->
**鲍里斯（00:11:44）** 甚至早期的 Apple I、Apple II，也就是沃兹做的那些东西里也是这样。他在自传里写到——那书太棒了，强烈推荐，叫《iWoz》。他写到，自己一心想把芯片组设计得再漂亮些。

**Boris Cherny (00:11:44)** And this is even in the, you know, like the early days of, you know, the Apple I, the Apple II, the stuff that Woz was working on. In his autobiography, he was writing about– it was amazing book. Highly recommend it. It’s called “iWoz”. And he was writing about how he wanted a more elegant chipset.

<!-- T035P01 -->
**鲍里斯（00:12:02）** 实际上看看 Apple I，那个东西像是镶在木头里，上面有芯片，布局漂亮极了，看得出有人花了很多心思和工夫。他就是想让布线更美观。于是他把更多东西编码进软件，用更少的芯片在板子上容纳更多东西，这样线路就漂亮一点。当时把程序移进软件还颇有争议，因为效率不高，对吧？放硬件里效率高多了。

**Boris Cherny (00:12:02)** And in fact, if you look at the Apple I, it was this thing was like carved into wood, and it had these chips, and they’re just beautifully laid out, and you could tell someone put so much craft and attention into this. And he just wanted more beautiful wiring. And the thing that he did is he just encoded more things into software so he could fit more things on the board with less chips, and so the wires are a little bit more beautiful. And at the time, moving the program into software was controversial because it wasn’t efficient, right? You put it in the hardware, it’s way more efficient.

<figure style="margin: 1.4em auto; max-width: 690px;">
  <a href="/uploads/2026/12/claude-lex/apple.webp"><img src="/uploads/2026/12/claude-lex/apple.webp" alt="米色外壳与键盘连成一体的 Apple II" width="1500" height="1000" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>鲍里斯提到的两代苹果电脑中，这是后一代。计算机历史博物馆收藏的 Apple II 于 1977 年问世。 图源为 <a href="https://commons.wikimedia.org/wiki/File:Apple_II,_1977,_Computer_History_Museum.jpg">The wub</a>，<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>（转为 WebP）。</small></figcaption>
</figure>

<!-- T036P01 -->
**鲍里斯（00:12:36）** 放软件里，CPU 就得处理，效率就很低，而且——后来发明语言时又是同样的故事。一旦东西移进软件，我们就能做抽象了，不用再写零和一。我们发明机器码，又发明汇编来做这种映射。你不用说一、零、零、一、零、零什么的，而是有汇编指令，比如 move，把一点信息从 CPU 的一个寄存器移到另一个。作为程序员，我们一直在抽象，一直在自动化。这始终是我们这个领域最根本的事情。

**Boris Cherny (00:12:36)** You put it in the software, now the CPU has to process it, and it’s, like, really inefficient and the– And again, it was the same story once we started– once we invented languages because as soon as stuff moved into software, now we gained the ability to abstract it. It wasn’t ones and zeros anymore. We came up with machine code, and then we came up with assembly as ways to kind of map this. So instead of saying, you know, one, zero, zero, one, zero, zero, whatever, you have the assembly and instruction, let’s say move, so you can move a bit of information between CPU registers. And so as programmers, we’ve always been abstracting, we’ve always been automating. That’s always a thing. That’s the essential thing that we do in our field.

> 译注：这里把几步变化合在了一起。机器码本身仍是二进制编码，汇编语言才用助记符来表示机器指令。

<!-- T037P01 -->
**鲍里斯（00:13:17）** 抽象层次不断提高，我想每次大家都有同一种担忧，觉得离机器越来越远，每次都不适应。而且确实如此，我们离机器越来越远了。程序效率越来越低也是真的，因为汇编之后就是高级语言，Fortran、COBOL。这些语言如今对我们来说都挺古老了。

**Boris Cherny (00:13:17)** And it just kept getting more abstracted and I think every time there was the same worry that we’re moving away from the machine, and it was this discomfort every time. And it was the same– And actually it was true. We were moving away from the machine. And it was also true that the program was becoming less efficient because the thing after assembly was the high-level language. It was Fortran, it was COBOL. It was these languages that, you know, to us nowadays, they’re kind of old languages.

<!-- T038P01 -->
**鲍里斯（00:13:43）** 但当时它们是高级语言，需要编译器。你用更接近人类语言而非机器语言的东西写代码，然后有个叫编译器的专门程序，把这种近似人话的语言翻译成零和一。批评声说，嘿，这编译器效率太低，我手写代码效率会高得多，硬件利用也更充分。没错，确实如此。但编译器同时让我们能提升一个层次，写出多得多的软件，做更多有用的工作，让更多人进入这个领域。这就是持续了大概七十年的过程。

**Boris Cherny (00:13:43)** But back then, these were high-level languages, and you needed a compiler. And so you wrote the code in something that mapped more closely to human language than to machine language. And then you had a special program called the compiler, which would translate it from that human-ish language to these ones and zeros. And the criticism was, “Hey, this compiler is inefficient. If I just write the code by hand, it’s gonna be way more efficient. It’s gonna use the hardware more efficiently.” And yes, this was true. But at the same time, the thing that compiler enabled was moving up a layer so we could produce way more software and do way more useful work and open up the field to way more people. And this is the process that’s been continuing for, like, 70 years.

<!-- T039P01 -->
**鲍里斯（00:14:22）** 我还真让 Claude 写过同一个计算机程序。它做了——我想它写了个计算器程序，又用历年来大约三十种不同语言写了几个游戏。

**Boris Cherny (00:14:22)** And I actually had Claude write the same computer program. It did it- I think it wrote a calculator program, and then it wrote a few games using like 30 different languages from over the years.

<!-- T040P01 -->
**鲍里斯（00:14:33）** 因为我好奇，随着语言越来越成熟，从 COBOL、Fortran 到 Java，再到 JavaScript、Python、Haskell，这一大堆语言，最后程序是不是变短了？抽象程度真的提高了吗？有意思的是，其实没有。每种语言都能发现新的问题，抓住程序员容易犯的错误，但程序长度其实差不多。我想这些年基本有三次飞跃。先是汇编和机器语言，然后到了源代码和高级语言，世界上所有程序员很长时间写的都是这些东西。

**Boris Cherny (00:14:33)** Because I was curious, have these languages, as they’ve gotten more sophisticated, you know, from COBOL and Fortran to Java and then JavaScript, Python, Haskell, kind of all these languages, do we end up with shorter programs? So has the abstraction actually been increasing? What was interesting is actually not really. Every language, it catches new kinds of issues and it catches mistakes that programmers tend to make. But actually the length of programs is about the same. So there was, I think, essentially three leaps over the years. There was assembly and machine language. Then we got to source code and these high-level languages, and that’s the stuff that every programmer in the world wrote, you know, for a long time.

<!-- T041P01 -->
**鲍里斯（00:15:15）** 那些语言写的程序长度大约是机器码的一半。然后我们跃迁到智能体，提示词就短得多，长度只有原来的五分之一，甚至十分之一。我觉得这是编程领域很长一段时间以来最大的一次飞跃。让我兴奋的是，编程一直在变化，一直是这样的旅程，而程序员始终在做同一件事。我们一直在自动化，一直在寻找如何再上一个层次。我们只是在这段旅程中，有机会亲眼看到这一幕。

**Boris Cherny (00:15:15)** And programs in those languages were about half as long as machine code. And then we made the leap to agents, and a prompt is much, much shorter, five, 10 times shorter. And I think this is the biggest leap that we’ve made in programming in a while. And the thing that excites me is programming has always been changing. It’s always been this kind of journey and programmers have always been doing the same thing. We’ve always been automating. We’ve always been looking for how to go up a level. And so we’re just on that journey, and we get to see this.

<!-- T042P01 -->
**莱克斯（00:15:48）** 每次飞跃都会改变你，也会让更多人能够做那个时代所谓的编程。但从你外公用穿孔卡片这样的个人体验来说，似乎又失去了一些过程之美、艺术性和技艺，失去了那个时代编程所代表的东西。失去一些魔法，多少有些伤感。

**Lex Fridman (00:15:48)** And with every leap, you change, but also open up the number of people that are able to do the quote-unquote programming of that era. But in the individual experience of a human like your grandfather with the punch cards, it feels like you’re losing some of the beauty of the process, the artistry, the skill of the process of that era, of what programming stood for, and there’s a sadness to it that you’re losing some of the magic.

<!-- T043P01 -->
**鲍里斯（00:16:20）** 这种感受是真实的，我觉得完全可以一边为此失落，一边又兴奋不已。我们在 Claude Code 团队也看到了，两边的工程师都有。有人怀念旧的做法。我们团队有位工程师莉娜，她以前写很多 C++。很长一段时间里，她周末还手写 C++——就为了写代码，因为她跟它有那么深的感情。

**Boris Cherny (00:16:20)** It’s a real feeling, and I think there is room to grieve and also room to be excited, and both things are true at the same time. And, you know, we see this on the Claude code team also. We have engineers on both sides of it. We have engineers that are lamenting the old way of doing things. You know, we had an engineer on the team, Lena, and she was a– Before this, she was writing a lot of C++ code. And for a long time, she was still writing C++ on the weekends by hand- … just to write code because she felt so connected to it.

<!-- T044P01 -->
**鲍里斯（00:16:50）** 与此同时，另一位工程师黛西参与过 C++ 本身的工作，可以说是设计这门语言的那群人之一。她却彻底投入了新方式，搭建智能体群，而且——她一直站在我们团队各种实验的最前沿。所以我觉得这些选择都有空间。让我稍感安慰的是，作为编程社群，我们都在经历这件事。让我兴奋的是，正是我们在向全世界开放它。人人都能做这件事，这才是真正让我兴奋的。

**Boris Cherny (00:16:50)** And at the same time, we had another engineer on the team, Daisy, and she worked on C++ itself, so she was part of the, kind of the group that designed the language. And she just leaned all the way in, and she built agent swarms, and- … she was– she’s just on the frontier of our– the experiments that our team does. So I, I think there’s room for all this stuff, but the thing that gives me some consolation is that we’re all in it together as a programming community. And the thing that gives me excitement is that we are the ones that are opening this up to the world. Everyone is getting to do this, and this is the thing that really excites me.

<!-- T045P01 -->
**莱克斯（00:17:29）** 不过你们私下都说过，书架上有些书，有些——真正的程序员按说书架上得有些编程书。你有没有在周五深夜看着书架，一滴眼泪慢慢滑下来，因为你知道这些书再也不会翻开了？

**Lex Fridman (00:17:29)** But you were saying offline, both of you, how like you have some books in your bookshelf that have some– You know, the canonical thing that a real programmer should have is some programming books on their bookshelf. So do you ever like, on a late Friday night, just look at that bookshelf and like as a tear slowly rolls down you, ’cause you know you’re never going to open one of those books again?

<!-- T046P01 -->
**鲍里斯（00:17:51）** 有意思的是，我没那么强烈地感到伤感，因为太令人兴奋了，而且这简直——感觉像突然背上了喷气背包。我好像什么都能做，这感觉不可思议。所以我个人其实不怎么惋惜，虽然有人会，我觉得那样也完全可以。但对我而言，最主要的感受还是兴奋。

**Boris Cherny (00:17:51)** It’s funny ’cause I don’t feel this feeling as much because it’s so exciting and because this is just– It feels like I have a jet pack suddenly. I can just do anything. The feeling is incredible. So I actually don’t really lament it, although people do, and I think that’s a fine thing to feel. But for me personally, the feeling is excitement more than anything.

<!-- T047P01 -->
**莱克斯（00:18:13）** 好。回到你刚才精彩梳理计算和编程历史时说的一件事，你现在还用两根手指打字？就是两只手各一根手指那种？

**Lex Fridman (00:18:13)** All right. Now, returning to something you’ve said as part of laying out beautifully the history of computing and programming, you said that you still type with two fingers? So we’re talking one finger on each hand, this kind of thing?

## 从敲键盘到对着手机嘟囔

<!-- T048P01 -->
**鲍里斯（00:18:29）** 现在我用语音——

**Boris Cherny (00:18:29)** Well, now I use voice-

<!-- T049P01 -->
**莱克斯（00:18:30）** 好，语音。

**Lex Fridman (00:18:30)** Okay, so voice.

<!-- T050P01 -->
**鲍里斯（00:18:30）** ……但必须打字的时候，是的。

**Boris Cherny (00:18:30)** … but when I have to type, yeah.

<!-- T051P01 -->
**莱克斯（00:18:32）** 所以语音模式是你与 Claude 互动的主要方式？

**Lex Fridman (00:18:32)** So voice mode is your primary way of interacting with Claude?

<!-- T052P01 -->
**鲍里斯（00:18:38）** 对。

**Boris Cherny (00:18:38)** Yeah.

<!-- T053P01 -->
**莱克斯（00:18:38）** 能不能请两位都说说各自怎么互动？你最喜欢用什么方式跟 Claude 交流？如果按时间分配来看，你花在各种互动方式上的时间各占多少？

**Lex Fridman (00:18:38)** Can you actually speak to both of you, how you interact? What’s your favorite way of interacting with Claude? If you look at the distribution of hours you spend interacting with Claude.

<!-- T054P01 -->
**鲍里斯（00:18:47）** 我写代码大概 90% 都在 Projects 里做，就是 Claude Code Projects。打开桌面应用，Code 标签，Projects，我大部分代码都在那里写。特别好用，因为是 Claude 把工作分派给其他 Claude，我不用管理并行会话，而且它做得挺好。剩下 10% 的代码是在 Slack 里直接 @Claude 写的。挺有意思，Projects 出来以前，我大概 100% 都是靠在 Slack 里 @它写的。

**Boris Cherny (00:18:47)** So for my coding, probably 90% I do in Projects. So this is Claude Code Projects. It’s like you go to the desktop app, Code tab, Projects. That’s most of my code. It’s really good because it’s Claude that fans out work to other Claudes, so I don’t have to manage my parallel sessions. And it’s quite good at it. My other 10% of code is tag, so I just write it in Slack. And it’s funny, until projects came out, tag was probably 100% of my code.

<!-- T055P01 -->
**莱克斯（00:19:19）** 给不熟悉的听众解释一下，你说的 tag 就是在 Slack 里 @Claude，然后提出请求。

**Lex Fridman (00:19:19)** So tag, so in case for people who don’t know, it’s just tagging Claude in Slack, and just make a request.

<!-- T056P01 -->
**鲍里斯（00:19:28）** 就是这样。有意思的是，使用形式让你对模型的感受完全不同。我在 Slack 里这么跟 Claude 说话，感觉就像个同事。它很主动，有记忆，有合适的工具，能像同事一样做事。这跟在终端里用 Claude 感觉很不一样。最后大概就是我一直用 Duet。在家工作时我就这样拿着手机走来走去，老对着手机嘟囔——Duet 就在替我做事。

**Boris Cherny (00:19:28)** That’s how that’s it. It’s funny, it’s like the form factor makes you feel the model completely differently, ’cause when I talk to Claude this way in Slack, it feels like a coworker. It feels proactive. It has memory. It has all the right tools. It’s able to just kinda do things the way a coworker would. This feels very different than using Claude in the terminal. Probably the last thing that I do is I use Duet just all the time, and whenever I’m working from home, I’m just kind of like walking around with my phone like this, like mumbling into my phone all the time- … and Duet’s just kinda doing stuff for me.

<!-- T057P01 -->
**莱克斯（00:20:02）** 对。

**Lex Fridman (00:20:02)** Yeah.

<!-- T058P01 -->
**凯特琳（00:20:02）** 你该试试 AirPods。

**Katelyn Lesse (00:20:02)** You should try AirPods.

<!-- T059P01 -->
**鲍里斯（00:20:03）** 是啊。

**Boris Cherny (00:20:03)** Yes.

<!-- T060P01 -->
**莱克斯（00:20:05）** 所以主要是语音。

**Lex Fridman (00:20:05)** So it’s mostly voice.

<!-- T061P01 -->
**鲍里斯（00:20:07）** 主要是语音，可能因为我不太会打字。

**Boris Cherny (00:20:07)** Mostly voice, maybe because I’m not very good at typing.

<!-- T062P01 -->
**莱克斯（00:20:10）** 在公共场合跟 AI 说话有什么礼仪讲究？

**Lex Fridman (00:20:10)** What is the etiquette in public about talking to AI?

<!-- T063P01 -->
**凯特琳（00:20:13）** 前几天我还想这个。我得出去办点事，当时在旧金山，走着走着就——

**Katelyn Lesse (00:20:13)** I was thinking about this the other day. I had to run an errand, and I was in San Francisco, and I was walking, and-

<!-- T064P01 -->
**莱克斯（00:20:19）** 你得小声说吗？

**Lex Fridman (00:20:19)** Do you have to, like, whisper?

<!-- T065P01 -->
**凯特琳（00:20:21）** 嗯——我第一次意识到自己戴着 AirPods，正跟 Claude 聊天，而路过的人只会以为我在打电话。于是我就边散步边跟 Claude 说话。完全没问题，也没觉得礼仪上有什么尴尬，因为别人肯定只当我在打电话。

**Katelyn Lesse (00:20:21)** Well- … for the first time, I found myself realizing I had AirPods in, and I was having a conversation with Claude, and I realized if I were to walk past somebody, they would just think I was on the phone. So I just had my walk, talked to Claude. It was totally fine, and I didn’t feel that weird about etiquette or what people would think ’cause they would definitely just assume I was on the phone.

<!-- T066P01 -->
**莱克斯（00:20:42）** 对，但旁人要是听见了，会发现你聊的内容更偏技术一点，也更……我觉得这跟我和人说话有根本区别。还有 Claude 能自己弄明白很多上下文，你不用解释那么多。

**Lex Fridman (00:20:42)** Yeah, but the nature of the conversation if somebody’s listening in, it’s a little bit more technical, a little bit more… I think they’re fundamentally different than the way I talk to humans. Also Claude is able to figure out a lot of the context. You don’t have to lay it out as much.

<!-- T067P01 -->
**鲍里斯（00:20:59）** 这是一个很大的变化，你知道……我们行业最大的问题就是指数增长。模型一直变得越来越聪明，这让做产品特别难。但这也彻底改变了我写提示词的方式。以前我的提示词是“修好这个测试”。现在我会说“保持代码库健康”，或是“一直管下去，别停”。然后 Claude 就说“好嘞”。

**Boris Cherny (00:20:59)** That’s been a big change over, you know, like… The biggest problem in our industry is the exponential. Just the model keeps getting smarter and smarter and smarter. This is what makes it really hard to build product. But also, this has just completely changed the way that I prompt. Like, my prompts used to be, “Fix this test.” And now my prompts are things like, “Keep the code base healthy,” and, “Keep doing it forever.” And then Claude’s like, “Cool.”

<!-- T068P01 -->
**莱克斯（00:21:24）** 继续干。对。

**Lex Fridman (00:21:24)** Keep going. Yeah.

<!-- T069P01 -->
**鲍里斯（00:21:25）** “看来我得修好测试，优化持续集成（CI），还有一大堆事得做。”

**Boris Cherny (00:21:25)** I think I need to, like, fix the test, and I need to optimize, like, CI, and I need to do all this stuff.

<!-- T070P01 -->
**凯特琳（00:21:29）** 对。不过说回我们平时怎么跟 Claude 打交道，最近我忽然发现，现在差不多有一半、甚至更多时候，是它有事主动来找我，我只是在回应它。

**Katelyn Lesse (00:21:29)** Yeah. I think, though, going back to the idea of interacting with Claude and primary ways of doing this, something that’s hit me lately is I think maybe almost more of the time now that I’m interacting with Claude, it’s me reacting to a proactive Claude that wants my attention on something.

<!-- T071P01 -->
**凯特琳（00:21:49）** 如果这么说能明白的话，我觉得这是过去大约一年最大的转变之一。以前你会想，是我这个人在用 Claude，通过某种方式跟 Claude 说话，派智能体去做事。但现在我们造了那么多持续运行、承担工作或努力完成任务的智能体，它们碰到需要人拿主意的时候，来找我的往往不是我自己的 Claude。可能是鲍里斯的 Claude 想完成某件事，得等我回答一个问题、批一件事，才能往下做。所以我觉得最近我的很多互动就是回应那些来找我才能把工作做完的 Claude。

**Katelyn Lesse (00:21:49)** If that makes sense, and that feels like one of the biggest shifts over the past, call it a year, where we went from you used to think about this as I’m a person, I’m using Claude, I’m talking to Claude in any given mechanism. I’m firing off agents to go do things. But now I think because we’ve built so many persistent agents, agents that are doing a job or trying to get something done, and then they find a moment when they need human input, it’s often not my own Claude that is asking me for something. It might be Boris’ Claude is trying to get something done and is blocked on me needing to answer something or approve something or whatever it might be. And so I think a lot of my interactions these days are just reacting to the Claudes that are coming to me to get their work done.

<!-- T072P01 -->
**莱克斯（00:22:38）** 对，因为那么多事情都是自主完成的，我也一样，它会把重要问题整理出来，紧急的话我就收到短信。我一直骑摩托横穿美国，所以大部分时候离线。有急事就会收到 Telegram 或短信。我还在用这个 Plaud 设备，离线——完全离线时用。它录音，按个按钮就行，我就……来，我给你看看。这里……这是摩托车头盔，我在里面放了个磁铁，就把它放在这里。

**Lex Fridman (00:22:38)** Yeah, because so, so much stuff is done autonomously that I have the same thing where it, it surfaces a set of questions that are important, and I’ll get a text message if it’s a urgent one. So I’ve been riding a motorcycle cross-country, so mostly I’m offline. So if there’s an urgent situation, I’ll get either Telegram or text message. I’ve also been using this, this Plaud device for offli- when it’s completely offline. It’s records audio. You just press a button, and I’ve… Here, I’ll show you. In the… So this is a motorcycle helmet, and I just have a, a, like, a magnet in here, and I just keep it in here.

<!-- T073P01 -->
**凯特琳（00:23:22）** 太棒了。

**Katelyn Lesse (00:23:22)** That’s awesome.

<!-- T074P01 -->
**莱克斯（00:23:23）** 说到嘟囔，里面简直乱七八糟……骑车时各种想法冒出来，因为没有网络，我就先把给 Claude 的提示词口述录下来，等 Plaud 有网络就自动同步。录的只是音频，然后转写、提交——视情况加到已有会话或者创建新会话。它会自己判断。一开始我以为得明确指定发到哪个会话，后来发现 Claude 很容易判断这是新项目还是延续之前的事。现在所有……总之我只要把话说出来，剩下的它都能搞定。

**Lex Fridman (00:23:23)** And it just, I speaking of mumbling, it’s just, it’s madness just in the… You’re riding, and all kinds of thoughts come up and because there’s no internet connectivity, I’m just writing offline prompts for Claude to be later when it gets internet, the Plaud device syncs automatically. It’s just audio, and then that audio gets transcribed and submitted- … to be added to an existing session or to create a new session, depending. It automatically figures it out. At first, I thought I have to explicitly specify which session this goes to, and then I realized Claude is able to figure out pretty easily, is this a new project or is this a continued thing? And now all… So basically, all I have to do at this point is just say stuff, and it just figures out the rest.

<!-- T075P01 -->
**莱克斯（00:24:14）** 出了问题我就会收到短信。

**Lex Fridman (00:24:14)** And when it’s broken, I get a text.

<!-- T076P01 -->
**鲍里斯（00:24:16）** 挺有意思，以前我们给它特别具体的指令，它做错了，你得再试，还是有地方理解错了，再试一次。我们花那么多时间规划，事先写极其详细的规格。现在这些都没了。我不跟 Claude 做规划，就大概告诉它去做什么。比如我今天怎么来的，应该是上周快结束时我跟 Claude 说，“嘿，我们有个录制，你能搞定吗？能弄几张票吗？”

**Boris Cherny (00:24:16)** It’s funny, the way we used to do this was you give it really specific instruction, then it gets it wrong, and then you have to, like, try again and still misunderstand something. You have to, like, try again. We spend all this time planning and making these really detailed specs up front. And now this is all gone. I don’t do planning with Claude. I just tell it broadly to do stuff. Like, the way that I got here today is I told Claude, I think like late last week, “Hey, we have this taping. Can you figure it out? Can you get some tickets?”

<!-- T077P01 -->
**鲍里斯（00:24:48）** 它找到了我们在 Slack 上聊这事的私信，找到了日历邀请，然后给我订了机票和酒店。它查到凯特琳住哪家酒店，就说“那我订同一家吧”。然后把一切加进日历，就完成了。大概就一条提示词。

**Boris Cherny (00:24:48)** And it found our Slack DMs where we were talking about this. It found the calendar invite, and then it booked the flight for me, it booked the hotel for me. It figured out the hotel that Katelyn was staying at. It was like, “I’ll just book the same one.” And it just added everything to the calendar, and it was done. That was like one prompt.

## 哪些本领会退化？

<!-- T078P01 -->
**莱克斯（00:25:06）** 你有没有觉得作为人的某些技能会退化？比如时间久了忘记怎么订机票、怎么安排事情，还是说那些都是生活里琐碎的东西，真正有价值的是像这样彼此交谈？

**Lex Fridman (00:25:06)** Do you find that your skill of being human gets atrophied? Like, you might over time forget how to book flights or how to, like, schedule things or is all that just the mundane fluff of human existence where the actual valuable stuff is like this, like talking to each other?

<!-- T079P01 -->
**鲍里斯（00:25:28）** 我经常想这个。你读过斯特罗斯的《加速》吗？我特别爱读科幻，这本是我的最爱之一。它是一种反乌托邦科幻，写的是人工智能开始飞速发展的头五十年左右。开场有个家伙骑着悬浮滑板到处走，神经计算全靠腰包里的设备，还有类似 Neuralink 的东西连接大脑。剧情里他把腰包弄丢了，感觉特别迷失方向，因为那本质上就是他大脑的一部分。他骑着悬浮滑板四处走，把想法外包出去。他说，“嘿，智能体，我有个点子。

**Boris Cherny (00:25:28)** You know, I think about this a lot. Did you ever read Accelerando by Stross? I’m a really big sci-fi reader. This is Accelerando is one of my favorites. It’s this kind of dystopian sci-fi, and it talks about takeoff happening. It happens in kind of the first fifty years of takeoff. In the opening scene is this guy, he’s riding a hoverboard around, and he has this fanny pack that that’s where his, like, neural compute is happening. And he has this Neuralink kind of thing where it’s connected to his brain. And there’s a plot point also where he loses this fanny pack and how disorienting that feels because that’s essentially part of his brain. And as he’s riding around on his hoverboard, he’s offloading ideas. He’s like, “Hey, agent, I have this idea.

<!-- T080P01 -->
**鲍里斯（00:26:06）** 你能不能替我成立一家有限责任公司，直接办了？”然后智能体就去成立公司，几个小时后回来。也许它是用 Stripe API 或者什么来做的。这让我想，那会是什么感觉？因为未来大概会有那么一种情形，我希望是乌托邦版本。技术人员的工作就是让事情进展得更好。这就是我们在这里的原因。

**Boris Cherny (00:26:06)** Can you go, like, start an LLC for me and just do it?” And then the agent goes off, it starts the LLC, it comes back a few hours later. May-maybe it’s using like a Stripe API or, or something to do this. And it just made me think like, what, what would that feel like? ‘Cause, you know, like there’s gonna be some future that’s like this, and I hope it’s a utopian version. And that, that’s sort of technologist’s job is to, to make it go better. That’s, that’s the reason that we’re here.

<!-- T081P01 -->
**凯特琳（00:26:33）** 对。然后你就能把时间花在自己想做的事上。我最近在想这个，因为我在给所有亲友的小孩订节日礼物，名单越变越长，都快失控了。我就跟 Claude 一起做，让它记着所有待办。有几次家长明确告诉我给孩子买什么，那太好了，Claude 你去办，我不用花时间。但我有些朋友的孩子爱读书，我决定给他们订一本个性化的小书。

**Katelyn Lesse (00:26:33)** Yeah. And then you just spend your time on the things you wanna spend your time on. I was thinking about this recently because I was ordering holiday gifts for all of my friends’ and family’s kids, and the list keeps growing. It’s getting out of hand. And so I was working with Claude because Claude was just kind of keeping track of the list of everything that I needed to do. And in a couple cases, there was, you know, okay, this parent gave me a specific thing to order for their kid, then great, Claude, just go do that, and I’m not gonna spend any time on that. But then I have some friends who have kids who love books, and I decided to order them a little personalized book.

<!-- T082P01 -->
**凯特琳（00:27:12）** 我就花时间制作那本书，因为好玩，值得花时间。至于付款、安排寄送、下单那些，我不用操心。这样一来，我反而有更多时间给孩子们做那本专属的小书。

**Katelyn Lesse (00:27:12)** And I spent the time on the making of the personalized book because that was fun, and it was a cool thing to spend the time on. But the parts that were just, you know, pay and ship and order and those sorts of things, I don’t have to think about. And then I had more time to spend on the personalized book than I would have had otherwise.

<!-- T083P01 -->
**鲍里斯（00:27:30）** 对，这也是我会想的。我爸爸特别擅长心算大数字乘法，因为他经常得做这种事。我小时候也算这么过来的。成长过程中我得背诗，因为那是一个受过教育的成年人应该做的事。现在你直接搜一下，或者说就……而心算乘法也不用了，交给计算器就行。我觉得这种能力确实退化了。

**Boris Cherny (00:27:30)** Yeah, and this is something I think about. You know, like my dad was really good at multiplying, you know, like big numbers in his head. ‘Cause that’s like a thing he had to do a lot. Like, and like, yeah, I kinda grew up doing that. I– when I was growing up, I had to like memorize poetry ’cause that’s like a, you know, that’s like a thing you’re supposed to do as an educated adult. And, you know, now you just like search it up or, you know, like it… And this idea of like multiplying numbers in your head, like you don’t have to do this anymore. You offload it to a calculator. And this is a thing that I think has atrophied.

<!-- T084P01 -->
**凯特琳（00:27:57）** 嗯。

**Katelyn Lesse (00:27:57)** Mm-hmm.

<!-- T085P01 -->
**鲍里斯（00:27:58）** 我还记得所有儿时朋友的电话号码，却连我妻子的号码都记不住，因为直接用通讯录，它就会处理。这样好还是坏？我想可能——对这些东西也许有点怀旧，但总体大概是好的。就像凯特琳说的，你能腾出手做真正喜欢的事，而那些大概不是你喜欢的事。

**Boris Cherny (00:27:58)** I still remember all my childhood friends’ phone numbers, but I don’t even remember my wife’s phone number ’cause I just use my phone book, and it just kinda does this. And is this good or bad? I think it’s pro– I think there’s like a little nostalgia maybe for this stuff, but I think on net it’s probably good because like Katelyn said, like you’re freed up to do the stuff you actually enjoy which is probably not this stuff.

<!-- T086P01 -->
**莱克斯（00:28:21）** 我觉得它确实能促进人际关系。可我也觉得，两个人直接说话的时候，要是让 AI 插进来，就太没人情味了。

**Lex Fridman (00:28:21)** I do think it serves as a catalyst for strengthening human relationships. I feel like that there is something deeply inhuman to allow AI to get in the loop of the actual direct like person-to-person communication.

<!-- T087P01 -->
**鲍里斯（00:28:39）** 这是我会想的事，对吧？今天的技术人员有机会摸索这东西是什么，未来的人也会继续摸索。事情可能往好处走，也可能往坏处走。往好处走，我们跟模型协作，一起做事，让我们更有人性，做喜欢的事。往坏处走，我觉得现在就有某家初创公司，基本上把人当作工具调用。模型把人当工具来做事——那些只有人才能做的事。我觉得那是非常反乌托邦的景象，我不想要。

**Boris Cherny (00:28:39)** This is a thing I think about, right? Like we get to– technologists today get to kind of figure out what this thing is, and then there’s people in the future that will get to figure out kind of what this thing is, and there’s sort of– there’s like a good version, and there’s a bad version. I think there’s a good version where we are collaborating with a model, and we’re doing stuff together, and it lets us be more human and do the stuff that we enjoy. There’s a bad version where I think there’s some startup right now that’s essentially the humans are the tool call. So the model gets to like use humans as a tool to do things- … that only humans can do. And I think that’s just like a deeply dystopian thing that I don’t want.
