---
layout: post
title: "莱克斯对谈 Claude Code 与平台团队负责人（三）为什么想把自己做的 Claude Code 删掉？"
categories: podcast
tags: [AI, programming, thinking]
author: LZN
description: "多派几个智能体，究竟能让答案更好，还是只能更快拿到答案？两位嘉宾谈起萨顿的《苦涩的教训》、不用逐行读代码的条件，以及他们现在怎样面试工程师。"
---

_书童按：本篇是《莱克斯·弗里德曼播客》第 507 期《Anthropic、Claude、Claude Code、AI 智能体与编程的未来》中英对照采访实录。鲍里斯·切尔尼（Boris Cherny）是 Claude Code 的创始人和负责人，凯特琳·莱斯（Katelyn Lesse）负责 Anthropic 的 Claude 平台工程团队。主持人莱克斯·弗里德曼（Lex Fridman）是人工智能研究者，常在这档长访谈节目中与科学家和工程师对谈。多派几个智能体，究竟能让答案更好，还是只能更快拿到答案？两位嘉宾谈起萨顿的《苦涩的教训》、不用逐行读代码的条件，以及他们现在怎样面试工程师。本稿由 Luna 初译，Gemini Helium（Medium）校审，Codex 统稿。全文分五篇，此为第三篇，以飨诸君。_

