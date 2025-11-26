## Canonical Name
**Focus Head**  
(also: *attention-focus head*, *semantic-focus head*, *content-prioritization head*)

---

## Summary
A **Focus Head** identifies which specific parts of the context should receive heightened attention for the current task.  
It sharpens the model’s internal focus by amplifying key phrases, entities, or concepts while downplaying secondary material.  
Its defining characteristic is high-contrast attention that strengthens the most relevant tokens for downstream reasoning.

---

## Functional Description
A Focus Head refines the model’s attention distribution by selectively boosting the residual-stream contribution of tokens that matter for the task at hand—such as primary entities, main claims, domain terms, or crucial instructions. It helps the model avoid drifting through long or complex contexts by anchoring generation to the most important semantic elements. Unlike Topic Relevance Heads (which broadly identify relevance), Focus Heads provide **fine-grained prioritization** of specific tokens within the relevant region.

Key operations include:
- **Salience amplification:** increases the weight of contextually important tokens.  
- **Fine-grained filtering:** identifies and suppresses secondary details or filler text.  
- **Semantic anchoring:** ensures that downstream reasoning or retrieval stays tied to core elements.  
- **Task-specific emphasis:** highlights parts of the prompt that define or constrain the requested output.

Focus Heads thus serve as local "attention sharpening" components within the relevance pipeline.

---

## Attention Pattern
Typical behavior:

- sharp peaks on highly relevant nouns, verbs, or domain terms  
- troughs over irrelevant clauses or scene-setting details  
- token-level contrast stronger than Topic Relevance Heads  
- sometimes displays multi-peak clusters when multiple focal points are required

---

## Typical Depth Range
Focus Heads are typically found in:

- [[Depth Model/Early]] → [[Depth Model/Middle]]

where fine-grained relevance refinement is most effective.

---

## Behavioral Examples

### Example 1: Sharpening focus in a mixed-content prompt

**Input:**  
*Einstein was born in Ulm.  
His work on general relativity revolutionized physics.  
Write a summary of the theory of general relativity.*

**Behavior:**  
The head strongly highlights *general relativity*, *theory*, *Einstein’s work*, ignoring biographical filler.

**Effect:**  
The summary centers on the theory, not his birthplace.

---

### Example 2: Focusing on the true question

**Input:**  
*The device uses lithium-ion cells and carbon fiber casing.  
How long does the battery last on a single charge?*

**Behavior:**  
The head focuses on *battery*, *single charge*, and *last*, ignoring the unrelated materials.

**Effect:**  
The answer addresses battery life exactly.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Routing & Relevance** (PRIMARY) | [[Relevance Filtering\|Mechanisms-Relevance-Filtering]] | [[Topic Relevance Head\|Head-Types-Topic-Relevance-Head]], [[Copy Suppression Head\|Head-Types-Copy-Suppression-Head]] | [[Latent Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Semantic Disambiguation\|Mechanisms-Semantic-Disambiguation]] | [[Entity Head\|Head-Types-Entity-Head]] | [[Entity Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |

---

## Notes
- Works alongside Topic Relevance Heads: relevance determines *where*, focus determines *which tokens*.  
- Essential for long-context reasoning, summarization, and factual question answering.  
- Improves clarity and reduces hallucination by anchoring the model’s attention to the core topic.
