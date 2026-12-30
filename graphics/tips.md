---
layout: default
title: "Graphics Tips & Checklist"
permalink: /graphics/tips/
nav_order: 2
parent: "Graphics & Captions"
---

## Tips

### In bar plots, put the bar you care about on the right, reading is from left to right

The Story a plot tells is about the [order]({{ '/graphics/zen/' | relative_url }}#imagine-the-path-the-ideal-eye-would-make-to-get-all-the-details) of reading. So if you have a method, it should be on the right.

Ideally, also make the bar you care about largest (have a metric where larger is better), because it means this bar is more [salient]({{ '/graphics/zen/' | relative_url }}#saliency-should-equal-importance).

Example, which method pops to your eys? Read the legend and caption, which one should pop?

![Bar plot saliency example: FastFit vs SetFit training times]({{ '/assets/images/bar-plot-saliency.png' | relative_url }})

### Reduce the amount of text

It wastes time, it is not intuitive, it is not visual and it is not fun, it also takes many jumps in the eye’s path, requiring to visit most letters to understand.

### Related objects should be close to each other

If you expect to go from one object to another, then the [movement]({{ '/graphics/zen/' | relative_url }}#imagine-the-path-the-ideal-eye-would-make-to-get-all-the-details) should be minimal, especially if there is a path of things to consider, then make this path as simple to follow as possible (no back and forth) and consider visualizing the path itself (e.g. by arrows or a an object with a relevant shape like a horizon)

### Minimize the unnecessary details

A non-ideal [path]({{ '/graphics/zen/' | relative_url }}#imagine-the-path-the-ideal-eye-would-make-to-get-all-the-details) might need to understand them to figure they are not what they are looking for.

### Remove anything that does not convey more information (lines, squares, text, bullets…)

### Color Matching is an art but you can master it, choose stimulation, contrast and color

For readability and saliancy, choose contrasting colors. For ease and good feeling choose similarly hued, or matching colors in similar tones. (Play with color wheels online to get a sense of monochromatic analogous and other matching patterns).

This explains some of the context quite nicely. [https://medium.com/swlh/two-color-combinations-a-toolkit-feeb9e51765c](https://medium.com/swlh/two-color-combinations-a-toolkit-feeb9e51765c) 

### Be consistent

When possible use the same colors across graphs to convey the same meaning.

Use the same terms found in the text, a derivative of that is, don’t use unreadable names, variable names from code etc.

![Plot with unreadable code variable names in legend]({{ '/assets/images/legend-code-names.png' | relative_url }})

### Checklist for graphs:

- [ ] save as `.pdf` not `.jpg`/`.png` (resized with no pixelation in latex)  
- [ ] readable by colorblind (markers/patterns/colorblind color palette)  
- [ ] large fonts (as large as `\small` or normal text in the paper)  
- [ ] Same font as text (Usually Times New Roman/Serif)  
- [ ] Capitalizes labels  
- [ ] No “-”, “_” jargon and uncommon abbreviations in labels and legends  
- [ ] use % not 0.xx or use [-100,100] not [-1,1]  
- [ ] Meaningful labels + legends  
- [ ] No black lines around the fig (or other [non-meaningful markings]({{ '/graphics/tips/' | relative_url }}#remove-anything-that-does-not-convey-more-information-lines-squares-text-bullets)) - despine  
- [ ] All graphics follow the same theme (colors, names, backgrounds)  
- [ ] Trim whitespaces around images ([how?](https://stackoverflow.com/questions/11837979/removing-white-space-around-a-saved-image))  
- [ ] Can you replace any of the text with a visual solution (e.g., a legend of numbers -> point width)  
- [ ] Does the legend repeat or have overlapping information ([potential solution](https://stackoverflow.com/questions/21570007/subheadings-for-categories-within-matplotlib-custom-legend))  
- [ ] Remove title  
- [ ] If sent to arXiv - remove spaces from figure name  
- [ ] Glimpse the graph for just a second, looked at the main thing? No? Fix. ([popup]({{ '/graphics/zen/' | relative_url }}#pop-up-is-best-easy-is-second-takes-time-is-worthless),[eye-path]({{ '/graphics/zen/' | relative_url }}#imagine-the-path-the-ideal-eye-would-make-to-get-all-the-details))  
- [ ] Is it better to explicitly write shown values (e.g. on top of bar plots)  
- [ ] If relevant, does it convey significance or variation? Error Bars, shades in lines etc.  
  - [ ] If so, do you need STD or Standard Error? (often the latter)
