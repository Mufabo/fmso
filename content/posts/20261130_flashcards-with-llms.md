---
title: "Making Flashcards with LLMs Without Losing What Makes Them Work"
date: 2026-11-30
draft: true
description: "How to use large language models to make spaced-repetition flashcards that make learning faster, help you remember longer and understand more: what the research says about retrieval practice and self-made cards, where the LLM belongs in the process, card types for understanding, prompts, Anki import and FSRS."
summary: "An LLM can turn a textbook chapter into 300 flashcards in a minute. But students who write their own cards learn more than students handed a ready-made deck. Where the model belongs in your flashcard workflow, and where it quietly does the learning for you."
tags: ["LLM", "ai", "flashcards", "spaced repetition", "anki", "learning science", "studying"]
---

Ask any LLM to "make Anki cards from this chapter" and it will produce a few hundred in under a minute. They look fine. They are mostly correct. And if you import them and start reviewing, you will probably learn less than if you had written fifty cards yourself.

That isn't a guess. In six experiments, Pan and colleagues had students learn from text passages using either flashcards they made themselves or premade flashcards covering the same material. Two days later, the students with their own cards scored better, with an estimated advantage of about d = 0.45, and in most experiments the advantage also showed up on questions that required applying the material.[^1] Writing a card forces you to decide what matters and to put it into your own words. That is learning in its own right, and a ready-made deck skips it.

So the useful question is not "how do I get an LLM to make my flashcards?" It is "which part of making flashcards should I hand over, and which part is the learning?" This post covers why flashcards work, what a good card looks like, three ways to use an LLM (one of which you should avoid), a full workflow with prompts, and how to tune it for the three things you actually care about: **speed, retention and understanding**.

## Why flashcards work

Flashcards combine two of the best-supported techniques in learning research.

**Retrieval practice.** Pulling something out of memory strengthens it far more than reading it again. In a classic experiment, students who studied a passage once and then took recall tests remembered much more a week later than students who studied it repeatedly, even though the re-readers *felt* more confident.[^2] Retrieval also helps with understanding, not just memorisation: in one study it beat building concept maps, even on questions that asked students to draw inferences.[^3]

**Spacing.** Reviews spread out over time beat the same number of reviews crammed together. A meta-analysis of more than 300 experiments found this across materials, ages and retention intervals.[^4]

A large review of ten common study techniques rated only these two, practice testing and distributed practice, as "high utility". Highlighting and re-reading came out as "low utility".[^5] Spaced-repetition software such as Anki simply automates both: it asks you to retrieve each card, and it schedules the next review just before you are likely to forget.

Two other effects matter for the LLM question:

- **The generation effect.** Information you produce yourself is remembered better than information you read.[^6] This is the most likely reason self-made cards beat premade ones.[^1]
- **Interleaving.** Mixing problem types during practice, instead of doing all of one kind in a block, improves later performance because you have to work out *which* method applies.[^7] A shuffled flashcard deck gets some of this for free.

## What a good card looks like

Most bad flashcard experiences come from bad cards, not from bad algorithms. Piotr Woźniak, the author of SuperMemo, summarised decades of experience in his "twenty rules of formulating knowledge". The most important ones are: **understand before you memorise**, and keep each card to **the minimum information** needed for one answer.[^8] Andy Matuschak's guide to writing prompts adds that a good card is:[^9]

- **Focused**: it asks about one detail.
- **Precise**: it's clear what answer is wanted.
- **Consistent**: it has the same correct answer every time.
- **Tractable**: you can usually get it right.
- **Effortful**: you have to actually retrieve something, not recognise it.

A concrete example. This is the kind of card an LLM produces by default:

> **Q:** What is a Kubernetes Service?
> **A:** A Service is an abstraction that defines a logical set of Pods and a policy by which to access them. It provides a stable IP address and DNS name, load balances traffic across Pods, and decouples clients from Pod lifecycles. Types include ClusterIP, NodePort and LoadBalancer.

It's correct, and it's useless as a card. There are five facts in the answer, so you'll "sort of" remember it every time and never know what you've actually got. Split it:

> **Q:** Why do clients talk to a Kubernetes Service instead of directly to Pods?
> **A:** Pods come and go and change IPs; the Service gives a stable IP and DNS name in front of them.

> **Q:** Which Service type is reachable only from inside the cluster?
> **A:** ClusterIP.

> **Q:** A Deployment's Pods are healthy, but its Service has no endpoints. What's the first thing to check?
> **A:** That the Service's selector matches the Pods' labels.

The first card asks *why*, the second checks a fact, and the third applies it to a situation. That mix is what gets you understanding as well as recall.

## Three ways to use an LLM

There are roughly three roles you can give the model. They are not equally good.

### 1. The dispenser: avoid

