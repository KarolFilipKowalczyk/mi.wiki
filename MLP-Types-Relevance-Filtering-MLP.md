## Canonical Name
**Relevance-Filtering Multi-Layer Perceptron (MLP)**  
(also: *focus-filter MLP*, *salience-filter MLP*, *signal-selection MLP*)

---

## Summary
The **Relevance-Filtering MLP** evaluates which semantic features should be strengthened or suppressed at a given token.  
It identifies *which information matters right now*—topics, entities, cues, dependencies—and prunes distracting or irrelevant features before deeper reasoning or routing occurs.

Where Context-Selection MLPs choose *where to look* in the sequence, the Relevance-Filtering MLP chooses *what to keep* at the feature level.

---

## Functional Description
This MLP produces **relevance-weight vectors** that amplify useful semantic features and downweight unhelpful or noisy ones.

- **Feature-level filtering**, selecting meaning components appropriate for the current task or context  
- **Noise suppression**, reducing irrelevant entities, off-topic semantic drift, or stale conversation threads  
- **Salience sharpening**, strengthening high-value concepts (e.g., the main entity, topic, or variable)  
- **Interaction-dependent filtering**, adjusting relevance based on task mode (explanation, reasoning, rewriting…)  
- **Cascade preparation**, ensuring that entity integration, topic routing, and reasoning layers receive clean inputs  

It provides a foundational layer of *semantic signal hygiene* across the mid-depth model pipeline.

---

## Typical Depth Range
- Typically found in **Middle** depth  
  (see [[Depth Model/Middle]]).  
- Often positioned between semantic-integration layers and task-mode / reasoning components.

---

## Input & Output Features

### Inputs
- Semantic features from:
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]  
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
- Topic and context cues from:
  - [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]]  
- Entity-related signals from:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
- Long-range contextual hints from:
  - [[Bridging Head\|Head-Types-Bridging-Head]]  
  - [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  

### Outputs
- **Relevance-weight vectors** that:
  - enhance key semantic features  
  - suppress irrelevant or conflicting signals  
  - stabilize the active topic and working memory  
- These outputs feed directly into routing, reasoning, topic, and context layers.

---

## Interaction with Attention Heads
Relevance-filtered features are consumed by:

- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  
- [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  

These heads rely on relevance-filtered features to prioritize correct context, entities, and reasoning paths.

---

## Behavioral Examples

### Example 1 — Filtering irrelevant entities
**Input:**  
*“Marie Curie discovered radium. Einstein later developed relativity. What did Curie discover?”*  
**Behavior:**  
Filters out “Einstein/relativity” features when answering the final question.

---

### Example 2 — Preventing topic drift
**Input:**  
*“Explain recursion in programming.”*  
**Behavior:**  
Suppresses unrelated CS concepts and strengthens recursion-specific semantics.

---

### Example 3 — Selecting the correct referent in multi-topic text
**Input:**  
*“Paris is beautiful in spring. Meanwhile, London is preparing for elections. Why is it beautiful?”*  
**Behavior:**  
Filters to “Paris” semantics and suppresses London context.

---

### Example 4 — Clarifying active variables during math reasoning
**Input:**  
*“Let x be the number of apples and y be the number of oranges. If x = 4y…”*  
**Behavior:**  
Strengthens the variables x and y and suppresses unrelated semantic noise.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Semantic & Reasoning** (PRIMARY) | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]], [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]], [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]], [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[Explanation Head\|Head-Types-Explanation-Head]] | [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[State-Tracking Head\|Head-Types-State-Tracking-Head]], [[Bridging Head\|Head-Types-Bridging-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |

---

## Notes
- Relevance filtering is a foundational stage of semantic organization and prevents early drift in reasoning.  
- Works closely with Topic-Routing MLPs and Context-Selection MLPs to stabilize the model’s interpretive space.  
- Large models typically include multiple variants specializing in entity relevance, topic relevance, or long-range relevance.  
- Plays a major role in coherent long-context reasoning, summarization, and multi-turn dialogue.
