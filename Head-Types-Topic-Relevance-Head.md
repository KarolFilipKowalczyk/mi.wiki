## Canonical Name
**Topic Relevance Head**  
(also: *relevance-scoring head*, *topic-focus head*, *context-relevance head*)

---

## Summary
A **Topic Relevance Head** determines which parts of the input are relevant to the user’s query and which should be ignored or deprioritized.  
It filters distractors—off-topic entities, unrelated sentences, or tangential details—and highlights content most important for the model’s reasoning.  
Its defining characteristic is strong, selective attention to topic-bearing tokens that match the user’s intent.

---

## Functional Description
A Topic Relevance Head evaluates the semantic match between the user’s request and the surrounding context. It attends strongly to tokens that are topically aligned—such as domain terms, key entities, or structural cues—and suppresses irrelevant or misleading segments. By writing relevance-weighted features into the residual stream, it shapes downstream reasoning, retrieval, and summarization systems toward the parts of the text that matter.

Key operations include:
- **Topic alignment:** identifies which tokens match the subject or domain of the query.  
- **Distractor suppression:** reduces emphasis on off-topic fragments or secondary narrative details.  
- **Relevance signaling:** writes latent vectors encoding which content should drive reasoning or retrieval.  
- **Context prioritization:** improves focus for long inputs, multi-topic prompts, and summarization tasks.

These heads appear across early and middle layers, enabling efficient routing of attention and semantic filtering.

---

## Attention Pattern
Typical behavior:

- sharp attention peaks on domain-specific or question-relevant terms  
- low-magnitude attention toward unrelated narrative or descriptive details  
- occasional cluster patterns, reflecting category- or topic-level grouping  
- diagonal reinforcement when summarizing or answering questions about long content

---

## Typical Depth Range
Topic Relevance Heads are mainly found in:

- [[Depth Model/Early]] → [[Depth Model/Middle]]

where global topic understanding and semantic filtering occur.

---

## Behavioral Examples

### Example 1: Filtering irrelevant story details

**Input:**  
*The castle was surrounded by fields of barley.  
Marie Curie discovered radium in 1898.  
Explain how radiation is used in medicine.*

**Behavior:**  
The head attends to *radiation*, *medicine*, *radium*, and *Curie*, ignoring the castle sentence.

**Effect:**  
The model bases its answer on the scientific content, not the narrative filler.

---

### Example 2: Relevance detection in a multi-topic question

**Input:**  
*Compare the economic impact of solar power and explain the structure of a solar cell.*

**Behavior:**  
The head highlights *economic impact* and *solar cell*, distinguishing between two related but separate tasks.

**Effect:**  
The model responds with appropriately separated and relevant content sections.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Routing & Relevance** (PRIMARY) | [[Relevance Filtering\|Mechanisms-Relevance-Filtering]] | [[Focus Head\|Head-Types-Focus-Head]], [[Copy Suppression Head\|Head-Types-Copy-Suppression-Head]] | [[Latent Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Semantic Disambiguation\|Mechanisms-Semantic-Disambiguation]] | [[Entity Head\|Head-Types-Entity-Head]], [[Coreference Head\|Head-Types-Coreference-Head]] | [[Entity Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |

---

## Notes
- Essential for summarization, Q&A, multi-topic prompts, and long-context reasoning.  
- Often co-activates with Focus Heads and Copy Suppression Heads to maintain semantic coherence.  
- Strongly influences which parts of long inputs are preserved or dropped during reasoning.
