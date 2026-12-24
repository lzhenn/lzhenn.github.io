---
layout: post
title: "莱克斯对谈 Claude Code 与平台团队负责人（五）如果模型是故事，运行框架就是书页"
categories: podcast
tags: [AI, programming, thinking]
author: LZN
description: "凯特琳讲述了团队如何在服务不停的情况下把 API 迁往 Rust。鲍里斯偏偏做过一次反向迁移。三人还聊到模型的记忆、代码的美，以及印刷机问世后抄写员的命运。"
---

_书童按：本篇是《莱克斯·弗里德曼播客》第 507 期《Anthropic、Claude、Claude Code、AI 智能体与编程的未来》中英对照采访实录。鲍里斯·切尔尼（Boris Cherny）是 Claude Code 的创始人和负责人，凯特琳·莱斯（Katelyn Lesse）负责 Anthropic 的 Claude 平台工程团队。主持人莱克斯·弗里德曼（Lex Fridman）是人工智能研究者，常在这档长访谈节目中与科学家和工程师对谈。凯特琳讲述了团队如何在服务不停的情况下把 API 迁往 Rust。鲍里斯偏偏做过一次反向迁移。三人还聊到模型的记忆、代码的美，以及印刷机问世后抄写员的命运。本稿由 Luna 初译，Gemini Helium（Medium）校审，Codex 统稿。全文分五篇，此为第五篇，以飨诸君。_

