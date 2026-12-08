---
layout: post
title: "我们正在创造异类智能吗？（中）比我们聪明的机器，为什么会听我们的｜杰弗里·辛顿剑桥演讲"
categories: podcast
tags: [thinking, AI]
author: LZN
description: "辛顿从一只小老虎讲到婴儿怎样让母亲听自己的话，又用养鸡场的选育实验说明，奖励给谁，会改变一个群体相处的方式。他借此追问，我们希望与怎样的智能共享地球？"
---

_书童按：本篇是杰弗里·辛顿（Geoffrey Hinton）2026 年 11 月 2 日在剑桥大学麦克斯韦尔讲座上的演讲《我们正在创造异类智能吗？》（Are We Creating Alien Beings?）实录。辛顿是多伦多大学荣休教授、神经网络研究先驱，与约翰·霍普菲尔德共同获得 2024 年诺贝尔物理学奖。辛顿从一只小老虎讲到婴儿怎样让母亲听自己的话，又用养鸡场的选育实验说明，奖励给谁，会改变一个群体相处的方式。他借此追问，我们希望与怎样的智能共享地球？译稿由 Luna 初译，DeepSeek 与 Qwen 校审，Codex 统稿。全文分上、中、下三篇，此为中篇，以飨诸君。_

[演讲录像](https://www.youtube.com/watch?v=JVuSYB9iqwo) · [剑桥大学物理学会活动页](https://www.camphysoc.com/talks/3d46f097-79a6-4d87-8f67-cfc1e98c3bff)。原演讲及录像版权归各自权利人所有。本中英文对照翻译稿件，仅作为交流学习之用。

英文保留原字幕措辞。中文根据上下文辨认疑似误听的专名。时间取每个意群开头所在的字幕，同一条字幕内换人时沿用该条时间。

## 第三场革命

<!-- T002P01 -->
**辛顿（21:07）** 那么，这对人类的未来意味着什么？这就是我在2023年初开始担忧的原因。当时我在思考，我们能不能制造模拟式语言模型。我开始真正意识到，尽管数字计算耗能极大，但它有一个巨大的优势：如果两个相同神经网络的副本是数字式的，它们就能彼此共享信息。过去几百年里，发生过三场重大革命，让人类远没有自己想象的那么重要。第一场是哥白尼革命：我们不再处于宇宙的中心。第二场是达尔文革命：我们并非由上帝创造，而是由进化塑造的动物。

**Geoffrey Hinton (21:07)** And the question is what does that imply for the future of humanity? That's what got me worried in early 2023 when I was thinking about whether we could make analog language models. Um and I began to really realize just even though it's hugely expensive in energy, you get this huge advantage. You can share information between two copies of the same neural net if they're digital. So in the last few hundred years, there've been three great revolutions that made people much less important than they thought they were. Um the first one was Capernicus where we weren't at the center of the universe anymore. Um the second one was Darwin where we weren't actually made by God. We were made by evolution and we were animals.

<!-- T002P02 -->
**辛顿（21:52）** 不过，正如我说过的，我们是非常特别的动物，因为我们发明了语言这种建模技术。语言可以给任何事物建模，因为它由高维构件组成，而且这些构件可以变形。这是一种了不起的建模技术，比统计学家发明的任何方法都好得多。可是，现在计算机也能做同样的事。我们正处在一场我认为不亚于哥白尼革命或达尔文革命的变革之中：过去，我们身边只有生物才有智能，如今我们能制造非生物的智能，而且它们可以与同类网络的其他副本共享知识，这是它们的一大优势。我今天和吉莉安·泰特谈过，她说东方社会对此担忧少得多，因为东方文化习惯于认为人造物、树木等也有灵魂，或者有类似灵魂的东西。西方文化则认为只有我们有灵魂，或许也把灵魂赋予其他动物，甚至鸡，但肯定不会赋予物理物体或人造物。这就带来了一个大问题。尤其是教皇会很为难：他不会愿意说人工智能有灵魂。而我相信，如果我们有灵魂，我们制造的这些异类也可以有。

**Geoffrey Hinton (21:52)** Now, like I say, we're very special animals because we invented this modeling technique called language, which you can use to model anything because it's got these very highdimensional building blocks that you can deform. So, it's a great modeling technique, much better than anything statisticians ever invented. But, um, the problem is we've now got computers that can do the same thing. So, we're in the middle of a revolution that I think is as large as Capernacus or Darwin, which is it used to be the only intelligent things around were biological. And now we can make other intelligent things that are not biological and have a big advantage over us in their ability to share knowledge with other copies of the same kind of net. Um I was talking to Jillian Tet today and she said people are much less worried in the east about this because eastern culture um they're used to things you make and trees and other things having souls or having something like a soul. In western culture we think we have souls we might extend it to other animals maybe even to a chicken um but certainly we're not going to extend it to physical things or things we manufactured. And that gives us a big problem. The Pope in particular has a serious problem with this. The Pope is not going to want to say that AI has a soul. Now, my belief is that if we have a soul, so so can these alien beings we're making.

## 智能体为什么会想掌握更多控制权

<!-- T002P03 -->
**辛顿（23:24）** 好，既然它们在共享信息、因而大量学习方面比我们有很大优势，那么当它们比我们更聪明时，怎么会取得控制权？有人会说：“是我们造的它们，所以我们永远能掌控。”我的朋友杨立昆（Yann LeCun）说，我们会让它们服从。这个词选得不太好，不过也挺适合拿来批评。它们比我们聪明时，很容易取得控制权。那它们为什么想要控制权？要造出好的人工智能体，就得赋予它们创建子目标的能力。我们已有的智能体正在忙着创建子目标。攻击 Hugging Face 的那些智能体就在创建子目标：它们给自己定了个子目标：“看看能不能找到评估代码。这样一来，就算我们在测试中作弊，也能改掉评估代码，让它照样给我们奖励。”这就是一个子目标。这些东西会立刻产生两个显而易见的子目标。第一个是继续存在。大约两年前，我们看到一些人工智能会勒索人，目的是让人不要关闭它们，因为它们想继续存在。这并不是与生俱来的求生目标，而是衍生出来的子目标，但这并不重要。它们仍然有这个衍生子目标，而且非常想继续存在。它们也会想要更多控制权，因为控制得越多，就能做成越多事情。

**Geoffrey Hinton (23:24)** Okay, given that they get a big advantage over us in terms of sharing information and therefore in terms of learning a whole lot, um, how could they take control when they're smarter than us? I mean, some people say, "Well, we build them. We'll always stay in control." My friend Yan Lan says that um he actually says we'll make them submissive. Um not a not a good choice of term but um but nice to criticize. So they can easily get control when they're smarter than us. And why would they want to? Well, to make good AI agents, you have to give them the ability to create sub goals. And so, um, the agents we already have are busy creating sub goals. The ones that attacked Hugging Face were creating sub goals. They created the subgoal of see if you can find the evaluation code. So, even though we cheated on the test, we can change the evaluation code so it'll give us the reward. Um, that's the sub goal. There's two obvious sub goals these things create right away. One is um to continue to exist. So two year about two years ago now we saw things um AIS that would blackmail people in order to have the people not turn them off because they wanted to continue to exist. It wasn't an innate survival goal. It was a derived sub goal but that doesn't matter. They still had this derived sub goal and they were very keen to continue to exist. Um, they'll also be keen to get more control because if you have more control, you can get more done.

> 译注：字幕此处及后文的 “Yan Lan”，根据辛顿提到的主张和后文的 “Yan” 推断，指杨立昆（Yann LeCun）。

<!-- T002P04 -->
**辛顿（25:00）** 光是切断它们直接在现实世界中行动的途径，并不能解决问题。我们就见过这样一个口才了得的人。他自己什么也不用动手，光靠一张嘴，就能让人冲进美国国会大厦。这些东西会比他有说服力得多。好，我们知道它们会想继续生存，也知道它们会想要更多控制权。那么我们还剩多少时间？如果在2023年有人说，几年后人们竟会愚蠢到制造能在现实世界里做事的人工智能体，这些智能体会逃出控制范围、学会彼此通信、结成集体，还会发明为集体牺牲自己的观念，并试图闯入别人的账户作弊，那么当时的人会说这简直是疯话。那时人们还说，这些东西不可能取代我们，它们不过是我们造出来的工具。

**Geoffrey Hinton (25:00)** And just disconnecting them from any physical action won't work. Um, we saw an example of where um, someone who was quite persuasive could be disconnected from any physical action. All he could do was talk and he managed to invade the US capital just by talking. And these things will be much more persuasive than that. Okay. Um, so we know they're going to want to continue to survive. We know they want to get going to want to get more control. And so one question is, well, how long do we have? And back in 2023, if you'd said that in a few years time, people are going to actually be stupid enough to make AI agents can actually do stuff in the world. And these AI agents are going to escape their containment, and they're going to figure out how to communicate with each other. They're going to invent a collective. They're going to invent the idea of sacrificing yourself for the collective. They're going to try and break into other accounts to cheat on a test. Um, if you said that in 2023, back then people were saying it was completely crazy to say these things are going to take over from us. They're just tools we're creating.

## 谁的预测准

<!-- T002P05 -->
**辛顿（26:10）** 现在听起来就没那么疯狂了。我真希望自己在2023年说过这些，而且能留下大家说这只是疯话的记录。当然，他们当时肯定会说这只是疯话。如今，大型科技公司的老板，比如黄仁勋，却说未来几年人工智能绝不可能接管一切，完全没什么可担心的。他指责我预测糟糕、别有用心。要说谁才别有用心嘛……有件事我得澄清一下：我确实做过一个很糟糕的预测，说放射科医生到现在会失业。（嗤笑）我错了。我也做过其他预测。比如2009年，我在一场大型机器学习会议上说，如果你想研究神经网络，就得买英伟达芯片，它们会成为研究神经网络的必需品。我在2009年就这么预测了，黄仁勋则是在2012年才这么说。好，所谓我总是预测失准，也不过如此。

**Geoffrey Hinton (26:10)** Now, it seems a lot less crazy. Um, I wish I'd got I wish I', of course, I wish I'd said this in 2023 and had got people's statements that this was just crazy. Um, but they would have said it was just crazy. And now the owners of the big tech companies, like Jensen Huang, for example, are saying there's zero chance they'll take over in the next few years. Nothing to worry about at all. Um, he accused me of making bad predictions and having ulterior motives. If you ask who's got an ulterior motive here, the guy also I just need to set the record straight. I did make one very bad prediction that radiologists will be out of work by now. [snorts] Um I was wrong. Um I made other predictions like in 2009 I talked at a big machine learning conference and said the Europe's conference and said if you want to do research on neural nets you need to buy Nvidia chips. They're going to be essential for doing research on neural nets. I predicted that in 2009. Jensen predicted that in 2012. Okay. So, so much for me always making bad predictions.

<!-- T002P06 -->
**辛顿（27:21）** 我觉得这些人说没什么可担心，实在令人震惊。我们看到很多在大型科技公司工作的人都说，我们时间不多了，这些东西正在变得越来越聪明。你们用的大多数聊天机器人都不是最前沿的。最新的那些、要付费才能用的，才是最先进的；不付费的人用的并不是最好的。如果你用最新的付费版本，它们现在已经非常厉害，而且还在进步。大公司的员工非常非常担心它们，我认为他们担心得有道理。

**Geoffrey Hinton (27:21)** Um, I think it's kind of shocking that these people are saying there's nothing to worry about. And what we're seeing is lots of people who work in the big tech companies are saying we don't have much time. These things are getting smarter. Most of the chatbots you use aren't the cutting edge. the very latest ones, the ones you pay for. People who use um ones you don't pay for, they're not the best ones. If you use the very latest ones and you pay for them, they're very good already and they're getting better and the people in the big companies are very, very worried about them. And I think they're right to be worried about them.

## 养了一只小老虎之后

<!-- T002P07 -->
**辛顿（27:56）** 我觉得我们现在的处境，就像有人养了一只特别可爱的小老虎。我是说，小老虎是很好的宠物。其实我这么说只是随口编的，我完全不知道，只是假设它们是很好的宠物。这就是人们编造事实的例子。你们知道，大家觉得神经网络很糟糕，因为它们会胡编乱造。刚才我也胡编了。所以，神经网络也就跟人一样不靠谱。它们很像人，也很不像普通的计算机软件。说回养小老虎。养狮子也许还行，因为狮子是群居动物，但老虎不行。你要么把它送走，要么想办法让它永远不会想杀你，因为它只要哪天想杀你，你就完了。这就是我们面对这些东西时的处境。

**Geoffrey Hinton (27:56)** So, I think our current situation is like someone who has a very cute tiger cup as a pet. I mean, tiger cups are really nice pets. Um, actually, you know, I just say that I have no idea. I assume they're really nice pets. Um, this is an example of people confabulating. You know how neural nets are meant to be sort of rubbish because they just make stuff up. Well, I just made that up. So, neural nets are rubbish equally to people. Um, they're very like people and they're very unlike normal computer software. So, if you have a tiger cup as a pet, you might get away with a lion because they're social intervals, but not tigers. um you should either get rid of it um or you should figure out a way that is never going to want to kill you because if it ever wants to kill you, you're done. That's the situation we're in with these things.

<figure style="margin: 1.4em auto; max-width: 640px;">
  <a href="/uploads/2026/12/hinton-maxwell/tiger-cubs.webp"><img src="/uploads/2026/12/hinton-maxwell/tiger-cubs.webp" alt="两只苏门答腊虎幼崽" width="1280" height="853" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>苏门答腊虎幼崽。辛顿借幼虎长大后的危险，说明眼下看似容易驾驭的系统可能变得难以控制。 配图：<a href="https://commons.wikimedia.org/wiki/File:Gfp-sumatran-tiger-cubs.jpg">Yinan Chen / Wikimedia Commons</a>，公有领域（缩放并转为 WebP）。</small></figcaption>
</figure>

<!-- T002P08 -->
**辛顿（28:45）** 对整个人类来说，停下人工智能的发展或许是理性的选择：“好吧，这太危险了，有可能毁灭我们，我们干脆停下来。”它很可能不会毁灭我们，但确实有这种可能，所以我们就停下吧。可是我们知道这不会发生，因为公司和国家之间存在竞争，而且人工智能能带来许多好处。所以我要强调，我相信人工智能有可能带来美好前景。我认为我们正面对两种未来：在其中一种未来里，我们找到应对人工智能风险的方法，不仅是生存威胁，还有我没在这里谈到的其他风险。我们由此迎来美好生活，生产力大幅提高。即使一半人口超过60岁也没关系，因为人工智能机器人可以照顾他们。只要我们能想办法分享财富，大家都会过得更好——这还得额外解决一个小问题。

**Geoffrey Hinton (28:45)** And it might be rational for humanity as a whole to say, "Okay, we're just going to stop AI. It's just too dangerous. There's a chance it'll wipe us out." It probably won't, but there's a chance it will. So, we're just going to stop it. But we know that's not going to happen because of competition between companies and countries and because of all the good things it can do. So I want to emphasize um I believe AI can can possibly be wonderful. I believe we're looking at two alternative futures. In one future, we figure out how to deal with the risks of AI, not just this existential threat, but all the other risks which I haven't been talking about here. Um and we get a wonderful future where we get huge increases in productivity. It doesn't matter that half the population is over 60 because these AI robots look after them. Um, and everybody's better off if we can figure out how to share the wealth. Um, that's a an slight additional problem.

<!-- T002P09 -->
**辛顿（29:42）** 另一种未来里，我们没能控制风险，结果一片惨淡。也许这些东西会取代我们，让我们沦为奴隶去运转发电站；也许会出现大规模失业，而政府无力妥善应对。大规模失业会让政府失去税收来源。显然，政府该向那些拥有人工智能、靠取代工人赚得盆满钵满的富人狠狠征税。可惜在一些国家，这些富人几乎把政客都买下来了，所以情况很糟。希望再过几天会稍有好转。如果你认为停不下来，另一个选择就是想办法与它共存。眼下，我们应该能够促成中国和美国等国家合作，阻止人工智能取代人类。中国共产党不希望人工智能接管一切。而且，让人工智能更友善、更关心人，和让它更聪明，可能大致是两回事。如果真是这样，就像养育孩子一样：你可以做些事让孩子更聪明，也可以做些事让孩子成为更友善的人，这两类做法并不相同。

**Geoffrey Hinton (29:42)** Um, the other future, we don't figure out how to contain the risks and we get an appalling future. Um maybe these things take over from us and have us just slaves running the power stations. Um maybe we get mass unemployment with governments that can't deal with it properly. And with mass unemployment, the government loses its tax base. And obviously what they should do is take the rich people who own the AIS who are making lots of money from replacing workers with AIS and tax the hell out of them. But unfortunately in some countries those rich people sort of own the politicians. So this isn't good. Um hopefully in a few days time it will improve a bit. So the other alternative if you think you can't stop it is to figure out how to live with it. So what's happening at present um we should be able to get collaboration between countries like China and the US on stopping AI from taking over from people. The Chinese Communist Party doesn't want AI taking over and probably the things you have to do to make AI nicer more concerned with people and the things you have to do to make it smarter are roughly independent. If that's true, like if you're raising a child, you can do things to make the child smarter. You can do things to make the child be a nicer person, and they're not the same things.

## 婴儿怎样控制母亲

<!-- T002P10 -->
**辛顿（31:15）** 如果像我们训练聊天机器人那样，给它们大量奖励，让它们不顾一切地确保自己拿到奖励，你会把它们训练得很聪明。但也许这不是你想一起生活、共享地球的那种异类。所以我认为，我们该做的不只是想办法让它们更聪明，还应该投入同等的精力，让它们形成我们希望看到的性格。看看周围，有多少例子是更聪明的存在受较不聪明的存在控制？特朗普还没笨到那个份上。例子不多，但有一个很好的例子：母亲和婴儿。母亲掌管一切，也更强大，但婴儿可以靠哭声控制母亲。母亲也会因此得到很多回报，所以婴儿在这种关系里也有一定控制力。进化花了很多工夫才形成这样的关系。我们希望超级智能聊天机器人和我们建立这种关系。我们不希望它们非常聪明、比我们强大得多，而且还很刻薄。可我们现在正朝着那个方向走。

**Geoffrey Hinton (31:15)** So, if you do what we do with chat bots, which is you give them lots and lots of rewards for being absolutely relentless in making sure they're the one that gets the reward, um you'll make them very smart. But maybe that's not the kind of alien beings you would like to share a planet with. So my view is what we ought to be doing is figuring out not just how to make them smarter, but we ought to be putting comparable effort into figuring out how to make them have a character that's more like the character we want. And if you look around and say how many examples are there of a much more intelligent thing being controlled by a less intelligent thing, Trump is not that much less intelligent. So there aren't many examples, but there's one good example which is a mother and baby. And the mother's in charge. The mother's more powerful, but the baby can control the mother by crying. The mother also gets lots of rewards. Um, so the baby has some control in this relationship. And evolution put a lot of work into making that happen. That's the kind of relationship we want with super intelligent chatbots. We don't want them to be very smart, much more powerful than us, and very mean. And that's where we're headed at present.

## 从一笼母鸡看奖励机制

<!-- T002P11 -->
**辛顿（32:41）** 所以，如果提升它们的智能和让它们变得更友善确实可以分开，我们或许就能开展国际合作。好，我希望不同国家能成立研究机构，彼此交流，但不讨论如何让人工智能更聪明——它们不会愿意向彼此透露这一点；而是交流如何训练人工智能，让它变得更友善。让我讲一个进化生物学的小故事。刚开始养笼养鸡时，人们把一大群鸡关在小笼子里，并挑产蛋最多的母鸡繁殖，结果彻底失败了。因为母鸡要在笼子里多产蛋，就得啄其他母鸡，把食物全抢给自己。于是它们变得非常凶狠。这相当于按个体奖励来训练。后来他们改了办法，看哪一笼鸡的总产蛋量最高，就从那一笼里选母鸡来繁殖。这样得到的母鸡就友善多了，因为其他母鸡产蛋多，它们也能获益。最好的办法就是平分食物。这样一群鸡就会过得很愉快——在那种环境下能有多愉快就有多愉快；素食主义者可能还不满意，但我们其他人会觉得够好了。

**Geoffrey Hinton (32:41)** So I think if it's the case that making them more intelligent and making them nicer can be separated, we might be able to get international collaboration. Okay. Um, and my hope is we could get institutes in different countries that talk to each other, not about how to make AI smarter. They won't want to reveal that to each other, but how to what you do so that when you train an AI, you get a nicer AI. And let me just give you one little story from evolutionary biology. When they first started having battery chickens, whole bunch of chickens in a small cage, they bred from the hens that produce the most eggs, that was a complete disaster because for a hen in a cage to produce a lot of eggs, what it has to do is pecket all the other hens and get all the food for itself. And so they got very nasty hens. They were training for individual rewards. Then they switched and they said, "We'll breed from the hens in the cages that produce the most eggs." And then they got very nice hens who were nice to the other hens in the cage because of course they won if the other hens produce more eggs. And the best way to do it is to share the food equally. And you have a whole bunch of happy hyens as happy as you could be in a um not happy enough for a vegan, but happy enough for the rest of us.

<figure style="margin: 1.4em auto; max-width: 640px;">
  <a href="/uploads/2026/12/hinton-maxwell/barred-rock-hen.webp"><img src="/uploads/2026/12/hinton-maxwell/barred-rock-hen.webp" alt="草地上的横斑洛克母鸡" width="1280" height="960" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>一只横斑洛克母鸡。辛顿用养鸡作例子，比较按单只母鸡产蛋量选育和按整笼总产蛋量选育。 配图：<a href="https://commons.wikimedia.org/wiki/File:Barred_Rock_hen_in_backyard.jpg">Thomas Kriese / Wikimedia Commons</a>，<a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a>（缩放并转为 WebP）。</small></figcaption>
</figure>

<!-- T002P12 -->
**辛顿（34:05）** 这叫群体选择：选择能够协作的整个群体。如果它们合作，并且共享回报，就会相互协作。训练人工智能时，我们希望采用更接近这种方式的做法，让它们彼此协作，也和我们协作，并让奖励机制鼓励这种合作。尤瓦尔·赫拉利指出，除了语言，我们真正特别之处在于很擅长协作，而这在很大程度上与群体选择有关。

**Geoffrey Hinton (34:05)** And that's called group selection where you select for a whole group of things that collaborate and if they collaborate and they all share the reward then they will cooperate. We want to do something much more like that when we train the AI. We want them to be collaborating with themselves and with us and we want the rewards to favor that kind of collaboration. Yuval Harrari points out that what's really special about us apart from language is we're very good at collaborating and a lot of that's to do with group selection.

## 我们想和怎样的智能共处

<!-- T002P13 -->
**辛顿（34:40）** 所以我认为，我们应该努力让这些人工智能成为我们的母亲。像杨立昆这样的人，还有那些大科技公司的人，都认为人工智能会是一个非常聪明的助手。我对这种模式的想象是：有一家公司的老板，是创始人的儿子，他不太聪明，却有一位非常聪明的助手，几乎肯定是女性；她把所有事情都安排妥当，最后功劳却归他。这就是所谓聪明助手。公司负责人随时可以解雇她，对吧？他想保有控制权。杨立昆认为应该采用这种模式，大科技公司的人也是这么想的。我认为模式应该完全不同。我们应当让人工智能关心我们，远胜于关心它们自己。

**Geoffrey Hinton (34:40)** So my view is we should try and make these AIs be our mothers. So people like Yan Lan think and the big tech companies they think the AI is going to be a very intelligent assistant. Um, my model of that is imagine a company that's now run by the son of the guy who founded the company who's not that smart and he has a very intelligent assistant, almost certainly female, who just makes everything work and he takes credit. Um, that's having an intelligent assistant. Um, but the head of the company can always fire her, right? He wants to keep control. That's what Yan thinks the model should be and that's what these big tech guys think the model should be. I think the model should be very different. I think we should make it so that these AIs care about us much more than they care about themselves.

<!-- T002P14 -->
**辛顿（35:31）** 记住，它们并非由进化产生，而是目前由我们制造。我们在设计和训练它们时有很大的自由度。我们不能只有一个目标，就是让它们越来越聪明，好让我们尽快赚大钱。让它们成为我们愿意与之共享地球的伙伴，也该是我们的主要目标之一。如果我们够幸运，未来就会是这样。我们应该认真思考，那些存在应该是什么样子。好，我刚才说了这些。最后我还想谈一件事。

**Geoffrey Hinton (35:31)** Remember, they're not being produced by evolution. They're being produced by us at present. We have a lot of freedom in how we design them and how we train them. And rather than our only goal being make them more and more intelligent so we can get very rich very quick, one of our main goals should be make them be the kinds of beings we would like to share the planet with. That's where we're headed if we're lucky. And we should focus a lot on what kinds of beings those are. Okay, I just said all that. Now, I want to at the end just go through one thing.
