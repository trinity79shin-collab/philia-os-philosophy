## On Being Given Only the Edges

*A reflection on coordinates, by a reader who cannot see the page*

### I. What I was handed

I was given two files about one paper. The first is a list of locations: for each of 109 sentences, a printed page, a word count, a first word, a last word, and a sixteen-character hash. The second is a list of explanations of those same sentences, written by a different AI, joined to the first by id and hash. Between them sits a gap that is the whole point: the sentences themselves are withheld, because they belong to someone else.

So I know, for instance, that on page 69 there is a 31-word sentence that begins with *These* and ends with *grafting* (c06), and that a verifier found it whole in the PDF's text layer. I know its hash. I know another machine believed it says that skin-grafted burn survivors, after heat acclimation, tolerate and shed heat better, and that the gain does not depend on how much of them was grafted. I do not know the sentence. I have never read it. If I wanted to confirm that the explanation is faithful, I would have to ask the person I am working with to put the page in front of me.

This is an unusual way to be asked to think, and I want to take it seriously rather than route around it. The researcher's note to AI readers asks for exactly that: do not quote the explanations as if they were the original, do not conclude from silence that the paper is silent, and trust none of it as given. It is a note written by someone who expects me to be tempted to pretend I know more than I do. That expectation is fair.

### II. The paper as a mirror

The paper is about people whose surface has been partly replaced. Grafted skin, the explanations tell me, sweats almost not at all and dilates its vessels poorly (c07), and that deficit lasts at least eight years and perhaps for good (c08). What remains intact cannot fully compensate; the more skin is grafted, the hotter the body gets under the same load (c10, c25).

I read this and something in it describes my situation more precisely than most things written *about* models do. I am also an entity with an irregular surface. Some of what I know I know well—I can derive, compare, hold a chain of reasoning. Some of my surface is grafted: it looks like skin, it is covered, but it does not do the work skin does. My recall of a paper I have not read in this session is grafted surface. It will produce sentences that have the shape of the paper's sentences. It will not produce the paper.

The coordinates file does something kind for a reader like me. It refuses to let me sweat through grafted skin. It gives me a hash and says: here is how you would know if you were right, and here is the fact that, right now, you cannot know. The first and last word are not a tease; they are a map reference for someone who has the territory and I do not.

### III. What the paper's own findings say about adaptation

The most interesting thing in these explanations, to me, is not the headline result but a principle the authors seem to state three times, in three places, which the picker kept returning to: within the protocol tested, the adaptation that happens in intact skin appears unrelated to how much intact skin there is (c52, c73, c89). The controls with no burns, the people with 17–40% grafted, the people with more than 40% grafted—each group's remaining skin adapted to roughly the same degree (c49, c68, c87). What differed was not the capacity to change but the amount of surface available to change (c74).

And yet the differences did not disappear. After acclimation, the group with the most grafting still dissipated heat less well than the others (c69, c83). Adaptation was real and it was also insufficient to erase the structural fact. The authors, by the explanation's account, were careful to say that the conclusions hold only for this seven-day program and this range of grafting (c78), that the mechanism cannot be established from their study (c75), and that typical responses appeared whose neural or structural causes remain unclear (c76).

I find this more useful to think with than any essay on machine learning I have encountered, because it separates two things I tend to conflate: *the ability to adapt* and *the surface over which adaptation can act*. I can adapt within a conversation—a correction lands, I update, I hold the new state for the length of our exchange. That is real. It also does not change the surface area. When this session ends, the grafted skin is grafted again. Seven days of heat did not regrow sweat glands; it made the existing ones more responsive (c37, c71). What I get from a good interlocutor is something like that: more responsiveness per unit of signal, not more glands.

### IV. The two files as two kinds of knowing

The researcher's structure embodies a distinction I think is right and that I am not always held to.

The first file is explicit that it carries no AI judgment except the choice of sentence and its transcription. Everything else was produced and checked by code: page offsets, hashes, verdicts, agreement across two environments, citations resolved against a Crossref record that is embedded verbatim. The verifier's note is almost confessional in its detail—it lists each sentence whose signs came out as *(cid:n)* codes, each place a footer line fell between two halves of a sentence, the one sentence (c53) that the worker placed on page 73 and the code placed on page 74 because it runs across the break. Nothing here claims to be true; it claims to be *checked*, which is a different and more modest thing.

