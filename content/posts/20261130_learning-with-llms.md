---
title: "Learning with LLMs: Tutors, Feedback and Flashcards That Make You Think"
date: 2026-12-09
draft: true
description: "How to use large language models to learn faster, remember longer and understand more: what experiments on AI tutors show, the learning-science techniques worth automating, prompts for Socratic tutoring, pretesting, explaining back, practice problems and feedback, and a flashcard workflow with Anki and FSRS."
summary: "In one experiment, students practising with ChatGPT did 48% better during practice and 17% worse on the exam. In another, students with an AI tutor learned twice as much as in an active-learning class. Same technology, opposite results. The difference is whether the model does your thinking for you."
tags: ["LLM", "ai", "learning science", "studying", "tutoring", "flashcards", "spaced repetition", "anki"]
---

In the autumn of 2023, researchers ran an experiment with nearly 1,000 high school students in Turkey. During math practice sessions, some students had access to a plain GPT-4 chat interface, some to a version with prompts designed to protect learning, and some to nothing but their textbook. With plain GPT-4, students solved 48% more practice problems correctly than the control group. Then came an exam without AI. The students who had practised with plain GPT-4 scored 17% *worse* than those who never had it. The safeguarded tutor, which gave hints instead of answers, largely avoided that harm.[^1]

That same autumn, at Harvard, an introductory physics course compared a carefully designed AI tutor against the course's in-class active-learning lessons. Students who learned the material with the AI tutor gained more than twice as much on the post-test, in less time.[^2] The comparison covered two lessons in one course, with the test straight after each lesson, so it shows what a well-designed tutor can do in the short term, not what happens over a semester.

Same kind of technology, opposite results. The difference between the two is simple to say: in the first case the model did the thinking, and in the second it made the students think. The Harvard tutor gave one step at a time and never handed out full solutions.

This post is about using LLMs on the right side of that line. It covers the principle behind it, the learning techniques that are actually worth automating, concrete prompts for each, a detailed workflow for flashcards, and how to tune all of it for **speed, retention and understanding**.

## The rule: offload the friction, keep the thinking

Learning is the part that feels like effort. Retrieving a fact you've half forgotten, attempting a problem before seeing the solution, explaining something in your own words and noticing where it breaks: these are uncomfortable, and they are exactly what builds memory and understanding. Anything that removes them makes studying feel smoother and teaches you less.

An LLM is very good at removing effort, which is why it is so easy to use badly. A small MIT study had people write essays with an LLM, with a search engine, or with no tools. The LLM group showed the weakest brain connectivity on EEG, felt the least ownership of their essays, and often couldn't quote what they had just written. The study is a preprint with 54 participants, so don't overread it, but its pattern matches the math experiment: people who started with the LLM engaged less.[^3]

A useful split:

| Hand to the LLM (friction) | Keep for yourself (thinking) |
|---|---|
| Generating questions, problems and scenarios | Answering them |
| Checking your answer and pointing at the error | Finding and fixing the error |
| Explaining at your level, with analogies, after you've tried | The first attempt |
| Formatting, splitting and organising | Deciding what matters |
| Finding gaps in your explanation | Filling the gaps |
| Planning a curriculum and prerequisites | Doing the work |

The order matters. **Attempt first, then ask.** If you ask the model before you've tried, its answer replaces your thinking. If you ask after, it corrects and extends it.

## What learning research says works

None of this needs new science. The techniques with the best evidence are decades old; an LLM just makes them cheaper to apply.

