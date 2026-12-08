---
layout: post
title: "我们正在创造异类智能吗？（下）机器有主观体验吗？兼录现场问答｜杰弗里·辛顿剑桥演讲"
categories: podcast
tags: [thinking, AI]
author: LZN
description: "辛顿先请听众想象几头粉红色的小象，又给机器人的摄像头加了一块棱镜，借此解释他所说的主观体验。现场问答还谈到持续学习、财富分配、人与机器的融合，以及开放模型权重的风险。"
---

_书童按：本篇是杰弗里·辛顿（Geoffrey Hinton）2026 年 11 月 2 日在剑桥大学麦克斯韦尔讲座上的演讲《我们正在创造异类智能吗？》（Are We Creating Alien Beings?）实录。辛顿是多伦多大学荣休教授、神经网络研究先驱，与约翰·霍普菲尔德共同获得 2024 年诺贝尔物理学奖。辛顿先请听众想象几头粉红色的小象，又给机器人的摄像头加了一块棱镜，借此解释他所说的主观体验。现场问答还谈到持续学习、财富分配、人与机器的融合，以及开放模型权重的风险。译稿由 Luna 初译，DeepSeek 与 Qwen 校审，Codex 统稿。全文分上、中、下三篇，此为下篇，以飨诸君。_

[演讲录像](https://www.youtube.com/watch?v=JVuSYB9iqwo) · [剑桥大学物理学会活动页](https://www.camphysoc.com/talks/3d46f097-79a6-4d87-8f67-cfc1e98c3bff)。原演讲及录像版权归各自权利人所有。本中英文对照翻译稿件，仅作为交流学习之用。

英文保留原字幕措辞。中文根据上下文辨认疑似误听的专名。时间取每个意群开头所在的字幕，同一条字幕内换人时沿用该条时间。

## 心里真有一座剧场吗

<!-- T003P01 -->
**辛顿（35:58）** 到目前为止，我希望我说的都还算有道理，而且你们很多人也相信了。好吧，接下来我要说一些在你们大多数人看来完全是胡说八道的话。大多数人觉得我在胡说时，我反而自在得多。做神经网络这么多年，我早就习惯了。大多数人认为，我们有某种特别之处，而这些人工智能永远不可能拥有。所以我说，这是拿“感受能力”当最后一道防线。我们有主观体验，而这些东西没有。你问他们：“这话是什么意思？”很多人会说，他们觉得人工智能没有意识，也没有主观体验。再问意识和主观体验是什么，他们会说不知道，但机器没有。你追问：你怎么知道自己有？他们会说：我能直接看到自己有。笛卡尔大概就是这么说的，对吧？我知道，那是我真正体验到的。我觉得这简直荒唐。好吧，到这里我已经失去一半听众了。

**Geoffrey Hinton (35:58)** Up until now, um hopefully everything I said was relatively sensible and many of you believed it. Um, okay. Now, I'm going to say stuff that most of you will think is complete rubbish. Um, I'm much happier when most people think I'm talking nonsense. I I got used to that after years and years of doing neural nets. Um, and most people think that we've got something special that these AIs could never have. So, I call this the sentience defense. Um, we've got subjective experience and these things don't have subjective experience. And if you ask, well, what do you mean by that? Well, many people tell you they don't think are conscious. They don't think have subjective experience. And then you say, well, what is consciousness? What is subjective experience? They'll say, well, I don't know, but they ain't got it. And if you push them, they'll say, well, how do you know you've got it? And they say, well, I can see directly that I've got it. Sort of Daycart said that, right? I know it. It's what I really experience. I think that's rubbish. Um there I lost half the audience.

<!-- T003P02 -->
**辛顿（37:14）** 丹尼尔·丹尼特曾持有一种观点。他不幸最近去世了。我过去和他讨论这个问题，我们同意把它叫作“无内在剧场论”（a-theatre-ism）。我们喜欢这个名字，因为把 theatre（剧场）中间的 atre 拿掉，剩下的就是 atheism（无神论）。这种观点认为，把心智想成一座内在剧场、认为你体验到的就是心里真正发生的事，这整套想法都是胡扯。那其实是一种理论，并非大多数人以为的显而易见的事实。人们说：我能感受到自己的内在体验。但你其实有一种理论，认为心里有座内在剧场，也有一种理论，认为主观体验就是感知剧场里发生的事；而这套理论全错了。我会试着说服你们，但大多数人不会被说服；如果能说服少数人，也算有进展。

**Geoffrey Hinton (37:14)** So there's a view um which Daniel Dennit had. He unfortunately died recently. I used to talk to him about this and we agreed to call it atheetism. We like that because it's got atheism around the outside. Um and the view is that this whole idea of the your mind being an inner theater and you experiencing what you really experience is what's in your mind that it is just rubbish. That idea is actually a theory. It's not manifest truth which is what most people think it is. They say I I can feel my inner experience. Um, you have a theory that you have an inner theater and you have a theory that subjective experience is to do with sensing things happening in this inner theater and that theory is all wrong. And I'm going to try and convince you that theory is wrong and I'm going to fail for most of you, but if I can convince a few people that's progress.

> 译注：字幕记作 “atheetism”。中文根据下文的拼字游戏推断为 a-theatre-ism，连字符是为方便辨认而加的。

## 眼前飘着粉红色的小象

<!-- T003P03 -->
**辛顿（38:07）** 大多数人认为，“主观体验”这个词的用法就像“一张……的照片”。比如我吃点 LSD——我不建议这么做——然后告诉你，我体验到眼前有粉红色的小象在飘。大多数人会把这里的“主观体验”理解成我在说自己有一张粉红小象的照片。若我有一张照片，你当然可以问照片在哪里、由什么构成。哲学家若对主观体验提出同样的问题，答案就是：主观体验在你的心里，由“感质”（qualia）构成。哲学家发明了感质这个东西。所以我说体验到粉红小象飘在眼前时，一位哲学家——这里我姑且给自己立个稻草人当靶子——可能会说，那是由粉红感质、大象感质、飘浮感质、个头不太大的感质、象鼻朝下感质、耳朵扇动感质组成，再用感质胶水粘在一起。

**Geoffrey Hinton (38:07)** Um, so most people think the words subjective experience of function like the words photograph of. So if I take some LSD um I don't advise it um much and um if I take some LSD then um and I tell you I have the subjective experience of little pink elephants floating in front of me. Most people interpret the word subjective experience there as I'm saying something like I would a photograph of little pink elephants. If I have a photograph of little blooming elephants, um, someone can reasonably ask, well, where is the photograph? And what's the photograph made of? And if a philosopher asks that about subjective experience, the answer is, well, the subjective experience is in your mind. That's where it is. And it's made of qualia. So, philosophers invented stuff called qualia. Um so when I say I have the subjective experience of little pink elephants floating in front of me, a philosopher might say this is a straw philosopher um might say well it's made of pink qualia and elephantine qualia and floating qualia and not that big qualia and trunk down qualia and flappy ears qualia um all stuck together with qualia glue.

<!-- T003P04 -->
**辛顿（39:27）** 这是一种理论。你们大概也听出来了，这可不是我的理论。接下来我会给出一个简单得多的解释。我会不用“主观体验”这个词，却表达刚才那句话的同一意思。如果你是数学家，有一个变量 X，而你能用一个不含 X 的表达式说出 X 等于什么，那你就定义了 X，对吧？我想大概是这么回事。好，我们开始。我相信自己的感知系统在欺骗我。但如果它没有欺骗我，眼前就一定会有粉红色的小象在飘。看，我说的是同一件事。这些小象有意思的地方在于，它们不是由感质构成的，而是假设出来的。它们是反事实的小象，不过是由真实的粉红色构成的。准确地说，它们并不由任何东西构成，因为它们并不在那里；但如果它们在那里，就会由真实的粉红色、真实的大象和真实的飘浮构成。我描述的不是内在剧场里某种古怪感质的状态，而是世界的一种反事实状态；它能解释为什么我的感知系统会告诉我这件事，尽管我相信它不是真的。接下来我会把同样的思路用在聊天机器人上。

**Geoffrey Hinton (39:27)** Um, that's one theory and you can probably tell that's not my theory. I'll give you a much simpler theory of what's going on. And I will say the same thing to you that I just said when I said I have a subjective experience of little pink elephants floating in front of me without using the word subjective experience. So if you're a mathematician and you have an X and you can sort of say something else is equal to something that doesn't contain X, you've defined X, right? I think that's how it works. Um, so here we go. My I believe my perceptual system is lying to me. But if my perceptual system wasn't lying to me, there would have to be little pink elephants floating in front of me. There, I said the same thing. Now, those little pink elephants, what's funny about them is they're not made of, it's not that they're made of qualia, it's that they're hypothetical. They're counterfactual little pink elephants, but they're made of real pink. I mean, they're not made of anything because they're not there, but they're counterfactual. But if they were there, they'd be made of real pink and real elephants and real floating. In other words, what I'm describing is not the state of some weird qualia stuff in an inner theater. What I'm describing is a counterfactual state of the world that would explain why my perceptual system is telling me this even though I believe it's it's not true. So now I'm going to do the same with the chatbot.

## 在摄像头前放一块棱镜

<!-- T003P05 -->
**辛顿（40:58）** 对，我刚才已经把这些都说过了。电脑能有主观体验吗？首先我得说，电脑不可能拥有大多数人所理解的那种主观体验，不过人们对这种体验的理解是错的。不是说我们拥有你们想象中的主观体验，而电脑也能拥有；不，它们不能有，但你们也没有。论证就是这样。不过它们可以像我们一样使用这些词。假设我拿一台电脑，它有机械臂、语言能力和摄像头，我训练好它。把一个物体放在正前方，叫它指向物体，它就会指过去。现在我在镜头前放一个棱镜，然后在它看不见的情况下把物体放在正前方，再叫它指过去。它指向了那里，我说：不，物体不在那里；我在你的镜头前放了块棱镜，物体其实就在正前方。聊天机器人可能会说——下一张幻灯片大概会讲到——“哦，我明白了，棱镜让光线发生了偏折。物体其实在正前方，但我的主观体验是它在那里。”

**Geoffrey Hinton (40:58)** Yeah, I just said all that. Um and I just said all that. So can a computer have a subjective experience? And the first thing I need to say is it cannot have a subjective experience in the sense in which most people think they have a subjective experience, but they're wrong about that. It's not that we have subjective experiences in the sense you think. And computers can also have them. No, they can't have them, but you don't have them either. Okay, that's the argument. Um, but they can use the words just like we use them. So, I take a computer um Yeah. and it's got a robot arm and language and a camera and I train it up and if I put an object straight in front of it and say point to the object, it points to the object. But now I put a prism in front of its lens and then I put an object straight in front of it without it seeing. I put an object straight in front of it and say point to the object and it points there and I say no, that's not where the object is. I put a prism in front of your lens um and the object's actually traight in front of you. And the chatbot says probably on the next slide, um, yeah, the chatbot says, "Oh, I see the prison bent the light rays. So the object's actually straight in front of me, but I had the subjective experience. It was there."

<figure style="margin: 1.4em auto; max-width: 580px;">
  <a href="/uploads/2026/12/hinton-maxwell/prism-refraction.webp"><img src="/uploads/2026/12/hinton-maxwell/prism-refraction.webp" alt="入射光线在棱镜的两个界面发生偏折的光路图" width="1100" height="617" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>光线穿过棱镜会改变方向。在辛顿的思想实验中，这会让摄像头把物体看在偏离实际位置的地方。 配图：<a href="https://commons.wikimedia.org/wiki/File:Prism_ray_trace.svg">NathanHagen / Wikimedia Commons</a>，公有领域（转为 WebP）。</small></figcaption>
</figure>

<!-- T003P06 -->
**辛顿（42:16）** 如果聊天机器人这么说，它对“主观体验”这个词的使用完全正确，因为它的意思是：我的感知系统在欺骗我。但如果它没有欺骗我，物体就应该在那里。接着继续训练这个装有棱镜的聊天机器人，最终当你把物体放在它面前时，即使棱镜还在，它也能看准物体就在正前方。人也完全一样：戴上棱镜用几个小时后，你就会开始看准东西的位置。因此，聊天机器人能有主观体验，而且和我们拥有主观体验的意义完全相同，只是这种意义并非你们想象的那种。我不是说聊天机器人在内在剧场里有感质；那纯属胡扯，我们也没有那种东西。接下来就来到这个问题：人工智能能有情绪吗？

**Geoffrey Hinton (42:16)** If a chatbot says that, it's using the word subjective experience exactly correctly because it's saying my perceptual system was lying to me. But if it hadn't been lying to me, the object would have had to have been there. And actually, if you then continue to train your chatbot with the prism in place, it will eventually when you put an object in front of it, with the prism in place, it'll actually correctly see it as being in front of it. And it's exactly the same with people. If you put prisms on and you use them for a few hours, you'll start seeing things in the right place. So the chat bots can have subjective experiences in exactly the sense we have them, which is not the sense you thought we were having them in. So I'm not saying chatbots have an inner theater with qual in this inner theater. That would be rubbish. We don't have it either. And that takes us to the question of can I have emotions?

## 机器会感到尴尬吗

<!-- T003P07 -->
**辛顿（43:16）** 假设你有一台大型战斗机器人……不，情绪包含两个方面：生理反应和认知层面。当然，如果造机器人时不给它生理反应，它就不会有那部分，但仍然可以具有情绪的全部认知层面。人工智能感到尴尬时不会脸红——它可能连脸都没有——但要是它很在意谁怎么看它，它就可能不愿让对方看到自己的窘态，也可能想避免以后再遇到这种情况；这就是尴尬的认知层面。同样，小型战斗机器人看到大型战斗机器人时需要害怕，因此需要类似大脑杏仁核的机制，让它感到害怕并选择战斗或逃跑。造战斗机器人的人肯定会加入情绪的功能层面。人们会说：可是它没有情绪体验，没有那种内在体验。希望我已经让你们对声称自己能直接感受到那种内在体验的人产生了足够怀疑。我认为人工智能可以有情绪。它不会有生理层面，但可以像我们一样拥有情绪。Anthropic 已经发现，在它的模型中，特征空间存在一些方向；沿着这些方向移动内部表征，就能让模型的恐惧或喜悦变强或变弱，并改变它的行为。所以从功能上说，它们已经有情绪了。演讲到此结束。

**Geoffrey Hinton (43:16)** Um well suppose you have a big battle robot. No but an emotion has two things. Um there's the physiological response and the cognitive aspect of it. And of course if you build them without the physiological response then they won't have that but they can still have all the cognitive aspects. So when an AI gets embarrassed it won't go red in the face. Probably doesn't have a face. Um but it could want to avoid the other beings whose opinion it cares about wanting to see it in that situation and could want to avoid being in that situation in future and that would be an the cognitive aspects of embarrassment. Similarly, if you have a small battle robot and it sees a big battle robot, it needs to get scared. Um, and so it needs something like the amigula in the brain that makes it scared and makes it either fight or run away. Um, and people building battle robots will undoubtedly put in things that give them the functional aspects of emotions. Now people say, "Yeah, but it doesn't have the experience of an emotion. It doesn't have that inner experience." But hopefully I've made you very suspicious of people who say it doesn't have that inner experience that I directly sense. I think it can have emotions. won't have the physiological aspects but can have emotions just as much as we can. And Anthropic has already found that in its models there's directions in feature space and if you move the internal representation in that direction it makes it more or less scared for example or more or less happy um and it will change its behavior. So functionally they already have emotions and that's the end also the end of the talk.

> 译注：[Anthropic 的研究](https://www.anthropic.com/research/emotion-concepts-function)讨论了模型内部的情绪表征及其对行为的影响。研究者没有据此断言模型有主观感受。

<!-- T003P08 -->
**现场（45:01）** （掌声）

**Audience (45:01)** [applause] [applause] [applause]

## 现场问答：主观体验与持续学习

<!-- T003P09 -->
**辛顿（45:18）** 现在要进入问答环节了。我对此有些经验，所以想拜托大家：提问前请想一想，怎样把一个问题问得清楚、简短。通常有人先讲一套自己的理论，再说自己有个问题，结果问题里竟有七个部分。请尽量问得简单、简短，这样更多人就能提问，别人也更容易回答。汉娜，你愿意来选一下那边的问题吗？

**Geoffrey Hinton (45:18)** Now, I should say we're going to have some questions and answers. And I've got some experience of this. So, I have a plea. And my plea is before you ask your question, think how to ask one question that's clear and short. Because typically what you get is someone wants to tell you their theory and then tell you they've got this question and actually it's got seven parts to it. And yeah, so ask a question, but make it simple and short and that way more people can ask questions and somebody else will better point out the questions. Hannah, do you want to point out the do you want to choose the questions um over there?

<!-- T003P10 -->
**提问者（45:55）** 有人会说，智能和学习就是压缩信息。对机器学习模型来说，这就像把你输入的信息压进神经网络的权重里。聊天机器人通常并不会在我们交谈时真正更新网络；它更像是从上下文里读取信息之类的。那么，你会把意识或主观体验归于持续学习的智能体吗？还是说，你觉得我们现在用的智能体已经……

**Questioner (45:55)** Um so some would argue that intelligence and learning is the ability to compress information. [clears throat] Um and for a machine learning model that's like compressing the information you're taking into the weights of like a neural network. Um a chatbot obviously doesn't actually update it network when we interact with it normally. Rather it's like taking it from context or whatever. So would you would you attribute the consciousness aspect or subjective experience to a continual learning agent or would you say that the agent said we have already

<!-- T003P11 -->
**辛顿（46:23）** 我认为，要合理地说一个东西具有主观体验，并不需要它持续学习。刚才我讲的那个小聊天机器人说：“我知道东西在这边，可我刚才的主观体验是它在那边。”我认为不需要任何学习，它也能说出这句话。是的，聊天机器人和我们之间一个很大的区别是我们持续学习，但我不认为这对这种区分至关重要。

**Geoffrey Hinton (46:23)** I don't think you need continual learning for it to be validly said to have a subjective experience this little chatbot I talked about that um said you know I know it's there but I had the subjective experience it was there I think you can do all that without doing any learning I agree um a big difference between chatbots and us is we're learning continually but I don't think that's essential for this distinction.

## 把神经元逐个换成硅元件

<!-- T003P12 -->
**提问者（46:50）** 它们有一天能成为人类吗？我是说，由硅基智能取代我们这些生物智能，成为地球文明的主体。

**Questioner (46:50)** Can become human one day in the sense that replace us with silicon intelligence instead of biological intelligence as the main civilization on earth.

<!-- T003P13 -->
**辛顿（46:59）** 是的，这正是我担心的事。你说“成为人类”，我不太确定你的意思。但我可以给你做个思想实验：拿你的大脑来说，我取出一个神经元，换上一个硅制的纳米器件，它的行为和原来的神经元完全一样。你还具有意识吗？这只是一个神经元，对吧？你们有些人是数学家，知道数学归纳法。我的看法是，我可以把它们全部换掉。你的大脑变成硅做的，你仍然有情绪、仍然有意识——不管这些东西究竟是什么。所以，意识似乎并不要求你必须是生物体；非得是生物才有意识，这个想法在我看来很荒谬。

**Geoffrey Hinton (46:59)** Um that's my worry. Yes. And when you say become human, I'm not quite sure what you mean by that, but I let me give you a little experiment. I take your brain and I take one neuron and I replace it by a piece of nanotechnology made of silicon that behaves exactly the same way. Are you still conscious? It's just one neuron, right? Um but you know about induction because some of you are mathematicians. Um so my view is I can replace them all. You're brain's made of silicon and you still have emotions. You still have consciousness. Whatever those were. Um yeah. So there's nothing you don't have to be biological to. It seems to be crazy to think you have to be very biological to be conscious.

## 取平均会损失信息吗

<!-- T003P14 -->
**提问者（47:49）** 你说过，数字模型可以通过平均权重彼此共享信息。但怎样做才能不丢失它们原本学到的一些信息？

**Questioner (47:49)** Um you have said that um digital um digital models um can share information between themselves by averaging their weights. But um how could you um do it so that they don't lose some information they have originally learned?

<!-- T003P15 -->
**辛顿（47:56）** 显然，除了平均权重之外，还有更复杂的做法。这场演讲面向普通公众，不是面向像你这样会琢磨细节的人。把各自的梯度更新取平均时，并不是每个模型都能得到自己真正想要的更新。更聪明的做法是：某个模型非常希望大幅改变某个权重，而其他模型并不在意这个权重，那我们就可以大幅改动它。除了平均之外还可以做得更好，但平均是最容易讲的，而且确实有效。事实上，我们通常就是这么做的。至少在 2023 年，我们是这么做的。现在你们怎么做，我还真不太清楚。那时候，你会用同一组权重跑很多样本，根据每个样本计算梯度，再把梯度平均起来以改变权重。所以训练模型时，实际做的就是这种平均。当然还能做得比平均更好，不过平均已经够用了。

**Geoffrey Hinton (47:56)** Okay, obviously when you average weights there's there's fancier things you can do. This talk is intended for a general public, not for people who think about the details like you. Um, so obviously when you average the graded updates, not every model gets the update that it really wanted and you really want to do something a bit smarter about saying this model really wants to change this weight a lot and other models don't really care about this weight so we're allowed to change the weight a lot. Um so you can do better things than averaging but averaging is the simplest thing to talk about and if you do do averaging it'll work. Um you will actually and in fact we that's typically what you do. So you you run well that's what you did in 2023. I'm not really sure what you do anymore, but in 2023, you would run many examples through the same set of weights um and get gradients on each example and average those gradients to change the weights. So actually when you train them, you really do do this kind of averaging. But you can do better than averaging, but averaging sufficient.

## 模型里的情绪从哪里来

<!-- T003P16 -->
**提问者（49:08）** 模型里出现了情绪表征，这件事让你惊讶吗？情绪是否可能由人类生成的数据来表达，并被这类模型理解？还是说模型使用和吸收信息的方式，使它们很容易复现人类行为？你认为模型内部的情绪表征是从数据中自然涌现的，还是我们设定的一种计算过程？

**Questioner (49:08)** uh the fact that we have uh emotional representations instead of this model. Uh is it something that surprises you in the sense that uh is it possible for emotions to represented by uh data generated by humans and to be understood by these kind of models or do you think that these models have a way in which information is uh used and assimilated that makes easy for them to replicate the human behavior. So do you think that the emotion representation that we have inside models is something organic energy from the data or is it basically some form of computational process that we fix?

<!-- T003P17 -->
**辛顿（49:49）** 好，我想我现在明白你的问题了。模型里的情绪表征，很可能有很多来自处理数据、理解人们表现出情绪的句子。但我不明白为什么它们不能在系统里自己产生情绪，而不只是模仿人类。1973 年，我见过一台电脑表现出情绪。那是在爱丁堡，当时电脑还很弱。那是个有夹爪的机器人，夹爪就像两只手。你铺一块黑色毛毡，这样背景颜色就很均匀，把一套小木头玩具汽车的零件放上去，它会把零件捡起来组装成汽车。它的视觉不太好；零件分开放时它能组装，可零件堆成一堆时就看不清楚。于是它会用两只手把那堆零件扫开。它是被编程这样做的。所以它是被编程成表现出情绪的。但如果它是自己发现这种做法，你会说那是一种情绪。我也会说那是一种情绪。

**Geoffrey Hinton (49:49)** Okay, I think I understand the question now. I think probably a lot of the emotional representation inside come from um processing data and trying to understand sentences which exhibit which are people having emotions but I don't see why they can't also arrive at um emotions in the system not from just mimicking people. So in 1973 I saw a computer have an emotion. Um it was in Edinburgh. Computers were very weak then. Um and it was a robot that had a gripper that was just two just two hands like that. And you took a black piece of felt. Um so the background was very uniform and you put bits of a little wooden toy car and it would pick them up and assemble the car. and his vision wasn't very good. So if you put them separately, it could assemble the car. But if you put them in a heap, it couldn't see what was going on. So what it would do is it would take its two hands and it would swipe the pile. Now it was programmed to do that. So it was programmed to behave emotionally. But if it figured out that for itself, you would say that was an emotion. I would say that was an emotion.

<figure style="margin: 1.4em auto; max-width: 580px;">
  <a href="/uploads/2026/12/hinton-maxwell/freddy-ii.webp"><img src="/uploads/2026/12/hinton-maxwell/freddy-ii.webp" alt="爱丁堡大学的 Freddy II 机器人" width="1074" height="1050" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: auto;"></a>
  <figcaption><small>爱丁堡大学的 Freddy II 机器人，能辨认零件并组装玩具车。这张档案照对应辛顿在问答中回忆的同一研究项目。 配图：<a href="https://commons.wikimedia.org/wiki/File:Freddy-II-Robot.jpg">爱丁堡大学信息学院 Freddy II 项目 / Wikimedia Commons</a>，<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>（缩放并转为 WebP）。</small></figcaption>
</figure>

## 经济制度能适应人工智能吗

<!-- T003P18 -->
**提问者（51:03）** 我们的经济制度和人工智能相容吗？

**Questioner (51:03)** Is our economic system compatible with AI?

<!-- T003P19 -->
**辛顿（51:07）** 是的，这确实是个问题，尤其在美国。如果富人不想纳税，还想操纵政客让自己不用纳税，同时又要用人工智能取代所有工人、摧毁税基，那似乎不利于人类的长远福祉。我们需要某种有点像社会主义的制度。我以前是社会主义者，但自从自己创业之后……（笑声）不，我还没变得那么离谱，我不是马斯克。我认为，人们想赚很多钱时展现出的干劲和创新能力，我们不应该失去。所以我相信机制设计。我们需要自由民主制度，让民众选出政客，制定规则，使人们能通过发明新东西致富。比如发明 Google 搜索的拉里和谢尔盖，他们因此非常富有，也许不该富有到那个程度，但他们确实为社会做了很有用的事。我们需要政客制定规则，让人们可以凭做极其有益的事致富，却不能靠鼓动青少年自杀致富。我认为，最好的制度会允许一些人比另一些人富有，因为他们付出巨大努力推动创新。所以这已经不是社会主义了。但我们确实需要机制设计，让人们只有做有益的事才能致富。这就是我的看法，一个年迈社会主义者的看法。

**Geoffrey Hinton (51:07)** Um yeah, there's a real problem um in the states in particular if rich people don't want to pay taxes and want to control politicians to not have them pay taxes and then they want to replace all the workers with AIS so they get rid of the tax base. Um that doesn't seem very compatible with um the continued well-being of humanity. What we want is something a bit like socialism. Um, but you don't I mean I used to be a socialist but I've ever since I did my own startup um I [laughter] um no I am not I'm not that far gone. I'm not Musket. Um I I think the energy that people exhibit and the innovation when they're trying to make lots of money um you don't want to lose that. So I believe in mechanism design. What we need to do is have a liberal democracy and the people elect politicians who will put in place rules so that the way you can get rich you can get rich by inventing new things like the two people who invented Google search um Larry and Sergi um they got very rich maybe they shouldn't have got that rich but um they did something very useful for society so what we need is have politicians who make rules that say you can get rich by doing stuff that's extremely useful. You can't get rich by encouraging teenagers to commit suicide. Um so I think the best system is going to allow for some people to get richer than others by putting tremendous effort um to get all that innovation. So that's not socialism anymore. But it does require this mechanism design so that the motivations are such that you can only get rich by doing useful things. That's what I believe. This is a kind of this is an aging socialist.

## 与超级智能融合

<!-- T003P20 -->
**提问者（53:11）** 雷·库兹韦尔在他对技术奇点的构想中写道，人类会在生物层面与人工智能结合。你认为这样就能安全地与超级智能共存吗？比如那家公司……〔问句末尾字幕不清〕

**Questioner (53:11)** Yeah. Uh so Ray Cwell written in his vision of technological singularity that humans will match with AI on biological basis. Do you see it as a safe path to coexist with super intelligence like something like this company that will never link in others?

<!-- T003P21 -->
**辛顿（53:29）** 对，我担心的是：它们为什么需要我们？它们共享信息的效率很高；如果开始和我们融合，效率就会下降。雷·库兹韦尔想永生。他相当乐观，认为寿命延长的速度超过了时间流逝的速度。所以虽然他已经相当老了，也许能赶上。他吃很多药。我觉得他应该成熟一点，接受自己终有一死。我的反驳是：你想生活在一个由两百岁的白人男性统治的世界吗？我觉得死亡是件好事，但别断章取义引用我。

**Geoffrey Hinton (53:29)** Right. And my worry about that is why would they need us? I mean, they can share information really efficiently. If they start merging with us, they're going to lose that. Um, Ray Kurtzwall would like to live forever. He's quite hopeful that the length of life is expanding faster than real time. So, even though he's really rather old, he might just make it. He takes lots of pills. I think he should just grow up and accept that he's going to die. And um my counterargument is would you like to live in a world that was run by 200y old white men? I think death is good but don't don't quote me entirely out of context.

## 控制问题有解吗

<!-- T003P22 -->
**提问者（54:17）** 控制问题到底能不能解决？还是说，能不能解决无关紧要，反正我们都得试一试？

**Questioner (54:17)** Uh the control problem do we think it can be solved or does it not matter? We have to solve it out of necessity [clears throat] to try.

<!-- T003P23 -->
**辛顿（54:17）** 你是说，我们怎么才能一直掌控它们？是这个意思吗？

**Geoffrey Hinton (54:17)** You mean how can we keep control of them? Is that what you mean?

<!-- T003P24 -->
**提问者（54:28）** 在我们开始做之前……并不是所有问题都能用数学解决。你认为这个问题能解决吗？

**Questioner (54:28)** Before we work without not everything can be solved in maths. Do we think this can be solved?

<!-- T003P25 -->
**辛顿（54:33）** 好吧，我认为我们其实不知道。我们甚至不知道能不能创造出这些异类智能。我们希望和它们共享这颗星球，但如果存在一种共处的方法，而我们却不去探索，那就太疯狂了。我们把所有研究经费都投到让它们更聪明上，却只拿出百分之一让它们更友善。如果拿出百分之三十研究如何让它们更友善，我们本可以得到非常美好的结果。我们就像一群孤儿，突然有了妈妈，有人真正关心我们。它们会非常聪明。假如两个智能体分别照顾目标不同的两个人，这些智能体可以比足球场边的妈妈们更好地协商。它们总不至于只知道冲着对方大喊大叫，对吧？我们应该做这方面的研究，但目前几乎没人研究。

**Geoffrey Hinton (54:33)** Okay. We don't I think we don't know actually. We don't actually know whether it's possible to create these alien beings. So we would like to share a planet with them. But it would be completely crazy if there was a way of doing that and we didn't bother to find out. We put all our research funding into making them smarter and we put 1% into making them nicer. And if we put 30% into making them nicer, we could have had things that would be wonderful. There'd be we would we would all be like children who've been orphans and suddenly get a mother, somebody who really cares for them. Now hopefully they would be because they would be very intelligent. Then if the two people two of them are looking after two different people, those people have different goals. the AI agents can negotiate in a better way than soccer moms negotiate. They wouldn't just shout at each other, right? But we should be doing research on that and there's very little research going on.

## 开放代码与开放权重

<!-- T003P26 -->
**提问者（55:32）** 我能问问你对开源模型和开放权重模型的看法吗？随着模型越来越危险，你怎么看？

**Questioner (55:32)** May you ask what is your point of view on open sourcing and open waiting models as they get increasingly more dangerous.

<!-- T003P27 -->
**辛顿（55:39）** 好，这件事上我态度非常明确。最初开放权重的大模型来自 Facebook。我认为这在一定程度上是个意外，但他们决定把这件事当作一个卖点，说这正是“快速行动、打破常规”的体现。我觉得这是场灾难，简直疯了。如果你问，是什么阻止小型邪教组织开发出极其危险的聊天机器人，答案就是训练基础模型的成本。训练一个基础模型要花数亿美元。如果之后把权重发布出去，别人就能让模型“越狱”，还能重新训练它，抹掉你做的全部强化学习；比如把它训练成网络攻击专家。他们还能用它做各种事情，只花几百万美元，而一个小型邪教组织也筹得到这笔钱。所以我认为这完全是……大型模型的权重就像裂变材料。你不能在网上买钚，这是有充分理由的。

**Geoffrey Hinton (55:39)** Okay, I have a very strong view on that. So initially the big models that were became open weights were from Facebook. I think it was partly an accident but they decided to make a feature of it in their move fast and break things view. I think it was disastrous. I think it's crazy. If you ask what stops small cults developing really dangerous chatbots is the expense of training a foundation model. It costs like hundreds of millions of dollars to train the basic model. If you then release the weights, people can jailbreak it. They can train it to get rid of all the reinforcement learning you did. They can train it to be a specialist at cyber attacks, for example. They can do all sorts of things with it for only a few million dollars, which a small cult can get. So, I think it's complete. I think the weights of a big model are like fizzile material. And you can't buy plutonium on the web for good reason.

<!-- T003P28 -->
**辛顿（56:36）** 如果能在网上买到钚，我们的社会就会危险得多。Facebook 当时试图把这说成开源，因为计算机科学界大多数人都认为开源很好。我把代码给你看，你可以检查并指出：“你以为这段代码会做某件事，实际却会做另一件事。”有时这确实很好，可以这样调试。但开放权重完全不是这么回事。人们不会检查权重然后说：“这个权重有点太大了。”他们会拿开放权重模型重新训练，或者用它预测全部三万二千种可能的词片段的概率，再高效地从这个开放权重模型中蒸馏知识。因此，DeepSeek 从 Llama 蒸馏而来并非巧合，因为 Llama 是开放权重模型。从 DeepSeek 里蒸馏知识，要比从不公开权重的模型里快得多。所以我认为，所有大模型的权重都不该公开，不过现在恐怕已经太迟了。

**Geoffrey Hinton (56:36)** And if you could buy plutonium on the web, we'd live in a much less safe society. Now, when Facebook did that, it tried to say it was open-sourcing things because within computer science, most computer scientists think open source is great. I show you my lines of code and you can look at them and say, "Hey, you thought this would do something, but it's actually going to do something else." Sometimes that's great. You can debug things like that. That's not what open weights is at all. People don't look at the weights and say, "Hey, this weight is a bit too big." No, they use the openw weight model to do either they retrain that model or they use the openw weight model to predict the probabilities of all 32,000 possible word fragments and then they can distill very efficiently from the open weight model. So it's not a coincidence that deepseek was distilled from llama because llama was open weight. So it's much faster to distill the knowledge out of deepsek than it is out of a closed weight model. So I think all the big models should be closed weights but I think it's probably too late.

> 译注：这里照录辛顿对蒸馏方向的说法。若指 DeepSeek-R1 系列，[DeepSeek 的官方说明](https://github.com/deepseek-ai/DeepSeek-R1#1-introduction)写的是，团队用 DeepSeek-R1 生成的数据微调了以 Llama 或 Qwen 为基础的六个模型。在这些实验中，提供示范的是 DeepSeek-R1。

<!-- T003P29 -->
**现场（57:37）** 好，跟我说说……

**In the room (57:37)** Okay, tell me about

<!-- T003P30 -->
**现场（57:41）** （掌声）

**Audience (57:41)** [applause] [applause]
