## Summary
The **Induction Circuit** is the multi-layer implementation of the Induction Mechanism (**A B … A → B**).  
It links together early pattern cues, mid-layer A→A match heads, and late retrieval heads to copy or reconstruct the appropriate next token.

This is one of the best-understood circuits in transformer interpretability.

---

## High-Level Flow (E → M → L)

1. **Early (setup)**  
   - early pattern heads create adjacency and token-identity features  
   - previous-token and local-pattern heads lay out initial cues  
   See: [[Depth Model/Early]]

2. **Middle (A→A matching)**  
   - Induction Heads detect that the current token matches an earlier token  
   - duplicate-token heads amplify token identity  
   This is the core of the circuit.  
   See: [[Depth Model/Middle]]

3. **Late (retrieval / movement)**  
   - the token following the *first A* (the B) is retrieved  
   - name-mover or continuation heads help bring B into the logits  
   See: [[Depth Model/Late]]

The final output reflects B, enabling pattern reuse inside the prompt.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]] — adjacency setup  
- [[Head Types/Relative-Position Head]]
- [[Head Types/Local-Pattern Head]] — early pattern cues  
- [[Head Types/Duplicate-Token Head]] — strengthening A-match signals  
- [[Head Types/Induction Head]] — core A→A matching  
- [[Head Types/Name-Mover Head]] — late retrieval behavior (model-dependent)

### MLP Blocks
MLPs contribute by:
- reinforcing A-match features  
- propagating retrieved-B information  
- stabilizing the multi-layer flow  

### Associated MLP Types
Specific MLP types participating in this circuit:

**Pattern Detection & Reinforcement:**
- [[MLP Types/Feature-Construction MLP]] (builds A-match pattern features)
- [[MLP Types/Latent-Feature MLP]] (maintains pattern state across layers)

**Token Propagation:**
- [[MLP Types/Representation-Compression MLP]] (compresses A→B relationship)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes B-token retrieval)

MLPs reinforce pattern matches and propagate retrieved information through the residual stream.

---

## Associated Mechanism
- [[Mechanisms/Induction]]

The circuit is the *concrete implementation* of that mechanism across depth.

---

## Implementation Details

### Attention Pattern
The defining visual signature is:
- a strong attention line from the **second A** to the **first A**  
- a secondary attention bump toward **B** (the token after the first A)

### Residual Pathway
Information about A and B accumulates layer by layer, allowing late heads to copy or reconstruct B.

### Multi-Layer Processing
The circuit is a textbook example of how transformers distribute computation across depth.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Textual induction**
    
    "John likes apples. Mary likes oranges. John likes"
    → “apples”

**Symbolic induction**
    
    "A=B, C=D, A="
    → “B”

**Repetition within structured text**
    
    "name: John
     name: Mary
     name:"
    → “John”  (or appropriate mapping)

---

## Notes
- The Induction Circuit is visible even in very small models (e.g., GPT-2-small).  
- It becomes sharper and deeper in larger models but follows the same architecture.  
- Often coexists with sequential-continuation logic in more complex settings.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Induction]]  
- [[Head Types/Induction Head]]  
- [[Depth Model]]