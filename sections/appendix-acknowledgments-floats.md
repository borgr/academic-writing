---
layout: default
title: "Appendix, Acknowledgments & Floats"
permalink: /sections/appendix-acknowledgments-floats/
nav_order: 6
parent: "Sections of a Paper"
---

## Appendix

Holds supplementary details, proofs, and extra results that support the paper without crowding the main text.

#### The place for too technical details and needs for reproduction

This includes documentation, numbers, graphs, statistics etc.

#### Additional findings which are too interesting to ignore, but you will not have a separate paper for

Do note that this will likely still get ignored, as it is not communicated as clearly as the main story, and most researchers are unlikely to know it exists.

### Purpose: 

#### Serve the most professional and interested researchers

If you think of a paper as a single writing that should fit many researchers, some that want to just understand how the field is currently moving (related works), some to understand a method or a result, and few to replicate, deeply understand or scrutinize. Appendix is a tool mainly used for giving the last what they wish to gain and is too much for others.

#### Share information that is important, but is too much for the main text

#### Make it easier for the writer to cut [what needs to be cut]({{ '/writing/story/' | relative_url }}#kill-your-darlings-cut-unless-serving-the-story)

Appendices often serve an emotional role, not only a practical one. It is true, if no one reads it, it doesn’t matter, but for most researchers the sentiment of putting it out somewhere still exists.

## Acknowledgments

An optional section to thank people who were not paper authors, or (most often) grants that supported the work. In double blind papers, acknowledgments are often added only in the camera ready.

## Floating aids: Graphs, Figures, Illustrations, Tables…

See also [graphics]({{ '/graphics/' | relative_url }})

### Should be as standalone as possible

In general, people tend to jump to those aids that usually contain the most important and dense information. Thus, you want those to explain themselves even if the reader did not read your text. Theorems, graphs and the like might require some term or definition to be clear and explaining those would make them too complex. If you must, you must, it is still a part of your paper, but aim to minimize it when possible.

#### Examples:

##### Lr \| k \| model

Consider the above table headers vs.

Learning rate \| depth \| model

The latter is more easy to read, the first might be used if the table is too big, if the abbreviation is known in the field or is an obvious part of the method (e.g. k-means).

### Caption placing should be consistent and often dictated by the venue

Also note that figure and table captions are sometimes dealt with differently (under the assumption that tables are read during the reading (`[h]` here in LaTeX) and figures often stand by themselves more (`[bt]`)) and might also be clearer without any caption.

### Every figure and table (and appendix) should be referred to from the text
