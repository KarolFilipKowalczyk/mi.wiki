## Canonical Name
**Entity-Integration Multi-Layer Perceptron (MLP)**  
(also: *entity-binding MLP*, *entity-context MLP*, *entity-unification MLP*)

---

## Summary
The **Entity-Integration MLP** fuses entity mentions, attributes, and relational cues into coherent, context-stable entity representations.  
It merges information coming from local references, long-range dependencies, and schema-level retrieval into a single consolidated entity state per token.  
This MLP provides the unified entity vectors that downstream structural and narrative circuits rely on to maintain coherence across sentences, paragraphs, and dialog turns.

---

## Functional Description
The Entity-Integration MLP consolidates features from reference resolution, coreference signals, schema retrieval outputs, and semantic cues to form unified entity-level vectors that persist across spans. It transforms scattered lexical and semantic clues into structured entity representations that reflect identity, attributes, roles, and relations.

- **Entity consolidation**, merging distributed cues into a stable representation  
- **Attribute binding**, associating properties, roles, and states with the correct entity  
- **Cross-span unification**, linking mentions across sentences and paragraphs  
- **Role integration**, encoding whether an entity is agent, patient, speaker, or target  
- **Context alignment**, refining entity meaning based on evolving narrative or dialog structure  

This MLP cooperates closely with Memory & Dependency heads to create stable entity scaffolds that narrative, dialog, and disambiguation circuits use for coherence.

---

## Typical Depth Range
- Mostly active in **Middle → Late** depth regions  
  (see [[Depth Model/Middle]] and [[Depth Model/Late]]).  
- Appears after core semantic construction and before final formatting and safety layers, where cross-span coherence becomes essential.

---

## Input & Output Features

### Inputs
- Reference and dependency cues from:
  - [[Reference Resolution Heads\|Head-Types-Reference-Resolution-Head]]  
  - [[Coreference Heads\|Head-Types-Coreference-Head]]  
  - [[Long-Range Dependency Heads\|Head-Types-Long-Range-Dependency-Head]]  
- Semantic and relational content from:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
- Schema and attribute hints from:
  - [[Schema Retriever Heads\|Head-Types-Schema-Retriever-Head]]  
  - [[Entity Heads\|Head-Types-Entity-Head]]

### Outputs
- **Unified entity vectors**, such as:  
  - entity identity embeddings  
  - attributes and roles aligned across mentions  
- **Relational cues**, such as:  
  - connections to other entities in context  
  - narrative or dialog roles (speaker, subject, target)  
- **Coherence markers**, such as:  
  - cross-span continuity signals  
  - disambiguation cues for overlapping entities  

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Coreference Heads\|Head-Types-Coreference-Head]]  
- [[Long-Range Dependency Heads\|Head-Types-Long-Range-Dependency-Head]]  
- [[Bridging Heads\|Head-Types-Bridging-Head]]  
- [[Explanation Heads\|Head-Types-Explanation-Head]]  

These heads use the integrated entity vectors to resolve references, track narrative participants, and maintain entity continuity across long ranges.

---

## Behavioral Examples

### Example 1: Linking attributes to an entity
**Input:**  
*Alice picked up the suitcase. The heavy object made her stumble.*  
**MLP Operation:**  
*Integrates “heavy object” with the existing entity representation for the suitcase and links it to Alice’s action.*  
**Effect:**  
*Downstream heads correctly resolve that “her stumble” refers to Alice reacting to the heavy suitcase.*

---

### Example 2: Dialog entity continuity
**Input:**  
*“I can help,” said Mark. “Thanks,” replied Jenna. He picked up the documents.*  
**MLP Operation:**  
*Binds pronoun “He” to Mark by integrating speaker-role cues and dialog turn structure.*  
**Effect:**  
*Dialog-level circuits maintain coherent participant tracking across the exchange.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Coreference Heads\|Head-Types-Coreference-Head]], [[Reference Resolution Heads\|Head-Types-Reference-Resolution-Head]], [[Long-Range Dependency Heads\|Head-Types-Long-Range-Dependency-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Entity-Tracking-Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Bridging Heads\|Head-Types-Bridging-Head]], [[Sectioning Heads\|Head-Types-Sectioning-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]], [[Focus Heads\|Head-Types-Focus-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |

---

## Notes
- Central to maintaining entity continuity across long contexts, especially in narrative and dialog tasks.  
- Often emerges as several related MLPs across adjacent layers rather than a single unit.  
- Ablations cause entity confusion, pronoun errors, and breakdowns in story or dialog coherence.  
