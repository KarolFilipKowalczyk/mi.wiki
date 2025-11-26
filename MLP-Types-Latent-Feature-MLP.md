## Canonical Name
**Latent-Feature Multi-Layer Perceptron (MLP)**  
(also: *latent-structure MLP*, *hidden-feature MLP*, *abstract-representation MLP*)

---

## Summary
The **Latent-Feature MLP** constructs **abstract, high-level internal representations** that support reasoning, semantic integration, topic adaptation, and long-range dependency handling.  
Unlike interpretable semantic or structural MLPs, Latent-Feature MLPs specialize in **dense, multi-purpose latent factors** that the model reuses across domains and depths.

These vectors often encode blended signals that cannot be mapped to a single human concept, but they form the internal “basis space” that powers flexible generalization.

---

## Functional Description
The Latent-Feature MLP generates mid- to high-level abstract embeddings by combining semantic, relational, and contextual cues. These latent features often encode:

- **Conceptual axes** (e.g., concreteness, agency, temporality, intentionality)  
- **Abstract roles** relevant to reasoning and narrative structure  
- **Cross-domain generalizations** useful for analogies and comparisons  
- **Hidden discourse and progression markers**  
- **Task-general reasoning scaffolding**  

Latent-Feature MLPs are typically **polysemantic**—they encode multiple weakly entangled dimensions that the model reuses across many mechanisms (context tracking, inference, entity binding, narrative flow).

---

## Typical Depth Range
- Found primarily in **Middle** layers  
  (see [[Depth Model/Middle]]).  
- Often adjacent to:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]]  
  - [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]]  

---

## Input & Output Features

### Inputs
- Compressed internal vectors from:
  - [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]]  
- Foundational meaning features from:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]]  
- Dependency and contextual cues from:
  - [[Bridging Head\|Head-Types-Bridging-Head]]  
  - [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  
  - [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  

### Outputs
- **Latent feature vectors**, encoding:
  - distributed abstract meaning  
  - cross-domain relational structure  
  - generalized reasoning cues  
  - task/phase-sensitive internal markers  
- These vectors become the substrate for deeper semantic interpretation, reasoning oversight, topic routing, and structured response generation.

---

## Interaction with Attention Heads
Latent features are consumed by:

- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
- [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  

These heads reinterpret and propagate latent embeddings to guide reasoning and contextual alignment.

---

## Behavioral Examples

### Example 1 — Abstract role encoding
**Input:**  
*“Alice gave Bob the key.”*  
**Behavior:**  
Constructs latent signals for giver/receiver/asset roles—not tied to explicit semantics but enabling robust relational reasoning.

---

### Example 2 — Discourse-state latent construction
**Input:**  
*“However, the situation changed when…”*  
**Behavior:**  
Produces latent “contrast/transition” markers that guide narrative and explanatory shifts.

---

### Example 3 — Latent temporal or causal direction
**Input:**  
*“Before starting the experiment, sterilize the equipment.”*  
**Behavior:**  
Encodes temporal precedence and causal ordering in abstract latent space.

---

### Example 4 — Cross-domain conceptual embedding
**Input:**  
*“Photosynthesis is to plants what respiration is to animals.”*  
**Behavior:**  
Builds latent relational embeddings that support analogical reasoning.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Abstraction & Semantics** (PRIMARY) | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]], [[Abstraction Mapping Mechanism\|Mechanisms-Abstraction-Mapping]], [[Superposition Mechanism\|Mechanisms-Superposition]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[Bridging Head\|Head-Types-Bridging-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]], [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]], [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |
| **Narrative & Dialogue** (SECONDARY) | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[State-Tracking Head\|Head-Types-State-Tracking-Head]], [[Explanation Head\|Head-Types-Explanation-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |

---

## Notes
- Latent-Feature MLPs are highly polysemantic and form the “internal language” of the model’s reasoning substrate.  
- Provide reusable abstract structure for tasks ranging from narrative flow to multi-step inference.  
- Closely tied to Representation-Compression MLPs, which make latent spaces more dense and efficient.  
- Large models may have many such MLPs, each specializing in different abstraction gradients across the network.