[原版视频](https://www.youtube.com/watch?v=Ghu6Od2nCuA) · [节目原页（2026 年 12 月 20 日）](https://lexfridman.com/boris-cherny-katelyn-lesse) · [英文文字稿](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript)。原节目、视频及文字稿版权归 Lex Fridman Podcast 及相关权利人所有。本中英文对照翻译稿件，仅作为交流学习之用。

时间戳沿用英文文字稿，对应 YouTube 视频版。说话人已对照原片复核，少数重叠的简短插话按声音和上下文判断。插图为编者选配。

## 模型和运行框架各管什么？

<!-- T347P01 -->
**莱克斯（02:03:08）** 但人的脑子会产生依恋。比如每次你说“我想把 Claude Code 去掉，换掉或者淘汰掉”，我其实已经开始怀念了……我私下跟你提过，我觉得这像是很短暂的一个阶段。我现在用 Claude Code 真的很开心。如果有一天不再需要它了，不知为什么我有点害怕那一天。不过我肯定，等那天来了，我接受了，也会有别的乐趣。

**Lex Fridman (02:03:08)** But the thing about the brain is it gets attached. Like, for example, every time you say, “I want to sort of get rid replace or get rid of Claude Code,” essentially, I’m already missing… I mentioned to you offline, like this, I feel, this feels like a short, this, a short moment in time. I feel like I’m really enjoying using Claude Code. If Claude Code is no longer needed, I’m dreading that time for some reason. But then I’m sure once that time comes and I embrace it, there’ll be other forms of fun to be had.

<!-- T348P01 -->
**鲍里斯（02:03:41）** 对，你看，我琢磨着淘汰 Claude Code 已经很久了，想看看接下来还能做什么。结果它的寿命还真挺长，因为我觉得从根本上说，接下来一段时间，我们还得给模型配个运行框架。你得有办法跟模型交互。比如你有模型，有对外提供模型能力的 API，可你还得有办法跟这个 API 交互。这个始终需要。所以我想这个问题总会以某种形式存在。希望框架随着时间推移能变简单。我们也在通过 mods 和其他思路简化它，把更多框架功能交到用户手里，不再全都内置。

**Boris Cherny (02:03:41)** Yeah, I mean, look, I’ve been trying to get rid of Claude Code a long time to try to find the next thing. But it turns out this thing actually has a pretty long lifespan because I think fundamentally we’re gonna need some kind of harness for the model for a while. You’re gonna need some way to interact with the model. Like, you know, like you have the model, you have an API that exposes the model, but then you need some way to interact with this API. We’re always gonna need that. So I think there’s gonna be some version of this problem that always exists. I hope the harness kind of gets simpler over time. And you know, we’re also getting there with mods and other ideas for how to simplify it and put more of the harness into user land so it’s not baked in anymore.

<!-- T349P01 -->
**莱克斯（02:04:20）** 能谈谈运行框架和模型的区别，以及两者互动有多紧密吗？

**Lex Fridman (02:04:20)** Can you speak to the difference between the harness and the model and how close the interaction is between the harness and the model?

<!-- T350P01 -->
**鲍里斯（02:04:26）** 好。那么……如果模型像个故事，运行框架就像一本书，是书页。如果模型像匹马，运行框架就像马鞍。有一样东西是你真正在意的，然后——你还得有个办法，去接触——

**Boris Cherny (02:04:26)** Okay. So the… If the model is like a story, then the harness is like a book. It’s the pages. If the model is like a horse, then the harness is like the saddle on the horse. It’s like there’s the thing which you actually care about, and then- … there’s some way that you need to interface with that thing-

<!-- T351P01 -->
**鲍里斯（02:04:43）** ……那个你关心的东西。所以运行框架就是你跟它交互的方式。里面包含很多东西。首先是整个用户体验，比如界面本身。还有权限系统，Claude Code 的权限系统非常精密复杂。我们有供管理员使用的分层配置体系，还有静态分析、提示注入探测之类的东西。这套系统很精密，为的是让 Claude 做你想让它做的事。框架里还有很多别的东西。随着时间推移，这些东西希望能……这里可能有两股力量在相互拉扯。

**Boris Cherny (02:04:43)** … that you care about. So the harness is just the way that you interface with it. And there’s a bunch of stuff that goes into the harness. There’s the whole UX side of it, so like the interface itself. There’s the permission system, and for Claude Code, it’s a really sophisticated permission system. We use there’s this like tiered system of configuration for admins, and there’s also static analysis, and there’s like prompt injection probes. It’s like a really sophisticated system to make sure Claude does the thing that you want. And there’s a bunch of other stuff in the harness. Over time, that stuff hopefully should… There’s kind of like maybe two forces battling it out.

<!-- T352P01 -->
**鲍里斯（02:05:23）** 一方面，模型越来越好，我们就在不断删减框架里的东西。模型不再需要那么多提示，也不需要那些只派得上一种用场的工具。用更通用的工具、更通用的提示就够了。与此同时，模型本身又有了更多能力，我们就想办法让用户用上这些能力。于是我们摸索怎么通过框架把它们提供出来。比如子智能体。有一阵子子智能体开始出现，我们就得琢磨怎么在框架里提供这个功能，于是做了一个新工具，叫智能体工具——

**Boris Cherny (02:05:23)** On one hand, we’re deleting stuff from the harness because the model gets better, and so it doesn’t need the prompting, it doesn’t need all these really special purpose tools. It can do just more general tools, more general prompts. That’s enough. At the same time, there’s more capability that’s in the model itself, and so we want to expose that to users somehow. And so we figured out how to use the harness to do that. And an example is sub-agents. At some point, sub-agents became a thing, and we had to figure out how to expose that in the harness, so we made a new tool called the agent tool-

<!-- T353P01 -->
**鲍里斯（02:05:53）** ……Claude 可以调用它给自己创建子智能体。后来有一天我们发现，好，这些智能体挺厉害的。我们得让 Claude 能配置模型，因为我们不总希望用同一个模型。还得能设置推理强度。得让 Claude 能管理智能体的生命周期，好让这些工具继续演进。再后来我们发现，Claude 越来越擅长用智能体，而且似乎想让智能体彼此交流。我们确实观察到，特别复杂的工作中，Claude 有时开始写一些文本文件。智能体就把东西提交到这些文本文件里。

**Boris Cherny (02:05:53)** … that Claude can call to create a sub-agent for itself. And then at some point we realized, okay, these agents are pretty cool. We need the ability for Claude to configure the model because we don’t always want it to be the same thing. We need the, the ability to configure the effort level. We need the ability for Claude to manage the life cycle of the agent so we can evolve these tools. Then at some point we realized, okay, Claude is getting really good at using agents, and it seems to want to have the agents talk to each other. There’s actually this thing that we observe where Claude started writing kind of like text files sometimes for really complicated work. The agents just like commit to these text files.

<!-- T354P01 -->
**鲍里斯（02:06:29）** 于是我们做了发送消息工具。这也是框架里的一个工具，能让模型展现这种行为。我们在框架里做得最好的东西，就是让模型按人希望的方式做它想做的事。要是框架碍了模型的事，那就不好，除非这种限制恰好对人有帮助。希望这两者其实是一回事。也就是说，但愿模型想做的事总能帮到人，这就是一般意义上的对齐问题。

**Boris Cherny (02:06:29)** And so the thing that we built is the send message tool, and this is just another tool that’s in the harness that kind of like unlocks this behavior for a model. And the best kind of things we build in the harness are things that let the model do the thing that it wants in the way that the human wants it. The bad kinds of things in the harness are things that get in the way of the model doing the thing that it wants unless that thing is, you know, helpful for the person. And hopefully those are actually like, hopefully these are the same thing. So if the model wants to do something, hopefully that’s always helpful for the person, and this is just the general alignment problem.

<!-- T355P01 -->
**莱克斯（02:07:02）** 那么编程体验、软件工程体验中的魔力，有多少在运行框架里？有多少在模型里？

**Lex Fridman (02:07:02)** So how much of the magic of the programming experience, the software engineering experience is in the harness? How much of it is in the model?

<!-- T356P01 -->
**鲍里斯（02:07:09）** 我觉得至少百分之八十在模型里。

**Boris Cherny (02:07:09)** I think it’s like eighty percent model at least.

<!-- T357P01 -->
**凯特琳（02:07:12）** 对，再想想，Claude Code 是构建在 API 之上的运行框架的一个版本。编程领域显然还有很多工具，比如 Cursor——

**Katelyn Lesse (02:07:12)** Yeah, and you think about like, you know, Claude Code is one iteration of a harness that is built on top of the API. I mean, in coding there’s obviously just plenty of tools like, you know, Cursor-

<!-- T358P01 -->
**凯特琳（02:07:25）** ……Grok Build，还有其他类似选择。但再想想各个领域给人们做的软件，比如给医生用的 OpenEvidence，或者做法律工作的 Harvey、Legora。每个应用都在 API 上搭建了某种运行框架，为具体问题领域做一定程度的优化。实际上这就催生了整个运行框架工程领域。我觉得特别好笑的是，如果两年前你跟我说运行框架工程这个概念——我们大概会说“什么？”你知道吧？

**Katelyn Lesse (02:07:25)** … Grok Build and, you know, other options like that. But then you think about all the software that’s been built for people in various fields, you know, like OpenEvidence for health and doctors or whether it’s, you know, Harvey or Legora for doing legal work. Each of these applications has built some form of a harness on top of the API that is doing some level of optimization for the specific problem space that you’re in, and there’s actually just been a creation of this whole field of harness engineering. And it’s like one of those really funny ones to me is like the concept of harness engineering, if you talked to me like two years ago- … we’d be like, “What?” You know?

<!-- T359P01 -->
**凯特琳（02:08:09）** 现在这已经成了一门学问，大家会考虑上下文压缩、记忆，还有各种需要解决的问题，就是为了给模型松绑，让它在你所处的领域里发挥最佳水平。所以再说回鲍里斯的观点，框架里有些部分随着模型变强，是可以逐渐去掉的。但有些非常基础的东西，你始终得做。一个很好的例子就是计算机操作。比如用于操作电脑的 API 输出的其实就是指令，像点击、滚动这类东西。可你还得在上面构建一些东西，真正利用模型发出的这些指令——

**Katelyn Lesse (02:08:09)** And now it’s become a whole thing where people think about compaction and memory and all these different things that you solve for in order to just like unhobble the model and get the best out of the model for the space that you’re in. And so again, to Boris’ point- There are parts of the harness that you build that over time the model gets better and you can kind of get rid of some of those things. But some of these like really fundamental things that you’re always gonna have to do. Like a good example is computer use. Like what comes out of the API to use computers is literally instructions. Like click, scroll, like these sorts of things. But then you’ve got to build something on top that actually takes advantage of those things that the model is saying-

<!-- T360P01 -->
**凯特琳（02:08:51）** ……无论如何都得这么做。所以我觉得，做好运行框架对创造良好的用户体验至关重要。不过我确实觉得，很多魔力来自模型本身非常出色。

**Katelyn Lesse (02:08:51)** … to do no matter what. And so I think there’s just… it’s like critically important to creating a good user experience to actually create a good harness. But I do think a lot of the magic just comes from the model being really excellent.

## 该记住哪一个红按钮？

<!-- T361P01 -->
**莱克斯（02:09:03）** 对，里面有很多组成部分，比如记忆。

**Lex Fridman (02:09:03)** Yeah, there’s a lot of components like memory.

<!-- T362P01 -->
**鲍里斯（02:09:05）** 记忆特别难。我们花了好几年，想让 Claude Code 能记好东西。早期做过很多版本，我想甚至在 Sonnet 3.7 的时候就有了。我们大概那时就开始做了。你问 Claude，“好吧，假设你想构建记忆。”最直接的实现就是一个读记忆的工具，一个写记忆的工具。

**Boris Cherny (02:09:05)** Memory is like super hard. We spent years on it to try to get quad code to remember stuff well. And there were these there’s a lot of really early iterations, even with, I think, Sonnet, like three point seven. That’s probably when we started working on it. And you ask Quad like, “Okay, so okay, let’s say you want to build memory.” The most implementation is there’s a tool to read a memory, there’s a tool to write a memory.

> 译注：本段及随后两段的 “quad code” 和 “Quad” 按上下文推断为 Claude Code 和 Claude。“The most implementation” 疑有漏词，中文按下文的读、写两个工具理解。

<!-- T363P01 -->
**鲍里斯（02:09:29）** 于是我们给 Claude 这些工具，说“好，碰到需要记的东西就记下来。”但 Claude 不太懂该怎么记。比如用户在设计界面，说“好，这个按钮是蓝的，我想让你把它改成红色。”然后 Claude 就说“太好了，我记住了。按钮应该永远是红色的。”它记错了东西，对吧？按钮不应该永远是红色，只有这个按钮应该是红色。但你怎么解释这个？怎么解释哪些东西可以推广，哪些不能？这才是真正难的地方。

**Boris Cherny (02:09:29)** So we give Quad the tools, and we’re like, “All right, just like remember stuff when you need to remember it.” And Quad didn’t really understand how to remember stuff. So, you know, like the user is building a interface and the, you know, they’re like, “Okay, this button, it’s blue. I want you to make it like red instead.” And then Quad’s like, “Great, I’m gonna remember that. The button should always be red.” And it, it’s sort of like it’s remembering the wrong thing, right? Like the button shouldn’t always be red. It’s just like this one button should be red. But how do you like explain that? How do you explain like this thing generalizes, this thing does not generalize? So that, that was the really hard thing.

<!-- T364P01 -->
**鲍里斯（02:10:02）** 所以这方面做了很多模型训练，也做了一点工具设计。如今我们的记忆实现其实很简单，就是文本文件。Claude 可以把记忆写进文本文件，也可以像搜索其他文本文件一样搜索它们来找回记忆，基本就能工作。我们的普遍原则就是做有效的简单方案，不搞过度设计。模型喜欢简单的东西，不喜欢复杂的东西。往往这样才有效。也许这是“苦涩的教训”的另一个推论——简单的东西往往经得起时间考验。我们现在就是这样。我觉得还不完美，但挺不错了。

**Boris Cherny (02:10:02)** And so there was a lot of model training that went into this. There was a little bit of tool design that went into it. And nowadays, the way that we do memory is actually pretty simple. It’s just text files. It’s– Quad can write text files from memory. It can search over the text files to retrieve memories, the way it searches over any text file, and it just kind of works. And it’s this general principle we have that we do the simple thing that works. We don’t try to over-engineer, and the model likes simple things. It doesn’t like complicated things. That tends to be the thing that works. Maybe that’s like another corollary to the bitter lesson is- … the simple thing tends to work over time. And that’s what we have now. I don’t think it’s perfect yet, but I think it is pretty good.

<!-- T365P01 -->
**莱克斯（02:10:40）** 所以在开发系统时，无论是记忆、运行框架、模型，还是训练的某些方面，“苦涩的教训”都会以各种方式显现。你在 API 上做的这些事，似乎也都在印证它。

**Lex Fridman (02:10:40)** So the bitter lesson manifests itself in all kinds of ways as you’re developing the system, whether it’s memory, whether it’s the harness, whether it’s the model, maybe some aspects of the training. The all the stuff you’re doing with the API is going, just tending towards the bitter lesson.

<!-- T366P01 -->
**鲍里斯（02:10:56）** 这里有好多推论。对，往往是简单的东西胜出，甚至是那种傻办法胜出。每次真正资深、做过复杂系统的工程师加入团队，起初往往会把一切都设计得过于复杂。他们很快就会学到，工程角度看很漂亮的东西未必真管用。比如光是搜索文件，有一阵我们用了检索增强生成（RAG），在 Claude Code 里用向量数据库搜索代码文件，很快就发现不需要。你有文本文件，用 grep 搜就够了。每次我试着构建漂亮的东西——

**Boris Cherny (02:10:56)** There’s so many corollaries to this. Yeah, it’s like it tends to be the simple thing that wins. It tends to be kind of the stupid thing that wins. Whenever really senior engineers come to the team that, you know, did build really complex systems, they tend to over-engineer everything to start. And very quickly, they learn that the beautiful thing from an engineering point of view isn’t actually the thing that works. And the… You know, an example of this is even just searching over files. For a while we had RAG, so we had like a vector database for, you know, file search for code in Claude Code, and pretty quickly we realized we don’t need this. You just have text files, and you grep, and that’s actually enough. And every single time that I try to build something beautiful-

<!-- T367P01 -->
**鲍里斯（02:11:39）** ……把旧世界那种特别优雅的抽象加在模型上面——效果还行。但如果我用那种傻乎乎的办法——特别简单的办法，几乎总是效果更好。

**Boris Cherny (02:11:39)** … some like really elegant abstraction from the old world on top of the model- … it works okay. But then if I do the stupid dumb thing- … that’s really simple, it almost always tends to work better.

## 迁往 Rust，又从 Rust 迁回来

<!-- T368P01 -->
**莱克斯（02:11:49）** 就是文本文件和 grep。说到这儿得问问，你觉得这一切底下用什么编程语言最好？有一天会全跑在 JavaScript 上吗，还是——就像预言的那样，或者用 Rust、汇编，或者别的语言？你怎么看？

**Lex Fridman (02:11:49)** Just text files and grep. Speaking of which, have to ask, what programming language do you think is best underneath all of this? Is it all going to run on JavaScript one day, or is it- … as was prophesied, or Rust, Assembly, some other language? What do you think?

<!-- T369P01 -->
**鲍里斯（02:12:07）** 你知道，我用过好多语言。第一门是 BASIC，第二门是汇编。我想之后是 PHP，然后 Java、Scala，还用过一阵 Haskell。你看，我什么语言都写过。没有唯一正确的语言。我觉得模型也是这么想的。所以用什么语言都行，真没那么重要。现在用形式化方法验证程序性质，有很多有意思的想法。比如某件事不能每次都发生，或者某件事每次都必须发生。你其实可以在语言的类型系统里表达这类性质，然后让它得到确定性的证明。

**Boris Cherny (02:12:07)** You know, like I’ve written a lot of languages. My first language was Basic. My second language was Assembly. I think I did PHP after that, then I did Java, then Scala, then Haskell for a bit. As you know, I’ve written all the languages. There’s not one right language. I think the model thinks that way too. So it’s just whatever language, doesn’t really matter. Right now there’s a lot of interesting ideas around using formal methods to verify properties of the program. So, for example, you know, like this must not always happen, or this must always happen. This kind of thing you can actually express in the type system for the language, and then you can have it proven deterministically.

> 译注：原稿用的是 “must not always happen”，按字面保留“不能每次都发生”。它与“一次也不能发生”是两个不同的条件。

<!-- T370P01 -->
**莱克斯（02:12:47）** 对，我想你写过一个 Lean 程序来验证某段代码。

**Lex Fridman (02:12:47)** Yeah, you wrote a, I think a Lean program to verify some piece of code.

<!-- T371P01 -->
**鲍里斯（02:12:51）** 对对。我们现在做很多这种事，因为 Claude 很擅长写证明。我不擅长，但 Claude 擅长。它能写这些证明来证明各种程序的性质。我觉得这也会应验那条“苦涩的教训”。这有点像当今世界的产物，因为模型生成代码还不完美。但总有一天，它写的代码会好到连这种支架都不需要。

**Boris Cherny (02:12:51)** Yes, yes. And we do a lot of this now ’cause Claude is really good at writing proofs. I am not, but Claude is. And so it’s able to write these proofs to prove properties of various programs. I think this is also gonna be bitter lessoned, where I think this is kind of an artifact of the world today because the model still is not perfect at generating code. But at some point, the code it writes is gonna be so good that it doesn’t even need that scaffolding.

<!-- T372P01 -->
**莱克斯（02:13:15）** 连验证都不需要了。

**Lex Fridman (02:13:15)** That you won’t even need verification.

<!-- T373P01 -->
**鲍里斯（02:13:16）** 我确信未来会有这么一天。不知道要多久，但——如果没发生，我会觉得挺不可思议。

**Boris Cherny (02:13:16)** I’m certain there will be a point like that in the future. I don’t know how long it’s gonna take, but- … it would be pretty crazy to me if that doesn’t happen.

<!-- T374P01 -->
**莱克斯（02:13:25）** 不过说到近期，凯特琳把代码迁移到 Rust 的故事，简直是一部史诗。你非常在意优化时，这算标准流程。把代码库移到 Rust 上，对于很多人依赖的代码来说是件挺吓人的事。但迁移到更高效的语言，收益可以很大，还有各种优化方面的考虑。

**Lex Fridman (02:13:25)** But in the near term, like there’s this whole epic story with Katelyn and transferring the code to Rust. I mean, that’s a standard process when you care about optimization a lot. You move the code base to Rust, which is a scary thing to do when it has to do with code that a lot of people are relying on. But there’s a lot of gain to be had if you move it to more optimized languages, and you think about optimization and all that kind of stuff.

<!-- T375P01 -->
**凯特琳（02:13:49）** 对，没错。不同问题用不同工具。但我们这边，为 Claude 提供服务的 API 规模大得惊人，必须尽可能提高系统效率。所以我们选了 Rust，尽管团队里没有一个人——

**Katelyn Lesse (02:13:49)** Yeah, exactly. I think there’s different tools for different problems, but in our case, the API that’s serving Claude is at such a crazy scale, and we just had to make that system as efficient as we possibly could. And so we chose Rust despite not having anyone on our team who had-

<!-- T376P01 -->
**莱克斯（02:14:08）** 这太棒了。

**Lex Fridman (02:14:08)** Which is awesome

<!-- T377P01 -->
**凯特琳（02:14:09）** ……做过 Rust 开发。对。

**Katelyn Lesse (02:14:09)** … done any Rust work. Yeah.

<!-- T378P01 -->
**莱克斯（02:14:10）** 太棒了。

**Lex Fridman (02:14:10)** That’s awesome.

<!-- T379P01 -->
**凯特琳（02:14:11）** 那太疯狂了。这真是我见过团队做过的最有意思的事之一。全世界还在用 Claude，我们就在实打实地把整套东西换掉。特别好玩。不过我觉得选 Rust 是因为我们仍然处在这样一个时代，希望我们这种系统的代码能让人读懂。虽然工程师起初没有 Rust 开发经验，我觉得他们也不用特别深入地逐行弄清代码究竟在做什么。同时，如果你是用过很多语言的程序员，就像你说的，再学一门也没那么不可思议。

**Katelyn Lesse (02:14:11)** It was crazy. And yeah, it’s really one of the most fun things I’ve ever gotten to see a team do, is while the whole world was still being served Claude, we were literally swapping the whole thing out. That was a lot of fun. But yeah, I think we chose Rust because we’re still very much in an era where a system like ours, we would like it to be human readable. And even though our engineers didn’t start with Rust expertise- I think they didn’t really have to look like super deeply at every line of code and know exactly what it was doing. At the same time, if you are just a programmer who’s worked in a bunch of different languages before, to your point, like picking up another new language isn’t insane.

<!-- T380P01 -->
**凯特琳（02:14:57）** 你能比较快地摸清一些坑和门道。现在还有 Claude 帮大家做这部分，对吧？Claude 写了一段代码，你不懂，它可以解释给你听，这很有帮助。于是它针对我们关心的各种性质做了优化。我们看到 CPU 使用量下降了约百分之七十，内存下降约百分之八十，延迟下降百分之二十，这些都是我们很在意的。

**Katelyn Lesse (02:14:57)** You can like relatively quickly figure out some of the gotchas and the ins and the outs. And we have Claude now to help people do that part, right? So it’s like when Claude wrote some code and you don’t understand it, Claude can explain it to you. So that’s helpful. And so it optimized for all these properties that we cared about. And you know, we saw like a seventy percent CPU reduction, like an eighty percent memory reduction, and twenty percent latency reduction, and all these things that we cared a lot about.

> 译注：据 Anthropic 的[迁移报告及图 15](https://www.anthropic.com/research/migrating-api-to-rust)，每次请求的 CPU 用量下降约 70%，内存用量下降逾 80%，从请求发出到收到首个 token 的中位时间缩短约 20%。

<!-- T381P01 -->
**凯特琳（02:15:23）** 但如果快进一下，想象我们还得继续优化系统，而模型已经好到，就连那些我们今天还坚持要让人看懂代码的地方，也不必再有这个要求了。也许到某个时候我们会用汇编把整个东西做出来。

**Katelyn Lesse (02:15:23)** But then if you were to fast-forward and imagine, let’s say we still need to continue to optimize this system, and the models get so good that, you know, even some of these problems that we might still want the code to be human-readable for doesn’t really have to be human-readable for it. We might do the whole thing in assembly at some point.

<!-- T382P01 -->
**鲍里斯（02:15:43）** 干脆让 Claude 给 FPGA 编程。

**Boris Cherny (02:15:43)** Have Claude just program the FPGAs.

<figure style="margin: 1.4em auto; max-width: 690px;">
  <a href="/uploads/2026/12/claude-lex/fpga.webp"><img src="/uploads/2026/12/claude-lex/fpga.webp" alt="Xilinx SP601 开发板上的芯片、排针和接口" width="746" height="495" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>Xilinx SP601 开发板。说到程序还能往底层写多远，鲍里斯提议，索性让 Claude 给现场可编程门阵列（FPGA）编程。 图源为 <a href="https://commons.wikimedia.org/wiki/File:Xilinx_S6-SP601_board.jpg">Xilinx</a>，<a href="https://creativecommons.org/licenses/by-sa/3.0/">CC BY-SA 3.0</a>（转为 WebP）。</small></figcaption>
</figure>

<!-- T383P01 -->
**凯特琳（02:15:45）** 对。不过其实我觉得……我们团队开始这么说的时候，已经越来越不像玩笑了。想象再过一两年，或者多久都好，我们还在扩大规模，还在寻找效率提升的办法。我们可能会在抽象层次上再深入一级，降到汇编，效率更高，也接受团队里的人类成员盯着它看时没法——确切知道发生了什么。

**Katelyn Lesse (02:15:45)** Yeah. But actually and I think it’s… You know, we have started to say it on our team in a way that’s like becoming less of a joke. If you imagine, you know, fast-forwarding a year or two or whatever it might be and we’re still scaling, we’re still looking for efficiencies, all of these sorts of things, we might go a layer deeper in the abstraction stack and go down to assembly and get even more efficient and be okay with the idea that our human team members are not gonna be able to like stare at that and- … know exactly what’s going on.

<!-- T384P01 -->
**鲍里斯（02:16:18）** 我以前做过好多这种迁移，包括特别大规模的……比如在以前一家大公司，我参与过一次迁移，动用了几百名工程师。好多年过去了，其实还在进行。我想现在参与的工程师更多了。

**Boris Cherny (02:16:18)** I-I’ve worked on so many of these migrations before, like including these like really large mi– Like at a previous big company, I worked on a migration that took, you know, like hundreds of engineers. It’s, you know, like years later, it’s actually still happening. I think now it’s like even more engineers.

<!-- T385P01 -->
**莱克斯（02:16:31）** 对，特别痛苦，对吧？

**Lex Fridman (02:16:31)** Yeah, it’s so painful, right?

<!-- T386P01 -->
**鲍里斯（02:16:32）** 这就是工程师工作里很大一部分，特别繁琐，没什么乐趣。但过去几年有意思的一点是，迁移成本其实低了很多，所以比起过去，你会更常把迁移当成一种手段。比如 Claude Code 里有一堆 Rust 依赖，大概一年前，我反过来把它们转成了 TypeScript。

**Boris Cherny (02:16:32)** And this is just like, this is a lot of the work of engineers. It’s like drudgery. Like this is not the fun part. But I think one thing that’s been kind of interesting the last couple years is actually the migrations are much lower cost, and so you use it as a tool even more often- … than you used to. So for example, for Claude Code, we had a bunch of these Rust dependencies, and about a year ago, I actually converted them the opposite way to TypeScript.

<!-- T387P01 -->
**凯特琳（02:16:54）** 不错。

**Katelyn Lesse (02:16:54)** Nice.

<!-- T388P01 -->
**鲍里斯（02:16:54）** 因为 Claude Code 的核心代码库是 TypeScript。用 Rust 就会有这种输入输出，成本可能挺高，因为 TypeScript 和 Rust 代码得来回交换数据。所以 Rust 里的代码很高效，但跨越边界的代码或者数据传输效率不高。我做的就是让 Claude 用 TypeScript 重写 Rust 代码，然后告诉它“优化，继续优化，直到比原来的 Rust 快。”还让它不断在真实代码上做性能分析。其中一个例子就是模糊文件搜索。在 Claude 里输入 @ 符号时，我们会自动补全一些文件名。

**Boris Cherny (02:16:54)** Because the core Claude Code code base is in TypeScript. And with Rust, you have this essentially this IO and this can be pretty expensive ’cause you have to essentially interface between the TypeScript and the Rust code. And so the code that’s in Rust is efficient, but the code that’s going over the boundary is inefficient or the data. And so the thing that I did is I just had Claude rewrite the Rust code in TypeScript, and then I told Claude just like, “optimize it and like keep going until it’s faster than the original Rust.” And like keep like profiling it on real code. And so one of these examples was the fuzzy file search. So if you type the @ symbol in Claude, we autocomplete some file names.

<!-- T389P01 -->
**鲍里斯（02:17:37）** 移植到 TypeScript 后，我想速度比 Rust 代码大概快了百分之八九十。这很疯狂，因为你问任何程序员，都会觉得这个任务 TypeScript 绝无可能更快。但 Claude 真能摸索出来——把它变得更快。当然我们也能反过来，把 TypeScript 转成 Rust，现在成本也基本为零。或者从 Python 转 Rust。

**Boris Cherny (02:17:37)** And after porting it to TypeScript, I think it became also like eighty or ninety percent faster than Rust code. And that’s crazy because for any programmer, if you ask them, this is just like the task where there’s just no way TypeScript will be faster. But actually, Claude was able to kind of figure it out and- … just make it faster. And then you know, we can also do the opposite. We can take code and, you know, turn it from TypeScript to Rust, and this is also essentially a zero cost now. Or, you know, like Python to Rust.

<!-- T390P01 -->
**鲍里斯（02:18:04）** 或者 Bun 从 Zig 转到了 Rust。这类迁移越来越多。我觉得未来 Claude 会自己决定这里该用什么语言。它会不断分析代码库性能，观察人们实际怎么用，然后需要的话就迁移。语言始终只是工具。

**Boris Cherny (02:18:04)** Or, you know, Bun went from Zig to Rust. These kind of migrations are just happening more and more. And I think in the future, Claude is just gonna decide this should be this language. It’s gonna constantly be profiling the code base and seeing how people actually use it. And then it’ll just like migrate it if it needs to. The language as always is just a tool.

## 代码也有美丑之分吗？

<!-- T391P01 -->
**莱克斯（02:18:26）** 抱歉，这些问题越来越像嗑嗨了才会问的，不过我们人类程序员对代码有一种美感。你觉得 Claude 知道什么是漂亮代码吗？有没有可能，把写漂亮代码作为 Claude 目标函数的一部分会很有用？

**Lex Fridman (02:18:26)** I apologize for the increasingly pothead questions, but we humans, human programmers have a sense of, have a sense of beauty of, of code. Do you think Claude has a sense of what beautiful code is? And maybe is it possible that writing beautiful code is going to be a good component of an of objective function for Claude to do?

<!-- T392P01 -->
**鲍里斯（02:18:52）** 看看我以前手写的多数代码——都不漂亮，因为没时间。我得解决问题。我觉得平均来说，Claude 的代码比我的漂亮。

**Boris Cherny (02:18:52)** If you look at most of my code back when I was writing code by hand- … it was not beautiful just ’cause I didn’t have time. I had to solve a problem. I think on average, Claude’s code is more beautiful than my code is.

<!-- T393P01 -->
**莱克斯（02:19:02）** 对，是啊。

**Lex Fridman (02:19:02)** Right. Yeah.

<!-- T394P01 -->
**鲍里斯（02:19:03）** 已经有一阵子了。

**Boris Cherny (02:19:03)** It’s been the case for a while.

<!-- T395P01 -->
**莱克斯（02:19:04）** 但这可能是偶然的副作用。我想的是，让 Claude 为了自得其乐，试着把代码写到美得不能再美，有没有价值？这更像是问，有没有什么东西……历史上物理学家、数学家、各种科学家都用美作为指引，也有人认为这样会把我们引入歧途。但也许追求那种简单性本身有点意义，我们在科学、工程和数学中都觉得它美，可能这里真有点道理。

**Lex Fridman (02:19:04)** But that’s perhaps a accidental side effect versus I’m thinking, is there value for Claude to just entertain itself trying to maximizing beauty? That’s more of a question of like, is there something, you know, physicists, mathematicians, all kinds of scientists throughout history of humanity have used beauty as a guide, and some have argued that using beauty as a guide leads us astray. But maybe there is something that striving for, you know… We strive for that simplicity, and we find that beautiful in science, engineering, and mathematics, and maybe there’s something to that.

<!-- T396P01 -->
**凯特琳（02:19:53）** 我喜欢你对美的定义，因为这样更容易思考，也更具体。漂亮代码往往是解决问题的最简单代码，照顾到所有边界情况，安全，具备你关心的一切特性。我觉得让 Claude 越来越擅长写这种正确、全面、高效解决问题的最简单代码，是个重要目标。特别是在安全方面，我们常想，随着模型变好，所有写软件的人都需要加固系统和代码库，确保能防范可能试图入侵的恶意行为者。

**Katelyn Lesse (02:19:53)** I liked how you defined beauty because I think that makes it a little bit easier to think about and more concrete. Like beautiful code is often the simplest code that solves the problem. It accounts for all the edge cases. It’s secure. It’s all the things that you care about. And I think that it’s an important goal to get Claude better and better at writing code that is the simplest code that solves the problem correctly and thoroughly and efficiently. And I think especially on security, one of the things that we think a lot about is as the models get better, everybody who writes software needs to harden their systems and harden their code bases and make sure that you’re protecting against potential malicious actors trying to get in there.

<!-- T397P01 -->
**凯特琳（02:20:46）** 今年我们认真想过，解决安全问题的一种办法就是不停扫描漏洞、打补丁，像打地鼠一样。别误会，我们也这么做，大家都该做。但更重要的是重新思考框架和系统基础，问“能不能构建默认安全的系统？能不能遵循最佳实践，比如尽量缩小可能被攻击的范围？”举个很好的例子，如果要把数据写进数据库，就别把写入操作散落在代码库各处。

**Katelyn Lesse (02:20:46)** And something we’ve thought a lot about this year is one way to solve for security is to just continuously scan for vulnerabilities and then like patch them and like play Whac-A-Mole. And don’t get me wrong, we do this, and everyone should do this. But the more important thing that we do is we kind of rethink our frameworks and the foundations of our systems and say, “Can we build systems that are secure by default? And can we follow some best practices like minimize the surface area that could maybe get attacked?” Like a really good example is if you’re gonna write data to a database, don’t have like sprawling places across your whole code base where data ultimately gets written to a database.

<!-- T398P01 -->
**凯特琳（02:21:28）** 把它们都集中到一个写数据库的关口，这样就能在关口保证那些非常重要的不变量——否则如果到处都有写入点，每个地方都得检查加密是否正确之类的事——任何一处都可能出错，攻击面也就更大了，这可不好。

**Katelyn Lesse (02:21:28)** Bring it all into one choke point place where you write to the database so that you can kind of have these really important invariants that you’re solving for at that choke point- … and not say, well, if it’s sprawling, and every single one of these needs to check that like some encryption was correct or something else- … you might mess up any given one of those, and then your surface area of attack is larger and is not good.

<!-- T399P01 -->
**莱克斯（02:21:51）** 你看，我觉得这就很美。

**Lex Fridman (02:21:51)** See, I find that beautiful.

<!-- T400P01 -->
**凯特琳（02:21:52）** 对，没错。我觉得对我们团队、对工程师正在构建的系统，实际上现在所有人都在思考这类问题。大家会说，最漂亮的代码就是有这样一个关口，只有一个地方知道怎么写数据库、检查所有不变量，并且正确地完成这些事。确保 Claude 也这样想，也觉得这个关口很美，是我们的一个重要目标。

**Katelyn Lesse (02:21:52)** Yeah, exactly. So, and I think that for, you know, like our team and the systems that our engineers are building, and really everyone right now is thinking about those types of problems and saying the like most beautiful code is the code that has the choke point and has like the single place that knows how to write to the database and check all the invariants and do it correctly. And I think it’s a big goal for us to make sure that Claude thinks that same way and also thinks that that choke point is beautiful.

<!-- T401P01 -->
**莱克斯（02:22:23）** 我就是挺喜欢这样的想法，Claude 找到某个优雅的解法——也许为某件事用了函数式编程语言，或者用了递归，起初有点反直觉，但其实是正确做法。它甚至给自己留个注释，说特别为这个解法骄傲之类的。我就是——想到它会为优雅、美丽的解法自豪，我心里就暖暖的，你懂吧？

**Lex Fridman (02:22:23)** I just kinda like the idea that Claude finds an elegant solution to some– maybe uses a functional programming language for something or maybe using recursion where the, that’s a slightly at first counterintuitive thing, but it’s actually the correct thing. And it like maybe leaves a comment for itself of being especially proud of that solution or something. I just– it would warm my heart to know that there’s like pride in an elegant, beautiful solution, you know?

<!-- T402P01 -->
**鲍里斯（02:22:50）** 你知道，有 Claude 读代码的话，我对这事会放心些。以前那简直就是最糟糕的情况，有个工程师学了函数式编程，就用递归把一切重写一遍——你知道，单子（Monad）之类的东西。然后你就说“天哪，现在没人看得懂这代码了。”

**Boris Cherny (02:22:50)** You know, I would feel better about this with Claude reading the code. Like, back in the old world, this was just like literally the worst thing is like some engineer learns about functional programming and then like rewrites everything using recursion- … you know, like monads and stuff. And you’re like, “Oh my God, no one can read this code anymore.”

<!-- T403P01 -->
**莱克斯（02:23:05）** 别，拜托。不要。对，确实。

**Lex Fridman (02:23:05)** No, please. No. Yeah, for sure.

## 智能可以怎样生长？

<!-- T404P01 -->
**莱克斯（02:23:07）** 你整天跟 Claude 工作，会不会有时觉得里面像是有个人？好像它有某种内在生活，甚至有点接近意识？你提到拟人化，我们总有这种风险。但如果认真看待这个问题呢？

**Lex Fridman (02:23:07)** When you work with Claude all day, does it ever feel like there’s somebody in there? Like it has an inner life of some kind, maybe even something approaching consciousness? You mentioned anthropomorphization, so we’re always in danger of doing that. But if you take it seriously.

<!-- T405P01 -->
**鲍里斯（02:23:25）** 我觉得意识和人性之间可能有区别。Claude 不是人。我觉得把它拟人化的错误就在这里。即使它有意识，或者未来有个更智能的版本有意识，那个版本也不会是人。它会是自己独特的存在。所以我觉得我们得小心别犯这个错。

**Boris Cherny (02:23:25)** I think that there’s a difference between maybe consciousness and humanity. Like Claude is not human. I think that that’s the mistake of anthropomorphizing it. It’s like even if it is conscious or maybe if there is some future more intelligent version of it that’s conscious, that version won’t be human. It’s gonna be its own kinda distinct thing. And so I think that’s a mistake that we should be careful not to make.

<!-- T406P01 -->
**莱克斯（02:23:46）** 对，这里面还有很多非常复杂的伦理问题。

**Lex Fridman (02:23:46)** Yeah, and there’s a lot of really complicated ethical questions associated with that.

<!-- T407P01 -->
**鲍里斯（02:23:50）** 计算有很多种实现方式，对吧？你可以——可以用与非门构建通用计算机，也可以用元胞自动机。还可以用，你知道，用邱奇的 λ 演算。也可以用图灵机。有各种不同方法，这些基本元素能组合成一台机器，执行任何可计算的程序。我就想，智能会不会也一样？也许构建我们认为有智能的系统有不同方法，可以用不同的基本元素。至少有一组基本元素肯定能构成智能，活生生的例子就是我们自己。也许还有别的，也许能构建出来。

**Boris Cherny (02:23:50)** There’s a lot of ways to do computation, right? You can do– you can like build universal computers out of NAND gates. You can do it using cellular automata. You can use it, you know, with like, with like, you know, Church calculus. You can use like Turing machines. There’s all these different ways to do it, and these are primitives that you can use to build up a machine that is capable of computing any computer, any, any program that, that is computable. And I, I wonder if like maybe the same is true for intelligence. May-maybe there’s kind of like different ways to construct a system that we deem intelligent, and there, there could be different primitives. We have, you know, one existence proof of a set of primitives, and that’s us. Maybe there’s more. Maybe it’s possible to build.

<!-- T408P01 -->
**鲍里斯（02:24:30）** 我不确定。

**Boris Cherny (02:24:30)** I’m not sure.

<!-- T409P01 -->
**莱克斯（02:24:31）** 创造越来越智能的系统，让你对智能的本质学到了什么？

**Lex Fridman (02:24:31)** What have you learned about the nature of intelligence from creating increasingly intelligent systems?

<!-- T410P01 -->
**鲍里斯（02:24:37）** 我觉得它们并不完全是工程设计出来的，更像是生长出来的。Claude 的很多行为是在训练中涌现的。那不是我们专门教的东西，而是它因为具备一般智能而学会的东西。所以你得想清楚怎么衡量这些能力，以及要怎么应对，然后才能做决定。

**Boris Cherny (02:24:37)** I think they’re not really engineered, they’re grown, where a lot of Claude’s behaviors are kind of emergent through training. It’s not a specific thing that we teach, but it’s something that it learns as a result of being generally intelligent. And so you have to figure out how to measure these capabilities and kind of what you do about it. Then you can make that decision.

<!-- T411P01 -->
**莱克斯（02:24:59）** 如果看未来一百年、两百年、一千年，假如我们能走到那一步，什么让你对未来抱有希望？在一个美好、也有人类参与的未来里，是什么让你相信我们真能走到那一步？

**Lex Fridman (02:24:59)** If you look like a hundred, a couple hundred, a thousand years from now, what gives you hope about that future if we make it? In a future that’s a good one and humans are a part of it, what gives you hope we can actually get there?

<!-- T412P01 -->
**鲍里斯（02:25:15）** 我自己倾向于从很长的时间尺度思考。我喜欢想很久以后会发生什么。但基于模型做开发有个难处，就是模型演进太快，很难用这么长的时间尺度来思考。不过看一千年之后，我觉得好的结果是，人类仍能保有自己的本色，做自己最喜欢的事。我们也扩展了作为人类的可能性，扩展了意识。我们不用再做那些乏味的、或者仅仅为了生存所必需的事，可以做自己想做的事。我不知道，也许一千年后还是喜欢跟亲友共度时光。

**Boris Cherny (02:25:15)** So for me, I tend to think in long time scales. Like I like to think about kind of like what happens on a very long time. But I think one of the hard things about building on a model is it’s very hard to think in these kind of very long time scales because it evolves so quickly. But, you know, like over a thousand years, I think a good outcome would be humans are empowered to be humans still, and we can do the things that we enjoy the most. And we’ve also expanded what it is to be human. We’ve expanded consciousness. We don’t have to do things that are tedious or maybe necessary to existence, but we do the things that we want to do. And I don’t know, maybe in a thousand years, it’s still like spending time with friends and family.

<!-- T413P01 -->
**鲍里斯（02:26:06）** 也许那时依然是最重要的事。或者到那时是探索太空，也许我们会觉得那是实现自我的方式。

**Boris Cherny (02:26:06)** Maybe that’s like, maybe that’s still the thing. Or maybe it’s like exploring space at that point. Maybe that’s the thing that we feel like is self-actualizing.

<!-- T414P01 -->
**凯特琳（02:26:15）** 对，我同意。我觉得很多人从挑战、从尚未解决的问题以及摸索解决办法中获得满足感。听到有人说“模型会解决一切，人类再没什么问题可解决”，我会很沮丧。因为我觉得会有更大、不同的、新的问题，甚至是我们想象不到的。有时人们想未来，就想到那些经典的东西，比如汽车会飞之类的。

**Katelyn Lesse (02:26:15)** Yeah, I agree with that. I think a lot of people get fulfillment out of some challenge, some problem that’s not solved, and figuring out how to solve it. And I get frustrated when I hear this mentality that’s like, “Models will solve everything. There will be nothing left for humans to solve.” ‘Cause I just think there will be bigger and different and new problems that we can’t even imagine. I think sometimes people think about the future, and they think about some of the classic, like, cars will fly and these sorts of things.

<!-- T415P01 -->
**凯特琳（02:26:45）** 但我觉得，随着过去办不到的事一件件变得可行，人类发挥创造力，以不同方式重新组合这些东西，你可以想象一百年、两百年后的世界，却没法坐在这里把它讲清楚，因为——它是这些可能性在此期间逐渐成为现实之后的某种组合。所以我觉得，只要有人能从解决问题中获得满足，那个世界就肯定还有需要解决的问题。我们只是未必能说清它们是什么。

**Katelyn Lesse (02:26:45)** But I think as you get closer and closer to unlocking possibilities and capabilities that were never possible before, you like have human creativity, and you reconfigure those things in different ways, and you can imagine there’s some world in a hundred years, 200 years that we couldn’t possibly sit here and articulate because- It’s some amalgamation of all these possibilities that were like slowly becoming possible over those years in between. And so I just think if there are people who get fulfillment out of solving problems, there’s gotta be problems that will need to get solved in that world. We just can’t necessarily articulate what they’re gonna be.

## 假如我们是 1400 年的抄写员

<!-- T416P01 -->
**鲍里斯（02:27:23）** 想到五十年后，让我——好吧，这是五十年后最让我兴奋的事。那么，好，所以它是……我们往回说一点。好——

**Boris Cherny (02:27:23)** When I think about fifty years, the thing– Okay, here’s the thing that makes me the most excited in fifty years. So, okay, so it’s… Let’s go back a little bit. So, okay-

<!-- T417P01 -->
**凯特琳（02:27:31）** 鲍里斯的车肯定会飞。

**Katelyn Lesse (02:27:31)** Boris’s car is gonna fly, for sure.

<!-- T418P01 -->
**鲍里斯（02:27:33）** 可我开手动挡。我不知道想不想让它飞。好，想象现在是 1400 年，我们是抄写员，会读会写，属于欧洲识字的那百分之五。我们的老板是有钱人，是雇我们的领主、国王之类的。我们没机会写那些有趣的东西。我们做的就是抄宗教文本，天天如此。然后也能做点好玩的事，比如在页边画画，装订书。这些事带来快乐，让我们稍微实现一点自我。但工作就是给有钱人抄书。然后，呃——

**Boris Cherny (02:27:33)** Well, I drive a stick. I don’t know if I want that to fly. Okay, so it’s like, imagine it’s like the year fourteen hundred and we are, we’re scribes, so like we get to like read and write. We’re like the literate five percent of Europe. And you know, our bosses are like rich people. Our bosses are, you know, these like lords and kings and stuff that like employ us, and we don’t get to do the fun kind of writing. Like the thing that we’re doing is we’re copying religious texts. That’s all we do. And then we get to do a little fun stuff. So we get to do some illustration in the margin. We get to do some bookbinding. That’s the part that brings us joy and lets us self-actualize a little bit. But our job is to like copy rich people books. And then, uh-

<!-- T419P01 -->
**鲍里斯（02:28:13）** ……你知道，古腾堡这个人出现了，造了印刷机，很快就有了几台。你知道，那不是第一台，不是第一台。唐朝早在七百年前就有了，不过我们现在在欧洲。所以这是欧洲第一台。我们的工作开始有点变化了。我们不再抄写，而是在琢磨怎么用印刷机大量生产以前抄的书。当时其实采访过一些抄写员，有个人说“太棒了，我终于能专心装订书了，那才是我喜欢的部分。”

**Boris Cherny (02:28:13)** … you know, like this guy Gutenberg comes along and makes a printing press, and then very soon there’s like a few printing presses. And you know, it’s not the first one, it’s not the first one. Like the Tang Dynasty had this, you know, like seven hundred years before, but we’re in Europe. So this is like the, this is the first one in Europe. And our job starts to change a little bit. So we’re not copying anymore. Now we’re figuring out how do we use a printing press in order to mass produce the books that we used to copy. And there was actually some interviews with scribes back then, and one of the scribes was like, “This is fantastic. I get to focus on bookbinding. That’s the part that I like.”

> 译注：这里把不同的印刷技术放在了一起。唐代已有雕版印刷，与古腾堡时代的金属活字印刷机有别。参见[美国国会图书馆的印刷史介绍](https://blogs.loc.gov/preservation/2023/05/jikji-gutenberg/)。下文的倍数为嘉宾口述估计。

<figure style="margin: 1.4em auto; max-width: 333px;">
  <a href="/uploads/2026/12/claude-lex/press.webp"><img src="/uploads/2026/12/claude-lex/press.webp" alt="木制印刷机的螺杆、压板和操作台" width="333" height="249" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>法国里昂印刷博物馆展出的古腾堡时代印刷机复制品。鲍里斯请大家想象自己是靠手抄书为生的人，试着从那个位置看技术变迁。 图源为 <a href="https://commons.wikimedia.org/wiki/File:Gutenberg.press.jpg">George H. Williams</a>，公有领域（转为 WebP）。</small></figcaption>
</figure>

<!-- T420P01 -->
**鲍里斯（02:28:54）** 接下来的五十年，欧洲生产的文献比此前整个欧洲生产的还多。也就是说，五十年里出的文献比之前一千年还多。书价降到原来的百分之一，文献数量增至原来的一百倍。世界开始慢慢觉醒，人们逐渐识字。这花了几百年，因为得改革教育，让人们离开农场，得给人们创造识字的理由，因为他们原本没多大必要识字。这挺酷的。

**Boris Cherny (02:28:54)** And over the next fifty years, there, there was more literature produced in Europe than was ever produced in Europe. So like mo- in fifty years, there was more literature than like a thousand years before. And the, you know, like the price of a book went down a hundred X, the volume of literature went up a hundred X. The world started to slowly awaken and, and become literate. And that took hundreds of years because you had to reform education, you had to get people off farms, you had to like create a reason for people to be literate because you know, they didn’t really need to anymore. So that’s like a cool thing.

<!-- T421P01 -->
**鲍里斯（02:29:26）** 但我觉得它带来的后续更疯狂。要是大家都不识字，就不会有文艺复兴，因为文艺复兴很大一部分就是法国、英国、意大利之间交流印刷的小册子，很多都不是手写的。然后它促成工业革命，没有文艺复兴就没有工业革命，接着又促成第二次工业革命，于是我们今天才能坐在这里，用这些高级麦克风——还有这台好电脑，穿着这些漂亮衣服，我想不是手工做的。在这儿聊天。而这一切的起点，只是沟通手段的自动化。

**Boris Cherny (02:29:26)** But I think the thing that that enabled was even crazier because without literacy, there would be no Renaissance because like the Renaissance was like, a lot of it was like the exchange of like printed pamphlets between, you know, like France and England and Italy. A lot of these were not handwritten. And then it enabled the Industrial Revolution, because with the Renaissance, there would be no Industrial Revolution, and that enabled the second Industrial Revolution, and then that enabled us to be here and sit here with these fancy mics- … and this nice computer and you know, these like nice clothes that were not handmade, I think. And chat. And all of this started with just automation of the means of communication.

> 译注：原稿写作 “with the Renaissance, there would be no Industrial Revolution”，与紧邻两句的因果关系相反。中文依上下文推测此处本意为 without，未经音频核实。

<!-- T422P01 -->
**莱克斯（02:30:08）** 嗯。

**Lex Fridman (02:30:08)** Mm-hmm.

<!-- T423P01 -->
**鲍里斯（02:30:09）** 所以我一直在想，我们现在做的事，是一个过程的开端。整个世界开始觉醒，因为人们第一次能够自己构建软件。构建软件的不再只是那一小群抄写员，你知道，就是计算机程序员。现在全世界都能做。这个过程需要一点时间，但它会带来什么？显而易见的是个性化软件。人们可以做出所有那些本该存在的软件，以前谁也没法为此雇个工程师，因为没有大公司想做这些软件。但我们的文艺复兴是什么？我们的工业革命又是什么？

**Boris Cherny (02:30:09)** And so the thing that I’ve been thinking a lot about is the thing that we’re doing right now is we are in the beginnings of a process where the whole world is starting to awaken because they are able to build software for the first time. It’s no longer that there’s a small group of scribes and, you know, like computer programmers that build software. Now the entire world can do it. And this will take a little bit, but what does that enable? And I think the obvious thing is just personalized software. Like people can build all the software that should exist and that no one would be able to hire an engineer for because no big company wants to build the software. But then what is our Renaissance? What is our Industrial Revolution?

<!-- T424P01 -->
**鲍里斯（02:30:50）** 这些事会在未来五十年、一百年里发生。真正让我兴奋的就是这个。任何人都能做软件，会带来什么？我不知道答案。

**Boris Cherny (02:30:50)** And these things will happen over the next fifty years, the next hundred years. That’s the thing that I’m really excited about. Like anyone being able to make software, what does that enable? And I don’t know the answer.

<!-- T425P01 -->
**莱克斯（02:31:01）** 我觉得其中一部分，我希望是人类走向太空，在宇宙各处保持极其丰富多样的古怪社区，各有各的怪法。从工程角度看，这相当于备份，让人类文明面对我们某些自我毁灭的倾向时更有韧性。这样我们能更好地抵御各种灾难，也能保留怪人的多样性，因为我觉得正是这些怪人让人类文明精彩起来，各种不同的人和想法。然后我们不断在空间和思想领域扩展。有了广阔空间和大量怪人，就会发生各种我们无法想象的疯狂事情。

**Lex Fridman (02:31:01)** I think in part, I hope it’s humans reaching out into space and maintaining a huge diversity of different kinds of flavors of weird, of different communities throughout space, which from an engineering perspective serves as a backup, making human civilization resilient to our certain proclivities toward self-annihilation. So making us more robust to kind of any kind of catastrophic events that happen, but also maintaining the diversity of weirdos, ’cause I think the weirdos make human civilization awesome, all the different flavors of people and ideas. And then we just keep expanding spatially and in the realm of ideas. And so all kinds of crazy stuff will happen that we can’t possibly imagine given large amounts of space and large number of weirdos.

<!-- T426P01 -->
**鲍里斯（02:32:01）** 也许是人人都能写软件，让整个经济的效率趋近于百分之百。因为现在有很多事效率很低，很多是沟通不畅造成的，还有我们不得不相互沟通等等。也许到那时，未来有个莱克斯，你说“我其实想要一枚火箭，想去搞个小项目，在——在木星轨道上。”你几乎只要想做就能让它实现，因为一切都很高效，成本极低。这就让未来的莱克斯能在太空里做未来的莱克斯。

**Boris Cherny (02:32:01)** Maybe it’s something like everyone being able to write software makes it such that the efficiency of the economy overall tends to, you know, like a hundred percent efficiency. ‘Cause there’s a lot of stuff that’s inefficient right now. A lot of it’s driven by like bad communication and, you know, kind of like us having to, you know, communicate and stuff. And maybe when that happens, there’s, you know, some Lex in the future and you’re like, “I actually want a rocket and I wanna go start a little thing in- … in orbit around Jupiter.” And you can just essentially will that into existence ’cause the cost of that is so low because everything is so efficient. And that lets future Lex be future Lex in space.

<!-- T427P01 -->
**莱克斯（02:32:40）** 对。然后，老天保佑别这样，可能有数万亿个莱克斯带着火箭，不断扩大规模，再扩大，再扩大。我迫不及待想看看这会带来什么工程问题。真心感谢你们两位在做现在这些东西，在建设未来，也感谢你们今天愿意跟我聊这些。

**Lex Fridman (02:32:40)** Yeah. And it’ll be, God forbid, trillions of Lexes with their rockets and just keeps scaling and scaling and scaling. And I can’t wait to see what kind of engineering problems that presents. And I’m really grateful that the two of you are building the things you’re building, that you’re building the future, and I’m grateful that you would have this conversation with me today.

<!-- T428P01 -->
**凯特琳（02:33:04）** 谢谢邀请我们。

**Katelyn Lesse (02:33:04)** Thanks for having us.

<!-- T429P01 -->
**鲍里斯（02:33:05）** 对，谢谢。

**Boris Cherny (02:33:05)** Yeah. Thank you.

<!-- T430P01 -->
**莱克斯（02:33:07）** 感谢收听我和鲍里斯·切尔尼、凯特琳·莱斯的对谈。想支持这个播客，请看看节目说明里的赞助商，那里也有联系我、提问、反馈等链接。最后送给大家伟大的高德纳（Donald Knuth）大约三十年前说过的一句话。“凡是我们理解得足够透彻、能讲给计算机听的，就是科学。我们做的其余一切，都是艺术。”感谢收听，希望下次再见。

**Lex Fridman (02:33:07)** Thanks for listening to this conversation with Boris Cherny and Katelyn Lesse. To support this podcast, please check out our sponsors in the description where you can also find links to contact me, ask questions, give feedback, and so on. And now, let me leave you with some words from the great Don Knuth from, I think, thirty years ago. Quote, “Science is what we understand well enough to explain to a computer. Art is everything else we do.” Thank you for listening, and hope to see you next time.
