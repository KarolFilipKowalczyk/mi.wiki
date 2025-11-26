## Canonical Name
**Global-Attention Head**  
(also: *full-context head*, *summary-attention head*, *broad-attention head*)

---

## Summary
A **Global-Attention Head** attends broadly to the entire prompt to integrate long-range context before finalizing generation.  
It enables the model to maintain global coherence, enforce constraints mentioned far earlier, and avoid local myopia.  
Its defining role is supplying whole-document context signals that influence final-layer decisions.

---

## Functional Description
Global-Attention Heads gather information from all parts of the sequence, identifying constraints, themes, and globally relevant tokens. They consolidate dispersed signals—such as length limits, metadata, or core topics—and write them into the residual stream for final integration. This ensures late-stage components consider complete context instead of only local cues.

Key operations include:
- **Full-Context Scanning**: attends widely across the entire sequence.  
- **Global Constraint Detection**: retrieves task requirements mentioned early in the prompt.  
- **Coherence Enforcement**: aligns generation with overarching themes or instructions.  
- **Signal Aggregation**: collects scattered contextual clues into a unified representation.

These heads operate close to the output layer, shaping late formatting, coherence, and constraint compliance.

---

## Attention Pattern
Typical behavior:

- wide, diffuse attention spread across most or all tokens  
- selective strengthening on contextually important global constraints  
- reduced emphasis on local syntactic tokens  
- distinctive “full-band” signature across entire attention map

---

## Typical Depth Range
Global-Attention Heads are mainly found in:

- [[Depth Model/Final]]

where they perform last-stage contextual integration.

---

## Behavioral Examples

### Example 1: Length constraints
**Input:**  
*Write a summary. Keep it under 100 words.*

**Behavior:**  
The head recalls the length constraint from the prompt.

**Effect:**  
The final output remains within the specified limit.

---

### Example 2: Revisiting early context
**Input:**  
*A long story where the main character’s name is given early.*

**Behavior:**  
The head retrieves the name despite large distance.

**Effect:**  
The model maintains consistent naming across the ending.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Routing & Relevance** (PRIMARY) | [[Global Attention Routing\|Mechanisms-Global-Attention-Routing]] | [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]], [[Focus Head\|Head-Types-Focus-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |
| **Output Formatting & Rewrite** (SECONDARY) | [[Completion Stabilization\|Mechanisms-Completion-Stabilization]] | [[Completion-Stabilization Head\|Head-Types-Completion-Stabilization-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |

---

## Notes
- Critical for long-context models where local heads cannot capture global constraints.  
- Avoids contradictions and drift by reinforcing consistent global signals.  
- Cooperates strongly with implicit-RAG routing heads and formatting heads.
