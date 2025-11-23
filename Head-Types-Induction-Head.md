## Canonical Name
**Induction Head**  
(also: *A→A match head*, *repeated-token match head*)

## Summary
An **Induction Head** detects when the current token matches an earlier token in the sequence and retrieves information from the earlier occurrence.  
This enables the pattern **A B … A → B**, the core of the Induction Mechanism.  
Induction Heads are the defining components of in-context learning for repeated structures.

---

## Functional Description
Induction Heads compare the current token embedding to earlier tokens and perform:

- **A→A matching**: detect that the current token is the same as a previous one.  
- **retrieval cueing**: gather information about the token that followed the first A.  
- **continuation support**: provide signals that guide the model toward predicting B.

They operate over **medium-range attention** and form the backbone of the Induction Mechanism.

---

## Attention Pattern
Typical behavior:

- strong attention from the *second A* to the *first A*  
- secondary attention to the token after the first A (the retrieved B)  
- distinctive “A→A diagonal jump” in attention maps  
- significantly longer context span than Previous-Token or Local-Pattern Heads

This pattern is the main diagnostic signature of Induction Heads.

---

## Typical Depth Range
Induction Heads are mainly found in:

- [[Depth Model/Middle]]

with contributions from Early (setup cues) and Late (retrieval refinement) layers, depending on model size.

---

## Implementation & MLP Interaction
MLPs interacting with Induction Heads:

- amplify match features between A tokens  
- propagate the retrieved B information  
- help stabilize the induction signal across layers  
- support token identity and semantic reinforcement

**Related MLP Types:**
- [[MLP Types/Feature-Construction MLP]]
- [[MLP Types/Latent-Feature MLP]]
- [[MLP Types/Reasoning-Step MLP]]
- [[MLP Types/Completion-Stabilization MLP]]

In some architectures, Late-layer name-mover or copy heads rely on induction-driven signals.

---

## Associated Mechanisms
Induction Heads are the primary operators of:

- [[Mechanisms/Induction]]

They also support:

- [[Mechanisms/Pattern Completion]] (weak form)  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Next-Token Structuring]]  

---

## Associated Circuits
Induction Heads form the core of the canonical induction circuit:

- [[Circuits/Induction Circuit]]

They also participate in supporting circuits:

- [[Circuits/Structural Alignment Circuit]]  
- [[Circuits/Output Formatting Circuit]] (when induction occurs inside structured text)

All circuits:  
- [[Circuits]]

---

## Behavioral Examples

**Canonical induction**
    
    Input:  "John likes apples. Mary likes oranges. John likes"
    Head:   strong attention from second “John” → first “John”

**AB…A→B match**
    
    Input:  "A=B, C=D, A="
    Head:   attends from second “A” → first “A”

**Template reuse**
    
    Input:
      "User: Q   Assistant: A
       User: Q"
    Head:   matches the second “Q” to the first

---

## Notes
- One of the most thoroughly studied head types in mechanistic interpretability.  
- Appears reliably in small and large transformers alike.  
- Fundamental to in-context learning and structured pattern continuation.
