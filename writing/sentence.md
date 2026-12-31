---
layout: default
title: "Sentence Level"
permalink: /writing/sentence/
nav_order: 5
parent: "Writing"
---

## Sentence 

#### Actions are more understandable as verbs, and concrete nouns as nouns

*Admittedly, this is hard to grasp at the beginning, but it is an important notion.* Most actions can be syntactically represented as a noun or a part of a noun phrase (shared representation omittance forgetfulness), and it may even be called for, but it is easier to read when those match the traditional role of a verb (share, represents, omitted, forgetting), often rephrasing the same complex sentence by replacing the roles of who is the active entity (ideally subject) what is the activity (the verb) and which is also an entity but a more passive one acting upon it.

Similarly, there is a hierarchy between nouns, one prefers nouns that can do actions as the noun, animate objects over inanimate, humans over animals and models over data, there is always some preference. E.g. the agent did the task, would be clearer than the task done by the agent.

##### The passive is not the enemy, the subject should be whoever the paragraph is about

Sometimes the character whose story the paragraph tells is the thing acted upon. In a paragraph about the task, “the task was done by the agent” keeps the task where the reader expects it; in a paragraph about the agent, “the agent did the task” does. Choose the voice that keeps the paragraph’s character in the subject, not the one that sounds more active.

##### Strong sentences let the subject perform the most important verb

In *strong* sentences, the subject is not just present but actively performing a clear, meaningful verb. This helps readers see quickly who or what is responsible for the main claim or result. 

##### Examples:

###### *On the face of it, this may seem as a contradiction to the proofs in the RLHF literature.*

On the face of it, this may seem to contradict the proofs in the RLHF literature.

Possibly even (for brevity)

On the face of it, this contradicts the proofs in the RLHF literature.

###### *These findings suggest that the effectiveness of specific prompt components is dependent on the dataset*

These findings suggest that the effectiveness of specific prompt components depends on the dataset

Or even something that makes “effectiveness” a verb as well

These findings suggest that a specific prompt component may be effective in one dataset but not another.

###### *We contribute improvements to the overall translation quality*

