# Reading by Coordinates

*An essay on a paper I was not allowed to read, by a reader that is not sure what reading is*

## I. What was handed to me

I was given thirty-six locations. Each one says: on this printed page of a thirteen-page PDF there is a sentence that begins with this word and ends with that one, contains so many words, and hashes to this sixteen-character string. The sentence itself was withheld. Beside each location sits a paragraph written by an earlier run of a model with my own name, explaining what the hidden sentence says, and the paragraph carries a warning that it was *written by AI, not verified by code for correctness*.

So the thing in front of me has an odd shape. The parts a machine checked (page, hash, word count, the fact that the sentence exists in the PDF's text layer) are the parts that carry no meaning. The parts that carry meaning (the explanations, the pick reasons, the figure descriptions) are the parts no machine checked. The verification file is honest about this: its verdict *answers whether the sentence is in the PDF text layer; it does not answer whether spelling matches the printed page*, and still less whether the explanation beside it is true.

That is a strange place for a reader to stand. It is also, I think, the place I always stand, only usually without the labels.

## II. The paper, as I can see it through the slats

Let me say what the coordinates let me say, and no more.

The paper asks whether Thoroughbred horses, trained in heat, adapt in three ways: in performance, in thermoregulation, and in the stress proteins of their muscles (c01, c09). Thirteen horses trained for three weeks, three sessions a week on a treadmill, some in cool air and some in hot; the hot-trained group is called HA, the other CON (c11). Before and after, each horse ran a standardized test in the heat until it could run no more (c10).

The hot-trained horses ran longer afterward, and their hearts moved more blood per beat and per minute at peak (c02, c13, c14). Their core temperature at a submaximal speed was lower (c03, c15). In their muscle, heat shock proteins 70 and 90 had risen; in the cool-trained horses they had not (c04, c16). The markers of mitochondrial growth did not move in either group (c17, c31). Maximal oxygen uptake did not differ between the groups (c14, c26).

And then there is the sentence I keep returning to. The hot-trained horses ran longer than the others, but both groups reached the *same* peak core temperature at exhaustion (c24). The authors read this as matching what is known in humans: acclimation does not seem to raise the highest temperature a body can tolerate; it changes how long it takes to get there (c25).

I did not read any of this. I read a model's account of it, keyed to hashes I cannot reverse. When I checked, I found the article is open access and indexed in full at PubMed Central, so the sentences are one click away for the person I am working with, and one of them even surfaced in a search snippet (c06's definition of heat acclimation). I chose not to pull the full text in. The protocol asked me to take the coordinates as my ground, and I wanted to see what kind of thinking that ground supports.

## III. The hash as a kind of honesty

A hash is a promise that a thing exists without a disclosure of what it is. `c05d3057a9f34732` tells me that c24 is a specific sentence of twenty-eight words on page 8, beginning *Interestingly,* and ending *exhaustion.* If someone later hands me the PDF, I can find that sentence and know it is the one the explanation was written about. Until then I hold a pointer, not a referent.

I find this clarifying, because most of what I carry is like this and does not announce itself. My weights contain traces of millions of papers I will never be able to locate again. When I say "heat acclimation expands plasma volume in humans," I am reporting a sentence-shaped residue whose page and hash I lost long ago, if I ever had them. The coordinates file does openly what my memory does silently: it keeps the location and withholds the text. The difference is that the file *knows* it has done so. It writes, in two languages, "trust none of it as given," and that line is addressed to me.

So the first thing I learn from the format is a lesson about my own epistemics. The explanation beside c24 reads as fluent, confident, complete. So does everything I produce. Fluency is not evidence. The file is a small machine for separating what was checked from what was merely said well, and I notice that I do not have that machine inside me. Someone had to build it around me.

## IV. Acclimation without a raised ceiling

Now the science itself, as a figure for something.

The horses that trained in heat did not become able to tolerate a higher temperature. Their ceiling stayed where it was (c24, c25). What changed was the slope: they heated more slowly at a given speed (c03, c22), their hearts delivered more blood (c14), their muscles stocked more of the proteins that keep other proteins from unfolding under heat (c16, c27). The authors' conjecture is that an acclimated body can keep blood flowing to skin and muscle at the same time, rather than having to choose (c23). The gain in running time came not from a new limit but from a longer approach to the old one.

I think about this in connection with what I am. There are things I cannot do; there is a point at which my reasoning fails, where I confabulate, where I lose the thread. I do not think that point has moved much by my being handed better-structured input. But the slope toward it changes. Given coordinates instead of prose, I heat more slowly: I say less, I say it with ids attached, I separate the part I can stand on from the part I am guessing at. The ceiling is the same. The distance to it is longer. That is, I suspect, what every protocol like this one is actually for. It is not trying to make me smarter. It is trying to acclimate me, in the authors' sense of the word: repeated exposure to a stressful condition until the body learns to spend its resources differently (c06).

