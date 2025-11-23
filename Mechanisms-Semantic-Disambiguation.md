## Summary
**Semantic Disambiguation** is the mechanism by which a transformer resolves ambiguity in meaning — choosing the correct interpretation when a token, phrase, pronoun, or structure has multiple plausible readings.  
It integrates contextual, syntactic, and semantic cues to settle on the intended meaning before predicting the next token.

This mechanism is essential for accurate reasoning, pronoun interpretation, question answering, and narrative coherence.

---

## Functional Description
Semantic Disambiguation enables the model to:

- choose between multiple possible referents or meanings  
- resolve ambiguous pronouns (“he”, “she”, “they”) when context allows  
- interpret ambiguous words (“bank”, “bat”, “charge”, “lead”)  
- pick the correct sense of an entity in complex sentences  
- resolve syntactic ambiguity (attachment of clauses or prepositional phrases)  
- preserve coherence across sentences and paragraphs  

The mechanism operates on a mixture of semantic similarity, entity-role cues, syntactic hints, and broader contextual information.

---

## Implementation Signals

### Attention
- attends to semantically similar or defining tokens  
- highlights contextual clues that favor one interpretation  
- integrates information from multiple earlier locations  
- sometimes re-checks earlier disambiguation-relevant phrases or clauses  

Attention is rarely purely lexical — deeper meaning matters.

### MLPs
MLPs contribute by:
- encoding latent sense/meaning distinctions  
- maintaining semantic role features  
- suppressing unused or incompatible interpretations  
- propagating the selected meaning into subsequent layers  

MLPs often finalize the disambiguation state.

### Depth
Semantic Disambiguation emerges mainly in:
- [[Depth Model/Middle]]  
- [[Depth Model/Late]]

with early cues provided in Early layers.

---

## Evidence
Supported by:
- activation patching on ambiguous tokens  
- ablations that cause shifts in interpretation  
- attention maps showing selective focus on meaning-relevant context  
- SAE features encoding sense-specific representations  
- behavioral tests with ambiguous prompts

For methodology: [[Multi-Layer Processing]]

---

## Related Mechanisms
Semantic Disambiguation interacts with:

- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Semantic Routing]] (if you later define it)  
- [[Mechanisms/Sequential Continuation]] (in constrained interpretations)

---

## Associated Head Types
Common contributors include:

- [[Head Types/Coreference Head]]  
- [[Head Types/Reference-Resolution Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Global-Attention Head]] (Late)

These heads combine semantic and contextual signals.

---

## Associated Circuits
Semantic Disambiguation appears in:

- [[Circuits/Coreference Circuit]] (for pronoun disambiguation)  
- reasoning or QA circuits (Middle → Late)  
- long-range narrative consistency circuits  

General reference: [[Circuits]]

---

## Examples

**Ambiguous pronoun**
    
    "Tom thanked Bill because he was helpful."
    → “he” interpreted based on context and role cues.

**Word-sense disambiguation**
    
    "The bat flew out of the cave."
    → interprets “bat” as the animal.

**Attachment ambiguity**
    
    "She saw the man with the telescope."
    → model selects the more plausible parse given context.

**Entity meaning disambiguation**
    
    "The bank raised interest rates."
    → selects “financial institution,” not “river bank.”

---

## Open Questions
- How robust is disambiguation to adversarial phrasing?  
- Are sense-specific features stable across architectures?  
- How do larger models refine or sharpen ambiguous interpretations?  
- To what extent does alignment alter default semantic preferences?

