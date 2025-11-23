## Summary
The **Entity Tracking Circuit** is the multi-layer computation responsible for maintaining **entity identity**, **entity state**, and **role consistency** across multiple mentions within a prompt.  
It enables a transformer to remember *who is who* and *what has happened to them*, even across long spans of text.

This circuit underlies narrative coherence, long-range context reasoning, cross-sentence consistency, and many forms of QA.

---

## High-Level Flow (E → M → L)

1. **Early (entity detection)**  
   - Previous-Token and Local-Pattern Heads identify entity boundaries.  
   - Reference-Resolution Heads gather potential mentions.  
   - Mentions are encoded into early “entity marker” features.  
   See: [[Depth Model/Early]]

2. **Middle (identity propagation + state accumulation)**  
   - Coreference Heads semantically link entity mentions across sentences.  
   - Entity-Tracking MLPs store and update latent entity representations.  
   - Global-Attention and Topic-Relevance Heads select context relevant to the active entities.  
   See: [[Depth Model/Middle]]

3. **Late (entity selection + movement)**  
   - Name-Mover Heads insert or copy the correct entity into the output.  
   - Format-Consistency / Output-Schema Heads maintain structural correctness.  
   - Late MLPs refine entity state and suppress distractors.  
   See: [[Depth Model/Late]]

The result is a persistent, multi-sentence “memory” of entities and their attributes.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Reference-Resolution Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Name-Mover Head]]

### MLP Blocks
MLPs contribute by:
- encoding latent identity vectors  
- updating entity roles and attributes  
- maintaining entity memory across depth  
- resolving competing entity candidates  
- shaping logits with persistent entity information  

MLPs are central to long-range entity memory.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (entity detection & encoding):**
- [[MLP Types/Lexical-Feature MLP]] (processes entity name tokens)
- [[MLP Types/Feature-Construction MLP]] (builds initial entity-category features)
- [[MLP Types/Boundary-Signal MLP]] (marks entity mention boundaries)

**Middle Stage (identity propagation & state tracking):**
- [[MLP Types/Entity-Integration MLP]] (stores and updates entity identity vectors)
- [[MLP Types/Semantic-Transformation MLP]] (refines entity representations based on context)
- [[MLP Types/Context-Selection MLP]] (selects entity-relevant context)
- [[MLP Types/Bridging-Inference MLP]] (links entity mentions across sentences)
- [[MLP Types/Latent-Feature MLP]] (maintains abstract entity state)

**Late Stage (entity selection & output):**
- [[MLP Types/Relevance-Filtering MLP]] (suppresses distractor entities)
- [[MLP Types/Representation-Compression MLP]] (compresses multi-mention entity information)
- [[MLP Types/Response-Polishing MLP]] (refines entity-based outputs)

MLPs propagate entity identity and attributes through the residual stream, creating persistent entity memory across depth.

---

## Associated Mechanisms
The Entity Tracking Circuit implements or relies on:

- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Coreference]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Sequential Continuation]] (when entity lists are involved)  
- [[Mechanisms/Factual Recall]] (when recalling attributes)

---

## Implementation Details

### Attention Signatures
- attention from new mentions → previous mentions of same entity  
- cross-sentence linking patterns  
- long-range jumps to entity-defining sentences  
- suppression of irrelevant or stale entity mentions  

### Residual + MLP Flow
Residual stream propagates entity information across many layers.  
MLPs store and update the entity’s latent features (identity, role, properties).

### Multi-Layer Processing
Entity Tracking is one of the strongest examples of *distributed memory* across layers.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Basic entity persistence**
    
    "Alice lives in Paris. Alice later moved to Berlin."
    → Entity Tracking holds Alice’s identity across sentences.

**Attribute accumulation**
    
    "John is tall. John is also a musician."
    → John’s representation accumulates attributes across depth.

**Multiple entity differentiation**
    
    "Tom met Bill. He greeted him warmly."
    → Correctly maintains two distinct entity states.

**Long-range linking**
    
    "The book was missing. Hours later, they found the book."
    → Tracks “the book” over long context.

---

## Notes
- Entity Tracking is strongly scale-dependent: larger models maintain more entities over longer contexts.  
- It is foundational for QA, summarization, and narrative generation.  
- RLHF and instruction tuning influence which entities are prioritized.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Coreference]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Head Types/Coreference Head]]  
- [[Depth Model]]