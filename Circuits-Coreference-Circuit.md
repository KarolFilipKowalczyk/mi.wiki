## Summary
The **Coreference Circuit** is the multi-layer implementation of coreference resolution: linking a pronoun or repeated mention (e.g., *he*, *she*, *they*, *the man*, *the city*) to the correct entity earlier in the context.  
It combines Early mention-marking, Middle semantic linking, and Late name/embedding movement.

This circuit is the backbone of entity tracking and semantic coherence in transformer models.

---

## High-Level Flow (E → M → L)

1. **Early (mention detection)**  
   - Previous-Token and Local-Pattern Heads mark beginnings of entities.  
   - Structural cues (capitalization, delimiters) are captured.  
   See: [[Depth Model/Early]]

2. **Middle (semantic resolution)**  
   - Reference-Resolution and Coreference Heads compute similarity between the pronoun/mention and earlier entities.  
   - Entity-Tracking features are updated.  
   See: [[Depth Model/Middle]]

3. **Late (entity movement / insertion)**  
   - Name-Mover Heads or similar retrieval heads insert the correct entity into the output distribution.  
   - Competing entities are suppressed.  
   See: [[Depth Model/Late]]

This yields a coherent reference: “he” → the correct person; “the city” → the right location.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]] (entity boundary cues)  
- [[Head Types/Local-Pattern Head]] (shape of mentions)  
- [[Head Types/Reference-Resolution Head]] (semantic matching)  
- [[Head Types/Coreference Head]] (pronoun/entity linkage)  
- [[Head Types/Name-Mover Head]] (final entity insertion)

### MLP Blocks
MLPs often:
- encode latent entity features  
- track states of active mentions  
- propagate semantic-role information  
- reinforce the selected antecedent  

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (mention detection):**
- [[MLP Types/Lexical-Feature MLP]] (processes entity mention tokens)
- [[MLP Types/Feature-Construction MLP]] (builds entity-category features)
- [[MLP Types/Boundary-Signal MLP]] (marks mention boundaries)

**Middle Stage (semantic resolution):**
- [[MLP Types/Entity-Integration MLP]] (maintains and links entity representations)
- [[MLP Types/Bridging-Inference MLP]] (connects pronoun to antecedent semantically)
- [[MLP Types/Context-Selection MLP]] (selects relevant candidate entities)
- [[MLP Types/Semantic-Transformation MLP]] (adapts mention representations)

**Late Stage (entity insertion):**
- [[MLP Types/Relevance-Filtering MLP]] (suppresses incorrect entity candidates)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes resolved reference)

MLPs encode entity identity and propagate semantic features that enable accurate coreference resolution.

---

## Associated Mechanisms
The circuit implements or relies on:

- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Sequential Continuation]] (when the mention appears in list-like structures)  
- [[Mechanisms/Next-Token Structuring]] (for grammatical consistency)

Main mechanism page:  
- [[Mechanisms/Coreference]]

---

## Implementation Details

### Attention Patterns
Typical signatures:
- attention from pronouns → correct antecedent  
- weaker but visible attention to other mentions of the same entity  
- suppression of incorrect candidates via competing heads/MLPs  

### Residual Pathway & Feature Flow
Entity features accumulate across layers:
- Early layers identify mention tokens  
- Middle layers compute similarity and select an antecedent  
- Late heads use refined embeddings to insert the correct entity into logits

For methodology, see: [[Multi-Layer Processing]].

---

## Behavioral Examples

**Simple pronoun resolution**
    
    "Alice met Bob. She smiled."
    → “Alice” interpretation supported by middle-layer head attention

**Repeated entity linking**
    
    "The city was quiet at night. The city"
    → attends to first “The city” and maintains consistent reference

**Semantic coreference**
    
    "John bought a car. The vehicle was red."
    → links “vehicle” to “car” even though word forms differ

**Role-dependent reference**
    
    "Tom told Bill that he should leave."
    → attends to the subject of the relevant clause depending on context

---

## Notes
- Coreference Circuits vary significantly with model scale — larger models show stronger semantic linking.  
- They interact closely with Induction, Entity Tracking, and Name-Mover behaviors.  
- Fine-tuning (RLHF, preference training) influences which entities get prioritized in ambiguous cases.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Coreference]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Reference-Resolution Head]]  
- [[Depth Model]]