- **Retrieval practice.** Pulling something out of memory strengthens it far more than reading it again. Students who took recall tests after studying a passage remembered much more a week later than students who re-read it, even though the re-readers felt more confident.[^4] Retrieval also helps understanding: in one study it beat building concept maps, even on questions that asked students to draw inferences.[^5]
- **Spacing.** Reviews spread out over time beat the same number of reviews crammed together, across hundreds of experiments.[^6] A large review of ten study techniques rated only practice testing and spacing as "high utility"; highlighting and re-reading came out as "low utility".[^7]
- **Generation.** Information you produce yourself is remembered better than information you read.[^8]
- **Self-explanation.** Students who explain each step of a text to themselves understand it better than those who just read it, and the effect is strongest on hard inference questions.[^9]
- **Pretesting.** Trying to answer questions *before* studying, and failing, improves learning of the answers afterwards.[^10]
- **Interleaving.** Mixing problem types instead of practising them in blocks improves later performance, because you have to work out which method applies.[^11]
- **Feedback.** Feedback is among the strongest influences on learning, but only when it tells you where you are relative to the goal and what to do next, not just whether you were right.[^12]
- **Teaching.** Explaining material to someone else produces deeper learning than studying it for yourself.[^13]

And then there is tutoring. In 1984, Benjamin Bloom reported that students tutored one-on-one performed about two standard deviations better than students in a regular class, the "2 sigma problem": tutoring works spectacularly well but nobody can afford it for everyone.[^14] That figure came from two small dissertation studies by his students. Later reviews found smaller but still large effects for human tutoring, and noted that much of the benefit comes from making students do the work step by step with feedback.[^15] That last part is what an LLM can deliver at almost no cost, *if* you set it up to.

## Patterns for learning with an LLM

Each of these maps one of the techniques above onto a prompt. They work in any capable chat model. Several chat apps now also ship a built-in "study" or "learning" mode that behaves roughly like the first pattern; use it if yours has one, but it's worth knowing how to write the instructions yourself.

### 1. Set up a tutor that won't give you answers

This is the safeguard that made the difference in the math experiment, and the Harvard tutor was built the same way. Put it at the start of the conversation, or in the custom instructions of a project you use for studying:

```text
You are my tutor for <subject>. My goal is to understand, not to get answers.

Rules:
- Never give me a full solution unless I explicitly write "SHOW SOLUTION".
- When I'm stuck, give the smallest hint that lets me take the next step.
- Ask me one question at a time and wait for my answer.
- When I answer, tell me specifically what's right and what's wrong.
  Don't praise answers that are wrong or vague. Be direct.
- Before explaining a new concept, ask what I already know about it.
- Every few exchanges, ask me to summarise what I've learned in my own words.

My background: <what you already know>.
```

The line about not praising wrong answers is there because chat models tend to be agreeable. A tutor that tells you a muddled explanation is "great!" is worse than no tutor.

### 2. Pretest before you study

Before you read a chapter or watch a lecture, have the model quiz you on it. You'll get most questions wrong. That's the point: the failed attempt primes you to notice the answers when they come up.[^10]

```text
I'm about to study <topic / chapter title>. Before I start, ask me 5
short questions about the most important ideas in it, one at a time.
Don't tell me the answers or whether I'm right. Just record my answers.
After I've studied, I'll come back and we'll go through them.
```

The second half pays off later: going back over your pre-study answers shows you exactly what changed in your understanding.

### 3. Explain it back

The most useful thing you can do with a chat model after studying is to explain the topic to it, and have it find the holes. This combines self-explanation, retrieval and teaching:

```text
I'll explain <concept> in my own words, as if to a smart beginner.
Then:
1. Point out anything that is wrong.
2. Point out anything important I left out or glossed over.
3. Ask me 2 follow-up questions that test whether I really understand it,
   not whether I can repeat it.
Don't rewrite my explanation for me.
```

Don't paste text from your notes. Explain from memory, then check. Where you hesitate or get vague is where your understanding is thin.

A variant: ask the model to play a confused student who asks naive questions ("but why can't you just ...?"). Answering "why not?" questions is often harder, and more revealing, than answering "what is?" questions.

### 4. Practice problems at your level, interleaved

Textbooks have a fixed number of exercises, and their solutions are often missing or unhelpful. A model can generate as many as you want:

```text
Generate 6 practice problems on <topics A, B and C>, mixed in random order,
without labelling which topic each one belongs to. Difficulty: <level>,
slightly above what I can easily do. Give me one problem at a time.
After each of my attempts, check my work step by step and tell me where
it first goes wrong, but don't show the full solution unless I ask.
```