You paste a chapter and ask for cards. You get a big deck that you didn't think about. You lose the generation effect, you get cards on things you don't care about, and you have to review all of them for months. This is the fastest way to *make* cards and one of the slowest ways to *learn*, because review time is where the real cost lies. Each card you keep costs you minutes of review over its lifetime, so a deck of 300 low-value cards is a debt, not an asset.

### 2. The editor: use this most

You write rough cards yourself, in your own words, right after studying. Then the LLM critiques and rewrites them: it splits overloaded cards, sharpens vague questions, flags errors and points out important things you missed. You keep the generation effect, because the decision about what matters and the first attempt to phrase it are yours. The model does the tedious part: formatting, splitting and spotting gaps.

### 3. The tutor: use this for understanding

Before you write any cards, the LLM quizzes you on the material, asks you to explain concepts back, and pushes on the gaps. Cards come out of that conversation, specifically for the things you got wrong or couldn't explain. This takes longer than the editor mode but it's the best option for hard, conceptual material.

A fair middle ground, when you're short on time: let the model draft cards, but **rewrite every card you keep in your own words before importing it**, and delete freely. That gets back part of the generation benefit at a fraction of the effort of writing from scratch.

## A workflow that holds up

### Step 1: Learn first, card second

Read the chapter, watch the lecture, work the problems. Cards are for keeping what you've understood, not a replacement for understanding it. Woźniak puts this first among his rules for a reason.[^8] If you can't explain a concept, a card about it will just teach you to recite a sentence.

### Step 2: Write rough cards yourself

Right after a study session, write what you want to remember as questions and answers. Don't worry about format; a bulleted list of `question → answer` lines is fine. Aim for what *you* found important or surprising. Five minutes is often enough.

### Step 3: Have the LLM edit them

Give the model your rough cards, and the source text if you have it, so it can check against the source instead of its own memory. A prompt that works:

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

Two details in this prompt matter. The model is told to **keep your wording**, so your phrasing, and the memory hooks it carries, survive. And it only **names** the gaps instead of filling them, so the decision about what's worth learning stays with you. Write the cards for the gaps yourself, or ask for drafts and rewrite them.

### Step 4: Add cards for understanding

Fact cards are the easy part. For anything conceptual, ask for card types that require reasoning. This is where an LLM is genuinely good, because inventing fresh scenarios and comparisons is tedious for a person and cheap for a model:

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

The "not an example from the source text" instruction is important. If the card reuses the textbook's example, you will memorise the example instead of learning to apply the idea.

### Step 5: Verify

LLMs make confident mistakes, and a wrong card is worse than no card: spaced repetition is very good at making things stick, including errors. Grounding the model in the source text (step 3) catches most of this. For anything you can't check against a source, check it yourself before importing. A useful habit is to keep a source reference on each card (a page number or a link) so you can look things up when a card feels wrong during review.

### Step 6: Import into Anki

Ask the model to output the final cards as tab-separated text, one card per line. Anki's text importer reads header lines at the top of the file that set the separator, note type, deck and tag column, which makes imports repeatable:[^10]

```text
#separator:tab
#html:false
#notetype:Basic
#deck:Kubernetes::Networking
#tags column:3
Why do clients talk to a Service instead of directly to Pods?	Pods change IPs; the Service gives a stable IP and DNS name.	k8s services
Which Service type is reachable only from inside the cluster?	ClusterIP	k8s services
```

Use cloze deletions (`{{c1::...}}`, with the Cloze note type) sparingly.[^11] They're convenient for lists and definitions, but it's easy to guess a cloze from the surrounding sentence, which turns retrieval into recognition.

### Step 7: Review with a modern scheduler

Since version 23.10, Anki ships with FSRS, a scheduler fitted to hundreds of millions of real reviews, as an alternative to its older SM-2-based algorithm. Anki's documentation states that FSRS needs fewer reviews for the same retention.[^12] Enable it in the deck options, and once you have a few hundred reviews, let it optimise its parameters on your own history.[^13]

FSRS also lets you set a **desired retention**: the probability that you still remember a card when it comes up. The default is 0.9. Raising it means more reviews; lowering it means fewer reviews but more forgetting.[^14] That one number is your main lever for trading time against retention.

### Step 8: Maintain the deck

Cards that you keep failing ("leeches", which Anki tags automatically) are almost always badly written, not too hard. Feed them back to the model with the editor prompt and the question "why might I keep getting this wrong?". Usually the answer is that the card asks two things at once, or that two cards are confusingly similar. Rewrite, split or delete. Deleting is fine: a card that doesn't earn its review time should go.

## Tuning for speed, retention and understanding

The three goals pull in slightly different directions. Here's what to adjust for each:

