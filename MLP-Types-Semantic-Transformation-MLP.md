## Canonical Name
**Semantic-Transformation Multi-Layer Perceptron (MLP)**  
(also: *meaning-shift MLP*, *semantic-mapping MLP*, *conceptual-transformation MLP*)

---

## Summary
The **Semantic-Transformation MLP** performs mid-level **meaning adjustment and refinement** inside the transformer.  
While Feature-Construction MLPs *build* semantic features, the Semantic-Transformation MLP **reorients, merges, or shifts existing semantic representations** based on context.

It is responsible for contextual meaning updates, disambiguation, conceptual refinement, analogy alignment, and evolving interpretations across layers.

---

## Functional Description
This MLP applies nonlinear, context-sensitive transformations that reshape semantic representations as depth increases.

- **Meaning disambiguation**  
  e.g., “bank” → riverbank vs. financial institution  
- **Context-based refinement**  
  tailoring meanings based on domain, entity, or causal cues  
- **Conceptual merging**, e.g. integrating local token semantics with long-range thematic context  
- **Abstract–concrete shifting**  
  adapting high-level vs. specific meanings depending on reasoning needs  
- **Role-sensitive transformation**  
  updating conceptual roles as schema or narrative cues evolve  

It is a core component of the model’s internal semantic pipeline.

---

## Typical Depth Range
- Dominantly in **Middle** layers  
  (see [[Depth Model/Middle]]).  
- Sits adjacent to:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  

---

## Input & Output Features

### Inputs
- Newly formed meaning features from:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
- Abstraction cues from:
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
- Long-range semantic context from:
  - [[Bridging Head\|Head-Types-Bridging-Head]]  
  - [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
  - [[State-Tracking Head\|Head-Types-State-Tracking-Head]]

### Outputs
- **Transformed semantic vectors**, including:
  - refined or disambiguated concepts  
  - context-adapted meanings  
  - merged multi-token semantics  
  - narrative- or schema-sensitive semantic shifts  
- These outputs flow into entity binding, reasoning, topic routing, and coherence systems.

---

## Interaction with Attention Heads
Semantic-transformed outputs are consumed by:

- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
- [[Content-Detection Head\|Head-Types-Content-Detection-Head]]  

These heads rely on stable, context-updated semantics for reasoning and narrative coherence.

---

## Behavioral Examples

### Example 1 — Word-sense disambiguation
**Input:**  
*“She sat by the bank watching the water flow.”*  
**Behavior:**  
Meaning of *bank* shifts toward “riverbank,” suppressing financial sense.

---

### Example 2 — Context-driven meaning refinement
**Input:**  
*“The virus spread rapidly in the crowded city.”*  
**Behavior:**  
Semantic refinement of “virus” shifts toward contagious pathogen, enabling correct causal interpretation.

---

### Example 3 — Analogical transformation
**Input:**  
*“Photosynthesis is to plants what respiration is to animals.”*  
**Behavior:**  
Transforms concepts into parallel relational structures to support analogical reasoning.

---

### Example 4 — Evolving meaning during multi-step reasoning
**Input:**  
*“If the box is bigger than the crate, and the crate is bigger than the trunk…”*  
**Behavior:**  
Progressively sharpens comparative semantics for transitive inference.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Semantic & Reasoning** (PRIMARY) | [[Abstraction Mapping Mechanism\|Mechanisms-Abstraction-Mapping]], [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]], [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[Bridging Head\|Head-Types-Bridging-Head]], [[Explanation Head\|Head-Types-Explanation-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]], [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |

---

## Notes
- Often highly polysemantic: a single MLP may encode several meaning-shift patterns.  
- Works in tandem with Feature-Construction MLPs (building semantics), Entity-Integration MLPs (binding semantics to entities), and Representation-Compression MLPs (packing meaning efficiently).  
- Essential for robust disambiguation, context-driven interpretation, and semantic continuity across long spans.
