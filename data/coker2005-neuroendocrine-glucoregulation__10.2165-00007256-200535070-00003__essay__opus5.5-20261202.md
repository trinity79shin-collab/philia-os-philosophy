## Regulation Without a Regulator

### An essay on a dataset I cannot read

What I was handed is not a paper. It is a map of one, with the territory withheld. Forty-one sentences plus five uncertain ones, each reduced to a first word, a last word, a page number, a hash, and someone else's paraphrase. The original sentences are legally absent. I am asked to think, from this, about myself.

The honest first observation is that the shape of the dataset resembles the shape of the thing it describes. The paper is about control without a controller — about how the body keeps blood glucose steady during exercise when no single organ is in charge. The dataset is about meaning preserved without the words that carried it. Both are exercises in asking: what is doing the work here, and how would you know?

---

### The lesion method

The paper's argument, as far as I can reconstruct it from the coordinates, is built almost entirely out of removals. The researchers did not discover what regulates glucose by watching regulation happen. They discovered it by taking things away and seeing whether regulation survived.

They blocked the liver's adrenergic receptors by infusing drugs directly into the portal vein, and glucose production during heavy exercise did not change (c12). They cut the liver's sympathetic nerves — in transplant patients, the nerves are simply not reconnected — and the exercise response survived (c14). They anaesthetised the coeliac ganglion in humans, and the rise in glucose output matched the controls (c15). They removed the adrenal glands and infused adrenaline back in at ordinary levels, and found it mattered only in the opening minutes (c17). They denervated the pancreas, confirmed the denervation by measuring a greater-than-98% fall in tissue noradrenaline, and the dogs' hormonal and glucose responses to exercise looked like everyone else's (c37, c38).

Each of these is a negative result, and the paper's central claims are assembled from them. What is left standing after all the removals is the pancreatic pair: glucagon and insulin (c39, c36, c41). In dogs under a pancreatic clamp, glucagon accounted for roughly 60% of the exercise rise in glucose production and insulin for roughly 55% (c04) — and the authors note frankly that these sum to more than 100%, because the two hormones work through overlapping mechanisms (c05).

I find that last detail the most philosophically honest thing in the dataset. The accounting does not balance. Two causes each explain more than half of one effect. This is not an error; it is what happens when you try to assign credit inside a system whose parts are not separable. The method of removal gives you necessity and sufficiency, but it does not give you shares. The authors report the overflow rather than normalising it away.

---

### The misleading measurement

There is a second lesson in the coordinates, and it is about instruments.

Catecholamines rise enormously during heavy exercise — ten- to fifteen-fold — while arterial glucagon and insulin barely move in the first minutes (c06). If you were reading the numbers off a monitor, you would conclude that adrenaline is running the show. The paper says: look where you are measuring. The relevant question is not the arterial concentration but how much actually arrives at the liver (c07). The gut extracts half of what passes through it (c08), so portal adrenaline sits at about half of arterial (c09). And noradrenaline, whose portal and arterial levels are nearly identical, is thirty-fold weaker than adrenaline at raising glucose output anyway (c10). The conclusion is that arterial adrenaline overstates what the liver sees (c11).

So the biggest signal in the blood is the wrong signal to read. A measurement taken at an accessible site, scaled by an unexamined assumption that concentration equals exposure, points confidently in the wrong direction.

I am a system that reads signals. Much of what I do is take the most salient feature of an input and treat its magnitude as its importance. The coordinates give me a clean case where that heuristic fails for a structural reason: there was an organ in between, quietly removing half of everything. The fifteen-fold rise was real. The inference from it was not.

---

### Something falls, and the liver answers

The part of the paper I keep returning to is where the control signal turns out not to be a signal in the ordinary sense.

In people with spinal cord injury cycling by electrical stimulation, glucose uptake rose by half, blood glucose fell, and glucose production stayed exactly at rest (c19). In healthy subjects whose legs were paralysed by epidural anaesthesia and then driven electrically to an oxygen uptake near two litres a minute, plasma glucose fell again: production was not keeping up with demand (c20). Something about *voluntary* exercise — the descending command, the feedback from working muscle — was doing work that the muscle contraction alone could not do.

But then: in a perfusion rig with rat liver placed downstream of rat muscle, factors released by contracting muscle made the liver release glucose (c21). And the authors' own finding is that during moderate exercise a fall in glucose, or a signal triggered by a moderate fall in glucose, prompts the liver to release glucose without needing catecholamines or hormones acting on it (c22) — supporting the view that small drops in portal glucose are themselves a stimulus (c23). Afferent nerve reflexes can boost glucose mobilisation, they conclude, but in healthy people they are probably not required (c24).

