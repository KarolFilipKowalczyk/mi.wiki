# Induction Circuit

_Last Verified: 2025-11 • Status: Well-Characterized_

## Summary
The **Induction Circuit** implements the Induction Mechanism:  
*A B … A → B*

It detects that the current token (the second A) matches an earlier token (the first A), then retrieves or reconstructs the token that followed the first A (the B). This allows transformers to generalize patterns within a prompt, enabling in-context learning, template continuation, and structural pattern reuse.

Modern analyses using **Circuit Tracing**, **Cross-Layer Transcoders (CLTs)**, and **Crosscoders** show that induction arises from a precise, multi-layer pipeline:

1. **Early:** token-identity & adjacency features  
2. **Middle:** A→A matching via induction heads  
3. **Late:** retrieval & movement of the next-token B into the logits

This is one of the best-understood circuits in all of mechanistic interpretability.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Feature Setup**
Early layers prepare the representational foundation that induction depends on:

- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] lays adjacency signals  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] forms early pattern cues  
- [[Relative-Position Head\|Head-Types-Relative-Position-Head]] encodes structural position  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] builds token-identity feature packets  
- Crosscoder representations align token-features across depth

These features allow the model to cleanly represent “A” and detect repeats later.

---

### **2. Middle Phase — A→A Matching (Core of the Circuit)**
This phase performs the essential induction step.

- [[Induction Head\|Head-Types-Induction-Head]] attends from the *second A* back to the *first A*.  
- [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] reinforces repeated-token identity.  
- MLP support from  
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
  strengthens the “this token is the same entity/string as before” signal.

CLT mappings show a clear causal path:

*identity-feature(first A) → strengthened identity-feature(second A)*  
*next-token-feature(B) begins propagating through depth*

This is where induction **forms the connection** between the two A's.

---

### **3. Late Phase — Retrieval & Movement of B**
Once the model knows the second A matches the first A, it retrieves B:

- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] or specialized continuation heads copy B into the logits.  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes the choice.  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] reveals a clean “A→B” causal flow through attribution graphs.

Two key operations appear in CLT-derived attribution graphs:

*role-feature(A) suppresses alternatives*  
*next-token-feature(B) is amplified and routed to final logits*

Induction is complete when B dominates the next-token distribution.

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]] — adjacency setup  
- [[Head-Types-Relative-Position-Head]] — structural cues  
- [[Head-Types-Local-Pattern-Head]] — pattern priming  
- [[Head-Types-Duplicate-Token-Head]] — strengthening A-match signals  
- [[Head-Types-Induction-Head]] — core A→A pointer  
- [[Head-Types-Name-Mover-Head]] — late B retrieval (model-dependent)

### MLP Blocks
MLPs support induction by:

- reinforcing identity matches  
- propagating B forward through layers  
- compressing “A→B” associations  
- stabilizing the final completion

### Associated MLP Types

**Pattern Detection & Reinforcement**
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Semantic-Integration-MLP]]  
- [[MLP-Types-Entity-Integration-MLP]]

**Token Propagation & Stabilization**
- [[MLP-Types-Representation-Compression-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]] (for attribution-graph mapping)

---

## Associated Mechanism
- [[Mechanisms-Induction]]

The Induction Circuit is the concrete implementation of the induction mechanism across transformer depth.

---

## Implementation Details

### Attention Pattern Signature
The characteristic visual pattern:

- Strong arrow from **second A → first A** (Induction Head)  
- Secondary attention toward **B** (neighbor after first A)

This signature is extremely stable across architectures and scales.

### Residual Stream Pathway
CLTs show:

1. early layers create identity packets  
2. middle layers attach A-match signals and begin propagating B  
3. late layers amplify the B-feature and suppress competitors  
4. final heads copy B into logits

### Multi-Layer Processing
Induction exemplifies distributed computation across depth.

See: [[Multi-Layer Processing]]

---

## Behavioral Examples

### Textual Induction
*“John likes apples. Mary likes oranges. John likes”*  
→ *“apples”*

### Symbolic Induction
*“A=B, C=D, A=”*  
→ *“B”*

### Structured Induction
*“name: John  
  name: Mary  
  name:”*  
→ *“John”* (or appropriate mapping)

Induction generalizes across text styles, symbols, and schemas.

---

## Notes
- The Induction Circuit appears clearly even in small models (e.g., GPT-2-small).  
- Larger models deepen but do not fundamentally alter the circuit.  
- Often coexists with sequential continuation and template-filling behaviors.  
- A classic case study for activation patching, circuit tracing, and ablation.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Induction]]  
- [[Head-Types-Induction-Head]]  
- [[Circuits-Entity-Tracking-Circuit]]  
- [[Circuits-Entity-Tracking-Circuit]]  
- [[Depth-Model]]
