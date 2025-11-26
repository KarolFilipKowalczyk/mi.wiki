## Canonical Name
**Context-Selection Multi-Layer Perceptron (MLP)**  
(also: *context-gating MLP*, *context-prioritization MLP*, *dynamic-context MLP*)

---

## Summary
The **Context-Selection MLP** produces vectors that indicate which spans of earlier text—sentences, paragraphs, dialog turns, or long-range references—are most relevant to the current token.  
These vectors guide selective attention toward the portions of context that matter for reasoning, retrieval, or coherence, preventing the model from being overwhelmed by irrelevant information.  
It operates as an internal “context compass,” helping the model decide *where to look* before subsequent mechanisms process the retrieved content.

---

## Functional Description
The Context-Selection MLP interprets task cues, semantic structure, entity relations, and discourse signals to determine the relevance of different context segments. It transforms these signals into latent selection vectors that shape which tokens, spans, or conceptual regions should receive priority in later layers.

- **Context-span relevance**, marking key earlier sentences or paragraphs  
- **Dialogue memory selection**, retrieving prior turns that remain active  
- **Topic continuity tracking**, identifying which themes persist  
- **Long-range recall prompting**, highlighting distant but important references  
- **Context suppression**, downweighting irrelevant or outdated spans  

These selection vectors support coherent multi-turn interaction, long-document reasoning, and stable information retrieval.

---

## Typical Depth Range
- Primarily located in **Middle** depth regions  
  (see [[Depth Model/Middle]]).  
- Works between semantic-integration layers and deeper reasoning or structural stages.

---

## Input & Output Features

### Inputs
- Instruction and task cues from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
  - [[Task-State MLP\|MLP-Types-Task-State-MLP]]  
- Semantic and discourse structure from:
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
  - [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]]  
- Long-range cues from:
  - [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
  - [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]]

### Outputs
- **Context-selection vectors**, indicating:
  - which spans to prioritize  
  - which tokens belong to the active working set  
  - which long-range memories to retrieve  
- **Context suppression signals**, reducing attention to irrelevant or outdated context regions.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]]  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  

These heads convert context-selection vectors into actual retrieval behavior across long documents or multi-turn conversations.

---

## Behavioral Examples

### Example 1 — Selecting the relevant paragraph for a question
**Input:**  
*Which planet has the highest surface temperature?*  
**MLP Operation:**  
*Selects the paragraph about Venus from earlier in the document.*  
**Effect:**  
*Guides retrieval and yields an accurate answer.*

---

### Example 2 — Maintaining conversational memory
**Dialogue:**  
User: *“My dog Luna is sick.”*  
Later: *“What should I feed her?”*  
**MLP Operation:**  
*Retrieves the earlier entity “Luna” and associated context.*  
**Effect:**  
*The model answers with correct referential continuity.*

---

### Example 3 — Long-range causal recall
**Input:**  
*The festival was delayed due to heavy rain earlier in the week. The mayor blamed…*  
**MLP Operation:**  
*Fetches the rain-related cause across several sentences.*  
**Effect:**  
*Maintains coherent causal reasoning.*

---

### Example 4 — Suppressing irrelevant context
**Dialogue:**  
Turn 1: *“Help me write a poem.”*  
Turn 8: *“Now explain photosynthesis.”*  
**MLP Operation:**  
*Suppresses earlier poetic content and selects only the biology-relevant context.*  
**Effect:**  
*Enables a clean topical shift.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Routing & Relevance** (PRIMARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]], [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]], [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- Pairs tightly with Routing-Control MLP:  
  - *Context-Selection chooses where to look; Routing-Control chooses what to do with it.*  
- A key contributor to long-context stability, reducing distraction from irrelevant earlier text.  
- Large models often include multiple context-selection MLPs specializing in dialogue memory, narrative memory, or technical-document recall.
