## Canonical Name
**Copy Suppression Head**  
(also: *copy inhibitor head*, *negative-attention head*, *suppression head*)

---

## Summary
A **Copy Suppression Head** reduces the probability of copying an entity or token that appears in context but should *not* be repeated in the model’s output.  
It prevents irrelevant, stale, or misleading entities from being surfaced, especially when they are syntactically salient but semantically incorrect.  
Its defining characteristic is targeted inhibitory updates that push the model away from repeating the wrong token.

---

## Functional Description
A Copy Suppression Head identifies tokens that are likely to be incorrectly copied—typically recently mentioned names, repeated words, or prominent entities—and suppresses their logit contribution. It works by attending to these distractor tokens and writing negative-direction vectors into the residual stream, counteracting the model’s natural tendency to copy high-salience contextual items. This prevents failures such as repeating the wrong name, duplicating irrelevant content, or echoing text fragments that are no longer logically appropriate.

Key operations include:
- **Distractor detection:** identifies high-salience tokens that should not be copied.  
- **Negative logit steering:** writes inhibitory signals targeting these words’ embeddings.  
- **Error avoidance:** reduces repetition errors and misaligned name copying.  
- **Coordination with entity-tracking:** ensures state-relevant entities are preserved while irrelevant ones are suppressed.

Copy Suppression Heads often complement Name-Mover and S-Inhibition Heads in disambiguation-heavy contexts.

---

## Attention Pattern
Typical behavior:

- selective attention to tokens that are not the correct answer but are strong distractors  
- one or more sharp peaks on tokens the model must *avoid* repeating  
- residual updates with negative or neutralizing directional components  
- complementary patterns to heads that amplify correct entities or facts

---

## Typical Depth Range
Copy Suppression Heads are mainly found in:

- [[Depth Model/Early]] → [[Depth Model/Middle]]

with particularly strong versions appearing in later layers for IOI-style disambiguation.

---

## Behavioral Examples

### Example 1: Avoiding repetition of a distractor entity

**Input:**  
*Alice gave Bob a gift. Later, she thanked*

**Behavior:**  
The head attends to *Alice* (the distracting subject) and suppresses her embedding.

**Effect:**  
The model avoids incorrectly repeating *Alice* and shifts probability toward the correct entity.

---

### Example 2: Preventing irrelevant repetition

**Input:**  
*The report covers climate policy, economic trends, and migration. Summarize the findings.*

**Behavior:**  
The head inhibits copying overly specific terms—e.g., *climate policy*—when the task is a general summary.

**Effect:**  
The model produces a broad-summary instead of repeating narrow fragments.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Routing & Relevance** (PRIMARY) | [[Relevance Filtering\|Mechanisms-Relevance-Filtering]] | [[Focus Head\|Head-Types-Focus-Head]], [[Topic Relevance Head\|Head-Types-Topic-Relevance-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Entity Tracking\|Mechanisms-Entity-Tracking]] | [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |

---

## Notes
- Prevents erroneous copying of salient but contextually incorrect tokens.  
- Complements Name-Mover and S-Inhibition Heads in ambiguous multi-entity prompts.  
- Plays a major role in reducing hallucinated repetitions and ensuring semantic fidelity.
