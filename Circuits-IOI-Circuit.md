## Summary
The **IOI Circuit** (Indirect Object Identification Circuit) is the multi-layer computation that identifies the correct *indirect object* (the recipient) in sentences like:

> “Alice gave Bob a book. Carol gave Dan a book. Alice gave ___”

The correct answer is **Bob**, and the IOI Circuit determines this through entity tracking, role resolution, and late-stage movement of the correct name into the output.

This is one of the most well-studied circuits in mechanistic interpretability.

---

## High-Level Flow (E → M → L)

1. **Early (entity + role cues)**  
   - Previous-Token and Local-Pattern Heads detect entity boundaries.  
   - Reference-Resolution Heads gather candidates.  
   - Surface cues (capitalization, mention structure) create early entity features.  
   See: [[Depth Model/Early]]

2. **Middle (role matching + disambiguation)**  
   - Coreference Heads determine subject/object/indirect object roles.  
   - Entity-Tracking MLPs accumulate role information across the examples.  
   - Reasoning-Oversight Heads help maintain the two-example pattern (A→B, C→D).  
   See: [[Depth Model/Middle]]

3. **Late (name movement + insertion)**  
   - Name-Mover Heads retrieve the correct recipient (e.g., Bob)  
   - Competing entities (Carol, Dan) are suppressed  
   - Output-Schema / Format-Consistency Heads maintain grammatical structure  
   See: [[Depth Model/Late]]

The circuit ends with the correct name being moved into the logits.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Reference-Resolution Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Name-Mover Head]]  

### MLP Blocks
MLPs contribute by:
- encoding entity-role assignments  
- propagating entity-state vectors  
- suppressing wrong entities (anti-features)  
- amplifying the correct indirect-object representation  

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early/Middle Stage (role assignment & tracking):**
- [[MLP Types/Feature-Construction MLP]] (builds entity-role features)
- [[MLP Types/Entity-Integration MLP]] (maintains separate entity states)
- [[MLP Types/Context-Selection MLP]] (selects role-relevant context)
- [[MLP Types/Semantic-Transformation MLP]] (distinguishes direct vs indirect objects)

**Late Stage (disambiguation & selection):**
- [[MLP Types/Relevance-Filtering MLP]] (suppresses incorrect entity)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes correct name selection)

MLPs encode entity-role assignments and suppress competing candidates to enable correct indirect-object identification.

---

## Associated Mechanisms
The IOI Circuit depends on:

- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Pattern Completion]] (for the structural AB…CD pattern)  
- [[Mechanisms/Sequential Continuation]] (general structure continuation)

These mechanisms cooperate to produce the final resolution.

---

## Implementation Details

### Attention Signatures
The circuit shows:

- attention from the blank position → the earlier *verbs + indirect object* pairs  
- cross-example attention (A→B, C→D)  
- Coreference Head attention to the correct recipient  
- Name-Mover attention sharply focused on the correct indirect object token  

### Residual + MLP Flow
MLPs maintain entity/role states across depth.  
Late residual mixing consolidates the final selected name into logits.

### Multi-Layer Processing
The IOI Circuit is a textbook example of a **multi-example, multi-layer semantic reasoning pipeline**.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Classic IOI pattern**
    
    "Alice gave Bob a book. Carol gave Dan a book. Alice gave"
    → “Bob”

**Different verbs / roles**
    
    "John sent Mary a letter. Tom sent Sarah a letter. John sent"
    → “Mary”

**Multiple distractors**
    
    "Emma taught Liam math. Sara taught Noah math. Emma taught"
    → “Liam”

**Scrambled or reversed examples**
    
    "Tom gave Anna a car. Anna gave Tom a jacket. Tom gave"
    → uses semantic role, not ordering alone

---

## Notes
- The IOI Circuit is **not induction**; it relies on **role semantics**, not AB→AB pattern matching.  
- It is often used as a testbed for mechanistic interpretability techniques.  
- Variants of this circuit appear in larger models but become more distributed.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Head Types/Name-Mover Head]]  
- [[Depth Model]]