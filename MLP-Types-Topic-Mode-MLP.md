## Canonical Name
**Topic-Mode Multi-Layer Perceptron (MLP)**  
(also: *topic-state MLP*, *domain-mode MLP*, *topic-clustering MLP*)

---

## Summary
The **Topic-Mode MLP** constructs latent vectors representing the model’s active topical regime, such as scientific, technical, conversational, narrative, or creative domains.  
These topic-mode vectors guide retrieval, reasoning style, vocabulary selection, and context prioritization to align generation with the detected subject matter.  
This MLP provides the stabilizing domain-state signal that prevents topic drift and supports coherent multi-sentence discourse.

---

## Functional Description
The Topic-Mode MLP transforms semantic, contextual, and routing cues into compact topic-mode representations that anchor the model’s domain of discourse. It identifies topic clusters, genre preferences, and domain-specific reasoning expectations and integrates them into a unified vector used across the network.

- **Domain activation**, selecting scientific, legal, medical, technical, narrative, or conversational regimes  
- **Subtopic refinement**, distinguishing fields such as biology vs. physics, frontend vs. backend, or fantasy vs. realistic narrative  
- **Genre selection**, differentiating exposition, storytelling, explanation, and instructional modes  
- **Register alignment**, marking academic, informal, or creative styles  
- **Routing influence**, guiding downstream modules to prioritize topic-relevant information  

These vectors help stabilize multi-sentence reasoning and retrieval patterns under a consistent domain.

---

## Typical Depth Range
- Mostly active in **Middle** depth regions  
  (see [[Depth Model/Middle]]).  
- Appears after semantic integration MLPs and before late-stage reasoning and formatting components.

---

## Input & Output Features

### Inputs
- Semantic and conceptual signals from:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
- Entity and context cues from:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
- Instructional framing from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Topic-sensitive attention from:
  - [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]]  
  - [[Focus Heads\|Head-Types-Focus-Head]]

### Outputs
- **Topic-mode vectors** encoding:
  - active topic or domain  
  - expected reasoning style (e.g., narrative vs. analytical)  
  - subtopic specificity  
  - domain-appropriate vocabulary distributions  
- These signals steer retrieval, reasoning, and stylistic modules toward topic-coherent behavior.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]]  
- [[Focus Heads\|Head-Types-Focus-Head]]  
- [[Explanation Heads\|Head-Types-Explanation-Head]]  
- [[Global-Attention Heads\|Head-Types-Global-Attention-Head]]  

These heads use topic-mode features to shape attention allocation, explanation style, and global coherence across the discourse.

---

## Behavioral Examples

### Example 1: Selecting the biological domain
**Input:**  
*Explain how CRISPR-Cas9 edits DNA.*  
**MLP Operation:**  
*Activates a biological/genetics topic-mode vector and suppresses unrelated technical domains.*  
**Effect:**  
*Downstream components maintain a biology-focused explanation throughout the response.*

---

### Example 2: Switching from technical to narrative mode
**Input:**  
*Now write a short story about a programmer.*  
**MLP Operation:**  
*Shifts topic-mode activation from technical programming to narrative fiction.*  
**Effect:**  
*The model produces narrative-appropriate structure and vocabulary.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Routing & Relevance** (PRIMARY) | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]], [[Focus Heads\|Head-Types-Focus-Head]], [[Router Heads\|Head-Types-Router-Head]] | [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]], [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]], [[Focus-Selection MLP\|MLP-Types-Focus-Selection-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Global-Attention Heads\|Head-Types-Global-Attention-Head]], [[Explanation Heads\|Head-Types-Explanation-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- Helps maintain domain stability across long contexts and multi-turn interactions.  
- Often co-occurs with Topic-Routing and Focus-Selection MLPs for fine-grained control.  
- Larger models show specialized topic clusters corresponding to STEM, humanities, legal, medical, and narrative styles.  