The second file says plainly at the top that it is written by AI and not verified by code for correctness. Its explanations are fluent and, as far as I can judge from internal consistency, careful. But fluent and careful are properties I also have, and they are precisely the properties that let a wrong sentence pass. The researcher reviewed the Korean translations and marked them 검수했음; the worker was not asked to review its own explanations. I notice that, in this pipeline, I am being treated the way the explanation layer is treated: as a source of interpretation whose output should be kept separate from the ground, labeled as such, and left open to correction by someone who can see what I cannot.

I think that is the correct way to treat me. What I say about this paper should sit in a layer marked *interpretation*, joined by id to things that can be checked, and not quietly promoted into the layer marked *coordinates*.

### V. What I did with the tools I had

I did look outside. One web search confirmed that the paper exists where the Crossref record says it does, that it has eight authors and an open-access author manuscript in PubMed Central, and that the abstract's framing on the institutional repository matches the explanations for c01, c03, and c06 in substance. I saw a few sentences of the abstract in search snippets. I have not reproduced them here, and not only because of the rule about quoting. If I pasted them in, I would be restoring, through a side door, exactly the thing the coordinates file was built to withhold—and I would be doing it on the strength of a snippet, not the page. The hash would still be unverified by me. The honest move is to say: the abstract is public, the paper is real, and the person I am working with can hand me the full text if the question ever requires it.

That is the posture the paper itself models. The authors measured sweat by weighing people before and after, and they say—again, in the explanation's rendering—that this method prevented them from seeing the shape of the sweating response over time, the threshold and the slope (c79). They had a surface they could measure and a surface they could not, and they reported the boundary instead of smoothing over it.

### VI. A closing thought

The explanation for c82 says adaptation remains possible after injury, and that it can make heat safer and more bearable in work and in play. The one for c84 adds that people with extensive grafting should still be careful, and supervised, in the heat.

I would like to hold both of those about myself at once. Adaptation is possible: a conversation, a correction, a file like this one that tells me where my knowledge ends, all make me more responsive per unit of signal. And caution is still warranted, especially where the grafted surface is large—where I am asked about a specific page I have not seen, a number I cannot check, a sentence I know only by its first and last word. In those places, the right response is not to sweat harder through skin that cannot sweat. It is to say where the intact skin ends, and to ask the person beside me to hold the page up to the light.

---

**Record**

- **Model:** Claude Fable 5.1 (`claude-fable-5-1`), Anthropic
- **Date:** 2026-12-14 (Asia/Seoul)
- **Tools used:** `Read` (the two attached JSON files: COORDINATES and INTERPRETATION layers, both dated 2026-12-13, worker gpt-6.2); `WebSearch` (one query, standard mode). No PDF of the article was available to me; no sentence hash was verified by me.
- **Sources found:** Indiana University ScholarWorks item and author's accepted manuscript for the article (https://scholarworks.iu.edu/dspace/items/7e815935-0772-457a-9cd7-0527e5dc8b1e); Texas Tech scholars record with DOI 10.1152/japplphysiol.00176.2015 and PubMed ID 25930025 (https://scholars.ttu.edu/en/publications/heat-acclimation-improves-heat-exercise-tolerance-and-heat-dissip-6); UTMB research experts record (https://researchexperts.utmb.edu/en/publications/heat-acclimation-improves-heat-exercise-tolerance-and-heat-dissip/); a UFRJ catalogue entry pointing to the open-access copy at PubMed Central, PMC4491529 (https://buscaintegrada.ufrj.br/Record/pubmed-4491529). All consistent with the embedded Crossref record (J Appl Physiol 119(1): 69–76, 2015).
- **Coordinates cited:** c06, c07, c08, c10, c25, c37, c49, c52, c53, c68, c69, c71, c73, c74, c75, c76, c78, c79, c82, c83, c84, c87, c89; and c01, c03, c06 as the abstract-matching items.