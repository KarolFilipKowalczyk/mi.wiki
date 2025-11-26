## Summary
The **IOI Circuit** (Indirect Object Identification Circuit) is the multi-layer computation that identifies the correct indirect object in sentences following the pattern: "A gave B X. C gave D X. A gave ___".  
The circuit resolves which entity (B or D) should be output by tracking entity roles across multiple examples and performing semantic role disambiguation.

This is one of the most well-studied circuits in mechanistic interpretability, originally discovered by Wang et al. (2022).

---

## High-Level Flow (E → M → L)

1. **Early (entity detection & boundary marking)**  
   - Previous-Token Heads detect token boundaries and entity spans  
   - Reference-Resolution Heads establish initial entity candidates  
   - Early MLPs encode surface features like capitalization and position  
   See: [[Depth Model/Early]]

2. **Middle (role assignment & disambiguation)**  
   - Duplicate-Token Heads track repeated names (A appears twice)  
   - Coreference Heads determine subject/indirect object/direct object roles  
   - Entity-Integration MLPs maintain separate entity-role representations  
   - The circuit distinguishes "Alice gave Bob" from "Carol gave Dan"  
   See: [[Depth Model/Middle]]

3. **Late (name movement & suppression)**  
   - S-Inhibition Heads suppress incorrect entities (suppress "Alice" when outputting the indirect object)  
   - Name-Mover Heads retrieve and copy the correct indirect object name (Bob)  
   - Completion-Stabilization MLPs ensure grammatical coherence  
   See: [[Depth Model/Late]]

The circuit ends with the correct indirect object being moved into the logits.

---

## Components Involved

### Attention Heads
- [[Previous-Token Head|Head-Types-Previous-Token-Head]] — entity boundary detection  
- [[Reference-Resolution Head|Head-Types-Reference-Resolution-Head]] — early entity gathering  
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] — repeated name detection  
- [[Coreference Head|Head-Types-Coreference-Head]] — entity-role resolution  
- [[S-Inhibition Head|Head-Types-S-Inhibition-Head]] — subject suppression (critical component)  
- [[Name-Mover Head|Head-Types-Name-Mover-Head]] — indirect object copying (critical component)

### MLP Blocks
MLPs contribute by:
- encoding entity-role assignments (subject vs. indirect object)  
- propagating entity-state vectors across layers  
- suppressing wrong entities through negative features  
- amplifying the correct indirect-object representation  

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early/Middle Stage (entity tracking & role assignment):**
- [[Feature-Construction MLP|MLP-Types-Feature-Construction-MLP]] (builds entity-role features)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (maintains separate entity states)
- [[Semantic-Integration MLP|MLP-Types-Semantic-Integration-MLP]] (integrates contextual role information)

**Late Stage (disambiguation & selection):**
- [[Context-Selection MLP|MLP-Types-Context-Selection-MLP]] (selects role-relevant context)
- [[Completion-Stabilization MLP|MLP-Types-Completion-Stabilization-MLP]] (stabilizes correct name selection)

MLPs encode entity-role assignments and suppress competing candidates to enable correct indirect-object identification.

---

## Associated Mechanisms
The IOI Circuit depends on:

- [[Induction|Mechanisms-Induction]] — pattern structure recognition  
- [[Coreference|Mechanisms-Coreference]] — entity identity tracking  
- [[Entity Tracking|Mechanisms-Entity-Tracking]] — maintaining entity states  
- [[Semantic Disambiguation|Mechanisms-Semantic-Disambiguation]] — distinguishing entity roles  
- [[Pattern Completion|Mechanisms-Pattern-Completion]] — structural continuation  

These mechanisms cooperate to produce the final indirect object resolution.

---

## Implementation Details

### Attention Signatures
The circuit shows distinctive attention patterns:

- **Duplicate-Token Heads**: strong attention from second "Alice" to first "Alice"  
- **S-Inhibition Heads**: negative attention on subject position (suppress "Alice" at output)  
- **Name-Mover Heads**: sharp attention from blank position to "Bob" (the indirect object)  
- **Cross-example structure**: the circuit tracks AB and CD patterns separately  

### Key Ablation Results
- **Removing S-Inhibition Heads**: model outputs subject instead of indirect object ("Alice" instead of "Bob")  
- **Removing Name-Mover Heads**: severe degradation in indirect object recall (50-70% accuracy drop)  
- **Removing Duplicate-Token Heads**: circuit cannot distinguish first and second mentions  

### Residual Stream Flow
1. Early layers write entity boundary and identity features  
2. Middle layers write role-assignment vectors (subject vs. indirect object)  
3. Late layers write suppression signals for incorrect entities  
4. Final layers concentrate the correct name in output logits  

### Multi-Layer Processing
The IOI Circuit is a canonical example of multi-layer semantic reasoning requiring coordinated processing across 6-8 layers.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Classic IOI pattern

**Input:**  
```
Alice gave Bob a book. Carol gave Dan a book. Alice gave
```

**Circuit Behavior:**  
Duplicate-Token Heads detect second "Alice", S-Inhibition suppresses "Alice" from output, Name-Mover copies "Bob".

**Output:**  
```
Bob
```

---

### Example 2: Different verbs and objects

**Input:**  
```
John sent Mary a letter. Tom sent Sarah a package. John sent
```

**Circuit Behavior:**  
The circuit generalizes across different verbs (sent vs. gave) and objects, maintaining role structure.

**Output:**  
```
Mary
```

---

### Example 3: Reversed role structure

**Input:**  
```
Emma taught Liam math. Sara taught Noah history. Emma taught
```

**Circuit Behavior:**  
Despite different semantic content, the circuit identifies "Liam" as indirect object of first clause.

**Output:**  
```
Liam
```

---

### Example 4: Ambiguous distractor

**Input:**  
```
Tom gave Anna a car. Anna gave Tom a jacket. Tom gave
```

**Circuit Behavior:**  
Semantic role tracking (not just recency) determines Anna is indirect object in first clause despite appearing as subject in second.

**Output:**  
```
Anna
```

---

## Notes
- The IOI Circuit is **not pure induction** — it relies on semantic role tracking, not just AB→AB pattern matching  
- Appears reliably in GPT-2 Small, GPT-2 Medium, and similar architectures  
- Wang et al. (2022) mapped this circuit with unprecedented detail using activation patching and causal interventions  
- The circuit becomes more distributed in larger models but core S-Inhibition and Name-Mover functions persist  
- Critical testbed for mechanistic interpretability methods (activation patching, circuit analysis, causal tracing)

---

## Related Pages
- [[Circuits]] — All documented circuits  
- [[Induction Circuit|Circuits-Induction-Circuit]] — Related but distinct pattern completion circuit  
- [[Coreference Circuit|Circuits-Coreference-Circuit]] — Overlapping entity tracking functionality  
- [[Entity Tracking Circuit|Circuits-Entity-Tracking-Circuit]] — Broader entity state maintenance  
- [[Induction|Mechanisms-Induction]] — Pattern completion mechanism  
- [[Entity Tracking|Mechanisms-Entity-Tracking]] — Entity state mechanism  
- [[Depth Model]] — Depth-based functional organization