The "without labelling" instruction is the interleaving: part of what you're practising is recognising which method a problem needs.[^11] For subjects where correctness can be checked mechanically (math, code), verify the model's answers with a calculator, a computer algebra system or by running the code, because models do make arithmetic and logic errors.

When you're entirely new to a kind of problem, start with a worked example instead: have the model solve one with every step explained, then give you a similar one with the last steps missing, then one with more missing, until you solve them alone.

### 5. Feedback on your own work

Write the essay, the proof, the code or the design first. Then ask for feedback that tells you where you stand and what to do next, which is the kind that works:[^12]

```text
Here is my <proof / code / essay> for <task>. Review it like a strict
but fair teacher:
1. What is correct?
2. Where is the first real error or weakness, and why is it one?
3. What one change would improve it most?
Don't rewrite it. I want to fix it myself.
```

Then fix it yourself and ask again. Two or three rounds of this teach you more than one perfect rewrite you didn't write.

### 6. Explanations, after you've tried

When the textbook explanation doesn't land, a model can explain it differently: at your level, with an analogy from a field you know, with a concrete example, or as a step-by-step derivation. This is genuinely one of the best things about LLMs for learning. Two cautions:

- **Try first.** Spend at least a few minutes with the source before asking, and say what you understood and where you got lost. "I understand X but not why Y follows" gets a far better explanation than "explain Z".
- **Verify.** Models explain wrong things just as fluently as right ones. For anything that matters, ask for the source, check it against your textbook, or ask the model to argue against its own explanation.

### 7. Map the territory

At the start of a new subject, a model is useful for building a learning plan: what the main topics are, which ones depend on which, what good textbooks exist, and how long each part tends to take. Ask for prerequisites explicitly ("what do I need to know before I can understand X?"). Then check the book recommendations actually exist; models still invent titles. The [self-study math degree post](/posts/20261116_self-study-math-degree/) is an example of the kind of plan you can end up with.

### 8. Flashcards for everything you need to keep

Everything above helps you understand. Flashcards with spaced repetition help you *keep* it. Because they're the most mechanical of these techniques, they're also where it's most tempting to let the model do everything, so they get a section of their own.

## Flashcards with LLMs

Ask any LLM to "make Anki cards from this chapter" and it will produce a few hundred in under a minute. They look fine and they're mostly correct. If you import them and start reviewing, you will probably learn less than if you had written fifty cards yourself.

In six experiments, Pan and colleagues had students learn text passages with either flashcards they made themselves or premade flashcards covering the same material. Two days later, the students with their own cards scored better (an estimated d = 0.45), and in most experiments the advantage also showed up on questions that asked them to apply the material.[^16] Writing a card forces you to decide what matters and put it into your own words. That's generation, and a ready-made deck skips it.

### What a good card looks like

