## Canonical Name
**Topic-Routing Multi-Layer Perceptron (MLP)**  
(also: *domain-routing MLP*, *topic-path MLP*, *topic-dispatch MLP*)

---

## Summary
The **Topic-Routing MLP** generates routing signals that guide the model toward topic-appropriate processing pathways, such as scientific reasoning, narrative structure, technical explanation, or conversational flow.  
It determines which topic clusters should influence attention, retrieval behavior, and semantic construction.  
This MLP supports stable domain adherence by ensuring computations are routed through mechanisms aligned with the active topic.

---

## Functional Description
The Topic-Routing MLP transforms semantic cues, entity signals, and instruction framing into topic-specific routing vectors. It steers downstream components toward topic-relevant information by modulating attention patterns and internal processing priorities.

- **Topic-path activation**, emphasizing domain-specific processing (e.g., math, biology, programming, narrative)  
- **Semantic-context routing**, guiding attention to conceptually related spans  
- **Discourse alignment**, reinforcing narrative or expository topic structures  
- **Cross-token topic propagation**, maintaining a consistent domain focus over long sequences  
- **Topic-shift detection**, adjusting routing when the prompt moves to a new subject  

These routing vectors form the backbone of topic-coherent reasoning and retrieval.

---

## Typical Depth Range
- Primarily active in **Middle** depth layers  
  (see [[Depth Model/Middle]]).  
- Typically co-located with Context-Selection and Routing-Control MLPs.

---

## Input & Output Features

### Inputs
- Semantic and contextual representations from:
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
- Instructional signals from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Topic relevance cues from:
  - [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]]  
  - [[Focus Heads\|Head-Types-Focus-Head]]

### Outputs
- **Topic-routing vectors**, encoding:
  - active topic/domain emphasis  
  - topic-specific reasoning or retrieval preferences  
  - which conceptual clusters should influence attention  
- **Topic-shift modulation**, promoting or suppressing topic pathways as needed.

---

## Interaction with Attention Heads
The outputs are consumed by:

- [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]]  
- [[Focus Heads\|Head-Types-Focus-Head]]  
- [[Router Head\|Head-Types-Router-Head]]  
- [[Global-Attention Heads\|Head-Types-Global-Attention-Head]]  

These heads interpret routing vectors to adjust attention toward topic-aligned spans and maintain coherent domain focus.

---

## Behavioral Examples

### Example 1 — Activating the scientific topic path
**Input:**  
*Explain the difference between mitosis and meiosis.*  
**MLP Operation:**  
*Activates a biology-specific topic-routing vector.*  
**Effect:**  
*Downstream modules retrieve and emphasize biological concepts, not unrelated scientific fields.*

---

### Example 2 — Routing toward narrative flow
**Input:**  
*Write a short story about a robot explorer.*  
**MLP Operation:**  
*Shifts routing toward narrative and creative-topic pathways.*  
**Effect:**  
*Produces cohesive storytelling rather than technical exposition.*

---

### Example 3 — Topic correction within a conversation
**Dialogue:**  
User: *“Tell me about Newton’s laws.”*  
Later: *“Now explain why time dilation occurs.”*  
**MLP Operation:**  
*Adjusts routing from classical mechanics → relativity topic cluster.*  
**Effect:**  
*Maintains domain coherence across the shift in subtopics.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Routing & Relevance** (PRIMARY) | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Topic-Relevance Heads\|Head-Types-Topic-Relevance-Head]], [[Focus Heads\|Head-Types-Focus-Head]], [[Router Head\|Head-Types-Router-Head]] | [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]], [[Focus-Selection MLP\|MLP-Types-Focus-Selection-MLP]], [[Topic-Mode MLP\|MLP-Types-Topic-Mode-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Global-Attention Heads\|Head-Types-Global-Attention-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- Works closely with Routing-Control and Context-Selection MLPs to maintain coherent topic flow.  
- Crucial for multi-turn topic stability and domain-appropriate retrieval.  
- Larger models often exhibit fine-grained topic-router variants that specialize in STEM, humanities, narrative fiction, or technical writing.  
