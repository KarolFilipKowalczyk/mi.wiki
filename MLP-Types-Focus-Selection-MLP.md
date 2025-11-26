## Canonical Name
**Focus-Selection Multi-Layer Perceptron (MLP)**  
(also: *focus-gating MLP*, *attention-prioritization MLP*, *focus-control MLP*)

---

## Summary
The **Focus-Selection MLP** determines which semantic features, entities, or topical elements should receive heightened attention for the current token.  
It adjusts the model’s internal “focus of thought,” helping emphasize the most relevant concepts or discourse elements in a way that complements context selection and routing decisions.  
This MLP is essential for directing fine-grained attention toward the right ideas during reasoning, narrative flow, and long-context interpretation.

---

## Functional Description
The Focus-Selection MLP transforms semantic, contextual, and topic signals into focus vectors that guide attention distribution on a conceptual level. It selectively amplifies certain entities, attributes, or semantic features while suppressing irrelevant ones, shaping what the model emphasizes during subsequent computation.

- **Entity-focus reinforcement**, choosing which entities should remain active  
- **Concept-focus filtering**, highlighting important relations or ideas  
- **Topic-focus refinement**, strengthening relevant subtopics or suppressing drift  
- **Reasoning-focus guidance**, supporting which semantic threads reasoning should follow  
- **Cross-token focus propagation**, ensuring stable emphasis across multi-sentence or multi-turn spans  

These vectors serve as mid-level prioritization signals that influence later attention heads and routing components.

---

## Typical Depth Range
- Primarily active in **Middle** depth layers  
  (see [[Depth Model/Middle]]).  
- Located near Topic-Routing and Routing-Control MLPs, forming a coordinated relevance subsystem.

---

## Input & Output Features

### Inputs
- Semantic and conceptual signals from:
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
  - [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]]  
- Entity and discourse structure from:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
- Instructional emphasis from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
  - [[Task-State MLP\|MLP-Types-Task-State-MLP]]  
- Topic-sensitivity from:
  - [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]]  
- Attention-level guidance from:
  - [[Focus Heads\|Head-Types-Focus-Head]]

### Outputs
- **Focus-selection vectors**, encoding:
  - which entities or concepts should be emphasized  
  - which narrative or reasoning threads should remain active  
  - which topic clusters are most relevant  
- **Focus-suppression signals**, deemphasizing irrelevant or outdated semantic threads.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Focus Heads\|Head-Types-Focus-Head]]  
- [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]]  
- [[Router Head\|Head-Types-Router-Head]]  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  

These heads use focus-selection vectors to modulate attention toward the most important semantic content.

---

## Behavioral Examples

### Example 1 — Maintaining focus on the correct entity
**Input:**  
*Alice gave Bob the keys before she left.*  
**MLP Operation:**  
*Maintains focus on “Alice” as the primary agent of “she left,” suppressing Bob as a candidate.*  
**Effect:**  
*Improves pronoun interpretation and narrative coherence.*

---

### Example 2 — Prioritizing the logical thread
**Input:**  
*Given that x is positive and y is negative, what is the sign of x – y?*  
**MLP Operation:**  
*Amplifies the “sign of variables” thread while suppressing irrelevant linguistic features.*  
**Effect:**  
*Strengthens reasoning performance.*

---

### Example 3 — Topic drift prevention
**Input:**  
*Explain why stars twinkle. Also, what causes meteor showers?*  
**MLP Operation:**  
*Focuses on astronomy-related conceptual clusters, maintaining domain continuity.*  
**Effect:**  
*Prevents the model from drifting into unrelated topics.*

---

### Example 4 — Emphasizing the active task
**Input:**  
*List the three steps needed to reset the device.*  
**MLP Operation:**  
*Maintains focus on procedural elements rather than explanation or narrative signals.*  
**Effect:**  
*Ensures a clean, structured list output.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Routing & Relevance** (PRIMARY) | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Focus Heads\|Head-Types-Focus-Head]], [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]], [[Router Head\|Head-Types-Router-Head]] | [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]], [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- Works closely with Topic-Routing and Routing-Control MLPs to shape mid-level relevance signals.  
- A key contributor to preventing topic drift and maintaining coherent reasoning threads.  
- Larger models often develop multiple Focus-Selection MLP variants specializing in narrative focus, technical focus, or entity-centric focus.  
