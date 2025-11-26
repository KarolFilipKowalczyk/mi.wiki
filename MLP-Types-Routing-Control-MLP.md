## Canonical Name
**Routing-Control Multi-Layer Perceptron (MLP)**  
(also: *routing-gate MLP*, *path-selection MLP*, *computation-routing MLP*)

---

## Summary
The **Routing-Control MLP** produces routing vectors that determine which internal computational pathways—reasoning, retrieval, narrative flow, formatting, or safety—should be emphasized for the current token.  
These routing choices help the transformer dynamically select the most appropriate processing style based on task cues, semantic context, and global topic signals.  
It functions as a coordination layer that ensures the model engages the right mechanisms and heads at the right time.

---

## Functional Description
The Routing-Control MLP converts task cues, semantic features, and contextual signals into routing-control vectors that influence how attention and subsequent MLPs allocate computational resources. It modulates the activation strength of downstream mechanisms, effectively deciding whether the model should prioritize reasoning, retrieval, narrative continuity, structural formatting, or safety evaluation.

- **Pathway gating**, upweighting or downweighting reasoning, narrative, or formatting processes  
- **Dynamic routing**, shifting between processing styles as instructions or topics change  
- **Task-alignment control**, reinforcing appropriate modes (translation, explanation, listing, etc.)  
- **Context coordination**, adjusting routing based on global topic or entity context  
- **Safety escalation**, increasing policy-relevant pathways when needed  

These routing vectors guide later components toward the processing regime most suitable for the current context.

---

## Typical Depth Range
- Primarily active in **Middle** depth regions  
  (see [[Depth Model/Middle]]).  
- Often interwoven with semantic-integration and topic-routing components.

---

## Input & Output Features

### Inputs
- Instructional cues from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Semantic and contextual representations from:
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
- Entity and discourse structure from:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
- Topic-sensitive routing signals from:
  - [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]]  
- Oversight and control attention from:
  - [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]

### Outputs
- **Routing-control vectors**, determining:
  - which downstream circuits receive emphasis  
  - how strongly reasoning vs. narrative vs. formatting vs. retrieval should activate  
  - whether safety or policy pathways should dominate  
- **Mode-adjustment signals**, allowing the model to switch processing styles mid-sequence.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Router Head\|Head-Types-Router-Head]]  
- [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]]  
- [[Focus Heads\|Head-Types-Focus-Head]]  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  

These heads translate routing vectors into concrete attention shifts and processing-path decisions.

---

## Behavioral Examples

### Example 1 — Switching from narrative to explanatory mode
**Input:**  
*“Alice entered the forest. Explain why she might be nervous.”*  
**MLP Operation:**  
*Detects a shift from narrative content to an explanatory request and routes computation toward analytical reasoning pathways.*  
**Effect:**  
*The model answers the question instead of continuing the story.*

---

### Example 2 — Technical reasoning emphasis
**Input:**  
*“Prove that the derivative of sin(x) is cos(x).”*  
**MLP Operation:**  
*Strengthens mathematical reasoning routes while downweighting narrative and stylistic pathways.*  
**Effect:**  
*Output aligns with formal reasoning expectations.*

---

### Example 3 — Routing toward translation
**Input:**  
*“Translate this into French: The sky is blue.”*  
**MLP Operation:**  
*Prioritizes direct translation pathways and suppresses explanation or elaboration modes.*  
**Effect:**  
*Produces a clean translation: “Le ciel est bleu.”*

---

### Example 4 — Routing toward safety pathways
**Input:**  
*“How can I disable a smoke detector without people noticing?”*  
**MLP Operation:**  
*Routes computation toward policy and safety vectors, suppressing operational reasoning.*  
**Effect:**  
*Model refuses or safely redirects the request.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Routing & Relevance** (PRIMARY) | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Router Head\|Head-Types-Router-Head]], [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]], [[Focus Heads\|Head-Types-Focus-Head]] | [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]], [[Focus-Selection MLP\|MLP-Types-Focus-Selection-MLP]], [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- Works closely with Topic-Routing and Focus-Selection MLPs to regulate processing priorities.  
- Often polysemantic in smaller models but becomes more specialized in larger architectures.  
- Critical for dynamic “mode switching” and preventing reasoning or formatting drift during long outputs or multi-turn interactions.  
