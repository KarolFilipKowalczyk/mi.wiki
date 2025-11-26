## Canonical Name
**Semantic-Integration Multi-Layer Perceptron (MLP)**  
(also: *meaning-integration MLP*, *concept-fusion MLP*, *semantic-binding MLP*)

---

## Summary
The **Semantic-Integration MLP** merges lexical cues, entity features, relational signals, and contextual information into coherent mid-level semantic representations.  
It creates unified meaning vectors that bind together concepts, roles, relations, and attributes across the sentence or discourse.  
This MLP provides the semantic backbone that later reasoning, narrative, and structural components rely on.

---

## Functional Description
The Semantic-Integration MLP consolidates features from lexical, entity, and bridging layers into unified semantic states that represent “what is being talked about” at each token. It performs nonlinear fusion of distributed signals to create stable conceptual features needed for reasoning, disambiguation, and narrative flow.

- **Concept binding**, unifying word-level cues into full concepts  
- **Entity–relation linking**, connecting entities with their attributes or actions  
- **Thematic role integration**, encoding agent, patient, instrument, or topic roles  
- **Semantic smoothing**, resolving small inconsistencies in meaning across adjacent tokens  
- **Context fusion**, incorporating discourse-scale signals into per-token semantics  

These integrated meaning vectors are consumed by later modules responsible for reasoning, narrative structure, and high-level coherence.

---

## Typical Depth Range
- Primarily active in **Early → Middle** depth regions  
  (see [[Depth Model/Early]] and [[Depth Model/Middle]]).  
- Sits after lexical and boundary layers but before reasoning or routing layers.

---

## Input & Output Features

### Inputs
- Surface cues from:
  - [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]]  
  - [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]]  
- Entity and reference signals from:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
  - [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]]  
- Relational and syntactic cues from:
  - [[Local-Pattern Heads\|Head-Types-Local-Pattern-Head]]  
  - [[Bridging Heads\|Head-Types-Bridging-Head]]  

### Outputs
- **Integrated semantic vectors**, encoding:
  - conceptual meaning  
  - entity roles  
  - local relations  
  - abstracted contextual meaning  
- **Disambiguation-ready semantics**, supporting coreference, bridging, and long-range interpretation.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Explanation Heads\|Head-Types-Explanation-Head]]  
- [[Bridging Heads\|Head-Types-Bridging-Head]]  
- [[Long-Range-Dependency Heads\|Head-Types-Long-Range-Dependency-Head]]  
- [[Coreference Heads\|Head-Types-Coreference-Head]]  

These heads rely on integrated semantic features to propagate meaning across long distances, resolve ambiguity, and maintain discourse cohesion.

---

## Behavioral Examples

### Example 1 — Integrating attributes into an entity concept
**Input:**  
*The tall engineer fixed the device.*  
**MLP Operation:**  
*Integrates “tall” + “engineer” + action role signals into a single engineer-entity semantic representation.*  
**Effect:**  
*Downstream heads can track this entity and its role throughout the paragraph.*

---

### Example 2 — Unifying verb–argument semantics
**Input:**  
*Maria emailed her colleague about the report.*  
**MLP Operation:**  
*Combines subject (“Maria”), verb (“emailed”), and object (“colleague”) into a unified semantic relation.*  
**Effect:**  
*Enables correct interpretation of who emailed whom about what.*

---

### Example 3 — Smoothing conceptual transitions
**Input:**  
*Solar panels work best in bright sunlight, but efficiency drops on cloudy days.*  
**MLP Operation:**  
*Creates a consistent semantic representation linking “solar panels,” “sunlight,” and “efficiency.”*  
**Effect:**  
*The model maintains coherent causal understanding across the sentence.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Coreference Heads\|Head-Types-Coreference-Head]], [[Bridging Heads\|Head-Types-Bridging-Head]], [[Long-Range-Dependency Heads\|Head-Types-Long-Range-Dependency-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Global-Attention Heads\|Head-Types-Global-Attention-Head]] | [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |

---

## Notes
- Acts as the primary semantic “fusion point” between lexical, entity-level, and relational information.  
- Strongly influences downstream reasoning and narrative components by providing clean, unified meaning inputs.  
- Larger models often include multiple variants specializing in event semantics, entity-role semantics, or discourse-level semantic integration.  
