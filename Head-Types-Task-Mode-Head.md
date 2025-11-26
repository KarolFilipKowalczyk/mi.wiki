## Canonical Name
**Task-Mode Head**  
(also: *task head*, *intent head*, *mode head*)

---

## Summary
A **Task-Mode Head** determines what kind of task the user is asking for—such as summarization, explanation, translation, or code generation.  
It enables the model to apply the correct processing strategy by writing mode-specific embeddings that shape downstream reasoning and formatting.  
Its defining role is classifying and encoding the user’s intended task early in the sequence.

---

## Functional Description
Task-Mode Heads read user instructions and early context to infer the intended operation type. They detect patterns such as “summarize,” “compare,” “translate,” or “write code,” then write a task embedding into the residual stream that conditions subsequent processing. These embeddings influence output style, structure, and reasoning depth.

Key operations include:
- **Task Classification**: identifies user intent from verbs, request structure, and format cues.  
- **Mode Embedding**: injects a mode-specific vector into the residual stream.  
- **Routing Prep**: prepares later router and formatting heads to activate appropriate patterns.  
- **Disambiguation**: distinguishes ambiguous requests via semantic cues.

These heads operate across early-to-middle layers and coordinate with instruction and router heads.

---

## Attention Pattern
Typical behavior:

- strong attention to imperative verbs and task-type keywords  
- selective attention to user-request structure (e.g., “In bullet points…”)  
- reduced attention to background context during classification  
- distinct early diagonal pattern correlating with instruction tokens

---

## Typical Depth Range
Task-Mode Heads are mainly found in:

- [[Depth Model/Middle]]

with early contributions from instruction heads.

---

## Behavioral Examples

### Example 1: Summarization detection
**Input:**  
*Summarize the following article about solar energy.*

**Behavior:**  
The head recognizes “summarize” as a mode selection cue.

**Effect:**  
Downstream layers produce a condensed, high-level output.

---

### Example 2: Code generation detection
**Input:**  
*Write Python code that sorts a list.*

**Behavior:**  
The head identifies programming intent and triggers coding mode.

**Effect:**  
The model outputs a code block formatted appropriately.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Instruction & Intent** (PRIMARY) | [[Task Mode Detection\|Mechanisms-Task-Mode-Detection]] | [[Instruction Head\|Head-Types-Instruction-Head]], [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Routing Control\|Mechanisms-Routing-Control]] | [[Router Head\|Head-Types-Router-Head]], [[Focus Head\|Head-Types-Focus-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes
- One of the most influential early heads for controlling generation style.  
- Helps avoid incorrect output types such as prose when code is requested.  
- Works closely with router and output-specification heads.