We *improve* the overall translation quality.   
Note how improvement is a noun, but has a feeling of an action. This is also a specific case of [minimalism]({{ '/writing/sentence/' | relative_url }}#be-precise-convey-a-clear-and-minimal-statement).

###### *To do that, we feed each prompt to all of the models and calculate a ranking of the models by their scores*

To do that, we feed each prompt to all of the models and **rank** the models by their scores

###### *The accuracy of the anchor-based evaluation is tightly linked to its performance against the other evaluated models*

An anchor produces the most accurate rankings when it is **comparable in strength** to the models it is evaluating

Note that the its also complicated the sentence, as well as the many terms

Strength Examples:

###### *While these are rare anecdotes, we see those as sparks of success that hint at the potential.*

While these are rare anecdotes, *they serve* as sparks of success that hint at the broader potential.

###### *It is important to note that there is evidence suggesting…*

The evidence suggests…

#### Be precise, convey a clear and minimal statement

##### Examples:

###### *Another trait that agents are expected to show is a manner of interacting with an environment.*

Agents are also expected to interact with the environment. (related also to [strengthening through the right actor choice]({{ '/writing/sentence/' | relative_url }}#strong-sentences-let-the-subject-perform-the-most-important-verb))

#### When there is parallelism in meaning, make it also parallel in form

Across sentences, when there is a general and a specific claim, they are easier to understand if the two sentences share the same components with the details changing. Such parallelism may include repeating keywords, making the same connections (Activities bring happy memories, specifically cooking together would welcome joyful and unforgettable moments) 

Inside a sentence, phrases may also ease reading 

##### Examples:

###### *Prompt Agreement as Evidence for Agreement of the Ground Truth*

Prompt Agreement as Evidence for Ground Truth Agreement 

###### *The agent must select a small subset from the tool catalog that typically spans hundreds to thousands of tools, where the shortlisting task can incur a substantial cost and take more than one minute to complete in multi-step long-horizon tasks.*

The agent must select a small subset from the tool catalog that typically spans hundreds to thousands of tools, where the shortlisting task can incur a substantial cost and take more than one minute to complete in multi-step long-horizon tasks.

The sentence talks about the agent (performing shortlisting) is doing x, then moves to say the shortlisting costs a lot. 

Instead, the second sentence should be along the lines of, this makes the agent slow, or costly. Or because of that the **agent** struggles with shortlisting etc. Or similarly, make the first sentence about the task. However, probably better to keep the agent as the acting object unless the focus is clearly the task. See also [noun choice discussion]({{ '/writing/sentence/' | relative_url }}#actions-are-more-understandable-as-verbs-and-concrete-nouns-as-nouns).

#### Explicit is often better than implicit

Using pronouns/coreferences (it, they, his) requires effort from the reader to resolve it and remember who we are talking about and to disambiguate. Similarly, quantifiers (many, different) often obscure rather than help. Try replacing such words with their specific names. 

Examples:   
such/given/many/various studies -> efficiency studies   
He -> Dan  
There are *different* methods to understand what knowledge they use to perform a given task through custom datasets and metrics -> *Interpretability and analysis* methods were devised to link internal knowledge to model outputs.  
“Recent advancements in Language Models (LMs) have catalyzed the creation of multiple benchmarks designed to assess their general capabilities.” **their (whose? models? benchmarks?)**

#### Link to the last paragraph or sentence (but only once)

Explicitly stating how the new sentence is connected to the ones before creates a feeling of flow (we expect what is coming). For example by words like, furthermore, instead and second. 

However, over-use of it may be tedious. *Moreover, like before*, over-use in the same sentence is often ungraceful, creating longer wait, less information and unnecessarily complex argumentation and linking structure. When possible, and that means almost always, don’t use two linkers in the same sentence.

#### Familiar concepts come first, surprises and new information come later

 to give a feeling of continuity, [reduce the mental load]({{ '/writing/sentence/' | relative_url }}#reduce-the-readers-mental-load) and surprise. When this new information is introduced, we already have all the context to understand it, and as it is new, we expect the next sentence to also talk about it (so we keep it in mind while reading the sentence if it doesn’t come). It also plays with [stress]({{ '/writing/sentence/' | relative_url }}#you-can-control-the-stress-the-emphasis) where the opening (topic) and ending (surprise) have the most attention, as they are close to a long pause and have little cognitive burden.

##### When a sentence has nothing familiar to open with, suspect the argument

If the only way to give it an opening is to invent a connection that is not in the draft, or to cut something the draft needs, you found a missing step in the reasoning. Ask what the step is instead of covering the seam with a linker (“furthermore”, “in this context”). Reordering prose is how missing science gets noticed.

##### Examples:

###### *If we want the efficient aspect to be the focus:* *Large Language Model (LLM) scaling laws predict the performance of an LLM efficiently*

More neutral emphasis:

Large Language Model (LLM) scaling laws efficiently predict the performance of an LLM

###### *Which one would better emphasize what I sterilized and which what happened?*

The petri dish was sterilized

I sterilized the petri dish

###### *Improve the following:* *Paragraph about internal representations. And then this sentence:* *Classifier-based probing is a common method for approximating information strength in the internal representations of LMs*

Instead something like:  
To approximate the strength of information within these **internal representations**, researchers commonly employ classifier-based probing.

#### You can control the stress, the emphasis.

If you want a part emphasized, beyond bold fonts, the writing can do it. By default, the sentence ending is that. So is the beginning. Both, come with near a strong pause and when the reader has little effort to keep sophisticated information for later. 

Judge a sentence against its neighbours. Two short ones in a row can tail off, so spend the short sentence on the payoff rather than on housekeeping, and let the last sentence carry enough weight to close the paragraph.

Which makes sentences that end with uninteresting words weaker. 

You can also assume control; and signal the reader that this part is stressed (here the control). 

You can also split the sentence and make a [short punchy one]({{ '/writing/paragraph/' | relative_url }}#short-statements-are-strong-especially-when-sentence-lengths-vary-which-makes-it-less-boring).

##### Examples for weak endings:

In scientific prose, the beginning and end of a sentence are where the reader "inhales" and "exhales."

**Weak:** The sensitivity of the sensors was the primary metric we focused the **optimization on.**

*The reader "lands" on the word "on," which carries no weight.*

**Strong:** We focused the optimization on the **primary metric: sensor sensitivity.**

*The "punch" is now the specific technical term.*

Ending with a verb like "occurred" or "happened" is often a missed opportunity because the reader naturally pauses at the period, expecting a "punch."

**Weak:** The rapid degradation of the protein samples during the incubation period **occurred.**

*The stress falls on "occurred," which provides no new data.*

**Strong:** During the incubation period, the protein samples **underwent rapid degradation.**

*The stress now falls on the specific result: "rapid degradation."*

Where you place the noun determines what the reader remembers as the primary focus of the sentence.

**Tool Emphasis:** The high-resolution data was gathered using **the new laser spectrometer.**

*This highlights the equipment as the most important element.*

**Result Emphasis:** Using the new laser spectrometer, we gathered **high-resolution data.**

*This highlights the quality of the information gained.*

Ending a sentence with a citation or a vague pronoun (like "it" or "there") drains the energy from your claim.

**Weak:** The hypothesis was supported by the experimental results, as shown in **Table 4.**

*The reader stops at a table reference rather than the scientific takeaway.*

**Strong:** As shown in Table 4, the experimental results **strongly supported the hypothesis.**

*The sentence ends on the most critical scientific conclusion.*

##### Examples for signaling stress not at the beginning:

One can cut the sentence so the pause is where you want it to be.

**Standard:** However, shaping group behavior is new to us and to the field

**Controlled Stress:** Shaping group behavior, however, is new to us and to the field

The colon is the most aggressive way to signal stress. It functions as a wall that stops the reader’s momentum, creates a high-tension pause, and then delivers the "payload."

**Standard:** The degradation was caused by the high acidity of the solution.

**Controlled Stress:** One factor was responsible for the sample degradation: **high solution acidity.**

*The reader is forced to wait for the explanation, increasing the "weight" of the final three words.*

You can signal what is important by first explicitly stating what *isn't*. This focuses the reader’s mental energy narrowly on your intended target.

**Standard:** We focused on the kinetic energy of the particles rather than their mass.

**Controlled Stress:** It was not the mass, but the **kinetic energy**, that dictated the outcome.

*Using the "It was not X, but Y" structure signals a deliberate choice and places the stress exactly in the center of the frame.*

An appositive (a noun phrase that renames another) allows you to pause the sentence right after a key term to define its importance, forcing the reader to linger on that specific concept.

**Standard:** This model uses a dynamic learning rate for better convergence.

**Controlled Stress:** This model utilizes a dynamic learning rate—**a critical departure from standard architectures**—to ensure convergence.

*The em-dashes (—) act as physical signals to stop and process why this specific feature matters before moving to the end of the sentence.*

#### Reduce the reader’s mental load

This is such a basic concept you can claim a lot of the other rules are just actionable ways to follow it. For example [be explicit]({{ '/writing/sentence/' | relative_url }}#explicit-is-often-better-than-implicit) or use [verbs as actions]({{ '/writing/sentence/' | relative_url }}#actions-are-more-understandable-as-verbs-and-concrete-nouns-as-nouns).

##### Shorten the distance between connected concepts

Many concepts in a sentence are connected to each other, and especially nouns to verbs and verbs to objects (also, adjectives to nouns and, adverbs to verbs). This means that when I read one of them, I need to keep it in mind and wait until the connected word appears. Reducing the distance between related concepts, or the tree depth (the X—which y that Z before N—did it) would make it easier to follow. The defect is the distance, not the length: a long sentence whose subject and verb sit together reads easily, so close the gap before you start cutting.

##### Ration the numbers

A reader carries about one number out of a paragraph, "sprinkled like pepper, not smeared like butter" ([Provost]({{ '/links/' | relative_url }})). When three compete, keep the one the argument turns on and send the rest to a table. A results section is the same rule from the other side. The table carries every number, and the prose keeps the one you want quoted back to you.

##### Reduce disambiguities

When there is more than one meaning, the reader needs to solve it in their heads by context. Simplifying it leaves them with more capacity to focus on your content. Perhaps the most common examples are referring to objects. Such coreferences and anaphors like “it”, “this”, and “those” may often refer to many entities in the past sentences, and even if not call to remembering. So use them, but sparsely.
