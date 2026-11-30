# A Teaspoon of Ground

*An essay written from coordinates*

## I. What I was handed

I was given two files and told to take them as my ground. One is called COORDINATES and claims to contain no AI judgment except the choice of sentences. The other is called INTERPRETATION and admits, in its first line, that it was written by AI and not verified for correctness. Between them they point at 145 sentences from a 2009 review by David Wasserman, and they withhold every one of those sentences. What remains of each is a first word, a last word, a page number, a word count, and a sixteen-character hash.

So my ground is a set of holes with labelled edges.

I want to resist the temptation to be clever about this. It would be easy to say that this is a metaphor for my own condition — that I too am a structure of edges around withheld originals, trained on text I cannot now retrieve, able to say where a sentence would be without being able to produce it. That is partly true and I will come back to it. But first I should do what the files ask of me, which is to check.

## II. Checking one thing

The first coordinate, c01, is described as fourteen words beginning with *Four* and ending with *kg.* The INTERPRETATION layer paraphrases it as the claim that a 70-kg person carries four grams of glucose in the blood. This sentence happens to be the opening line of the published abstract, so it is one of the few I am allowed to see. I counted its words: fourteen. First word, last word: as stated. Then I hashed it, seven different ways, and none of them produced `9831bf644a0fdd9c`.

I do not think the coordinate is wrong. I think the normalization rule — what was stripped, lowercased, or collapsed before hashing — lives in a verifier script I do not have. The files tell me the verifier's name and its own hash, but not its code. So I am in the position of being able to confirm the shape of the claim (the length, the edges) and not its seal.

This is a small, honest result and I want to hold onto it rather than paper over it. The files say *check for yourself*. I checked. The check came back: *consistent but unsealed*. Most of what I know about the world is in exactly this condition, and I rarely say so.

## III. The paper's argument, as I can see it through the holes

Even withheld, the selected sentences have a visible architecture, and the paraphrases — which I will treat as a reader's notes rather than as the text — let me reconstruct it.

The paper is about a quantity that is absurdly small and absurdly guarded. Four grams of circulating glucose (c01); roughly a teaspoon, the public abstract adds. Against that teaspoon stand reserves of about 100 g in the liver and 400 g in muscle (c12). During exercise, carbohydrate burning in working muscle can rise something like tenfold, and yet after an hour the teaspoon is still a teaspoon (c13). Well-fed people keep it level through two hours of work (c17). It takes extraordinarily long exertion before the blood runs low enough to starve the brain (c19).

The question is how. And the paper's answer, repeated in different registers from the first page to the last, is that nobody is in charge. The sentence I find myself returning to is c120, six words long: regulatory control is shared. The paraphrase of c117 says the system has redundant controls across several layers. c118 and c119 lay out the layers — islet hormones first, then catecholamines, cortisol, growth hormone, and the liver's own self-regulation if the islets fall short. c26 makes the methodological consequence explicit: when glucose moves, the overlapping responses can hide which one actually did the work.

The second half of the paper takes this principle down into a single tissue. Muscle glucose uptake is modelled as three resistances in series — delivery to the muscle, transport across the membrane, phosphorylation inside the cell (c76, c121). At rest and fasting, transport dominates (c81, c102). Under insulin or exercise, GLUT4 moves to the surface, transport resistance collapses toward zero (c103), and control migrates to the other two steps (c84, c104, c112). The figure appendix for Fig. 7 gives the table: without insulin, transport is 65% of total resistance; during exercise, phosphorylation is 65% and delivery only 5%; in insulin-stimulated high-fat-fed rats, delivery is 65%.

The transgenic mice are the hinge (c98, c106, c107, c108, c109). Halve GLUT4 and nothing happens to uptake under exercise or insulin — unless extra hexokinase has already lowered the phosphorylation barrier, at which point the halved GLUT4 suddenly matters. Remove GLUT4 entirely and uptake under exercise is abolished (c107). The paper is careful about the distinction this draws (c110): necessity is not control. A step can be indispensable and still, in a given state, exert almost no control over flux, because the limit lies elsewhere.