[原版视频](https://www.youtube.com/watch?v=Ghu6Od2nCuA) · [节目原页（2026 年 12 月 20 日）](https://lexfridman.com/boris-cherny-katelyn-lesse) · [英文文字稿](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript)。原节目、视频及文字稿版权归 Lex Fridman Podcast 及相关权利人所有。本中英文对照翻译稿件，仅作为交流学习之用。

时间戳沿用英文文字稿，对应 YouTube 视频版。说话人已对照原片复核，少数重叠的简短插话按声音和上下文判断。插图为编者选配。

## 多派几个智能体就会更聪明吗？

<!-- T162P01 -->
**莱克斯（00:54:53）** 你们谈到了软件工程的未来，我想你们都提到了多智能体系统。越来越多的智能体一起工作，凯特琳，你的工作也就越来越有意思了。因为智能体数量一多，它们就得彼此沟通、协作，承担不同角色，做各种事情来解决难题。支撑这一切的工程和基础设施……也就难得多了。你能谈谈你对多智能体系统中软件工程未来的看法吗？

**Lex Fridman (00:54:53)** But you did talk about the future of software engineering being I think both of you mentioned sort of multi-agent systems, so more and more and more agents working together, making your job, Katelyn, more and more interesting because as the number of agents multiplies, and then they have to communicate together, and they collaborate, and they have different roles, and all this kind of stuff in order to solve some of these difficult problems, the engineering and the infrastructure that makes that happen- … becomes much more challenging. So can you speak to your vision for the future of software engineering in multi-agent systems?

<!-- T163P01 -->
**凯特琳（00:55:25）** 是啊。我们最早大概从聊天开始，人参与其中，跟一个智能体来回交流。多智能体刚起步时，我觉得有意思的是，显而易见的做法就是先弄个编排智能体，把活儿分给子智能体。后来大家开始尝试，能不能别把所有 token 和所有智能体的时间精力都花在执行上，给它们安排点别的工作。

**Katelyn Lesse (00:55:25)** Yeah. So we kind of started with, you know, chat, human in the loop. You go back and forth with one agent. And multi-agent, where it kind of started, I think, was interesting because the obvious thing was you start with maybe, like, an orchestrator agent that can delegate work to sub-agents. And then I think people kind of started to experiment with this idea that rather than just spending all your tokens and all of your multiple agents’ time and energy on executing, you can give these agents different jobs than just executing.

<!-- T164P01 -->
**凯特琳（00:55:59）** 前阵子，夏天的时候，我和负责产品的同事做过一次演讲，讲的是 token 也该有自己的工作。比如可以有个智能体负责给执行智能体的工作打分，让它不断迭代，直到把活儿干完。或者让一个由更大模型驱动的智能体当顾问，执行智能体需要帮助时就去找它。又或者让智能体“做梦”，回顾过去的会话，整合出更好的记忆供智能体工作时使用。

**Katelyn Lesse (00:55:59)** And I gave a talk last summer or over the summer with my product counterpart on this idea that tokens should have jobs because you could say maybe you have an agent that’s job is to grade the work of the executor agent and tell it to iterate until it got the work done. Or maybe you have an agent that is powered by a bigger model that’s an advisor to the executor agent, and it can reach out to the advisor and get help when it needs to. Or maybe you have this concept of dreaming, where you look back over past sessions and consolidate better memories for the agents to go do work.

<!-- T165P01 -->
**凯特琳（00:56:35）** 我们做了一些实验，发现一个很简单的事实，给部分智能体安排一些不只是蛮干的工作，用同样的预算，或是同样数量的 token，就能得到好得多的结果。我想现在大家开始说，“你甚至用不着费那么多心思去想 token 和智能体该做什么。

**Katelyn Lesse (00:56:35)** And we were able to run some experiments and find, like, pretty simply that if you give some of these agents jobs that aren’t just brute force executing, you could get much better outcomes within, you know, the same budget or the same number of tokens. And I think now people are starting to say, “You shouldn’t even have to think that hard about what jobs you’re giving your tokens, what jobs you’re giving your agents.

<!-- T166P01 -->
**凯特琳（00:56:59）** 你只要说一句‘我要把这件事做完’，Claude 就该很会自己安排工作流程了。”于是我们在 Claude Code 和 API 里都加入了动态工作流的概念。你开始做事，Claude 就会设计需要什么系统、哪些智能体才能完成任务。我们说的可能是成百上千个智能体参与完成一项规模庞大、相当棘手的任务。

**Katelyn Lesse (00:56:59)** You should be able to just say, ‘I want this thing done,’ and Claude should get really good at how it designs its workflows.” And so we’ve built this concept of dynamic workflows into both Claude Code as well as the API, which is, you know, you kind of get started, and Claude will design what is the system, what are the set of agents that I need in order to get something done, and we’re talking, like, hundreds or thousands of agents that might be involved in the work of getting some really big, meaty thing done.

<!-- T167P01 -->
**凯特琳（00:57:28）** 你说得对，要继续扩大这些系统的规模，还要不断优化，让它们真正有效地解决问题，还有很多难关要过。因为今天还不能说智能体越多，大问题就自动解决了。这里得下很多功夫反复优化。还有信任的问题，你得放心，这么大一队智能体始终沿着正确方向，朝你的目标做有益的工作，不会跑偏去做最后可能造成伤害的事。我觉得这对我来说是我们正在解决的最重要的问题之一。

**Katelyn Lesse (00:57:28)** And to your point, yes, like, there’s a lot of problems to solve in order to continue to scale up those systems and actually hill climb them so that they solve problems and they’re effective, ’cause it’s not today yet more agents equals bigger problem automatically gets solved. You gotta do a lot of hill climbing there. But then there’s also the trust factor and being comfortable that that large team of agents, it’s staying on track, and it’s doing positive work towards the goal that you have and not getting off track and doing something that could end up being harmful. And so I think that, to me, is one of the most important problems that we’re solving.

<!-- T168P01 -->
**凯特琳（00:58:07）** 研究团队在提高智能体的协作能力，深入思考它们该怎样沟通之类的问题。我们则围绕智能体搭建配套系统，确保智能体能相互识别身份，或者需要通过网络做事时有合适的防护措施。我想这会越来越好。说到世界上那些真正的大问题，我们怀着近乎疯狂的使命感想去解决的那些，改进这类系统将是实现目标最关键的事。

**Katelyn Lesse (00:58:07)** It’s like our research team is making agents better at working together and thinking really deeply about how they should communicate and these sorts of things. And then we’re kind of putting the systems around those to make sure that, you know, the agents can identify themselves to each other, or if they need to go do something over the network, you’re putting the right guardrails in place and these sorts of things. So I think that this is gonna get better and better. I think that when you talk about the really big problems that need to get solved in the world and we’re, like, on a kinda crazy mission to solve, it’s the improvement in these types of systems that is gonna be the most existential to make that happen.

<!-- T169P01 -->
**鲍里斯（00:58:47）** 还有一种误解，觉得遇到问题就多派几个智能体……事情总会变好。恐怕大多数问题都不是这样。问题没难到一定程度，一个智能体就够了，不需要十个。比如说“给我写一行代码”，一个就够了。十个也不会写得更好。但如果是“这是我的代码库，我想从 COBOL 迁移到 Java”，这就很容易并行处理。多派智能体，确实能快得多。

**Boris Cherny (00:58:47)** There’s also this misconception that if you have a problem, you should just throw more agents at it- … and it’ll get better somehow. That’s actually not true for probably most problems. ‘Cause unless a problem is hard enough, it just needs, like, one agent. It doesn’t need 10 agents. A good way to think about it is a problem like, “Hey,” like, you know, “write me a line of code.” That just needs one agent. That doesn’t need, you know, 10 agents. That won’t give you a better result. But a problem like, “Here’s my code base. I want you to migrate it from my COBOL to Java,” this is a problem that’s really parallelizable. And so actually, if you throw more agents at it, you can get the problem done much faster.

<figure style="margin: 1.4em auto; max-width: 690px;">
  <a href="/uploads/2026/12/claude-lex/cobol.webp"><img src="/uploads/2026/12/claude-lex/cobol.webp" alt="一张印有字符和成排数字、按列打孔的程序卡" width="1388" height="645" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>这张穿孔卡上只有一行 COBOL 代码。鲍里斯举的例子把任务放大了许多倍，要迁移的是整个代码库。 图源为 <a href="https://commons.wikimedia.org/wiki/File:Punch-card-cobol.jpg">Rainer Gerhards</a>，<a href="https://creativecommons.org/licenses/by-sa/3.0/">CC BY-SA 3.0</a>（转为 WebP）。</small></figcaption>
</figure>

<!-- T170P01 -->
**鲍里斯（00:59:23）** 所以差别甚至可能不在结果质量，只在速度。比如并行做可能一天就够了，不并行可能要六个月。

**Boris Cherny (00:59:23)** And so the difference might not even be in the quality of the result. It might just be in the speed. Like, maybe this takes a day to do as opposed to, you know, like, six months if you didn’t parallelize with a bunch of agents.

<!-- T171P01 -->
**莱克斯（00:59:35）** 所以多智能体系统的一个方面就是并行化，事情能做得快得多。但感觉还有一种……这有点哲学意味了，多智能体一起工作时，似乎会出现某种涌现现象。好像它们的集体智能比单个智能体更强，这或许对人类也适用。即便不在乎时间，通过某种协作，它们还是能做成更多事。这有道理吗？还是说纯粹就是并行化？

**Lex Fridman (00:59:35)** So one aspect of multi-agent systems is the parallelization. You get stuff done much faster. But it feels like there’s a… This is almost philosophical, but it feels like there’s almost emergent phenomena that happens when multi-agent systems work together. Like, they seem to be this probably applies to humans too, that the collective intelligence is somehow greater than the individual agents themselves. Like, if you didn’t care about time, you could still get done more by them somehow collaborating. Is there a truth to that, or is it just truly as much as just parallelization?

<!-- T172P01 -->
**鲍里斯（01:00:10）** 我觉得我们确实挺容易把这些系统拟人化的。

**Boris Cherny (01:00:10)** I think we do a fair bit of anthropomorphizing these systems.

<!-- T173P01 -->
**莱克斯（01:00:13）** 过度拟人化是人类思维的缺陷，还是说也无所谓？

**Lex Fridman (01:00:13)** Is that a flaw of our human thinking that we over-anthropomorphize, or is it okay?

<!-- T174P01 -->
**鲍里斯（01:00:18）** 这些东西很聪明，世界上像它们这么聪明的东西不多，所以我们容易这么做。但它们毕竟不是人。我也不知道人类这方面有没有研究，没准人类也是一样的，不过我没见过数据。对智能体来说，多智能体系统带来的智能提升，通常就是因为往问题里投入了更多 token。因为要找到有效利用 token 的方法，就像凯特琳说的，那才是真难。我们把这个领域叫智能体拓扑，就是怎样安排智能体，让 token 用得有价值。安排的方法有很多。

**Boris Cherny (01:00:18)** These things are smart, and there’s not a lot of stuff in this world that’s this smart. So I think it’s a thing that we tend to do. But, you know, it’s not human. And I don’t know actually if this has been studied for humans, ’cause actually humans might– it might be the same thing. But I haven’t seen the data. But for agents, the gain in intelligence from a multi-agent system, typically the thing it comes from is just throwing more tokens at the problem. Because if you figure out a way to use tokens productively, like Katelyn said, that’s really the hard thing. And we call this area agent topologies. This is how do you lay out the agents such that tokens are used productively? And there’s many different ways to lay them out.

<!-- T175P01 -->
**鲍里斯（01:00:54）** 可以让智能体平等协作，也可以让智能体带子智能体，子智能体下面或许还有子智能体，形成层级。也可以弄成智能体网络。办法很多，取决于问题，Claude 应该很擅长找出合适的布局。但多智能体系统的智能增益通常来自更多 token。其次是各自独立的上下文窗口，让智能体能更独立地思考，不受其他智能体影响。不过据我们观察，多智能体系统通常最大的好处还是能缩短等待时间。

**Boris Cherny (01:00:54)** You can have agents that are collaborating as peers. You can have agents with sub-agents. Maybe those sub-agents have sub-agents. You can have these hierarchies. You can have, like, kind of networks of agents. There’s all sorts of different ways, and it depends on the problem, and Claude should just be really good at figuring out the right way to lay out the agents. But if you wanna get an intelligence gain for multi-agent systems, typically where that comes from is more tokens. The second place it comes from is agents having context windows that are separate because they can think about the problem more independently without being influenced by other agents. But I think from what we’ve seen with multi-agent systems, usually it’s about latency.

<!-- T176P01 -->
**鲍里斯（01:01:33）** 智能上也有些效果，但其实很小。通常只用一个智能体，等它做完再说“继续，继续，再努力点”，结果也差不多。

**Boris Cherny (01:01:33)** There’s some intelligence effects, but it’s actually quite slight. Usually, it’s more if you just have a single agent and you maybe when it’s done, you just say like, “Keep going, keep going, try harder,” it’ll be roughly the same result.

<!-- T177P01 -->
**凯特琳（01:01:45）** 对于某些特别宽泛的问题，上下文窗口的限制反而会让多智能体带来智能增益。每个智能体的上下文窗口都是有限的。如果你设计一个系统，“这里有个智能体，给它系统提示和某些记忆之类的，让它深入了解某个主题，具备你希望它有的专长。那边还有个智能体，你通过技能、系统提示等等，在它的上下文窗口里放进完全不同的专业知识”，然后把它们组合起来解决问题，就相当于有了多个可以装入不同内容、不同专长的上下文窗口，合力解决——

**Katelyn Lesse (01:01:45)** For certain shaped, like, really broad problems, you get an intelligence gain because of the context window problem. Every agent’s working with a finite context window, and if you design a multi-agent system that says, “Here’s an agent with maybe like a system prompt and certain memory or whatever it is that’s like more in-depth about some topic or some expertise that you want that agent to have, and then here’s an agent over here with a totally different set of expertise that you put in its context window, whether it be through skills, system prompts, all these sorts of things,” and then you put those things together to go solve a problem, it’s like you end up with multiple context windows that can be filled with different things and different expertise that can come together and solve

<!-- T178P01 -->
**凯特琳（01:02:33）** ……这个问题。所以我们设计了一个允许定义和运行智能体的 API。你可以定义一个智能体，给它自己的提示、技能、工具和 MCP 服务器，让它访问这些东西，其他智能体也一样。然后你为每个智能体规定它能调用哪些其他智能体。

**Katelyn Lesse (01:02:33)** the problem. So when we designed one of our APIs that lets you define agents and run those agents, you can define an agent and give it its own prompt, skills, tools, MCP servers, it can access all these things, and then other agents the same. And then you define for each of those agents which other agents you can call.

<!-- T179P01 -->
**凯特琳（01:02:56）** 比如说，你想解决一个很大的问题，像治愈一种疾病，就可以有个智能体精通过程中的某个环节，另一个精通基因组学里的某个具体问题，诸如此类。再明确告诉它们如何一起工作、如何协作。从一开始你就不可能把端到端解决问题所需的全部上下文塞进一个窗口。所以在这类情况下，我想我们真正努力优化的，就是实现刚才说的这种智能提升。因为直觉上应该是能做到的。

**Katelyn Lesse (01:02:56)** And so, you know, like if you’re trying to say, “I’m gonna solve some really big problem like curing a disease,” you might have an agent that has expertise on, you know, like some part of the process. You might have an agent that has expertise on some genomics specific thing, whatever it might be. And then you tell those agents exactly how they can work together and how they can collaborate, and you could never fit all the context that you would need to end-to-end solve that problem in one context window up front. And so in those sorts of situations, this is what I think we’re really trying to hill climb on, is actually unlocking what we’re saying, which is more intelligence as a result of being able to do that, ’cause intuitively you should be able to do that.

<!-- T180P01 -->
**凯特琳（01:03:40）** 我觉得有些问题领域已经看到这种方法效果很好，我们会继续大力推进。也像鲍里斯说的，有些领域里你只是增加了不必要的复杂度。到头来，要是一开始就让一个智能体解决问题，不用管理多个上下文窗口，反而会得到更好的答案。所以我觉得这类大而宽泛的问题确实能从更强的多智能体系统中获益，因为可以有彼此独立的上下文窗口。

**Katelyn Lesse (01:03:40)** And I think there are certain problem spaces where we’ve seen it work really well, and we’re gonna keep pushing really hard on that. And then to Boris’s point, there’s other problem spaces that you just, you’re adding complication that you don’t really need, and at the end of the day, had you just start– had a single agent try to solve the problem and not manage all the multiple context windows sort of problem, you would get to a better answer. And so I think these like big, broad problems kind of could definitely benefit from more powerful multi-agent because you can kind of have these separate context windows.

<!-- T181P01 -->
**鲍里斯（01:04:08）** 很有意思。我在想，药物发现是不是就是个需要多得多 token 的领域，问题本身难得多。甚至让我觉得我们应该尝试用编程解决更难的问题。大概六个月前吧，我突然发现没什么编程问题可以给 Claude 了，因为我给它的每个问题，它基本一次就做对，有时也许要试第二次。进步之处在于，解决一个问题所需的提示越来越少……可是我——

**Boris Cherny (01:04:08)** It’s really interesting. Like I wonder if like drug discovery is just a domain where you need way more tokens. It’s just a much harder problem. And it almost makes me think that we should be trying to do harder problems with coding. At some point, maybe six months ago, I just ran out of coding problems to give Claude ’cause every problem I was giving it, it was just kind of getting it right on the first shot, maybe the second shot. And the thing that’s improved is it takes less and less prompting- … to get it to solve a problem. But I-

<!-- T182P01 -->
**莱克斯（01:04:33）** 所以你是说，你想得还不够大，鲍里斯。

**Lex Fridman (01:04:33)** So you’re saying you’re not thinking big enough, Boris.

<!-- T183P01 -->
**鲍里斯（01:04:36）** 但我不知道软件领域接下来会是什么，对吧？想想最复杂的软件，操作系统或者浏览器。现在你只要给 Claude 提示，它就能写这些东西，能替你写出来。

**Boris Cherny (01:04:36)** But I don’t know what this is gonna be for software, right? Like you think about the most complex software, right? It’s like an operating system or a web browser. These are things that Claude is able to write if you just prompt it. It’s able to write these things for you.

<!-- T184P01 -->
**莱克斯（01:04:48）** 我觉得浏览器是 Claude 的终极大 boss。

**Lex Fridman (01:04:48)** I think a web browser is the ultimate boss for Claude.

<!-- T185P01 -->
**鲍里斯（01:04:51）** 对。可再往后呢？有点像上世纪六十年代，晶体管刚出现，我们在想，“好吧，我们能编程解决的最难问题是什么？”那时候还没人会想到操作系统或浏览器。那今天我们面对的那个问题是什么？什么东西那么……也许是星际飞船，或者类似的东西吧。

**Boris Cherny (01:04:51)** Yes. But then what happens after? It’s almost like 1960s or something. Like transistors just became a thing, and we’re thinking about, “All right, what’s the hardest problem that we can program?” And no one would be thinking about an operating system or a web browser yet. So what is that problem for us today? What is so… Maybe it’s like a starship or, you know, like something like that.

> 译注：这里是打比方。早在 20 世纪 50 年代，就有了为 IBM 704 设计的操作系统，见计算机历史博物馆保存的[开发者回忆](https://softwarepreservation.computerhistory.org/os/gm.html)。

<!-- T186P01 -->
**莱克斯（01:05:11）** 我的意思是，这很美妙，创新空间完全敞开了。不过我们再聊聊你说的智能体拓扑这个领域。你提到了上下文窗口，这是不是在某种意义上延续了《Attention Is All You Need》（只需注意力）的思路？几乎就像上下文窗口的拓扑。你安排一群智能体，各自获得上下文窗口、要处理的那一部分问题，以及一张规定能跟谁说话的图。这基本上就是在分配注意力。我觉得这是攻克难题非常强大的机制，不知道是不是光看投入多少 token 就够了。

**Lex Fridman (01:05:11)** I mean, that, that’s beautiful. It’s wide open for innovation. But just if we can linger on the field that you’re talking about of agent topology. So is this some kind of continuation of attention is all you need, where you said context window. So it’s, it’s almost like context window topology. You’re figuring out a bunch of agents. They get their context window. They get the slice of the problem they get to work on. They get a graph of who they’re allowed to talk to, and that’s, that’s basically you’re allocating attention. I feel like that’s a really powerful mechanism by which to take on really difficult problems, and I don’t know if it’s all about just how many tokens you throw at it.

<!-- T187P01 -->
**莱克斯（01:05:54）** 不同的智能体拓扑、不同的上下文窗口拓扑，似乎会让你能用上的有效 token 数量不同。它让问题以不同方式展开，你就可以分配 token，真正把问题解决。这真是……你让我以一种很有意思的方式思考这一切。这确实是注意力概念的一种延续，对吗？

**Lex Fridman (01:05:54)** It feels like different topologies of agents and different topologies of context windows will lead to a different amount of useful tokens that you can spend. So it opens up a problem in different ways where you could allocate tokens and to actually solve it. It’s just an in… You’re making me think about all this in a very interesting way, which is it is a kind of continuation of attention, is it not?

<!-- T188P01 -->
**凯特琳（01:06:21）** 完全是。而且有趣的是，今天我们仍然需要人类大量参与，才能想清楚怎么做才有效。更有趣的一层是，Claude 越来越擅长判断该如何设计这样的系统、分配注意力和上下文窗口。我觉得这类问题还有很大潜力可挖，尤其是世界上那些人们投入大量时间精力却尚未解决的重大问题。是的，我觉得可以这么想。

**Katelyn Lesse (01:06:21)** Yeah, totally. And I think what’s interesting about it is today we’re still in a place where there’s a lot of human involvement in figuring out how to do that in a way that will actually be effective. But the kind of like meta fun thing about this is Claude is getting better and better at figuring out how you should design a system like that and allocate the attention and allocate the context windows. And so I think there’s a ton of juice to squeeze on this sort of problem, again, for these like massive unsolved problems in the world that people are spending time and energy on. But yeah, I think that’s the way to think about it.

<!-- T189P01 -->
**鲍里斯（01:07:00）** 我们以前在 Claude Code 里有自定义子智能体。就是 .claude/agents，你可以往里面放 Markdown 文件，写这些智能体的定义。大概一年前，这很流行。大家有前端工程师智能体、后端工程师、设计师、产品经理——

**Boris Cherny (01:07:00)** We used to have these custom sub-agents in Claude Code. You know, it’s like the .claude/agents, and you can drop in markdown files with these custom agent definitions. And maybe a year ago, this was very popular. They had, you know, people had these like front end engineer agents and back end engineer and designer PM-

<!-- T190P01 -->
**凯特琳（01:07:16）** 或者 Git 专家之类的——

**Katelyn Lesse (01:07:16)** Or like Git expert or-

<!-- T191P01 -->
**鲍里斯（01:07:17）** 对，Git 专家，还有负责调试的智能体。后来发生的事就是“苦涩的教训”又一次应验了。现在这么做已经不是最佳方式。你只想让 Claude 当场设置它需要的智能体。

**Boris Cherny (01:07:17)** The Git expert, exactly, like the debugger. And what happened is this has just been bitter lessoned in this way. Now this is not the best way to do stuff. You just wanna have Claude set up the agents it needs in the moment.

## 挂在办公室里的《苦涩的教训》

<!-- T192P01 -->
**莱克斯（01:07:31）** 能谈谈理查德·萨顿阐述的“苦涩的教训”背后深层的智慧和哲学吗？你们过去几个月的工作里又是怎样体现的？

**Lex Fridman (01:07:31)** Can you speak to the deep underlying wisdom and philosophy of the bitter lesson, as Rich Sutton articulated, and how you see it manifest itself in the work you’ve been doing over the past few months?

> 译注：见理查德·萨顿 2019 年的文章 [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)。下文把这一观点用于编程工具，是嘉宾自己的引申。

<figure style="margin: 1.4em auto; max-width: 690px;">
  <a href="/uploads/2026/12/claude-lex/sutton.webp"><img src="/uploads/2026/12/claude-lex/sutton.webp" alt="理查德·萨顿穿着花衬衫站在讲台后" width="1500" height="844" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>《苦涩的教训》的作者理查德·萨顿，2025 年摄于圣迭戈。莱克斯想知道，模型越来越强，工程师该放手让它做些什么？ 图源为 <a href="https://commons.wikimedia.org/wiki/File:SD_2025_-_Richard_Sutton_01.jpg">Xuthoria</a>，<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>（转为 WebP）。</small></figcaption>
</figure>

<!-- T193P01 -->
**鲍里斯（01:07:46）** 我们还真把“苦涩的教训”装裱起来，挂在 Claude Code 团队办公的地方。

**Boris Cherny (01:07:46)** We have a framed print of the bitter lesson actually hanging by where the Claude Code team sits.

<!-- T194P01 -->
**莱克斯（01:07:51）** 果然如此。

**Lex Fridman (01:07:51)** Of course you do.

<!-- T195P01 -->
**鲍里斯（01:07:51）** 还是金色木框的。我觉得除了那些讨论规模定律的论文之类的，这就是今天所有在 AI 上做开发的人最该读的东西。很短，没读过的人可以看看，大概就五段吧。我不知道为什么它就是对的，但它一直都是对的。每次我们给模型加一点支架，哪怕是 Claude Code 本身，随着模型进步，我们就倾向于删掉支架，因为模型更聪明了，不需要了。就像“苦涩的教训”说的，长期来看更通用的模型会胜过更专门的模型，但这个教训还有很多推论。

**Boris Cherny (01:07:51)** It has this like golden wooden frame. I think it’s just, you know, like maybe after the scaling papers or something, this is just the most important thing that anyone that’s building on AI today should be reading. You know, it’s very short, so for people that haven’t read it, it’s like five paragraphs or something. I don’t know why it’s true, but it just, it continues to be true. Like, any time that we add a little bit of scaffolding around the model, even Claude Code itself, as the model improves, we tend to delete the scaffolding because the model gets more intelligent, and it doesn’t need it. And it’s almost like the bitter lesson, the idea is more general models beat more specific models over time, but there’s a lot of corollaries to the bitter lesson.

<!-- T196P01 -->
**鲍里斯（01:08:37）** 更通用的模型不断进步，不光能接手专用模型的活儿，连外围支架起的作用也能一并包办。例子很多。推出 Opus 5 时，我们删掉了系统提示的大约百分之八十。推出 Opus 5.5 时，我记得又删了 Claude Code 系统提示的百分之二十、三十、五十吧，差不多那样。我们一直在删工具、调整东西。一年前我做所有工作都用计划模式，跟 Claude 来回讨论，制定计划，再让它执行。我已经很久很久没用计划模式了，因为 Claude 自己就能规划，不需要额外的支架和提示。类似的例子太多了。

**Boris Cherny (01:08:37)** So the more general model continues to get better, it even subsumes the scaffolding around it, not just the more specific models. There’s a lot of examples of it. Like when we shipped Opus five, we deleted like eighty percent of the system prompt. When we shipped Opus five point five, we deleted, I think another twenty, thirty, fifty percent, something like that, the Claude Code system prompt. We’re constantly deleting tools. We’re constantly changing stuff around. A year ago, I used plan mode for all my work. So you go back and forth with Claude, you make a plan, then Claude executes on that plan. I haven’t used plan mode in a really, really long time because Claude can just plan, and it doesn’t need the extra scaffolding, the extra prompting to do it. So there’s just many versions of it.

<!-- T197P01 -->
**鲍里斯（01:09:21）** 我不知道最终会怎样。也许几年后我们干脆删掉 Claude Code，因为你直接通过 API 跟模型说话就行，只需要非常非常简单的运行框架，不需要我们塞进去的其他东西。今天这些东西还有附加价值，但我完全能想象它们也会在“苦涩的教训”中被淘汰。

**Boris Cherny (01:09:21)** And I don’t know where it goes. Like, maybe in a few years, the place it goes is we just delete Claude Code ’cause you can just talk to the model over the API. You just need some very, very, very simple harness. You don’t need all this other stuff we put in there. But today, there’s still added value, but I could totally see this also being bitter lessoned away.

<!-- T198P01 -->
**莱克斯（01:09:41）** 所以归根结底是简化。我在 Perplexity 上查一下，用的当然是 Opus 5.5。这里说，利用计算的通用方法最终最有效，而且优势巨大。简单、通用的方法，去掉各种中间环节，随着时间推移持续利用计算，最终会胜出。你是说 Claude Code 目前或者最终会成为挡在人脑和计算之间的东西。

**Lex Fridman (01:09:41)** So ultimately, it’s about simplification. So here going to Perplexity with Opus five point five, of course that general methods that leverage computation are ultimately the most effective and by a large margin. So simple methods, they’re universal, that just remove all the different intermediate stuff and just leverage computation over time are gonna win out. And you’re saying Claude Code is the thing that gets in the way between the human brain and the computation for now, or eventually.

<!-- T199P01 -->
**鲍里斯（01:10:20）** 我的预测通常都不太准。其实我当时觉得，Claude Code 上线大概六个月后，我们就会把它撤下来了。

**Boris Cherny (01:10:20)** My prediction tends to be off. I actually thought that we would have unshipped Claude Code like six months after we launched it.

<!-- T200P01 -->
**莱克斯（01:10:25）** 把 Claude Code 撤下来。

**Lex Fridman (01:10:25)** Unshipped Claude Code.

<!-- T201P01 -->
**鲍里斯（01:10:26）** 我以为我们会删掉它，因为你直接跟模型说话就行。

**Boris Cherny (01:10:26)** I thought we would have deleted it ’cause you can just talk to the model.

<!-- T202P01 -->
**莱克斯（01:10:28）** 所以你作为 Claude Code 的创造者和负责人，目标是把它撤下来。

**Lex Fridman (01:10:28)** So your goal as the creator and lead of Claude Code is to unship it.

<!-- T203P01 -->
**鲍里斯（01:10:35）** 我觉得那会是件很美妙的事。

**Boris Cherny (01:10:35)** I think that’ll be a wonderful thing.

<!-- T204P01 -->
**莱克斯（01:10:36）** 好。那这让你有什么感受？

**Lex Fridman (01:10:36)** Yeah. Now, how does that make you feel?

<!-- T205P01 -->
**鲍里斯（01:10:40）** 很令人兴奋。总有下一件事。你能想象它之后是什么吗？

**Boris Cherny (01:10:40)** It’s exciting. There’s always something next. Can you imagine what’s after it?

## 还要读代码吗？

<!-- T206P01 -->
**莱克斯（01:10:45）** 大概总还是需要人参与其中的，对吗？你怎么看接下来的发展？

**Lex Fridman (01:10:45)** Presumably, there’s always going to be some need for human in the loop. Correct? Like, how do you see this moving forward?

<!-- T207P01 -->
**鲍里斯（01:10:55）** 我大概六个月前就不读代码了。我认识的大多数程序员也不怎么读代码了。仍然有人读，系统的某些部分也仍然需要读，尤其是凯特琳团队处理的那类代码。所以这取决于领域。但我们已经开始看到一些苗头，有些领域就是不需要读代码了。我觉得这显然就是未来的方向。

**Boris Cherny (01:10:55)** I stopped reading the code maybe six months ago. I think most programmers I know don’t really read the code anymore. There are still people that do, and there are still parts of the system where you need to, especially for the kinds of code Katelyn’s team works on. So it depends on the domain that you’re in, but I think we’re starting to see glimmers of this, and we’re starting to see domains where you just don’t need to read the code, and I think just obviously that’s the future and that’s where things are gonna go.

<!-- T208P01 -->
**莱克斯（01:11:22）** 得强调一下，你说不读代码，并不是说抱着 YOLO 的心态，什么都不管，安全之类的也不在乎。只是有系统负责安全。

**Lex Fridman (01:11:22)** We should really emphasize that when you say you don’t read the code, it’s not that YOLO, you don’t care about things like security and all that kind of stuff. It’s just that there are systems that take care of the security.

<!-- T209P01 -->
**鲍里斯（01:11:34）** 没错。而且这些系统比我做得更好，这才是关键。每次我们写代码并上线，都有系统寻找 bug。它们会参照过去的每一次事故。以前代码每次出故障、每个 bug，检测系统都从中学到了东西，今后会排查各种各样的问题。

**Boris Cherny (01:11:34)** Exactly. And it’s systems that are better at it than I am. I think that’s the key thing. Anytime that, you know, we write a piece of code and it goes to production, there are systems that look for bugs. They look against every past incident. So every time that the code broke in the past, every past bug, these bug detection systems have learned from it, and they look for different stuff in the future.

<!-- T210P01 -->
**鲍里斯（01:11:55）** 负责落实隐私和安全要求的系统，以及保障可靠性的系统也一样。我们的标准是，这件事交给系统，能不能比交给工程师做得更好？一旦能，我们就默认使用系统。内部代码量一直在指数增长。我忘了最新数字，好像已经是年初的十倍左右，具体记不清了。但同期事故大幅减少。事故就是代码出故障。所以代码、API、产品都更可靠，出故障的频率更低了。

**Boris Cherny (01:11:55)** And it’s the same thing for the privacy enforcement systems, for security enforcement systems, for everything, reliability system. And so the bar for us is, does this outperform what a human engineer would have done? And at the point where it does, we just switch to the system as the default. And so, you know, like, internally, the volume of code has just– it’s growing exponentially. I forget what the latest number is, but it was up like ten X since the beginning of the year or something. I forget the exact number. But over that same time, the incidents are way down. And the, you know, an incident is when the code breaks. So the code is more reliable, the API is more reliable, the products are more reliable, things are breaking less often.

<!-- T211P01 -->
**鲍里斯（01:12:33）** 同时，代码量还在增长。我认为这是因为我们让模型做更多事，同时严格控制、充分研究这些做法，确保它做对。

**Boris Cherny (01:12:33)** At the same time, the volume is going up. And I would attribute that to letting the model do more in a way that is well controlled and well studied to make sure that it’s doing the right thing.

<!-- T212P01 -->
**莱克斯（01:12:43）** 凯特琳，以你的经验，你做的工程有很多涉及延迟和可靠性之类的方面。那团队里的工程师在哪些地方还得看代码？

**Lex Fridman (01:12:43)** Katelyn, in your experience, because you’re… There’s a lot of aspects of the kind of engineering that you have to do that are about latency and reliability and all that kind of stuff. So where the engineers on the team, where are the places where they still have to look at the code?

<!-- T213P01 -->
**凯特琳（01:12:59）** 他们花在看代码上的时间不多。即便系统本身可能很难设计，比如各部分怎样组合、怎样大规模运行之类，仍然很少有问题需要人深入查看逐行实现细节。我觉得可能只有在解决相对新颖的问题时才会这样。对我的团队来说，我们解决的大量问题其实是别人处理过的规模问题。

**Katelyn Lesse (01:12:59)** They’re not spending much time looking at the code. Even in a world where the system itself is maybe not the most straightforward to design, like how all these pieces fit together and how we’ll run them at scale and these sorts of things, there are still very few problems where the implementation detail of the line-by-line code that’s getting written is something that a human needs to deeply look at. And I would say this maybe only happens in some of the places where we’re solving relatively novel problems. And I think for my team, there’s a huge set of problems that we’re solving that are just problems of scale that people have dealt with before.

<!-- T214P01 -->
**凯特琳（01:13:40）** 比如跨多个云和区域部署，还有基础设施、网络，以及它们之间发生的一切。甚至这些事情里很多安全方面的思路，跟传统做法相比也没变多少。团队还有很大一部分人在考虑新出现的问题，为智能体开展所需工作创造条件。

**Katelyn Lesse (01:13:40)** So deploying across multiple clouds and regions and the infrastructure and the networking and all these things that are happening in between them. Even a lot of this, the way we’re thinking about security on some of these things hasn’t changed much from what has classically happened. Then there’s a big part of my team that’s thinking about the new problems that are getting created in order to unlock agents to do the type of work that they need to do.

<!-- T215P01 -->
**凯特琳（01:14:06）** 举个好例子，我们最近参与制定了新的智能体身份标准。这些事情相对新颖，世界上未必已经有针对这个具体问题的完美答案。我觉得这时团队会深入一些具体细节。不过真正需要仔细查看正在编写的代码行，仍然非常少见。只要系统能保证那些必须始终成立的条件，也就是不变量，而且你能验证它按预期运行，就只有极少数情况下，它本该这样工作却没做到。模型可能卡在某个很深的技术问题上——

**Katelyn Lesse (01:14:06)** A good example, we recently worked on a new standard for agent identity, and I think these are some of the things that again, are kind of just novel, and there isn’t necessarily a perfect right answer out there in the world to that exact problem. And this is where I think the team tends to go a little bit more deep into the details of what’s happening. But again, I still think it’s so rare to need to really deeply look at the lines of code that are getting written, because as long as the system is solving for the invariants you need it to, and you’re able to verify that it’s working as intended, then it’s only in the rare cases where it’s like it’s supposed to work a certain way. It’s not working a certain way. The model got stuck because there’s maybe some like deep technical problem-

<!-- T216P01 -->
**凯特琳（01:14:53）** ……模型目前还不够擅长，这时工程师才得进去处理。但这方面的情况确实越来越少了。

**Katelyn Lesse (01:14:53)** … the model’s not perfect at yet, and then an engineer has to go and get in there. But again, just it’s getting rarer and rarer on that front.

<!-- T217P01 -->
**莱克斯（01:15:01）** 所以工程师更多是在明确各种边界情况……比如用人的直觉判断应该考虑哪些边界情况、哪些不变量，还有——

**Lex Fridman (01:15:01)** So the engineers are more specifying the different edge cases that you would be… Like you’re using your human intuition to see like what are the edge cases that should be considered, what are the invariants, what are-

<!-- T218P01 -->
**鲍里斯（01:15:12）** 对，比如性质。我们又上升了一个层次。以前写机器码，后来写源代码，再后来用智能体，现在考虑的是智能体应该构建的系统具有什么性质。

**Boris Cherny (01:15:12)** Yeah, like the properties. Like we’ve gone up another level. Like we don’t do like machine code, then we went to like source code, and then we went to agents, and now we’re thinking about what are the properties of the system the agent should build.

<!-- T219P01 -->
**莱克斯（01:15:24）** 能谈谈……我其实好奇，有没有很厉害的人从没真正学过编程，却能做这件事？现在工程团队里有没有连 Hello World 程序都不会写的人，还是说还没到那一步？

**Lex Fridman (01:15:24)** Can you speak to like… I’m actually curious about whether there’s strong people that can do that task without having ever really learned to program. Are there people on engineering teams now that don’t know how to write Hello World program, or we’re not there yet?

<!-- T220P01 -->
**凯特琳（01:15:45）** 我觉得还没到那一步。

**Katelyn Lesse (01:15:45)** I don’t think we’re there yet.

<!-- T221P01 -->
**莱克斯（01:15:46）** 好吧，确认一下。

**Lex Fridman (01:15:46)** Okay. Just checking.

<!-- T222P01 -->
**凯特琳（01:15:47）** 我想到的问题有些是，比如我们的边缘节点、网络还需要做大量扩容。

**Katelyn Lesse (01:15:47)** I think some of the problems I’m thinking about are like, you know, we have a lot of scaling to do on our edge, on our networking.

<!-- T223P01 -->
**莱克斯（01:15:54）** 嗯。

**Lex Fridman (01:15:54)** Mm-hmm.

<!-- T224P01 -->
**凯特琳（01:15:55）** 我们招了一些人，他们在构建这类系统方面堪称世界顶尖。出了问题，或者碰到今天模型能力的边界时……我想这会随时间改变，未来模型会越来越好，但现在仍有不少事情会碰到它的能力极限。如果没有深入理解这类系统、知道怎样写代码修复和改进系统的人，我们就只能卡在那里。所以这类事情还是需要工程师。

**Katelyn Lesse (01:15:55)** And we’ve hired some people who are just kind of the best people in the world at how to build systems like that. And when something’s going wrong or there’s a problem that we’re kind of hitting the edges of what the model can do today, I think this will change over time. In the future, it’ll get better and better, but there’s still plenty of things where we hit up on the edge of what it can do. We would just be stuck if we didn’t have people who deeply understood those types of systems and understood, you know, how to write code to fix and evolve those types of systems. So I think for these sorts of things, it’s like you need an engineer.

<!-- T225P01 -->
**鲍里斯（01:16:33）** 以前世界上最好的工程师，实际会亲自进去实现这些系统。也许有些是架构师式的工程师，跟其他工程师合作，由后者实现系统。但我现在看到的是，最好的工程师善于提出正确的问题。我认识的顶尖工程师，无论做产品还是做基础设施，几乎全部价值都在这里。比如我看负责 Bun 的工程师 Jarred，他在问……他让 Claude 为我们依赖的运行时做各种极其疯狂的事情。而那些东西我完全不懂。

**Boris Cherny (01:16:33)** It used to be that like these best engineers, like the best people in the world, the thing that they would do is actually go in and implement these systems. Maybe some of them were, you know, these kind of like architect kind of engineers, where they would work with other engineers who then implemented the system. But I think now the thing I’m seeing is the best engineers are the ones that ask the right questions. And that’s, I think, where almost all the value of the best engineers that I know are both on the product side and on the infra side. And, you know, like I’m looking at like an engineer like Jarred that works on Bun, and he’s asking… He has Claude do all this completely insane stuff for the runtime that we run on. And I just don’t know any of this stuff.

<!-- T226P01 -->
**鲍里斯（01:17:10）** 所以那些问题我一个也问不出来——但他能。

**Boris Cherny (01:17:10)** So like I wouldn’t be able to ask any of these questions- … but he can.

<!-- T227P01 -->
**莱克斯（01:17:13）** 所以就是不断跳出框架思考，越怪越好。

**Lex Fridman (01:17:13)** So like constantly thinking outside the box, just be as weird as possible.

<!-- T228P01 -->
**凯特琳（01:17:18）** 对，但你得先有扎实的专业功底——我是说，在你自己做的那个领域里。

**Katelyn Lesse (01:17:18)** Yeah, but doing that on top of a baseline of expertise- … in the category that you’re working.

<!-- T229P01 -->
**莱克斯（01:17:24）** 有件事……工程师身上确实会发生这种情况。一般来说，我们人类很容易把脚下的基础视为理所当然。你一生花了几千、几万小时调试或修东西，这些经历不知不觉都成了你的底子，换个场合也能派上用场。也许就是挣扎，在挣扎和失败中学习。这种东西可能很容易迁移。

**Lex Fridman (01:17:24)** There’s something that… Actually, this does happen with people who are engineers. They kind of take for granted, in general, as humans, we take for granted the foundational base on which we stand of like all the hours, thousands, tens of thousands of hours you spent debugging or fixing stuff in your life, that’s loaded in there as base knowledge somehow that then transfers. Maybe it’s just struggle, learning through struggle and failure. Maybe that transfers well.

<!-- T230P01 -->
**凯特琳（01:17:56）** 是啊。我们招网络专家来应对超大规模的挑战时，不会招那种说“我要用五年前的办法，撸起袖子，掏出 IDE，开始写代码”的人。我们招的是以前做过这些事、碰过各种奇怪边界情况，因此积累了惊人知识的人。那些东西可能还不在模型的训练数据里，对吧？

**Katelyn Lesse (01:17:56)** Yeah. And I think those networking experts that we’ve hired that are helping solve some of these really crazy scale problems for us, we don’t hire the ones who are like, “You know, I’m gonna do this the way that I did it five years ago, and I’m gonna buckle in, and I’m gonna, you know, break out my IDE, and I’m gonna write some code.” We hire the ones who have done that in the past and have that baseline of crazy knowledge from hitting all the weird edge cases and all these things that, again, aren’t like quite yet in the model’s training data necessarily or whatever, right?

<!-- T231P01 -->
**凯特琳（01:18:29）** 模型自己还不能直接解决那些问题。但我们招的是这些人里愿意彻底拥抱 AGI、按我们今天的方式工作的人。再说 Jarred 的例子就很好。他对自己构建的这类系统的性能优化有扎实基础，再加上 Claude 的力量——

**Katelyn Lesse (01:18:29)** Like the model can’t solve those problems directly itself yet. But we hire the versions of those people who are like, “I’m going to be AGI pilled, and I’m gonna work in the way that we work today.” So like going back to the Jared example, I think is a really good one. It’s like the baseline knowledge of much like performance optimization of the types of systems that Jared has built, combined with the power of Claude-

> 译注：英文原稿在 Jarred 和 Jared 两种拼法间切换。根据 [Bun 的署名文章](https://bun.sh/blog/bun-joins-anthropic)，中文统一写作 Jarred，指 Jarred Sumner。

<!-- T232P01 -->
**凯特琳（01:18:55）** ……能做出来的事情很惊人。但我觉得两者都需要。我还想象不出，如果网络专家或 Jarred 只靠自己的知识、没有 Claude，或者反过来，一个没有深厚专业知识的人直接拿 Claude 就干，还能取得如今这样的成果。今天最重要、最难的一些问题之所以能解决，是因为有人既有专业知识，又以拥抱 AGI 的方式工作。

**Katelyn Lesse (01:18:55)** … is crazy what you can do. But I think it’s a little bit of both, and I can’t yet imagine somebody being able to accomplish what those networking experts are accomplishing or what Jared’s accomplishing if all it was was them, you know, taking their knowledge and working without Claude, or the other way around, being someone who’s not a deep expert and, you know, just taking Claude and running with it. I think today, the most important and some of the hardest problems are getting solved because of the combination of people who have both the expertise and the AGI-pilled way of working.

## 招聘变了，年轻人该学什么？

<!-- T233P01 -->
**莱克斯（01:19:29）** 稍微岔开聊聊招聘，过去几个月招聘有什么变化？你们还做编程面试吗？这事还存在吗——

**Lex Fridman (01:19:29)** And taking a little bit of a tangent on hiring, how has hiring changed over the past few months? Do you do coding interviews anymore? Is this a thing-

<!-- T234P01 -->
**凯特琳（01:19:38）** 没有。

**Katelyn Lesse (01:19:38)** No

<!-- T235P01 -->
**莱克斯（01:19:39）** ……还是已经不做了？

**Lex Fridman (01:19:39)** … or not a thing?

<!-- T236P01 -->
**凯特琳（01:19:41）** 我们逐步取消了编程面试，换成让候选人展示能力。就像刚才说的，有些人拥抱 AGI，已经很擅长与模型合作解决问题。我们现在考察这个。我们其实还在尝试几种面试方式，因为怎么准确识别这种能力还不明显。比如给你一个系统，让你和 Claude 一起修问题，或者从头用 Claude 构建一个有意思的东西——

**Katelyn Lesse (01:19:41)** We have phased out coding interviews, which we replaced with just being able to show that, to the earlier point on you have people who are AGI-pilled and they’ve gotten really good at working with models to get problems solved. We now test for that. So there’s, you know, things that we… We’re actually experimenting with a few different types of interviews because it’s not obvious yet exactly how you suss this out in people. But maybe, you know, you take some system and you work with Claude to, like, fix issues in it, or maybe you’re starting from scratch and you’re using Claude to build something interesting-

<!-- T237P01 -->
**莱克斯（01:20:15）** 嗯。

**Lex Fridman (01:20:15)** Mm-hmm

<!-- T238P01 -->
**凯特琳（01:20:15）** ……而且还得有点挑战性，你还得解释它为什么这样运作、能做到什么。

**Katelyn Lesse (01:20:15)** … and ambitious, and you’re able to explain why it works the way it works and what it’s able to do.

<!-- T239P01 -->
**莱克斯（01:20:22）** 我知道这问题难回答，你大概也不能说“直接问 Claude”，嗯。假设现在有个十八岁的人想，“怎样才能有一天在 Anthropic 工作，或者在世界上做些有趣的事？”你会给怎样的路径建议？首先，要不要上大学？面对技术飞速发展，该怎么铺路？

**Lex Fridman (01:20:22)** I know this is a difficult question to answer, and probably you’re not allowed to say, “Just ask Claude,” um, but if there’s, let’s say, an 18-year-old now trying to figure out, “How do I one day work at Anthropic or just do some cool stuff in the world?” Like, what advice would you give on the trajectory in terms of, first of all, go to college or not? What do you do in this world to pave your way, given how fast the technology is moving?

<!-- T240P01 -->
**凯特琳（01:20:51）** 是啊。我想一直都有……我们前几天还聊过这个。从自己平时工作的抽象层次再往下，至少多了解一层，一直很有价值。比如我上大学学计算机科学，必须上汇编、操作系统这些课。毕业后你未必会亲自构建这些东西，尤其是当你开始在今天大家工作的更高抽象层上构建系统时。

**Katelyn Lesse (01:20:51)** Yeah. I think there’s always been… We were actually talking about this the other day. There’s always been value in understanding at least one layer of abstraction lower than where you actually work. And so a good example, you know, when I went to college, I studied computer science, and you had to take all of the classes on, like, assembly and, you know, operating systems and all these things that you weren’t necessarily going to be building yourself after school and once you were building systems at the higher layer of abstraction that people now work at today.

<!-- T241P01 -->
**凯特琳（01:21:23）** 但理解这些基础，有助于深入思考系统能做什么、你可能构建什么。所以对今天的人来说，继续学习这些东西仍然很有价值。首先它很好玩，其次即便你会说“这有什么用，模型能替我做”，学习也有价值。有了基础，你最终就能在更高层次上处理更大的问题。

**Katelyn Lesse (01:21:23)** But understanding those foundations is really helpful for being able to think hard about what systems can do and what you can possibly build. And so I would say for people today, there’s still so much value. First of all, it’s just fun, but there’s also value in continuing to learn, you know, some of these things that you might say, “Well, why does that matter? The model’s gonna be able to do that for you.” If you kinda have those foundations, then you can, like, go higher and go bigger on the types of problems that you’re ultimately solving and spending time on.

<!-- T242P01 -->
**莱克斯（01:21:56）** 真有意思，Python 如今也成了“汇编语言”。它成了你实际工作层次下面的那层抽象。年轻人到这里就会翻白眼，“我为什么要学写 Python——或者 C++？”

**Lex Fridman (01:21:56)** I like how Python has now become the assembly. That’s the layer of abstraction below the one you would actually be working with. So this is where young people would be just rolling their eyes. “Why do I need to learn how to write this Python- … or this C++?”

<!-- T243P01 -->
**鲍里斯（01:22:15）** 我觉得也有……跟往常一样，有不同的路。比如我没学计算机科学，我学的是经济学，后来直接退学创业。我觉得这些人都有空间。工具变了，做事方式变了，但大致还是那些路线。

**Boris Cherny (01:22:15)** I think there’s also– Like as always, there’s different ways to do it. You know, like I didn’t study computer science. I studied economics, and I actually dropped out to just start startups. And I think there’s just room for all these people. The tools have changed. The way we do it has changed, but it’s kinda still the same tracks.

<!-- T244P01 -->
**莱克斯（01:22:33）** 是啊。我觉得 AI 在某种程度上让人能在人生中四处探索，在不同领域长见识。只要好奇并真正追下去，就能做更多事。可以多探索，再从中做出很棒的东西。现在你能很快从零起步，在许多学科里达到能做事的程度，所以感觉就是这样。

**Lex Fridman (01:22:33)** Yeah. I do think in part, what AI enables is to stumble about life, like the diversity of experiences you gather in terms of intellectually, as long as you’re curious and really pursue it, you could do more stuff. You can stumble around more and make something great out of it. It feels that way because you can accelerate yourself from zero to productive in any number of disciplines really quickly now.

<!-- T245P01 -->
**鲍里斯（01:23:05）** 也许是好奇心的回报变高了。所以保持好奇，找到你感兴趣的、想学习的东西，找到你愿意花一生投入的那类问题、那个领域。如果你对某个领域有热情，现在能做的事情就多得多。

**Boris Cherny (01:23:05)** Maybe it’s like the return to curiosity has increased. So you wanna be curious, like find the thing that you’re interested, find the thing that you wanna learn about, find the thing that– the kind of problem, the domain that you wanna spend your life on. And I think now you can just do so much more if you’re passionate about an area.

<!-- T246P01 -->
**莱克斯（01:23:24）** 是啊，现在做通才有价值。但真正的挑战，我觉得对年轻人来说，是别总被分散注意力。到处走走太容易了——一直东摸西碰，却从没在一段时间里深深专注于一件事。因为所有东西都在拉扯你的注意力。这才是真挑战。想做出一番大事，终究得认准一件事，沉下心来做。

**Lex Fridman (01:23:24)** Yeah. So there’s value to being a generalist now. But again, the real challenge– I would say that for young people, the real challenge is not to be constantly distracted. It is so easy to just move about- … stumbling around and never finding the deep focus on a single thing for a time, like pursuing it deeply. Because there’s just everything is pulling your attention. That’s the real challenge. Ultimately, great things are accomplished when you deeply focus on a singular pursuit.

<!-- T247P01 -->
**鲍里斯（01:23:55）** 没错。这一直都是问题，对吧？也许现在时时刻刻吸引注意力的东西更多了。但我也希望 Claude 能在这里帮上忙。如果没帮上，我会把它看作产品设计问题——它应该始终寻找办法帮助你集中注意力，把宝贵的注意力花在真正关心的事情上。

**Boris Cherny (01:23:55)** That’s right. I mean, that’s always been the problem, right? Maybe now there’s more things that are trying to get your attention all the time. But I think that’s also a place where I want Claude to be something that helps with that, and I view it as a product design problem- … if it’s not helping. And it should just always be looking for ways to help you focus your attention and to help you spend your precious attention on the stuff that you actually care about.

<!-- T248P01 -->
**莱克斯（01:24:20）** 从设计角度看，你觉得能不能把 Claude Code 设计得让你在心流状态里多待一会儿？你会这么想吗？

**Lex Fridman (01:24:20)** Do you think from a design perspective, it’s possible to have Claude Code optimize the, the amount of time you spend in flow? Do you ever think of it that way?

<!-- T249P01 -->
**鲍里斯（01:24:29）** 会。我倒不一定把它想成心流，而是使用产品时有些感觉好，有些感觉不好。比如得在一千个权限提示上说“是”，不停猛按“是”，这感觉就很糟。就像“Claude，你为什么问我？为什么非得……我为什么要把时间花在这上面？你怎么不往前推进？”对此的答案就是自动模式。

**Boris Cherny (01:24:29)** I do, yeah. And it’s more like I don’t think about it as flow necessarily, but I think about it as when I use the product, there’s like good feelings and bad feelings. Like a bad feeling is, you know, having to say yes on 1,000 permission prompts and just like mash, mash the yes button. That’s like a bad feeling. It’s like, “Claude, why are you asking me? Why do you have to– Why am I spending time on this? Why aren’t you making progress?” And so, like, the answer for that was Auto Mode.

<!-- T250P01 -->
**鲍里斯（01:24:50）** 结果发现，把 Claude 要问你的问题交给另一个 Claude，而不是让你花时间回答……它实际上能给出更好、更安全的答案，减少提示注入和安全问题。在我们做的每项评估、每次红队测试中，它都胜过人类。这就是 Claude 帮你把注意力集中在某件事上的例子。我们谈过的 Projects，我想那也是一个例子。你不用分别跟所有这些 Claude 交谈，所有事情都转给另一个 Claude，由它替你处理。就像有个非常棒的私人助理。

**Boris Cherny (01:24:50)** It turns out that if you take this thing that Claude is asking you, and you ask another Claude instead of asking you and spending your time on it- It’s actually gonna be able to give you a better answer that is safer, that results in less prompt injection, less security issues. It outperforms humans on every eval, every red teaming that we do. That’s an example where Claude can help you focus your attention on something. We talked about projects. That’s, I think, another example where you don’t have to talk to all these Claude separately. It’s all routed through another Claude that will handle this for you. It’s like having a really great personal assistant.
