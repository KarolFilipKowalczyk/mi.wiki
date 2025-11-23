## Canonical Name
**Latent-Feature Multi-Layer Perceptron (MLP)**  
(also: *latent-structure MLP*, *hidden-feature MLP*, *abstract-representation MLP*)

## Summary
The Latent-Feature MLP constructs **abstract, high-level, often non-human-interpretable features** that support reasoning, semantic integration, memory, and superposition.  
Unlike the more interpretable semantic or structural MLPs, this type specializes in **hidden latent factors** that the model repeatedly reuses across depths, often serving as internal “basis vectors” for complex behaviors.

These latent features may not correspond to any single concept, but they power the model’s ability to generalize, compose knowledge, and handle multi-domain tasks.

---

## Functional Description
- Creates **mid- to high-level latent embeddings** that encode a mixture of:
  - semantic relationships  
  - abstract roles  
  - conceptual axes (e.g., concreteness, intentionality, temporal orientation)  
  - multi-token dependencies  
  - internal task-state markers  
- These latent directions are often polysemantic:
  - part entity-role signal  
  - part discourse marker  
  - part reasoning-state feature  
- Supports **neural reuse**: the same latent basis is used by multiple mechanisms across depth.

Latent-Feature MLPs are the building blocks of the transformer's “internal representational language.”

---

## Typical Depth Range
- Predominantly in **Middle** depth (see [[Depth Model/Middle]]).  
- Often adjacent to:
  - [[MLP Types/Feature-Construction MLP]]  
  - [[MLP Types/Semantic-Transformation MLP]]  
  - [[MLP Types/Representation-Compression MLP]]

These MLPs form the model’s internal mid-layer abstraction space.

---

## Input & Output Features

### Inputs
- Compressed vectors from [[MLP Types/Representation-Compression MLP]].  
- Constructed semantic features from:
  - [[MLP Types/Feature-Construction MLP]]  
  - [[MLP Types/Semantic-Transformation MLP]]
- Long-range dependency signals from:
  - [[Head Types/Bridging Head]]  
  - [[Head Types/State-Tracking Head]]  

### Outputs
- **Latent feature vectors**, typically:
  - abstract conceptual axes  
  - cross-domain embeddings  
  - task-general reasoning signals  
  - entity-role or discourse-state hints  
- These latent vectors feed deeper semantic interpretation, reasoning, and routing.

---

## Interaction with Attention Heads
Latent-feature outputs are used by:

- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Task-Mode Head]]

These heads interpret and redistribute latent features across the sequence.

---

## Associated Mechanisms
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Superposition]]  
- [[Mechanisms/Multi-Step Inference]]

---

## Associated Circuits
Latent features appear throughout:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]

They provide the “glue” for connecting information across different depths and domains.

---

## Behavioral Examples

### **Example 1 — Abstract role encoding**
**Input:**  
`"Alice gave Bob the key."`

**Behavior:**  
The MLP constructs abstract “giver/receiver/asset” latent roles—distinct from lexical semantics—used by mid-layer attention heads for coreference and logical inference.

**Effect:**  
Improves tracking of who did what, enabling deeper reasoning.

---

### **Example 2 — Discourse-state latent construction**
**Input:**  
`"However, the situation changed when..."`

**Behavior:**  
MLP produces latent markers for **contrast** or **discourse shift**, not tied to any single keyword.

**Effect:**  
Downstream layers adjust reasoning and narrative flow.

---

### **Example 3 — Latent temporal or causal direction**
**Input:**  
`"Before starting the experiment, sterilize the equipment."`

**Behavior:**  
MLP produces abstract latent signals for **temporal order** and **precondition-first** semantics.

**Effect:**  
Reasoning circuits identify the correct task sequence.

---

### **Example 4 — Cross-domain conceptual embedding**
**Input:**  
`"Photosynthesis is to plants what respiration is to animals."`

**Behavior:**  
MLP constructs analogical latent patterns, mixing biology, relational reasoning, and contrastive structure.

**Effect:**  
Supports analogy resolution later in the stack.

---

## Notes
- Often highly polysemantic and difficult to interpret—latent features may combine several conceptual axes.  
- Provides the internal “language” that makes downstream reasoning efficient.  
- Works symbiotically with [[MLP Types/Superposition-Support MLP]] to enable dense feature packing.  
- Large models may contain dozens of latent-feature MLPs, each specializing in particular abstraction layers or conceptual clusters.
