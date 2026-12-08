---
layout: post
title: "我们正在创造异类智能吗？（上）理解一句话，为什么像蛋白质折叠｜杰弗里·辛顿剑桥演讲"
categories: podcast
tags: [thinking, AI]
author: LZN
description: "辛顿用一口煎锅教听众学会一个新词，又拿乐高积木和蛋白质折叠打比方，解释神经网络怎样理解句子。随后他算了一笔账，看看人能用一句话传递多少信息，数字智能之间又能分享多少。"
---

_书童按：本篇是杰弗里·辛顿（Geoffrey Hinton）2026 年 11 月 2 日在剑桥大学麦克斯韦尔讲座上的演讲《我们正在创造异类智能吗？》（Are We Creating Alien Beings?）实录。辛顿是多伦多大学荣休教授、神经网络研究先驱，与约翰·霍普菲尔德共同获得 2024 年诺贝尔物理学奖。辛顿用一口煎锅教听众学会一个新词，又拿乐高积木和蛋白质折叠打比方，解释神经网络怎样理解句子。随后他算了一笔账，看看人能用一句话传递多少信息，数字智能之间又能分享多少。译稿由 Luna 初译，DeepSeek 与 Qwen 校审，Codex 统稿。全文分上、中、下三篇，此为上篇，以飨诸君。_

