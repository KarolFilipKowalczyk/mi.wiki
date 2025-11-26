## Canonical Name
**Representation-Compression Multi-Layer Perceptron (MLP)**  
(also: *compression MLP*, *dimensionality-reduction MLP*, *latent-packing MLP*)

---

## Summary
The **Representation-Compression MLP** reduces the dimensionality of the residual stream by **packing many semantic, lexical, structural, and contextual features into a smaller set of latent directions**.  
This preserves essential information while allowing the transformer to carry dense signals across depth without exceeding its fixed hidden size.

It supports **superposition**, **long-range reasoning**, and **multi-domain coherence** by creating compact representations that later MLPs and attention heads can expand or decode.

---

## Functional Description
The Representation-Compression MLP:

- performs **low-rank projection** of mixed features  
- bundles semantic, entity, reasoning-state, and formatting features into compact vectors  
- supports superposition by mapping recurring feature combinations into shared directions  
- produces “latent packets” that deeper MLPs or heads can re-expand into:  
  - entity-role features  
  - reasoning substeps  
  - schema or template structures  
  - style and persona layers  
- reduces representational redundancy and ensures efficient capacity usage

This MLP transforms **what the model knows** into a form that can be **stored efficiently** across layers.

---

## Typical Depth Range
Representation-compression MLPs appear across a wide band of layers, typically:

- **Early** compression: lexical + delimiter features  
- **Middle** compression: semantic + reasoning features  
- **Late** compression: stylistic, safety, and formatting features  

Most commonly concentrated in **Middle** depth (see [[Depth Model/Middle]]), where representational load peaks.

---

## Input & Output Features

### Inputs
Receives mixed-feature inputs from:

- semantic interpretation layers:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]]

- structural sources:
  - [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]]  
  - [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]

- reasoning and context layers:
  - [[Task-State MLP\|MLP-Types-Task-State-MLP]]  
  - [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]]  
  - [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]]

- latent/abstraction layers:
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  

- attention-derived summaries:
  - [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
  - [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  
  - [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]]

### Outputs
Produces **compressed latent feature vectors** characterized by:

- reduced rank  
- superposition-friendly mixtures  
- preserved semantic content  
- improved decodability by deeper layers  

These compressed vectors feed directly into latent-feature, superposition-support, and reasoning MLPs.

---

## Interaction with Attention Heads
Compressed representations are consumed by:

- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] — integrating information across long sequences  
- [[State-Tracking Head\|Head-Types-State-Tracking-Head]] — for maintaining multi-turn and multi-phase state  
- [[Bridging Head\|Head-Types-Bridging-Head]] — for linking long- and short-range information  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] — for guiding deeper logical progression  

These heads rely on compressed representations because they must combine many types of information at once.

---

## Associated Mechanisms
- [[Mechanisms/Representation Compression\|Mechanisms-Representation-Compression]]  
- [[Mechanisms/Superposition\|Mechanisms-Superposition]]  
- [[Mechanisms/Layer Integration\|Mechanisms-Layer-Integration]]  
- [[Mechanisms/Depth-Spanning Coordination\|Mechanisms-Depth-Spanning-Coordination]]  
- [[Mechanisms/Feature Construction\|Mechanisms-Feature-Construction]]

---

## Associated Circuits
Compression MLPs are essential to:

- [[Circuits/Reasoning Circuit\|Circuits-Reasoning-Circuit]]  
- [[Circuits/Chain-of-Thought Circuit\|Circuits-Chain-of-Thought-Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]]  
- [[Circuits/Structural-Alignment Circuit\|Circuits-Structural-Alignment-Circuit]]

These circuits require dense, multi-feature representations to function over long contexts.

---

## Behavioral Examples

### **Example 1 — Multi-entity compression**
**Input:**  
*“Alice gave Bob the key after meeting Carol at the station.”*

**Behavior:**  
Entity roles and relationships are compressed into a latent packet.  
**Effect:**  
Downstream heads re-expand each role for correct reasoning.

---

### **Example 2 — Packing reasoning-state transitions**
**Input:**  
*“To compute the derivative, first rewrite the function…”*

**Behavior:**  
Intermediate reasoning steps are packed into compressed representations.  
**Effect:**  
Reasoning layers continue reliably without losing substeps.

---

### **Example 3 — Compressing formatting + style + safety signals**
**Input:**  
*“Explain safely, simply, and in a short list.”*

**Behavior:**  
Formatting, style, and safety instructions are compressed into a single latent vector.  
**Effect:**  
Downstream layers can cleanly satisfy multiple constraints at once.

---

### **Example 4 — Handling long context**
A 2,000-token dialogue with shifting topics.

**Behavior:**  
Older but relevant information is compressed into memory-efficient latent packets.  
**Effect:**  
Model maintains long-range coherence without losing track.

---

## Notes
- One of the most crucial MLPs for enabling **dense representation** in modern transformers.  
- Works tightly with:
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
  - [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]]
- Highly polysemantic and difficult to interpret directly, but essential for efficiency.  
- Without compression, the model would fail under high feature load (reasoning + style + safety + context).

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Representation & Abstraction** (PRIMARY) | [[Representation Compression Mechanism\|Mechanisms-Representation-Compression]], [[Superposition Mechanism\|Mechanisms-Superposition]], [[Layer Integration Mechanism\|Mechanisms-Layer-Integration]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]], [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Dialogue & Structure** (SECONDARY) | [[Depth-Spanning Coordination Mechanism\|Mechanisms-Depth-Spanning-Coordination]] | [[Bridging Head\|Head-Types-Bridging-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]], [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