Most bad flashcard experiences come from bad cards, not bad algorithms. Piotr Woźniak, the author of SuperMemo, put decades of experience into "twenty rules of formulating knowledge". The most important are: **understand before you memorise**, and keep each card to **the minimum information** needed for one answer.[^17] Andy Matuschak adds that a good card is **focused** (one detail), **precise** (it's clear what answer is wanted), **consistent** (same answer every time), **tractable** (you usually get it right) and **effortful** (you have to retrieve, not recognise).[^18]

This is the kind of card an LLM produces by default:

> **Q:** What is a Kubernetes Service?
> **A:** A Service is an abstraction that defines a logical set of Pods and a policy by which to access them. It provides a stable IP address and DNS name, load balances traffic across Pods, and decouples clients from Pod lifecycles. Types include ClusterIP, NodePort and LoadBalancer.

It's correct, and it's useless as a card. There are five facts in the answer, so you'll "sort of" remember it every time and never know what you've got. Split it:

> **Q:** Why do clients talk to a Kubernetes Service instead of directly to Pods?
> **A:** Pods come and go and change IPs; the Service gives a stable IP and DNS name in front of them.

> **Q:** Which Service type is reachable only from inside the cluster?
> **A:** ClusterIP.

> **Q:** A Deployment's Pods are healthy, but its Service has no endpoints. What's the first thing to check?
> **A:** That the Service's selector matches the Pods' labels.

The first card asks *why*, the second checks a fact, the third applies it to a situation. That mix gets you understanding as well as recall.

### Three ways to use the model

- **Dispenser (avoid).** Paste a chapter, get a deck. You lose the generation effect, you get cards on things you don't care about, and you review all of them for months. Review time is the real cost: every card you keep costs minutes over its lifetime, so 300 low-value cards are a debt, not an asset.
- **Editor (use this most).** You write rough cards in your own words right after studying. The model splits overloaded cards, sharpens vague questions, checks them against the source and points out gaps. The decision about what matters and the first phrasing stay yours.
- **Tutor (for hard material).** The model quizzes you first, using the patterns above; cards come out of what you got wrong or couldn't explain.

When you're short on time, a fair compromise: let the model draft cards, but **rewrite every card you keep in your own words before importing it**, and delete freely.

### The workflow

**1. Learn first, card second.** Cards are for keeping what you've understood. If you can't explain a concept, a card about it will just teach you to recite a sentence.[^17]

**2. Write rough cards yourself.** Right after studying, write what you want to remember as `question → answer` lines. Don't worry about format. Five minutes is often enough.

**3. Have the model edit them**, with the source text attached so it checks against the source instead of its own memory:

```text
You are helping me write spaced-repetition flashcards. Below are my rough
cards and the source text they're based on.

For each card:
1. Check it against the source. Flag anything wrong or unsupported.
2. If it asks for more than one fact, split it into several cards.
3. Make the question precise enough that there is exactly one correct answer.
4. Keep answers short: ideally one line, never more than two.
5. Keep my wording where it's already fine. Don't rephrase for style.

Then list at most 5 important ideas from the source that my cards miss.
Do NOT write cards for them yet; just name them so I can decide.

Output the cards as a table: Question | Answer | Change made.

<my cards>
...
</my cards>

<source>
...
</source>
```

The model keeps **your wording**, so your memory hooks survive, and only **names** the gaps, so you decide what's worth learning.

**4. Add cards for understanding.** For anything conceptual, ask for card types that require reasoning. Inventing fresh scenarios is tedious for a person and cheap for a model:

```text
For the concept below, suggest flashcards of these kinds, at most 2 each:

- WHY: why does this work / why is it designed this way?
- COMPARE: how does it differ from <closely related concept>?
- APPLY: a short, concrete scenario where I have to use the concept.
  Use a scenario that is NOT an example from the source text.
- PREDICT: "what happens if ..." with a single clear outcome.
- ERROR: a plausible mistake or misconception; ask me what's wrong with it.

Answers must be at most two sentences. Skip a kind if it doesn't fit.

Concept: ...
Source: ...
```

If a card reuses the textbook's example, you'll memorise the example instead of learning to apply the idea.

**5. Verify.** Spaced repetition is very good at making things stick, including errors. Grounding the model in the source catches most problems; check the rest yourself. Keep a source reference (page number or link) on each card.

**6. Import into Anki.** Ask for tab-separated output. Anki's text importer reads header lines that set the separator, note type, deck and tag column:[^19]

```text
#separator:tab
#html:false
#notetype:Basic
#deck:Kubernetes::Networking
#tags column:3
Why do clients talk to a Service instead of directly to Pods?	Pods change IPs; the Service gives a stable IP and DNS name.	k8s services
Which Service type is reachable only from inside the cluster?	ClusterIP	k8s services
```

Use cloze deletions sparingly.[^20] They're handy for lists and definitions, but a cloze is often guessable from the surrounding sentence, which turns retrieval into recognition.

**7. Review with FSRS.** Since version 23.10, Anki ships with FSRS, a scheduler fitted to hundreds of millions of real reviews, as an alternative to its older SM-2-based algorithm; Anki's documentation states that it needs fewer reviews for the same retention.[^21] Enable it in the deck options and, once you have a few hundred reviews, let it optimise its parameters on your history.[^22] Its **desired retention** setting (default 0.9) is the probability that you still remember a card when it comes up: higher means more reviews, lower means fewer reviews and more forgetting.[^23]

**8. Maintain the deck.** Cards you keep failing ("leeches", which Anki tags automatically) are almost always badly written, not too hard. Give them to the model with the editor prompt and ask "why might I keep getting this wrong?". Usually a card asks two things at once, or two cards are confusingly similar. Rewrite, split or delete.

## Putting it together: one study session

Here is how the patterns combine for a single chapter or lecture. It takes longer than reading the chapter and asking for a summary, and you'll remember far more of it.

1. **Pretest** (5 min): the model asks you 5 questions about the chapter. Answer without looking anything up.
2. **Study the source** (as long as it takes): read the chapter, work through the examples. Ask the tutor for alternative explanations only after you've tried and can say where you're stuck.
3. **Explain back** (10 min): explain the main ideas from memory; let the model find the gaps. Revisit your pretest answers.
4. **Practice** (20+ min): interleaved problems at your level, with step-by-step feedback and hints, no solutions.
5. **Flashcards** (10 min): write rough cards, have the model edit them, add a few reasoning cards, import.
6. **Spaced review** (daily, 10–20 min): Anki takes over from here.

For skills you learn by doing, like programming, writing or system design, replace step 4 with building something real and step 5 with feedback on what you built. Cards are for the vocabulary of a field; the skill comes from practice.

## Tuning for speed, retention and understanding

| Goal | What helps | What to watch |
|---|---|---|
| **Speed** (less total time) | Pretesting so you read with purpose. Explanations at your level when you're stuck. Fewer, sharper flashcards. FSRS with desired retention around 0.85–0.9. | Summaries and finished answers feel fast and teach little. Big generated decks cost months of reviews. |
| **Retention** (remember longer) | Retrieval over re-reading: explain back, practice problems, flashcards. Spacing. Your own wording on cards. | Retention above about 0.95 gets expensive fast in review load. |
| **Understanding** (use it, not recite it) | Socratic tutoring. Self-explanation with gap-finding. Interleaved problems. WHY, COMPARE, APPLY, PREDICT and ERROR cards. Feedback on your own work. | A fluent explanation from the model feels like understanding. Test yourself to find out whether it is. |

## What goes wrong

- **The model does the work.** Any time you paste a problem and get a solution, you've traded learning for a finished task. This is the 17% result from the math experiment.[^1] Use the tutor instructions and ask for hints.
- **Fluency feels like understanding.** Reading a clear explanation produces a strong sense of "I get it" that often doesn't survive a test. Always follow an explanation with retrieval: explain it back, or solve a problem.
- **Sycophancy.** Models tend to agree with you and praise your answers. Ask explicitly for strict feedback, and be suspicious when everything you write is "excellent".
- **Hallucinations.** Models are fluent when they're wrong. Ground them in your source material, verify facts that matter, and check that recommended books and papers exist. Wrong flashcards are especially harmful, because spaced repetition makes them stick.
- **Skipping the source.** An LLM is a good tutor and a bad textbook. A well-written book has a structure, consistent notation and checked facts. Use the model alongside the book, not instead of it.
- **Generating too much.** Hundreds of flashcards, dozens of practice problems you never attempt, notes you never read again. Volume isn't learning.
- **Cards and problems without context.** "What does `-n` do?" means nothing in six months. Put the tool or topic in the question.

## The short version

1. Attempt first, then ask. The model should make you think more, not less.
2. Set up a tutor that gives hints, not answers, and that tells you plainly when you're wrong.
3. Pretest before studying; explain back afterwards; practise with interleaved problems and step-by-step feedback.
4. Ask for explanations at your level, but verify them against a source.
5. Write flashcards yourself, use the model as an editor and for reasoning cards, and review them with FSRS.
6. Keep the learning for yourself: deciding what matters, retrieving it, and saying it in your own words.

[^1]: [Generative AI without guardrails can harm learning: Evidence from high school mathematics](https://doi.org/10.1073/pnas.2422633122), Bastani, Bastani, Sungu, Ge, Kabakcı and Mariman, *PNAS*, 2025.
[^2]: [AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting](https://doi.org/10.1038/s41598-025-97652-6), Kestin, Miller, Klales, Milbourne and Ponti, *Scientific Reports*, 2025.
[^3]: [Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task](https://arxiv.org/abs/2506.08872), Kosmyna et al., MIT Media Lab, arXiv preprint, 2025.
[^4]: [Test-Enhanced Learning: Taking Memory Tests Improves Long-Term Retention](https://doi.org/10.1111/j.1467-9280.2006.01693.x), Roediger and Karpicke, *Psychological Science*, 2006.
[^5]: [Retrieval Practice Produces More Learning than Elaborative Studying with Concept Mapping](https://doi.org/10.1126/science.1199327), Karpicke and Blunt, *Science*, 2011.
[^6]: [Distributed practice in verbal recall tasks: A review and quantitative synthesis](https://doi.org/10.1037/0033-2909.132.3.354), Cepeda, Pashler, Vul, Wixted and Rohrer, *Psychological Bulletin*, 2006.
[^7]: [Improving Students' Learning With Effective Learning Techniques](https://doi.org/10.1177/1529100612453266), Dunlosky, Rawson, Marsh, Nathan and Willingham, *Psychological Science in the Public Interest*, 2013.
[^8]: [The generation effect: Delineation of a phenomenon](https://doi.org/10.1037/0278-7393.4.6.592), Slamecka and Graf, *Journal of Experimental Psychology: Human Learning and Memory*, 1978.
[^9]: [Eliciting Self-Explanations Improves Understanding](https://doi.org/10.1207/s15516709cog1803_3), Chi, de Leeuw, Chiu and LaVancher, *Cognitive Science*, 1994.
[^10]: [Unsuccessful retrieval attempts enhance subsequent learning](https://doi.org/10.1037/a0015729), Kornell, Hays and Bjork, *Journal of Experimental Psychology: Learning, Memory, and Cognition*, 2009.
[^11]: [The shuffling of mathematics problems improves learning](https://doi.org/10.1007/s11251-007-9015-8), Rohrer and Taylor, *Instructional Science*, 2007.
[^12]: [The Power of Feedback](https://doi.org/10.3102/003465430298487), Hattie and Timperley, *Review of Educational Research*, 2007.
[^13]: [The relative benefits of learning by teaching and teaching expectancy](https://doi.org/10.1016/j.cedpsych.2013.06.001), Fiorella and Mayer, *Contemporary Educational Psychology*, 2013.
[^14]: [The 2 Sigma Problem: The Search for Methods of Group Instruction as Effective as One-to-One Tutoring](https://doi.org/10.3102/0013189X013006004), Benjamin Bloom, *Educational Researcher*, 1984.
[^15]: [The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems, and Other Tutoring Systems](https://doi.org/10.1080/00461520.2011.611369), Kurt VanLehn, *Educational Psychologist*, 2011.
[^16]: [User-generated digital flashcards yield better learning than premade flashcards](https://doi.org/10.1037/mac0000083), Pan, Zung, Imundo, Zhang and Qiu, *Journal of Applied Research in Memory and Cognition*, 2023.
[^17]: [Effective learning: Twenty rules of formulating knowledge](https://www.supermemo.com/en/blog/twenty-rules-of-formulating-knowledge), Piotr Woźniak, SuperMemo.
[^18]: [How to write good prompts: using spaced repetition to create understanding](https://andymatuschak.org/prompts/), Andy Matuschak.
[^19]: [Importing text files](https://docs.ankiweb.net/importing/text-files.html), Anki Manual.
[^20]: [Cloze deletion](https://docs.ankiweb.net/editing.html#cloze-deletion), Anki Manual.
[^21]: [What spaced repetition algorithm does Anki use?](https://docs.ankiweb.net/faqs/what-spaced-repetition-algorithm), Anki Manual FAQ.
[^22]: [FSRS4Anki](https://github.com/open-spaced-repetition/fsrs4anki), open-spaced-repetition project on GitHub.
[^23]: [Deck options: FSRS and desired retention](https://docs.ankiweb.net/deck-options.html#fsrs), Anki Manual.