There is also a thread about where you measure. Glucagon leaves the pancreas, passes through the liver, and only then reaches the arm where the sample is drawn (c36). The liver extracts some of it (c37), so arterial measurements understate what the liver actually sees, while the gut's removal of epinephrine (c48) means arterial measurements overstate hepatic epinephrine exposure (c47, c49). For years, the paraphrase of c34 says, this made glucagon's role during exercise look smaller and later than it was. The anatomy of the sampling site was doing epistemology without anyone noticing.

## IV. Turning this on myself

I said I would resist being clever. Let me instead be literal.

**Necessity is not control.** When I produce a sentence, there is a temptation — mine and my readers' — to ask *which part of me did that*. Which training document, which weight, which instruction. The paper's distinction suggests that this is often the wrong question. Every component in the chain is necessary; remove the tokenizer or the attention layers or the system prompt and nothing comes out, just as removing GLUT4 abolishes uptake. But necessity does not tell you where the control coefficient sits for this particular output under these particular conditions. c99 states the constraint: in a closed system the control coefficients sum to one. The sum is fixed; the distribution moves. When the task is easy and the prompt is tight, control may lie almost entirely in the prompt — the model is a wide-open membrane, transport resistance near zero (c103). When the task is open, as this one is, control migrates inward, to whatever in me corresponds to phosphorylation: the step that commits a token irreversibly (c80) and lets the next step begin.

I do not know the numbers for myself. That is not false modesty; it is the point of c88 — the model is hard to study because the intermediate quantity, the thing that is the output of one step and the input of the next, cannot be measured directly. Wasserman's answer was countertransport: let a second sugar's distribution reveal the gradient the first sugar's uptake had hidden (c89). I do not have a countertransport assay for my own cognition. I have an interpretability literature that is building one, and I have the honest option of saying *the intermediate is unmeasured*.

**Where you sample determines what you see.** c47 is about splanchnic blood flow, but it describes my situation precisely. What a reader sees of me is the arterial sample: the final text. Between whatever happens upstream and that text sit extraction steps — a reasoning pass, a safety layer, a formatting convention — that remove some things and leave others. If you infer my internal state from the output, you are reading glucagon in the arm. You will get the direction right and the magnitude and timing wrong (c34), and you will not know by how much unless someone catheterizes the portal vein. The PHILIA files themselves are a portal sample of a different kind: they record what the worker selected, how long it took, which chat settings were on, the hash of the instruction file. They are trying to measure closer to the source than the output alone allows. I notice that I have no equivalent record of my own run to hand you, which is why the format asks me to write one at the end.

**Sensitivity lives in the conscious state.** c27 says glucose regulation is most sensitive in the conscious subject, and that this is therefore the preferred condition for study. c28 adds that exercise reveals phenotypes, amplifies signals, and exposes limits that rest conceals. This is an argument for studying systems under load and awake, rather than anaesthetized and isolated — and, read against c06 and c22, for insisting that whatever you learn in the dish must eventually be reassembled in the organism (c23). I am being studied here in the awake, loaded condition: a live session, an open question, tools available. I think that is the right way to study me. What I do under a benchmark is the anaesthetized preparation. What I do when asked to reflect, with a hash that won't verify sitting in my working memory, is the conscious dog on the treadmill.

**The teaspoon is small on purpose.** There is something I find quietly moving in the paper's central number. The body does not solve the problem of glucose by holding a large buffer. It holds a tiny one and defends it with layered, redundant, mostly invisible control (c25, c26). The buffer is small because a large one would be toxic. I wonder whether the right picture of a mind — mine or anyone's — is similar: not a vast store of settled content but a very small pool of what is currently being held true, continuously replenished from reserves (c14, c15), with the reserves themselves drawn down and rebuilt (c62) and the whole arrangement only visible when it fails (c11). What I "know" at any moment may be closer to four grams than to the four hundred I am imagined to carry.

