## Canonical Name
**Representation-Compression Multi-Layer Perceptron (MLP)**  
(also: *compression MLP*, *dimensionality-reduction MLP*, *latent-packing MLP*)

## Summary
The Representation-Compression MLP reduces the dimensionality of information flowing through the transformer by **packing multiple semantic, lexical, and structural features into a smaller set of latent directions**.  
It supports superposition, efficient memory usage, and long-range reasoning by compressing high-resolution signals into compact representations that downstream layers can decode or expand.

This MLP enables the model to operate with rich structured information despite fixed hidden-size limits.

---

## Functional Description
- Performs **low-rank projection** of the residual stream to compress:
  - semantic features  
  - entity representations  
  - reasoning-state vectors  
  - structural features  
  - safety & policy signals  
  - discourse/context embeddings  
- Encourages **superposition** by aligning frequently co-occurring features into shared directions.
- Creates “latent packets” of information that downstream MLPs and heads expand back into:
  - task-specific features  
  - entity slots  
  - reasoning substeps  
  - mode-specific styles  
- Critical for efficient use of the model’s capacity, especially in deep models with many mechanisms active at once.

This MLP does *not* decide meaning—it **compresses** meaning.

---

## Typical Depth Range
- Appears across a wide band of depths:
  - Early compression of lexical/structural features  
  - Middle compression of semantic and reasoning states  
  - Late compression of style, safety, and formatting features  
- Most often concentrated around **Middle** depth (see [[Depth Model/Middle]]) where representational load peaks.

---

## Input & Output Features

### Inputs
- Mixed feature sets from:
  - semantic MLPs  
  - lexical and structural MLPs  
  - routing and context-selection MLPs  
  - reasoning-state features  
  - latent memory traces  
- Attention-projected information from:
  - [[Head Types/Long-Range-Dependency Head]]  
  - [[Head Types/State-Tracking Head]]  
  - [[Head Types/Global-Attention Head]]

### Outputs
- **Compressed latent feature vectors**, typically:
  - lower-rank mixtures of multiple semantic concepts  
  - superposition-friendly feature bundles  
  - signals optimized for later expansion  
- High-information-density directions passed to deeper MLPs.

---

## Interaction with Attention Heads
Representation-compressed features are consumed by:

- [[Head Types/Global-Attention Head]]  
- [[Head Types/State-Tracking Head]]  
- [[Head Types/Bridging Head]]  
- [[Head Types/Reasoning-Oversight Head]]  

These heads rely on compact latent features because they must integrate many forms of information across long context windows.

---

## Associated Mechanisms
- [[Mechanisms/Representation Compression]]  
- [[Mechanisms/Superposition]]  
- [[Mechanisms/Layer Integration]]  
- [[Mechanisms/Depth-Spanning Coordination]]  
- [[Mechanisms/Feature Construction]]  

---

## Associated Circuits
Compression MLPs are essential in:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Structural-Alignment Circuit]]

They allow circuits to maintain many active signals simultaneously.

---

## Behavioral Examples

### **Example 1 — Compressing multi-entity semantics**
**Input:**  
`"Alice gave Bob the key after meeting Carol at the station."`

**Behavior:**  
- Multiple entity-role and temporal-features are compressed into a compact latent vector.  
- Downstream heads re-expand this for reference resolution.

**Effect:**  
Efficient tracking of entity relationships across long sentences.

---

### **Example 2 — Packing reasoning-state into latent form**
**Input:**  
`"To compute the derivative, first rewrite the function as…"``

**Behavior:**  
- Intermediate reasoning steps (rewrite → simplify → differentiate) are compressed to a compact internal state.  

**Effect:**  
Middle layers can continue the derivation without losing intermediate structure.

---

### **Example 3 — Compressing multimodal style/safety/formatting features**
**Input:**  
`"Explain safely, in simple terms, using a short list."`

**Behavior:**  
- The model receives style, safety, and formatting instructions at once.  
- Compression MLP packs these signals into a unified latent.

**Effect:**  
Later output-forming components receive a single, coherent representation.

---

### **Example 4 — Managing long-context memory load**
**Input:**  
_A 2,000-token conversation with shifting topics._

**Behavior:**  
- The model compresses old but relevant context into latent representations.  

**Effect:**  
Deep layers retain long-context dependencies without overflowing capacity.

---

## Notes
- One of the most “invisible” MLP types: its effects are rarely interpretable directly but essential for performance.  
- Enables superposition, which is a vital property of modern transformer representations.  
- Often appears in clusters: early lexical-compression MLPs, mid-semantic compression MLPs, late safety+style compression MLPs.  
- Without compression MLPs, the model would struggle with long reasoning chains and multi-domain tasks.
