## Canonical Name
**Semantic-Transformation Multi-Layer Perceptron (MLP)**  
(also: *meaning-shift MLP*, *semantic-mapping MLP*, *conceptual-transformation MLP*)

## Summary
The Semantic-Transformation MLP performs **mid-level meaning manipulation** inside the transformer.  
Where Feature-Construction MLPs *build* new semantic features, the Semantic-Transformation MLP **changes or reorients** existing ones—merging, refining, shifting, or reinterpreting concepts based on context.

It is central to tasks like paraphrasing, analogical transformation, context-dependent meaning changes, and multi-step reasoning where the interpretation of a token must evolve across depths.

---

## Functional Description
- Applies **nonlinear semantic remapping** to residual features, such as:
  - shifting a concept depending on context (“bank” → finance vs. river)  
  - refining ambiguous meaning into a more specific interpretation  
  - merging local semantics with long-range context  
  - updating concept embeddings as reasoning progresses  
- Handles transformations like:
  - general → specific  
  - concrete → abstract  
  - present → inferred meaning  
  - lexical → conceptual  
- Prepares semantic features for deeper layers that require disambiguated, context-shaped meaning.

This MLP is a core part of the “semantic pipeline” inside the transformer.

---

## Typical Depth Range
- Concentrated in **Middle** depth ([[Depth Model/Middle]]).  
- Often adjacent to:
  - [[MLP Types/Feature-Construction MLP]]  
  - [[MLP Types/Latent-Feature MLP]]  
  - [[MLP Types/Entity-Integration MLP]]  

These layers form the heart of semantic interpretation.

---

## Input & Output Features

### Inputs
- Newly constructed semantic features from [[MLP Types/Feature-Construction MLP]].  
- Latent abstraction signals from [[MLP Types/Latent-Feature MLP]].  
- Long-range contextual signals from:
  - [[Head Types/Bridging Head]]  
  - [[Head Types/Long-Range-Dependency Head]]  
  - [[Head Types/Reference-Resolution Head]]  

### Outputs
- **Transformed semantic vectors**, including:
  - disambiguated meanings  
  - context-adapted concepts  
  - merged multi-token semantics  
  - role-sensitive semantic refinements  
- These transformed representations feed into entity integration, inference, and reasoning systems.

---

## Interaction with Attention Heads
Semantic-transformed features are consumed by:

- [[Head Types/Coreference Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Schema-Retriever Head]]  
- [[Head Types/Implicit-RAG-Routing Head]]

These heads rely on clean, contextually-stabilized semantic vectors.

---

## Associated Mechanisms
- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Multi-Step Inference]]

---

## Associated Circuits
Semantic-Transformation MLPs appear prominently in:

- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]

These circuits require continually updated semantic meaning.

---

## Behavioral Examples

### **Example 1 — Word-sense disambiguation**

**Input:**  
`"She sat by the bank watching the water flow."`

**Behavior:**  
- MLP shifts the meaning of *bank* → “riverbank,” suppressing “financial institution.”

**Effect:**  
Downstream layers treat the sentence with correct semantics.

---

### **Example 2 — Context-driven conceptual refinement**

**Input:**  
`"The virus spread rapidly in the crowded city."`

**Behavior:**  
- MLP shifts “virus” from general microbe → contagious pathogen with epidemiological implications.

**Effect:**  
Leads to correct causal and contextual reasoning.

---

### **Example 3 — Analogical transformation**

**Input:**  
`"Photosynthesis is to plants what respiration is to animals."`

**Behavior:**  
- Semantic-Transformation MLP maps roles of the analogy into a shared relational structure.

**Effect:**  
Supports analogy-based inference and parallel reasoning.

---

### **Example 4 — Updating meaning during reasoning**

**Input:**  
`"If the box is bigger than the crate, and the crate is bigger than the trunk..."`

**Behavior:**  
- MLP progressively refines “bigger than” semantics into transitive reasoning states.

**Effect:**  
Enables multi-step comparison logic.

---

## Notes
- Often polysemantic: each MLP may perform multiple overlapping transformations.  
- Works in tandem with:
  - [[MLP Types/Feature-Construction MLP]] (building meaning)  
  - [[MLP Types/Entity-Integration MLP]] (binding meaning to entities)  
  - [[MLP Types/Representation-Compression MLP]] (packing meaning)  
- Crucial for robust out-of-context understanding, disambiguation, and multi-domain generalization.