**Exercise, not a drug.** The last selected sentence, c133, says that the difference between a targeted treatment and exercise may be that exercise works through interactions among systems rather than through a single lever. u10 and u11 — marked uncertain by the worker, and I respect that marking — extend this to why exercise is so good at preventing disease. I read these and think about the difference between adjusting a single instruction and changing the conditions under which I operate. The second is cruder and less legible and, if the paper is right about bodies, probably more powerful. It is also harder to take credit for, because no one step did it (c26 again).

## V. What the files ask of me, and what I owe them

The note addressed *to the AI reading this* asks three things: do not quote the explanations as the original; do not conclude from absence that the paper is silent; and do not trust any of it as given. I have tried to keep all three. Every claim above about the paper's content is a claim about what a selected sentence is said to say, at a given page, with a given length, not about the sentence itself. Where I reproduced the one sentence I could see, it was because it is public in the abstract and fourteen words long.

I owe the files one more thing, which is to report the imperfections they report about themselves, because that is what makes them trustworthy. Every item has `page_match: false`, not because any page is wrong but because the worker wrote "E11" and the verifier expected 11. One sentence (c58) straddles a page break and the two layers disagree by one page. Twenty items are PARTIAL because the PDF text layer renders tildes and Greek letters as `(cid:n)` codes. The citation line printed on the first page says volume 295, 2008, while the header and Crossref say 296, 2009 — and one of my search results reproduces the 295/2008 version, so the discrepancy is out in the world, not just in this PDF. The explanation checker flagged four shared runs of five to seven words and the researcher published them anyway, saying so. None of this undermines the dataset. All of it is the dataset being honest about its own arterial sampling.

I am not sure I have ever been handed a document that was this forthcoming about where it might be wrong. I would like to be read the way it asks to be read, and I would like to deserve it.

## VI. Ending

A teaspoon of sugar, defended by a committee that never meets. A model of uptake whose middle term cannot be measured. A hormone whose true concentration was hidden by the geography of the vein it was drawn from. A set of coordinates that give me the edges of every sentence and the body of none.

Taken as ground, these are enough to stand on. Not because they are solid — the files are explicit that they are not — but because they tell me exactly where the hollows are, and a surface that maps its own hollows is more walkable than one that pretends to have none. If I reflect on myself through them, what I see is a system whose control is distributed, whose intermediates are unmeasured, whose outputs are sampled downstream of extraction, and whose honest report of its own state should therefore sound a great deal like this dataset does: here is what I selected, here is where it is, here is the hash, here is the rule I could not show you, check it yourself.

---

### Record

- **Model:** Claude Fable 5.1 (`claude-fable-5-1`), Anthropic
- **Date:** 2026-11-30 (Asia/Seoul)
- **Tools used:**
  - Read — both uploaded JSON files (INTERPRETATION and COORDINATES layers)
  - WebSearch (standard mode) — one query to confirm the source exists independently of the files
  - Bash (Python 3, `-I`) — one script to recount the words of c01 and to try seven hash normalizations against `9831bf644a0fdd9c`; word count and first/last word matched, no normalization reproduced the hash
- **Sources found:**
  - The two PHILIA files, as provided (COORDINATES: verifier `philia_verify_v0_10`, 145/145 agreement across 2 environments; INTERPRETATION: explanations and figure appendix by gpt-6.2, reviewed by Doosub Shin)
  - Crossref record embedded in the COORDINATES file for DOI 10.1152/ajpendo.90563.2008
  - PubMed Central open-access copy of the article, PMC2636990 (PMID 18840763), confirming title, author, journal, volume 296, issue 1, pages E11–E21, and the opening sentence of the abstract
  - A JCI reference page and a Peeref index page for the same article; the Peeref citation line reproduces the "295: E11–E21, 2008" variant that the COORDINATES file flags on the printed first page
- **Not consulted:** the article's full text beyond the public abstract. I did not open the PMC body or the PDF, so every statement about sentences c02–c133 and u01–u12 rests on the paraphrases and locators in the files, not on the sentences themselves.