[演讲录像](https://www.youtube.com/watch?v=JVuSYB9iqwo) · [剑桥大学物理学会活动页](https://www.camphysoc.com/talks/3d46f097-79a6-4d87-8f67-cfc1e98c3bff)。原演讲及录像版权归各自权利人所有。本中英文对照翻译稿件，仅作为交流学习之用。

英文保留原字幕措辞。中文根据上下文辨认疑似误听的专名。时间取每个意群开头所在的字幕，同一条字幕内换人时沿用该条时间。

## 开场

<!-- T001P01 -->
**现场（00:11）** 大家都特别想见到您。好，可以开始了吗？——可以了。

**In the room (00:11)** They are very very keen to see you. Okay. Are we good to go? Yeah, we're good.

<!-- T001P02 -->
**主持人（00:22）** 晚上好。首先，欢迎大家来到2026年麦克斯韦尔讲座。今晚看到观众席里来了这么多人，真令人欣喜。我真心希望火警不要响，不然我想我们可能会遇到麻烦。大家都知道，今晚的演讲嘉宾非常令人期待。我非常荣幸地为大家介绍杰弗里·辛顿教授，他被广泛视为人工智能的奠基人之一。他凭借神经网络方面的研究获得了2024年诺贝尔物理学奖。此外，他也是当下讨论人工智能未来角色的重要人物（笑）。请大家一起热烈欢迎杰弗里·辛顿教授。（掌声）

**Host (00:22)** Good evening. Um, first of all, welcome to our 2026 Maxwell lecture. It's amazing to see so many people here in the audience tonight. I'm really praying that the fire alarm doesn't go off, otherwise I think we might have an issue. Um, as I'm sure you all know, we have a very exciting speaker for this evening, and it's an absolute privilege of mine to introduce Professor Jeffrey Hinton, who is widely regarded as one of the founders of artificial intelligence. Um, his work on neural networks and him the Nobel Prize in physics in 2024. Um but alongside that he's an important voice in the conversation today [laughter] about the role that artificial intelligence holds for the future. So please can we please can you all join me in giving a very warm welcome to Professor Jeffrey Hans. [applause] [applause]

## 从推理出发，还是从学习出发

<!-- T001P03 -->
**辛顿（01:40）** 好。我先用大约三张幻灯片，简要介绍一下人工智能的历史。当然，这个介绍会非常偏颇。20世纪50年代，人工智能有两条截然不同的路线。一条受到逻辑启发，认为智能的本质是推理；要进行推理，就必须使用逻辑，所以我们必须理解逻辑。另一条路线则完全不同：我们所知道的智能系统是大脑，而大脑通过改变连接的强度来学习。因此，我们需要弄清楚大脑如何改变连接强度。此后五十年，逻辑路线一直主导着这个领域。始终有少数人在研究神经网络。早期相信神经网络的两个人是约翰·冯·诺伊曼和艾伦·图灵；谁也不能说他们不懂逻辑。可惜他们都英年早逝。

**Geoffrey Hinton (01:40)** Okay. So, um I'm going to give a brief introduction to the history of AI that's going to be about three slides long. Um it's going to be very biased. So, back in the 1950s, there were two different approaches to AI that were very different. One was inspired by logic. And the idea was the essence of intelligence is reasoning. And if you want to do reasoning, you have to use logic. So we have to understand that. There was a very different approach that said, well, the intelligent system we know is the brain that learns by changing the strengths of connections and so we need to figure out how the brain changes the strengths of connections. Um for 50 years the field was dominated by the logic approach. There were always a few people doing neural networks. Um, two early people who believed in neural networks were John Fonoyman and Alan Turing and you couldn't really accuse either of them of not knowing logic. Um, but unfortunately they died young.

<!-- T001P04 -->
**辛顿（02:40）** 在受生物学启发的路线中，你不会把推理看作智能的核心，而是把学习看作核心。那些认为推理才是核心的人会说：“等我们弄清大脑如何用符号来表征事物、又如何进行推理之后，再来考虑学习。”有了这个背景，我们就能谈谈关于词语意义的两种截然不同的理论。词语显然有意义。符号人工智能研究者认为，意义隐含在词语与其他词语共同出现在命题中的方式里。这种观点可以追溯到一百多年前的费迪南·德·索绪尔，我想，后来人工智能研究者和语言学家都采纳了它；他们一直认为，意义隐含在一个词与命题中其他词语的关系里。

**Geoffrey Hinton (02:40)** So in the biologically inspired approach, um, you don't think of reasoning as the core thing in intelligence. You think of learning as the core thing. The people who thought of reasoning said, "We'll worry about learning once we figured out how the brain represents things in symbolic expressions and how it does reasoning. So with that background in mind, um there's two very different theories about the meaning of a word. So words clearly have meaning. Um psychologists, oh sorry, the symbolic AI people thought the meaning was implicit in the way it occurs with other words in propositions. So this goes back to Ferdinand Desur um more than 100 years ago, I think. um that was picked up by the AI people and the linguists and they always thought the meaning was kind of implicit in how it relates to other words in propositions.

<!-- T001P05 -->
**辛顿（03:25）** 20世纪30年代的心理学家则有一种完全不同的理论：一个词的意义，就是一大组被激活的特征。这种观点与神经网络更契合，因为你可以想象每个神经元都在学习识别某种特征；当它被激活时，就表示那个特征存在。比如“猫”这个词的意义，就是激活“捕食者”“孤傲”“宠物”“有爪子”“跟面包箱差不多大”等特征，以及另外成千上万个特征；这些便构成了大脑中对“猫”的表征。这和“一个词的意义隐含在它与命题中其他词语的关系里”是非常不同的理论。

**Geoffrey Hinton (03:25)** Psychologists in the 1930s had a completely different theory um that the meaning of a word is just a big bunch of activated features that fits much better with neural networks because you can think of each neuron as learning to become some kind of feature and when it's active it means that feature is present. So the meaning of the word cat would be you activate the feature that is predator and aloof and pet and has claws and about the size of a bread box and thousands of other features and that's your representation in the brain of cat. So that's a very different theory from saying the meaning of a word is implicit in how it relates to other words in propositions.

## 让网络自己学会词义

<!-- T001P06 -->
**辛顿（04:09）** 所以，早在1985年，我就想到其实可以把这两种理论统一起来。它们听起来很不一样，但如果让一个神经网络学习把词语符号转换成特征，也就是一大组特征，那么它就得把“猫”转换成对所有这些特征的激活。接着，你让它根据提示词（现在我们会这么称呼）中各个词的特征，去激活下一个词的特征，再利用这些被激活的特征来预测下一个词。你可以用反向传播来训练整个系统，我就不解释了。哦，我还是解释一下：训练的目标是改善对下一个词的预测。犯错时，信息会沿着网络反向传递，改变连接权重，让下一次少犯错。这样学到的系统就会把词转换成特征，学会该用哪些特征，并让特征彼此作用，以预测下一个词的特征。

**Geoffrey Hinton (04:09)** So back in 1985 I figured you could actually unify those two theories. They sound very different. But if you took a neural net and you got it to learn to convert word symbols into features, big sets of features. So it has to convert cat into activating all those features. And then you got the features of the words in in a context in a prompt you call it now to activate features for the next word. And then from those activated features you try to predict the next word. Um, what you could do, you could train that whole thing with back propagation, which I'm not going to explain. That is, you're trying to improve your predictions of the next word. When you make a mistake, I guess I am explaining it. When you make a mistake, you send information backwards through the network to change connection strength so you make less of a mistake next time. And what that will learn to do is convert words into features. And it'll create features. it'll learn what the feature should be and have the features interact to predict the features of the next word.

<figure style="margin: 1.4em auto; max-width: 640px;">
  <a href="/uploads/2026/12/hinton-maxwell/neural-network.webp"><img src="/uploads/2026/12/hinton-maxwell/neural-network.webp" alt="输入层、隐藏层和输出层用不同颜色标记的神经网络示意图" width="873" height="1050" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>人工神经网络的分层结构。辛顿讲到的反向传播会根据预测误差调整层与层之间的连接权重。 配图：<a href="https://commons.wikimedia.org/wiki/File:Colored_neural_network.svg">Glosser.ca / Wikimedia Commons</a>，<a href="https://creativecommons.org/licenses/by-sa/3.0/">CC BY-SA 3.0</a>（转为 WebP）。</small></figcaption>
</figure>

<!-- T001P07 -->
**辛顿（05:09）** 1985年，我让这个方法在一个小系统上跑通了：大约100个神经元、100个训练样例和1000个连接。它非常小，因为当时我用的那台电脑做一次浮点数乘法要花12微秒。现在的电脑比那时快了数十亿倍。不过，无论如何，你可以拿句子，也就是符号串，来学习词语的特征。你还可以利用对词语特征如何相互作用的知识来预测下一个词。因此，系统可以生成句子，而不必把句子预先存储起来；需要时再生成就行。这更像人类记忆的运作方式。

**Geoffrey Hinton (05:09)** And so in 1985 I got that working um on something with um about a 100 neurons and about a 100 training cases and about a thousand connections. So it was tiny because computers back then took the computer I did it on took 12 microsconds to do a floatingoint multiply. Um, computers are now billions of times faster than that. Okay, but anyway, you could take sentences, strings of symbols, and learn features for words. You could also take your knowledge of how features of words interact and use that to predict the next word. So, you could now generate sentences and you didn't actually store the sentences at all. You generate them when you need them. That's much more like how human memory works.

<!-- T001P08 -->
**辛顿（06:02）** 再看接下来的三十年。大约过了十年，电脑快多了。约书亚·本吉奥使用了类似的网络。他用了两种设计，其中一种和我用过的非常相似。我是个学者，所以得指出这一点。抱歉。（笑）而且它能处理真正的自然英语：输入英文文本，它就能预测下一个词。我的只是一个非常简单的玩具示例。再过大约十年，计算语言学家终于接受了：用大组特征来表示意义是个好办法。他们把这种表示称为“词嵌入”，它就是大组特征。再过大约十年，谷歌的人发明了Transformer。Transformer让这些系统预测下一个词的能力大幅提升。随后，OpenAI的人想出了怎样让Transformer少说那么多糟糕的种族主义言论，于是发布了ChatGPT，从此，我们就进入了一个不得不为人工智能操心的时代。

**Geoffrey Hinton (06:02)** So over the next 30 years, about 10 years later, computers were faster. Yoshua Benjio used a similar network. He used two designs, but one of them was very similar to the one I'd used. Um I'm an academic, so I need to point that out. Um sorry about that. And um it worked for real natural English. You could take English text and it could predict the next word. Mine was a very simple toy example. About 10 years after that, computational linguists finally accepted that actually big sets of features were a good way to represent meaning and they used what they called word embeddings, which are big sets of features. And about 10 years after that, people at Google invented transformers. And transformers um made these things much better at predicting the next word. And then people at OpenAI figured out how to make transformers not say too many awful racist things. and they released chat GBT and that's the start of the modern era of having to worry about AI.

<!-- T001P09 -->
**辛顿（07:05）** 现在的大型语言模型，就像我1985年的小模型，只不过它们的词汇量大得多，神经元的层数也多得多。它们能处理有歧义的词。比如出现“May”时，它可能是女性的名字，也可能是月份，还可能是情态动词。最初，你把它表示成这些可能性的某种平均。在高维空间里，平均值相当好用。随着信息经过一层层网络，模型会根据它与其他词的相互作用，逐步消除歧义。不过，这些相互作用比我当年的模型复杂得多。它们理解语言的方式是：把词转换为特征，让特征相互作用，再预测下一个词的特征。这一点是它们共同的地方。接下来我想用一个类比来解释词语是怎样运作的。

**Geoffrey Hinton (07:05)** So the large language models we have now are like the tiny model I did in 1985 um but they use many more words and many more layers of neurons because they can deal with ambiguous words. So when a word like may comes in, it could be a woman's name, it could be a month, it could be a modal. Um, initially you represent it as kind of the average of all those. In highdimensional spaces, averages work quite well. And then as you go through these layers, you're disambiguating what it means given interactions with other words. But the interactions are much more complicated than I had. Um, but the way they understand language is they convert words into features, have the features interact to predict the features of the next word. So that they have that in common. And now what I'm going to try and do is give you an analogy for how words work.

## 词语像能变形的乐高积木

<!-- T001P10 -->
**辛顿（07:58）** 语言学家一直没有真正令人信服的意义理论。他们主要关注句法，因为句法可以用数学处理。你可以说某个东西不合句法，也可以说它合乎句法，但他们始终没有一种好办法来说明事物是什么意思。（清嗓）我认为，我们是非常聪明的猴子，发展出了一套建模系统。它比统计学家发展出的任何建模系统都复杂得多，因为统计学家最初只能手工拟合模型，后来才用电脑。这是一套非常复杂、而且普适的建模系统：任何东西都可以用词语来建模。不过先从乐高说起。假设你有乐高积木，想要模拟三维空间中的物体位置；你可以拼搭积木，例如模拟保时捷的外形。考虑到在座有物理学家，空气动力学效果当然不会很准确，因为边缘会有些锯齿；但你仍然能表示物体的位置。在一定分辨率范围内，这种方法是普适的，而且不需要很多种不同的积木。

**Geoffrey Hinton (07:58)** So linguists never really had a good theory of meaning. They focused mainly on syntax because syntax is something you can do math on. Um, you can say this isn't syntactic, that is syntactic. but they never really had a good way of saying what things mean. Um, [clears throat] my view is that we're very clever monkeys that actually developed a modeling system. It's a much more sophisticated modeling system than anything ever developed by statisticians because they developed modeling systems that they could fit by hand to begin with and later with computers. It's a very sophisticated modeling system and it's universal. You can model anything with words. But let me start off with Lego. So if you have Lego blocks and you want to model where stuff is in 3D, you can put together some Lego blocks and you can model for example the shape of a Porsche. Since as physicists here, the aerodynamics won't be quite right because it'll be sort of jagged at the but but you can say where the stuff is and it's universal for saying where stuff is up to a certain resolution. Um and you don't need a lot of different kinds of blocks. Well,

<!-- T001P11 -->
**辛顿（09:02）** 词语就像乐高积木，不过有四点不同。第一，词语多得多，你平常会用大约三万个。第二，它们是高维的。高维的东西很难想象。许多数学家和物理学家对此很熟悉；如果你不是数学家或物理学家，我的建议是：要想象高维物体，就在脑子里想一个三维物体，再对自己大声喊“一千”。我就是这么做的。所以，当我谈论这些东西时，我会讲一千维的事物，并用三维图示说明它们看起来是什么样子。好。第四点不同之处是：词语的这几千个维度代表可能的特征。它们在这些维度上的数值，表示相应特征有多活跃。比如“猫”在“捕食者”这个维度上的值就相当高。此外，词语之间还会相互作用。这种相互作用比我最初模型里的复杂得多；它由Transformer引入，也是Transformer表现出色的关键。

**Geoffrey Hinton (09:02)** words are like Lego blocks except for four things. First of all, there's many more of them. you you routinely use about 30,000. Um secondly, they're highdimensional. So it's very hard to imagine highdimensional things. Um many mathematicians, physicists are used to it. If you're not a mathematician or a physicist, my advice is to imagine something high dimensional. Imagine something three-dimensional and just say thousand to yourself very loudly. That that's what I do. And so when I talk about these things, I'll be talking about thousand dimensional things and indicating in 3D what they look like. Okay. Um and the fourth difference is so these thousands of dimensions of words are the possible features. So their values on these dimensions, how active that feature is. So cat for example, there's a dimension for predator and it's pretty active on that dimension. Um, then there's the way they interact. And the way they interact is much more sophisticated than I had in my original model and was was what was introduced by transformers and what made them work so well.

<!-- T001P12 -->
**辛顿（10:15）** 乐高积木上有小塑料圆柱，可以插进小塑料孔里。哦，我还要补充一点关于词语的事：它们是灵活的，乐高积木却不是。词语带有一个大致的意义。我们来看没有歧义的词，不是“bank”这类有歧义的词；它们带有近似的意义，也就是特征的激活状态，但可以依照语境稍作变形。孩子学会一个新词时，做的就是让这个词变形，以适应语境。不过变形的方式很复杂，我马上再讲。我想教你们一个新词，除非你们以前听过我的讲座。你们只要一个例子就能学会这个词的意思。我们不用定义，我只说一个句子，你们就知道它的意思。这个词是“scrum”。句子是：“她拿煎锅把他给 scrum 了一下。”也可能是她用煎锅做了一份很棒的煎蛋卷，给他留下了深刻印象。但你们知道，这个词的意思是她做了类似用煎锅打他脑袋的事，而且他活该。好。所以，你可以通过改变词义，让它适应语境留下的空位，从而学会词语的意思。

**Geoffrey Hinton (10:15)** So, Lego blocks have little plastic cylinders that fit into little plastic holes. Um, oh, one more thing I should say about words. They're flexible. Lego blocks aren't flexible. Words, they come with an approximate meaning. Let's take words that aren't ambiguous words, not words like bank, but unambiguous words, they come with an approximate meaning, which is the activation of the features, but you can deform it a bit for the context. And when you learn a new word, for example, when a child learns a new word, what they're doing is they're deforming this word to fit in with the context. Um, but in a complicated way, which I haven't come to in a minute. So, I want to tell you a new word, unless you've heard any of my lectures before. Um you will learn the meaning of this word from one example. So we don't use definitions. I just tell you one sentence and now you know the meaning of the word. The word is scrum. And the sentence is she scrummed him with the frying pan. Now it might be she made a very nice omelette which impressed him with the frying pan. But you know it means she did something like hit him over the head with it and he deserved it. Okay. Um, so you can learn the meanings of words by deforming them to fit a hole left by the context.

<!-- T001P13 -->
**辛顿（11:27）** 现在，特征之间、也就是词语之间的相互作用，在Transformer里比我当年的模型复杂得多。我可以给你们一个近似的说法，但不完全准确。懂Transformer原理的人请多包涵，这里有很多地方都不对。不过它能让大家更好地理解词语是什么样的。想象一个词长着许多细长的手臂，每条手臂末端都有一只手。当你改变这个高维词语的形状时——我没法真的做出来——手的形状会改变，套在手指上的手套形状也会改变。理解句子时，你要拿起这些词并改变它们的形状（别移动麦克风），让一些词的手能够套进另一些词的手套里。手和手套有不同颜色；你要把红手放进红手套里。这叫“多头注意力”。这并不完全符合Transformer的实际工作方式，但比完全不知道要好得多。

**Geoffrey Hinton (11:27)** Now the way the features interact, the way the words interact in um, transformers is much more complicated than I had. And I can give you an approximation to it that's not quite right. And my apologies to people who know how transformers work. There's lots wrong with this. but it'll give people a better model of what words are like. So, think of a word as having long spindly arms attached to it. A lot of long spindly arms. And on each long spindly arm, there's a hand. And as you change the shape of this very I can't do it with as you change the shape of this very highdimensional word, the shapes of the hands changes and the shapes of the gloves that are stuck to them by the fingertips changes. And what you have to do to understand a sentence is you have to take the words and you have to deform them without moving the microphone so that um the hands of some words fit in the gloves of other words. Now hands come in different colors and gloves come in different colors and you know you put a red hand in a red glove. That's called multi-hud detention. Um this isn't quite right for how transformers work but it'll give you a much better idea than having no idea. Um,

<!-- T001P14 -->
**辛顿（12:37）** 在神经网络的所有这些层中，为了理解句子，你要随着信息逐层传递而不断改变词语的形状，让一些词的手套正好套在另一些词的手上。懂行的人会知道，这只适用于每一层使用相同权重的Transformer，不过你可以构造这样的Transformer。它大概不会那么好用，但确实能这么做。好，你们现在大致知道发生了什么。这就是理解。关键在于，语言学家从来没有真正的理解模型。他们总认为理解就是把语言翻译成某种内部符号表达，人工智能研究者也这么想；只要有了清晰、无歧义、合乎逻辑的内部符号表达，就算理解了这个句子。根本不是这样。我们有一套建模工具，也就是词语；它们形状非常复杂，也有默认形状。你要把它们变形，让它们彼此契合。词语最终采用的形状中包含大量信息；意义就是采用恰当的形状，让词语彼此契合。

**Geoffrey Hinton (12:37)** and what you're doing in all these layers of the neural network to understand a sentence is as you go through the layers, you're deforming the words so that the gloves of some words fit in the hands of others. Now, for people who know about it, this is only true of transformers that use the same weights at every layer, but you can make a transformer like that. Probably won't work quite so well, but you can make it like that. Um, okay. So, you have a rough idea of what's going on. And that's what understanding is. The point is linguists never had a sort of model of what understanding is. They always thought it was translating into some internal symbolic expression or air people did. And once you've got this proper logical internal symbolic expression that's unambiguous, that's understanding. You've understood the sentence. It's not like that at all. We have this modeling kit which is words and they have very complicated shapes and they have kind of default shapes which you deform so they all fit together. But there's a huge amount of information in the shapes that the words adopt. And that's what meaning is, adopting the right shapes so they fit together.

## 理解一句话，像把蛋白质折起来

<!-- T001P15 -->
**辛顿（13:42）** 还有一个过程有点像这样：弄清蛋白质如何折叠。对于蛋白质，你拿到一串符号，也就是蛋白质里的碱基，然后要推断它们如何折叠成三维结构。大致说来，彼此相吸的部分会聚在一起，彼此不相吸的部分则不会。把符号折叠成三维结构的过程，比起把自然语言翻译成某种毫无歧义的逻辑语言，更接近理解；或者说，理解更像蛋白质折叠，而不像人们一直以为的那种翻译。好。

**Geoffrey Hinton (13:42)** So there's another process that's a bit like that. Um, which is figuring out how you fold a protein. So with proteins, you get a string of symbols, the bases in the protein, and you have to figure out how they fold up in 3D. So the bits that like each other go together, and the bits that don't like each other don't go together. Um, roughly speaking. And so you can see the process of folding a protein up, getting symbols to get a 3D structure is more like understanding um or rather understanding is more like that than it is like translating from uh natural language into some unambiguous logical language which is what the people always thought it was. Okay.

<figure style="margin: 1.4em auto; max-width: 640px;">
  <a href="/uploads/2026/12/hinton-maxwell/protein-folding.webp"><img src="/uploads/2026/12/hinton-maxwell/protein-folding.webp" alt="多肽链折叠成三维结构的示意图" width="994" height="440" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>多肽链折叠成三维结构。辛顿借这个过程比喻词语如何随上下文改变、彼此契合。 配图：<a href="https://commons.wikimedia.org/wiki/File:Protein_folding.png">DrKjaergaard / Wikimedia Commons</a>，公有领域（转为 WebP）。</small></figcaption>
</figure>

> 译注：字幕原文为 “bases”。蛋白质的组成单元是氨基酸，碱基则是核酸的组成部分。这里的类比指从一串氨基酸的排列推断蛋白质的三维结构。

<!-- T001P16 -->
**辛顿（14:21）** 我在1985年开始研究的这个模型，并不是为了开发语言理解技术，而是为了模拟人们如何学会词语的意义。所以，实际上，眼下我们掌握的、关于人们如何学习词义、什么是理解以及人们如何理解事物的最佳模型，就是这些聊天机器人。有些语言学家会告诉你，它们完全不理解。刚问世时，乔姆斯基在《纽约时报》上发表文章，说它们对语言毫无理解，只是个廉价把戏，什么也不懂。他还举了些例子，说它们不可能理解。你把例子输入进去，它们却理解得好好的。他那么确信它们无法理解，甚至都没亲自试过。嗯，它们理解的方式和我们很像；它们确实理解。这是关于这些聊天机器人最重要的一点。你用得越多，就越会发现它们确实理解。不过，仍然有人说它们不理解，说没什么可担心的。他们错了。

**Geoffrey Hinton (14:21)** Now this model um that I started in 1985 wasn't designed for doing the technology of language understanding. It was designed as a model of how people learn the meanings of words. So actually right now the very best model we have of how people learn the meanings of words and what understanding is and how people understand things is these chat bots. Some linguists will tell you they're not understanding at all. So when they first came out, Chsky published something in the New York Times that said they have no understanding of language. It's a cheap trick. They don't understand anything. Um and then he gave examples of what they wouldn't understand. And if you type the examples in, they understood those perfectly well. He he was so sure they wouldn't understand, they didn't actually try it. Um, so um, they understand much like we understand and they really do understand and that's the most important thing to understand about these chatbots. The more you use them, the more you realize they really do understand. But there's still people around who say they don't understand. There's nothing to worry about. Um, they're wrong.

<!-- T001P17 -->
**辛顿（15:35）** 好，我刚才已经说过了，这不，又说了一遍。到目前为止可以总结为：理解一个句子，就是为句子里的每个词找到彼此兼容的特征向量，让它们很好地契合。它们理解，它们像我们一样理解。但它们也有一些方面和我们很不一样，接下来我会讲这些不同之处。

**Geoffrey Hinton (15:35)** Right, I just said that and I just said that. So the summary so far is that understanding a sentence consists of getting mutually compatible feature vectors for all the different words in the sentence. So they fit together nicely. They understand they understand like us. But there's some ways in which they're very different from us. And I'm going to go into those ways now.

## 为什么大脑里的知识不能直接复制

<!-- T001P18 -->
**辛顿（15:57）** 计算机科学系之所以可以不设在工程学院里，是因为软件和硬件可以分开。计算机科学系研究软件，这一点之所以成立，是因为我们用的是数字计算机。如果你有一台数字电脑，同一个程序可以在不同硬件上运行。数字神经网络也是如此；我们现在的神经网络都是数字式的，同一个数字神经网络可以在另一套硬件上运行。数字计算的问题在于它非常耗能。你必须用高功率驱动晶体管，才能确保得到1和0，而不能得到类似0.49的数。还有一种耗能低得多的计算方式，就是我们大脑采用的模拟计算。但模拟计算的问题是，每次运算得到的答案都会略有不同。因此，两台模拟计算机无法完全精确地计算出相同结果。模拟计算的巨大优势是：制造时可以不那么精密；如果有学习算法，就能学会调整权重，利用各种奇特的性质。

**Geoffrey Hinton (15:57)** So the reason we can have computer science departments that aren't part of an engineering department is you can separate software from hardware. And computer science department studies software and that's because we're dig we computers are digital. Um if you have a digital computer, you can run the same program on some different hardware. Or if it's a digital neural net like all our neural nets are now, you can run the same digital neural net on a different piece of hardware. Um now the problem with digital is it's very expensive. You have to drive transistors at high power to make ones and zeros. You don't want sort of 049s. Um there's a different way to do computation that uses much less power which is what our brain does which is analog. But the problem with analog computation is that each time you do an operation you'll get a slightly different answer. So you can't have two different computers that compute the same thing if they're analog computers that compute exactly the same thing. The big advantage of analog is you can manufacture it sloppily and you can if you got a learning algorithm you could learn the weights so they take advantage of all the weird properties.

<!-- T001P19 -->
**辛顿（16:59）** 我脑中的神经元都有各种奇特的个体特性，而我脑中的连接强度经过调整，正好能利用这些神经元的特性。每个人的神经元都不同，连接模式也有些不同。所以我脑中的连接对你完全没有用。瞧，我说到后头去了。这叫“有死计算”（mortal computation）。它最大的优势是功耗低，而且可以低成本制造。它最大的缺点则是：如果一台有寿命的模拟计算机学到了很多东西，随后它死了，那么所有知识也会随之消失，因为知识储存在连接权重里。可以说，每台模拟计算机的连接模式都不一样。因此，要把一台行将就木的计算机里的知识传给一群年轻的计算机，老计算机会生成一串串词语；年轻计算机若相信它，就会想办法调整自己大脑里的连接强度，使自己也可能说出同样的话。这种方式效率极低——正如我正在演示的。

**Geoffrey Hinton (16:59)** So the neurons in my brain have all sorts of weird individual properties and the connection strengths in my brain are designed to make use of all those weird properties of my neurons. Um, everybody's neurons are different and everybody's connectivity patterns a bit different. So, the connection in my brain are absolutely no use to you. I'm getting ahead of myself as you can see. This is called mortal computation. Um, and it big advantage is low power and you can make the things cheaply. And the big problem is if you have an analog computer that's learned a lot of stuff, a mortal computer, and then it dies, all the knowledge goes with it because the knowledge is in its connection strengths. And each analog computer has different connectivity, let's say. So the way you get knowledge out of a very old computer, a very old mortal computer into young mortal computers is the old mortal computer produces strings of words and the young mortal computers, if they believe him, figure out how to change the connection strengths in their brain so that they might have said the same thing. And that's extremely inefficient um as I'm demonstrating.

## 一句话能传递多少信息

<!-- T001P20 -->
**辛顿（18:16）** 一个句子大约只有100比特的信息。中等长度的句子就是这样，因此我不可能通过一句话向你传递超过100比特的信息。我最多每秒传递10比特。那么数字电脑之间能以多快的速度通信呢？顺带一提，这个过程叫“蒸馏”：你试着预测我接下来要说的词，并据此改变你脑中的连接强度。如果是从一个开放权重神经网络向另一个神经网络蒸馏，效率可以高很多。因为对于开放权重神经网络，你不必只看它预测或生成的下一个词，而可以查看全部三万二千种可能的词片段各自的概率。因此，你得到的不是三万二千种选择中的一个（也就是15比特），而是三万二千个实数——减去一个，因为我以前是教授，知道它们加起来等于1。（笑）所以，开放权重模型之间可以相当高效地进行蒸馏。

**Geoffrey Hinton (18:16)** So a sentence only has about a 100 bits of information. a medium-sized sentence and so there's no way I can communicate more than 100 bits to you with a sentence. So I'm communicating at most 10 bits a second. Now how fast can things communicate if they're digital computers. So this is called distillation by the way um where you try and predict you're trying to predict the word I'll say next and changing the connection strengths in your brain. um distillation can be a lot more efficient if you're distilling from an openw weight neural net to some other neural net because with an openw weight neural net instead of saying what word it predicted next or what word it produced next you can look at all 32,000 probabilities for all the 32,000 possible word fragments and so instead of getting one choice from 32,000 which is 15 bits you get 32,000 real numbers minus one because I used to be a professor they add to one Right. Um so you can distill from openw weight models quite efficiently

<!-- T001P21 -->
**辛顿（19:21）** 但当我们把知识蒸馏进电脑，也就是电脑拿文档做训练，只看我们在文档里接下来写了哪个词时，这种方式效率很低；我把知识传给你时也很低效。不过，如果有数字电脑，就能制造出两台行为完全相同的电脑。一台可以查看互联网的一部分，另一台查看另一部分。它们因此获得不同的经验，各自判断想怎样调整连接权重，然后把这些调整取平均。于是，每台电脑都从另一台的经验中学到了东西。假设它们有一万亿个权重，那么在平均这些调整时，它们交换的信息量大约是一万亿比特。这意味着，它们共享信息的效率并非只比我们高十倍，而是高出数十亿倍。虽然数字智能耗电更多，硬件也更难制造，但在这一点上它们强得多。实际上，你的聊天机器人知道的东西是你的数千倍。原因之一是它们在多台电脑上训练，还能共享彼此学到的东西。

**Geoffrey Hinton (19:21)** but when we distill our knowledge into the computer that is when it trains on the data it's just seeing which word we produce next in a document it's very inefficient and when I transfer knowledge to you it's very inefficient but now if you have digital computers um you can make two different ones that do exactly the same thing and so one can look at one bit of the internet another can look at another bit of the internet. So they get different experiences and each figures out how it would like to change its connection strengths and then they just average those changes. And now each one has learned from the other one's experience and if they've got say a trillion weights when they average those changes they're communicating of the order of a trillion bits. So that means it's not like they're 10 times as efficient as us. They're billions of times more efficient than us at sharing information. Um, and that means in that respect or even though they take more power and it's harder to manufacture the hardware they run on, um, they're hugely better at sharing information. And in fact, your chat bots know thousands of times more than you do. Um, and one way, one reason they do that is because they're trained on multiple computers and they can share what they learn.

<!-- T001P22 -->
**辛顿（20:38）** 要是你上大学时能选一门课，同时有999个伙伴各自去上不同的课，而且大家在上课期间不断分享各自的连接权重信息，那么等课程结束时，每个人就都知道所有课程里教了什么，那该多好。数字智能可以做到这点，我们却做不到。所以，在某个方面，它们比我们强得多。

**Geoffrey Hinton (20:38)** It would be great if you could come to university and you could do one course and you could have 999 buddies each of whom did a different course and as you were doing these courses you could keep sharing information about your connection strengths and by the time you'd finished your courses everybody would know what was in every course. That's what digital intelligences can do and we can't. So there's a respect in which they're much better than us.
