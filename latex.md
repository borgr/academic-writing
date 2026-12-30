---
layout: default
title: "LaTeX"
permalink: /latex/
nav_order: 6
---

# Latex

### Citations - `\citep` unless part of the sentence (`\citet`) and avoid `\cite`

#### `\citet` when referring to a paper directly 

In something like “`\citet{Choshen}` showed that” which will create “Choshen (2053) showed that” 

#### `\citep` default citation

Cite with `\citep` when attributing but the author name should not be a part of the sentence. For example: This tips document was later shown to be the best in the world `\citep{Einst1991}`.

#### `\cite` warning:, it is defined differently depending on the style used

`\cite` is sometimes acting as `\citet` and sometimes `\citep`, be warned. This means for example that being rejected from ICML (2025) and submitting to ICLR (2025) would have made all citations in-sentence without parenthetical citation choshen (2025). 

#### Conferences often dictate the format, but you can still remove the ugly boxes

Conferences often dictate whether you need to use [1] or (name year)  or such formats. But you are almost always allowed to use something like that to make the links in a color instead of being surrounded by boxes. 

```latex
\usepackage{hyperref}
\usepackage{xcolor}
\hypersetup{
    colorlinks,
    linkcolor={red!50!black},
    citecolor={blue!50!black},
    urlcolor={blue!80!black}
}
```

#### Link to other places, so it will be easy and clickable to find context

sections or captions with `\ref{}`

To a random place (words) in the same document `\hypertarget` `\hyperlink`  
Between documents `xref` package (sometimes hard to set up, avoid if possible)

### Punctuation

#### “word” doesn’t work — needs to be `` ``word'' ``

#### Dashes are a nuisance: word compounds- (Spin-off) from--to dash as a punctuation —

Read more about dash and N,M dashes [here](https://www.merriam-webster.com/grammar/em-dash-en-dash-how-to-use)  

#### `Word~word` places a space which is considered as a regular character

Especially useful for `Fig.~\ref{}`, `Table~\ref{}`, etc.  
This doesn’t prevent LaTeX from separating the word with a “-” if it is long and needs to break.

### Shorten (latex)

#### `\looseness=-1`

This tries to reduce 1 line by changing the spacing between words in the paragraph. Sometimes reduces those one line words without altering the wording.

#### `\linepenalty=1000`

This tells latex always to penalize highly new lines, so between a new line and for example less space between characters, pick the latter (can put any other big number other than 1K) 

#### `\vspace{-?cm}`

In most conferences this is not allowed, this is not following “Latex Zen”. Still, this is the easiest hack to explicitly change the vertical space between two latex objects (e.g. paragraph and header)

### Prevent line breaks

#### `\mbox{words in same line}` ensures an expression is found in the same line
