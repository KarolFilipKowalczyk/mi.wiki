## Summary
**Coreference** is the mechanism by which a transformer links a pronoun or reference expression (e.g., *he*, *she*, *they*, *the man*, *the city*, *the vehicle*) to the correct earlier entity in the context.  
It enables internal narrative coherence, consistent entity use, and grounded reference tracking.

Coreference is a mid-depth, semantically informed mechanism that builds on earlier pattern and entity cues.

---

## Functional Description
The mechanism works in three conceptual steps:

1. **Identify the reference** (pronoun or noun phrase).  
2. **Locate candidate antecedents** earlier in the prompt.  
3. **Select the correct entity** based on semantic, syntactic, or contextual clues.

Coreference allows models to:
- maintain identity across mentions  
- disambiguate between multiple entities  
- answer questions referring to earlier text  
- produce coherent narratives  

It is more semantic than Induction and more abstract than simple pattern detection.

---

## Implementation Signals

### Attention
- attention from pronouns/references → the correct antecedent  
- weaker but visible attention to other mentions of the same entity  
- attention to role markers (subject/object cues, clause boundaries)  
- patterns depend on semantic similarity, not just lexical identity

### MLPs
MLP contributions include:
- latent entity embeddings  
- entity-role tracking features  
- propagation of semantic information  
- suppression of incorrect entity candidates

Together, attention and MLPs form entity-linking states used in later layers.

### Depth
Coreference is strongest in **Middle** layers, with Late layers performing final selection/insertion.  
See: [[Depth Model/Middle]] and [[Depth Model/Late]]

---

## Evidence
Coreference is supported by:
- attention probes showing pronoun → entity links  
- activation patching restoring entity selection when disrupted  
- ablation eliminating correct pronoun resolution  
- SAE features encoding entity roles or identities  
- cross-model consistency (LLaMA, GPT-J, GPT-2, Mistral, etc.)

Methodology: [[Multi-Layer Processing]]

---

## Related Mechanisms
Coreference interacts with:

- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Pattern Completion]] (early cues)  
- [[Mechanisms/Induction]] (in certain structured cases)

---

## Associated Head Types
Coreference is implemented primarily by:

- [[Head Types/Coreference Head]]  
- [[Head Types/Reference-Resolution Head]]  
- [[Head Types/Duplicate-Token Head]] (weak surface cues)  
- [[Head Types/Name-Mover Head]] (final entity insertion)

---

## Associated MLP Types
MLP types that implement or support entity linking and antecedent selection:

- [[MLP Types/Entity-Integration MLP]] (binds mentions to persistent entity-state vectors across depth)  
- [[MLP Types/Semantic-Transformation MLP]] (aligns pronoun/reference embeddings with the target entity’s semantic features)  
- [[MLP Types/Context-Selection MLP]] (selects the correct antecedent when multiple candidate entities compete)  
- [[MLP Types/Bridging-Inference MLP]] (propagates relational or role-based cues needed to choose the right entity)  
- [[MLP Types/Representation-Compression MLP]] (compresses accumulated entity information into stable latent states used for linking)

These MLPs collectively provide the semantic-role features, entity-state vectors, and selection signals required for accurate coreference resolution.

---

## Associated Circuits
This mechanism is realized across depth via the:

- [[Circuits/Coreference Circuit]]

with cooperation from:
- [[Circuits/Structural Alignment Circuit]]  
- [[Circuits/Output Formatting Circuit]] (narrative formatting)

More circuits: [[Circuits]]

---

## Examples

**Simple pronoun resolution**
    
    "Alice met Bob. She smiled."
    → “She” links to “Alice”

**Semantic equivalence**
    
    "John bought a car. The vehicle was red."
    → “vehicle” links to “car”

**Role-sensitive resolution**
    
    "Tom told Bill that he should leave."
    → ambiguous cases handled via role cues

**Recurrent entity**
    
    "The city was quiet. The city"
    → links to the earlier entity mention

---

## Open Questions
- How well does coreference emerge in smaller vs. larger models?  
- How do models resolve ambiguity when multiple entities are plausible?  
- How does RLHF affect pronoun interpretation biases?
