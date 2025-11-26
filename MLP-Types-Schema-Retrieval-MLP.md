## Canonical Name
**Schema-Retrieval Multi-Layer Perceptron (MLP)**  
(also: *template-retrieval MLP*, *structured-knowledge MLP*, *schema-activation MLP*)

---

## Summary
The **Schema-Retrieval MLP** activates latent template-like knowledge structures—causal patterns, procedural templates, definitional frames, and narrative arcs—based on contextual and linguistic cues.  
It provides mid-level “schema vectors” that guide downstream reasoning, formatting, and narrative modules toward coherent structural patterns.  
This MLP enables the model to organize information using learned abstract frameworks, improving consistency in explanations, procedures, stories, and definitions.

---

## Functional Description
The Schema-Retrieval MLP fuses semantic, entity-level, and bridging cues into schema-activation vectors that represent abstract structural templates. It identifies linguistic and conceptual markers that indicate which schema class is appropriate for the current context.

- **Schema cue detection**, identifying markers such as *first*, *because*, *therefore*, *usually*, *in summary*  
- **Activation of abstract schema classes**, such as:
  - causal schemas  
  - procedural schemas  
  - hierarchical/taxonomic schemas  
  - definitional schemas  
  - narrative-phase schemas  
- **Structured recall**, retrieving internal template-like patterns encoded in long-term weights  
- **Discourse alignment**, aligning token-level semantics with global structural expectations  
- **Cross-step stability**, maintaining schema consistency across long reasoning chains or narrative sequences  

These schema vectors provide scaffolding for coherent high-level reasoning and structured text generation.

---

## Typical Depth Range
- Located primarily in **Middle → Late Middle** depth regions  
  (see [[Depth Model/Middle]]).  
- Typically deeper than feature-construction and entity-integration layers, but earlier than final formatting and safety components.

---

## Input & Output Features

### Inputs
- Semantic features from:
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
- Entity and relational cues from:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
  - [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]]  
- Schema-related signals from:
  - [[Schema-Retriever Heads\|Head-Types-Schema-Retriever-Head]]  
  - [[Reasoning-Oversight Heads\|Head-Types-Reasoning-Oversight-Head]]  
  - [[Local-Pattern Heads\|Head-Types-Local-Pattern-Head]]

### Outputs
- **Schema-activation vectors**, capturing:
  - causal chain templates  
  - procedural step structures  
  - definitional or classificatory frames  
  - hierarchical or taxonomic structures  
  - narrative-phase schemas (setup → conflict → resolution)  
  - comparative and analogical patterns  
- **Structural guidance signals** for downstream reasoning and formatting modules.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Schema-Retriever Heads\|Head-Types-Schema-Retriever-Head]]  
- [[Reasoning-Oversight Heads\|Head-Types-Reasoning-Oversight-Head]]  
- [[Explanation Heads\|Head-Types-Explanation-Head]]  
- [[Task-Mode Head\|Head-Types-Task-Mode-Head]]  

These heads use schema vectors to drive structure-aware reasoning, explanations, and discourse planning.

---

## Behavioral Examples

### Example 1 — Activating a causal schema
**Input:**  
*The bridge collapsed because the supports weakened.*  
**MLP Operation:**  
*Retrieves a causal chain schema linking cause → effect.*  
**Effect:**  
*Downstream reasoning produces coherent causal explanations.*

---

### Example 2 — Triggering a procedural schema
**Input:**  
*To make tea, first boil water. Then…*  
**MLP Operation:**  
*Activates a procedural template (step 1 → step 2 → …).*  
**Effect:**  
*Model continues with structured steps.*

---

### Example 3 — Definitional schema retrieval
**Input:**  
*A photosynthetic organism is one that…*  
**MLP Operation:**  
*Recognizes definitional structure and activates definitional schema vectors.*  
**Effect:**  
*Output follows category → property → example format.*

---

### Example 4 — Narrative-phase schema activation
**Input:**  
*The hero entered the cave, not knowing what awaited.*  
**MLP Operation:**  
*Activates narrative-stage schema (setup → ordeal → resolution).*  
**Effect:**  
*Model generates story content aligned with narrative structure.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Schema-Retriever Heads\|Head-Types-Schema-Retriever-Head]], [[Reasoning-Oversight Heads\|Head-Types-Reasoning-Oversight-Head]], [[Local-Pattern Heads\|Head-Types-Local-Pattern-Head]] | [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]], [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Explanation Heads\|Head-Types-Explanation-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Task-State MLP\|MLP-Types-Task-State-MLP]], [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |

---

## Notes
- Provides structural scaffolds for reasoning, explanation, classification, and narrative generation.  
- Often co-occurs with Reasoning-Step and Task-State MLPs to orchestrate multi-step structure.  
- Larger models may feature specialized schema-retrieval MLPs for procedural, causal, hierarchical, definitional, and narrative reasoning.  
- A critical component for generating coherent, structured answers across long contexts and complex prompts.  