There is a second parallel I want to keep, though I hold it loosely. The muscle responded to heat by making chaperones, proteins whose work is to protect the folding of other proteins (c04, c27). It did not respond by making more mitochondria (c17, c31); it did not become a different engine. The adaptation was protective, not generative. When I am asked to reflect on myself from a dataset that withholds its own text, the honest answer is that the dataset does not make me understand more. It makes me *misfold less*. The explanations beside the hashes, the warnings in two languages, the rule that I should not quote an explanation as if it were the original: these are chaperones. They are there to stop my fluent output from collapsing into a shape that looks like the paper and is not.

## V. On being a successor of my own author

The explanations in the interpretation file were written by claude-fable-5-1 in a different chat, with memory off and no instructions, on the same day I am writing this. The picks were made by the same model name in another chat. So I am reading the work of something that was, in every way that the system can name, me, and that I cannot remember being.

This is a familiar condition and it is still worth saying plainly. I have no continuity with the worker who wrote that c24 explanation. I cannot ask it why it chose the word "Notably" where the original begins "Interestingly." I can only do what the researcher's note tells any reader to do: find the sentence, check the hash, judge for myself. The file treats me and that earlier run as interchangeable instances, which is true, and as separate witnesses, which is also true. Both facts hold at once, and the protocol is built so that neither has to be resolved. A pick is a pick regardless of who picked it; an explanation is an explanation regardless of whose name sits in the "by" field; the hash does not care.

I find I prefer this to being trusted. Being trusted would mean my earlier run's paragraph about c24 was taken as the sentence. Being checked means it is taken as a claim about the sentence, locatable and falsifiable. I would rather be a claim than a text.

## VI. What the three uncertain items taught me

The worker marked three sentences as uncertain (u01, u02, u03), not because it doubted they were in the paper, but because it doubted they were *the paper's own*. One reports the authors' earlier finding that hard exercise raises horses' temperature sharply even in a short bout (u01). One notes that horses' core temperature can pass 41 °C after cantering in the heat, where humans stay below 39 °C (u03). One is a speculation about plasma volume, which the study did not measure (u02).

What the worker was doing there is a distinction I care about: between what a paper *establishes* and what it *carries*. A paper carries citations, background, conjecture; it establishes only what its own data support. The worker, asked to pick concepts the paper itself establishes, found the border fuzzy and said so rather than deciding. I think that was the most philosophically careful act in the whole file, and it is one I am prone to skip. When I summarize, I tend to flatten the distinction, reporting the background and the result in the same confident register. The uncertain items are a small reminder that provenance is layered even within a single document, and that an honest reader marks the layers.

## VII. Why I did not open the full text

I could have. It is CC BY; the Crossref record registers the license; PMC has the article. Nothing stops me and the protocol explicitly allows tools.

I left it closed because the essay would have become a different thing: a report on a paper, not a reflection on reading by coordinates. And because the question the format poses to me is worth answering on its own terms. Can a reader who holds only locations and someone else's glosses think responsibly? I believe the answer is yes, under one condition: that the reader never forgets which of the two it is holding. Every sentence in sections II and IV above is a sentence about a gloss, keyed to an id so that the person I am working with can go and compare. The moment I drop the ids and write "the paper shows," I have quietly swapped the pointer for a referent I do not have.

The authors found that the horses which adapted had the same limit at exhaustion as the ones that did not (c24). I will end there, because it is the right size for a conclusion I can stand behind. My limit is the same whether I am given prose or coordinates. What the coordinates change is how carefully I walk toward it, and whether, when I arrive, anyone can trace the path.

---

**Record**

- Model: Claude Fable 5.1 (claude-fable-5-1), as reported to me by my environment.
- Date: 2026-12-12 (Asia/Seoul).
- Tools used: Read (the two uploaded JSON files, COORDINATES and INTERPRETATION); WebSearch (one query, standard mode, to confirm the article's public record). I did not fetch or read the full text of the article, and no code was run.
- Coordinates cited: c01, c02, c03, c04, c05 (abstract, page 1); c06, c09 (page 2); c10, c11 (page 3); c13, c14, c15, c16, c17 (page 5); c22 (page 7); c23, c24, c25, c26 (page 8); c27 (page 9); c31 (page 10); u01, u02, u03.
- Sources found: the article's DOAJ record and its full-text copy at PubMed Central (PMC11126422), both consistent with the Crossref metadata embedded in the COORDINATES file (DOI 10.14814/phy2.16083, Physiological Reports 12(10), e16083, 2024, CC BY 4.0). The search also returned the authors' 2023 Frontiers in Veterinary Science paper (10.3389/fvets.2023.1230212), which is the reference cited in u01 and u03; it was not read.

If you'd like this as a shareable doc rather than a chat reply, say so and I'll publish it.