| Goal | What helps | What to watch |
|---|---|---|
| **Speed** (less total time) | Fewer, sharper cards. LLM for editing and formatting. FSRS. Desired retention around 0.85–0.9. Ruthless deletion of leeches. | Generating big decks feels fast but costs months of reviews. |
| **Retention** (remember longer) | Atomic cards. Your own wording. Daily reviews, even short ones. Higher desired retention for material that really matters. | Retention above about 0.95 gets expensive fast in review load. |
| **Understanding** (use it, not just recite it) | WHY, COMPARE, APPLY, PREDICT and ERROR cards. Tutor mode before writing cards. Fresh scenarios, not textbook examples. | Cards can't replace working problems. Pair them with actual practice. |

Some honest limits. Flashcards are excellent for the vocabulary of a field: definitions, facts, commands, distinctions. That vocabulary is what lets you think about the field at all. But they don't replace doing the work. In the [self-study math degree post](/posts/20261116_self-study-math-degree/) I argue for cards for definitions and theorem statements, but not for proofs, which should be understood and reconstructed. The same goes for code, system design or anything else you learn by doing. And for long ordered lists of arbitrary items, a mnemonic like the [method of loci](/posts/20261105_method-of-loci-dark-souls/) may beat a stack of cards.

## Common mistakes

- **Importing a whole generated deck.** Hundreds of cards you never chose. This is the dispenser mode with all its costs.
- **Long answers.** If an answer needs more than two lines, it's more than one card.
- **Questions that can be answered by recognising the wording.** If you can answer from the first three words of the question, rephrase it or turn it into an APPLY card.
- **Cards without context.** "What does `-n` do?" means nothing in six months. Put the tool or topic in the question.
- **Trusting the model's facts.** Ground it in a source, or verify before importing.
- **Making cards before understanding.** You'll memorise sentences, not ideas.
- **Never deleting.** The deck should get better over time, not just bigger.

## The short version

1. Study first.
2. Write rough cards yourself, in your own words.
3. Use the LLM as an **editor**: split, sharpen, check against the source, name the gaps.
4. Use it to generate **reasoning cards** (why, compare, apply, predict, error) with fresh scenarios.
5. Verify, then import into Anki with FSRS enabled.
6. Feed leeches back to the model, and delete freely.

The model is very good at the mechanical part of flashcard writing. Keep the part that does the learning, deciding what matters and saying it in your own words, for yourself.

[^1]: [User-generated digital flashcards yield better learning than premade flashcards](https://doi.org/10.1037/mac0000083), Pan, Zung, Imundo, Zhang and Qiu, *Journal of Applied Research in Memory and Cognition*, 2023.
[^2]: [Test-Enhanced Learning: Taking Memory Tests Improves Long-Term Retention](https://doi.org/10.1111/j.1467-9280.2006.01693.x), Roediger and Karpicke, *Psychological Science*, 2006.
[^3]: [Retrieval Practice Produces More Learning than Elaborative Studying with Concept Mapping](https://doi.org/10.1126/science.1199327), Karpicke and Blunt, *Science*, 2011.
[^4]: [Distributed practice in verbal recall tasks: A review and quantitative synthesis](https://doi.org/10.1037/0033-2909.132.3.354), Cepeda, Pashler, Vul, Wixted and Rohrer, *Psychological Bulletin*, 2006.
[^5]: [Improving Students' Learning With Effective Learning Techniques](https://doi.org/10.1177/1529100612453266), Dunlosky, Rawson, Marsh, Nathan and Willingham, *Psychological Science in the Public Interest*, 2013.
[^6]: [The generation effect: Delineation of a phenomenon](https://doi.org/10.1037/0278-7393.4.6.592), Slamecka and Graf, *Journal of Experimental Psychology: Human Learning and Memory*, 1978.
[^7]: [The shuffling of mathematics problems improves learning](https://doi.org/10.1007/s11251-007-9015-8), Rohrer and Taylor, *Instructional Science*, 2007.
[^8]: [Effective learning: Twenty rules of formulating knowledge](https://www.supermemo.com/en/blog/twenty-rules-of-formulating-knowledge), Piotr Woźniak, SuperMemo.
[^9]: [How to write good prompts: using spaced repetition to create understanding](https://andymatuschak.org/prompts/), Andy Matuschak.
[^10]: [Importing text files](https://docs.ankiweb.net/importing/text-files.html), Anki Manual.
[^11]: [Cloze deletion](https://docs.ankiweb.net/editing.html#cloze-deletion), Anki Manual.
[^12]: [What spaced repetition algorithm does Anki use?](https://docs.ankiweb.net/faqs/what-spaced-repetition-algorithm), Anki Manual FAQ.
[^13]: [FSRS4Anki](https://github.com/open-spaced-repetition/fsrs4anki), open-spaced-repetition project on GitHub.
[^14]: [Deck options: FSRS and desired retention](https://docs.ankiweb.net/deck-options.html#fsrs), Anki Manual.