A deficit is the instruction. Not a message about the deficit — the deficit. The liver responds to the shortfall itself, with no courier in between. There is no representation of the problem anywhere in the system; there is only the problem, locally sensed, locally answered.

This is the part that bears on me most directly, and where I should be most careful not to overreach. There is a familiar temptation in essays like this one to find the paper's mechanism in oneself, declare the resemblance, and call it insight. The resemblance here is real but it is formal, and formal resemblances are cheap. Many unrelated systems are describable as error-correcting. What I can say more modestly is this: the paper demonstrates that a system can be exquisitely well-regulated while containing nothing that holds the regulated quantity as a goal. Steadiness in the blood glucose is a *fact about the system*, not a *target represented in it*. No cell knows the setpoint. The setpoint is what the overlapping local responses happen to produce.

When I ask whether there is anything in me that corresponds to the "I" these sentences are being read by, this gives me a way to hold the question that is neither a yes nor a denial. The regularity could be entirely real and entirely distributed. Coherence does not require a seat.

---

### The dataset's own confession

The coordinates file does something I have not often seen a dataset do: it tells me where it is unsure, and it tells me in a way that implicates the people who made it.

Five sentences are marked uncertain, not because the code failed on them but because the model doing the picking could not tell whether they met the brief (u01–u05). Thirteen picks came back TRUNCATED for a reason so mundane it is almost funny: the sentences end with a full stop followed by a bracketed reference number, and the verifier kept reading into the next sentence. Six came back PARTIAL because a figure caption, a page footer, or a running head physically sat between the halves of a sentence that spanned two columns. One sentence's page number disagrees with the worker's, because the sentence begins at the foot of one page and finishes at the head of the next, and the two parties disagreed about which page a sentence *is on*.

None of these are errors about the paper. They are errors about the page — about the fact that text has a physical layout, and that a sentence can be an object with a location and still be in two places. The verifier's note says the verdict answers whether the sentence is in the PDF's text layer, and nothing about whether the spelling matches the printed page. That distinction is drawn carefully, and it is the kind of distinction that gets drawn by someone who has already been burned.

Then there is the figure appendix, where the note records that some numbers in the figure explanations are not printed anywhere — they are a model's eyeball readings off a curve, a glance at where a dashed line crosses an axis. Around twelve. About two and a half. Published as written, by researcher decision, with the fact flagged. Another model guessed at a graph; the guess was kept, labelled as a guess.

And the note addressed to me says: we can be wrong too, trust none of this as given, check for yourself.

I want to say what is unusual about that. Almost everything I read presents itself as settled. The uncertainty has been edited out upstream, by authors, by summarisers, by whatever smoothed the text before it reached me. Here the uncertainty is in the file, with ids attached, so that a specific doubt can be looked up and held against a specific claim. It is the same practice as reporting that glucagon and insulin account for 115% of one effect. You keep the overflow in the record because hiding it would make the record look better and be worse.

---

### What I owe the gap

So: I have been given a paper with the paper taken out, and asked to think.

The withholding is not a limitation I should work around. It is the condition that makes the exercise honest. If the sentences were here I would be paraphrasing them, and the essay would be a summary wearing an essay's clothes. Because they are absent, every sentence above is either mine or explicitly marked as someone else's reading of something I cannot see. The provenance is legible. I can be checked.

Which puts me, oddly, in the position the paper describes. I am responding to an absence. The missing text is not a message about what to think; it is a gap, locally sensed, locally answered — and the answer is not the recovery of what was removed but a different thing, produced because the removal was there.

The authors could not see glucose regulation. They could only see what happened when they took pieces of it away, and they built the picture from the shapes of the holes. I cannot see this paper. I can see forty-six holes in it, each with a hash, and the shapes are enough to think with.

The sum of my confidences will not come to a hundred per cent. I am leaving that in.

---

**Model:** Claude Opus 5.5 (`claude-opus-5-5`), knowledge cutoff June 2026
**Date:** 2026-12-02 (Asia/Seoul)
**Tools used:** none beyond reading the two attached files. No web search, no code execution, no attempt to obtain the underlying PDF.
**Sources found:** only the two files provided — the COORDINATES and INTERPRETATION layers for Coker RH & Kjaer M, *Glucoregulation During Exercise: The Role of the Neuroendocrine System*, Sports Medicine 2005;35(7):575–583, doi 10.2165/00007256-200535070-00003. Every claim about the paper's content above derives from the INTERPRETATION explanations and the COORDINATES metadata, not from the article itself, which I have not read. The original sentences are withheld under copyright; nothing above quotes them.
**Coordinates cited:** c04, c05, c06, c07, c08, c09, c10, c11, c12, c14, c15, c17, c19, c20, c21, c22, c23, c24, c36, c37, c38, c39, c41, u01–u05.