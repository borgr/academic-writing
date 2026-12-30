---
layout: default
title: "Story Level"
permalink: /writing/story/
nav_order: 2
parent: "Writing"
---

## Story level

Clarity is a means, not a goal — the value of a text is what it changes for its readers, and a paragraph that is perfectly clear but changes nothing is a clear waste of their time.

#### Readers scan for tension, not for addition

Writers reach for “and”, “furthermore” and “moreover”. Readers of an argument look for “but”, “however”, “although”, “nonetheless”, “inconsistent” and “anomaly”, usually beside a marker of what is believed (“widely”, “commonly reported”, “accepted”). When a paragraph feels flat, check whether an “and” should have been a “but”.

#### Take the reader on a journey of understanding, not the journey you made

Almost always, the way towards a finding was not direct and involved roundabouts (stuck there? [Great watch](https://www.ted.com/talks/uri_alon_why_science_demands_a_leap_into_the_unknown?language=en) ). Those do not matter any more, neither is the chronological order of experiments you’ve made, nor including everything you tested along the way. (More on this distinction [here](https://archive.blogs.harvard.edu/groundtruth/2004/10/08/three-styles-for-writing-a-paper/))

What should you do? [Discuss only the things that teach the reader]({{ '/writing/story/' | relative_url }}#kill-your-darlings-cut-unless-serving-the-story), [add the background]({{ '/writing/story/' | relative_url }}#what-how-why-and-then-the-crux) that leads to understanding them and feel good about your way that led you here, even if others would not share it.

#### Keep one voice across the paper

A paper is read as one person talking. But written by several people that write it over several months, so the voice drifts, and the drift reads as carelessness even where every section is good alone. Four checks, all fast, all at the end.

- [ ] **One name per object.** The thing you built is a model in the intro, a network in the method and an architecture in the results. Replace the runners-up, then check the abstract and the captions, which were written apart from the text and keep the old name.  
- [ ] **One confidence level per finding.** "We show" in the abstract and "may suggest" in the discussion are one result at two strengths, and the reader believes the weaker one. Search may, might, suggests, indicates, then compare each hit against the abstract's version of the same claim.  
- [ ] **One tense.** Past for what you did, present for what the paper does and for what is true. Read the first sentence of every section in a row and the drift is obvious.  
- [ ] **One grammatical form for headings.** "Evaluating Transfer", "We Evaluate Transfer" and "Evaluation" in one table of contents. Read the contents on their own with the body hidden.

The section you enjoyed writing is the one that breaks tone, usually the analysis or the discussion, since it came last and freely, and the rhetorical questions and the "interestingly" cluster there. It happens in reverse too, where a paper is bullish for eight pages and then confesses everything in [limitations]({{ '/sections/related-work-conclusion-limitations/' | relative_url }}#limitations-section-or-in-text)).

#### Reader's attention is your most valuable asset, use it well

This principle is the basis of many tips:

* Put the most effort in the beginning where many read.

* The things you care about should grab attention (be salient)

* The things you want readers to remember should be clear early on (early abstract, early introduction, early in each sections, early in each paragraph).

You can also think about it from a different perspective. A paper is not a regular story where surprise and process are appreciated, you want the memorable information to appear as early as possible and allow people to learn what they needed (some, just need the bottom lines).

#### Find the opening by cutting

The entry above asks for the memorable thing early in the abstract, the introduction, every section

and every paragraph. This is how you find it. Cross out sentences until you reach one you cannot do

without, and that one is your opening.

The unit changes with the scale and the test does not. In a paragraph you cross out sentences, which

catches the two spent clearing the throat. In an introduction you cross out paragraphs, which catches

two openings written on different days, both fine alone. Keep the one that leads into the problem you

actually solve, even when the other is prettier. In a paper you cross out findings, which is [Kill your darlings]({{ '/writing/story/' | relative_url }}#kill-your-darlings-cut-unless-serving-the-story).

#### What, how, why and then the crux

Paper has different readers, and they have different goals. Tell them   
What did you do? So they will choose if it is worth reading.  
How did you do it? So they can reproduce or criticize.  
Why did you do it (in that way)? So they would gain insights as well  
And of course, what happened? Because you both care most about the new findings and deep knowledge gained.

#### Kill your darlings, cut unless serving the story

As an expert, you know more than anyone else. You’ve learnt many interesting things. But eventually, you want to tell the readers something they will remember, and follow. So often all kinds of **side findings should stay out of the paper** if they do not contribute to the main finding (or at least move out to an appendix). Everything in the paper should follow the purpose of telling a coherent story.

Beginners are just learning how to fill the page, where expert writers learn to cut down.

This whole tip can also be seen as: **concentrate your tale** to a very specific line of thought, usually a single finding, supported by evidence. Everything should serve this tale, if it doesn’t, then why is it here. If the tale is not convincing, you are overclaiming. And if your findings do not give this bottom line, maybe your telling the wrong story and capturing the interest of the wrong people? (who would be disappointed by the findings).

Why?

Because the readers are there due to the previous parts calling them to read the paper (e.g. title) and the audience of something else is likely just not that audience.  
Because it competes on [attention]({{ '/writing/story/' | relative_url }}#readers-attention-is-your-most-valuable-asset-use-it-well) with more relevant parts.  
Because it makes for easy reading and is the way that people consume information, and you have a strong incentive to

- #### Minor tips

##### Avoid repetitions

A good structure presents what it needs once ([motivation]({{ '/sections/introduction/' | relative_url }}#motivation) in advance, [details]({{ '/sections/experiments-results-analysis/' | relative_url }}#experimental-setup) in a separate section) and then almost never repeats it. Then, every topic is almost a standalone.  

For example, an experiment should be mostly understood and the details (e.g. what model is that?) are found somewhere else.

##### The paper happens in the present

Previous work, previous sections and previously ran experiments are in the past.

##### When many examples could fit, pick the example that would return later

There are often places where you just need to state something, but it isn’t quite critical what, e.g. state something positive on the field of study at the beginning of the paper, give an example of a use case etc.  
When you do that, this is where experts use the flexibility for priming. Don’t waste the mental fatigue of the user on understanding just a concept, pick the one you later have a graph on, lay the ground to the issue that this opens later on, or have the same example returning with variations each time.

#### Handle a difficulty, don't acknowledge it

Naming a difficulty is not handling it. "The comparison is admittedly imperfect" tells the reader you saw the problem and walked past it, which costs more than silence would. Either explain why the conclusion survives, or move it to limitations. Either way, [space should align with importance]({{ '/sections/related-work-conclusion-limitations/' | relative_url }}#space-should-align-with-the-problems-importance) holds for any caveat and not only for that section. Three sentences on a small issue make it a big one.

##### Every claim should be substantiated

In most venues (possibly unlike Science and Nature, blog, or newspaper and such more public-oriented and less scientific field-oriented) every claim should be supported. Thus, you should refrain from claiming what you can’t show, to a believable amount (this is slightly subjective). But it means every claim you make, whether it is the main claim of the paper or a side claim, should be cited, explained, or supported by new evidence (experiment or proof). 

#### Exercise:

##### These failures, frequently dismissed as minor, carry rich information about model limitations.

Need a citation, even this small example, is a claim “frequently dismissed”. Prove to the reader so they can judge for themselves or dig deeper into the claim. 

#### A paper should support all depths of reading

Some readers just try to figure if they want to read, make them already remember your finding even if they don’t.

Some readers will read, but it is only half relevant to them, so they will skim. They should be able to get it from skimming.

Most readers might care about a specific part, so they will skim, but want to understand more deeply a single part. Well, you just have to write all parts well for them 🙂

Last, some people will want to base their work on yours, they will come back for the tiniest details, make sure to be replicable and as full as possible.

Oh, and there will be a few reviewers, don’t give them a reason to criticize… Unless it is good for science, then they can criticize all they want.
