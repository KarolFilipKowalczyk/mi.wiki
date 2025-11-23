## Canonical Name
**Superposition-Support Multi-Layer Perceptron (MLP)**  
(also: *superposition-stabilization MLP*, *feature-mixing MLP*, *overlap-support MLP*)

## Summary
The Superposition-Support MLP enables the model to **store many partially overlapping features in the same representational space** without destructive interference.  
While the [[MLP Types/Representation-Compression MLP]] focuses on compressing information, the Superposition-Support MLP ensures that **compressed or overlapping features remain recoverable, separable, and linearly decodable** by downstream components.

It is one of the key architectural pieces that allow large transformers to scale in capability without proportionally increasing hidden dimensionality.

---

## Functional Description
- Reinforces **orthogonalizable or near-orthogonalizable subspaces** that reduce feature interference.  
- Creates **feature bundling patterns** that can be decomposed by:
  - mid-layer semantic MLPs  
  - attention heads with specialized QK geometry  
  - late-layer reasoning and routing components  
- Supports storage of:
  - multiple semantic features in one direction  
  - overlapping entity-role signals  
  - layered reasoning states  
  - stacked formatting + style + safety features  
- Stabilizes distributed representations across long contexts by preventing drift or collapse of superposed signals.

In short, this MLP helps the transformer **pack more meaning into the same number of neurons** without losing the ability to unpack it later.

---

## Typical Depth Range
- Appears across **Middle → Late** depths (see [[Depth Model/Middle]] and [[Depth Model/Late]]).  
- Often colocated with:
  - [[MLP Types/Latent-Feature MLP]]  
  - [[MLP Types/Representation-Compression MLP]]  
  - reasoning and routing layers  
- Located where representational load and feature overlap peak.

---

## Input & Output Features

### Inputs
- Compressed representations from [[MLP Types/Representation-Compression MLP]].  
- Abstract latent vectors from [[MLP Types/Latent-Feature MLP]].  
- Multi-signal mixtures from:
  - reasoning heads  
  - safety/style/formatting MLPs  
  - long-range dependency signals

### Outputs
- **Superposition-stabilized feature mixtures** with:
  - reduced destructive interference  
  - improved linear separability  
  - more orthogonal bases for downstream layers  
  - preserved semantic content even under compression  
- These outputs allow deeper components to decode multiple features simultaneously.

---

## Interaction with Attention Heads

Consumed by heads that rely on **dense, multi-feature representations**, including:

- [[Head Types/Global-Attention Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Context-Selection Head]]

These heads exploit the stabilized superposition to integrate information from many sources at once.

---

## Associated Mechanisms
- [[Mechanisms/Superposition]]  
- [[Mechanisms/Representation Compression]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Depth-Spanning Coordination]]  
- [[Mechanisms/Layer Integration]]

---

## Associated Circuits
Superposition-support MLPs are especially important for:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Structural-Alignment Circuit]]

These circuits rely on storing many features simultaneously over long sequences.

---

## Behavioral Examples

### **Example 1 — Multiple entity states in overlapping vectors**
**Input:**  
`"Alice gave Bob the key, but Carol still had the documents."`

**Behavior:**  
The MLP maintains overlapping semantic states (Alice-role, Bob-role, Carol-role, object roles) in shared subspaces without collapse.

**Effect:**  
Downstream reasoning layers can decode multiple entity roles in parallel.

---

### **Example 2 — Dense reasoning-state packing**
**Input:**  
`"First convert the units, then apply the formula, then simplify."`

**Behavior:**  
Three reasoning substeps are superposed into a compressed but recoverable latent vector.

**Effect:**  
Later reasoning layers retrieve each step cleanly while generating the continuation.

---

### **Example 3 — Safety + style + formatting overlap**
**Input:**  
`"Explain safely, politely, and in bullet points."`

**Behavior:**  
Safety, persona, and formatting instructions all map into overlapping latent patterns; the MLP stabilizes them.

**Effect:**  
Final output respects all three instructions simultaneously.

---

### **Example 4 — Long dialogue context with multiple active themes**
**Input:**  
_A long multi-turn conversation with questions, answers, jokes, technical parts, and emotional support._

**Behavior:**  
The MLP supports multi-theme superposition—technical, emotional, narrative, and formatting signals all coexist.

**Effect:**  
Dialogue remains coherent and contextually aware without forgetting earlier threads.

---

## Notes
- One of the most important MLPs for enabling **scaling without dimensional blow-up**.  
- Works synergistically with:
  - [[MLP Types/Latent-Feature MLP]]  
  - [[MLP Types/Representation-Compression MLP]]  
- Highly polysemantic by design—its role is *not* to separate features but to keep mixed features usable.  
- Critical for long-context reasoning and multi-domain tasks where many signals must coexist.
