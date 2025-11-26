## Canonical Name
**Output Specification Head**  
(also: *format-request head*, *instruction-formatting head*, *spec-enforcement head*)

---

## Summary
An **Output Specification Head** detects when the user requests a specific output format—such as JSON, bullet points, code blocks, tables, or a fixed number of sentences.  
It enables the model to honor structural constraints by identifying explicit formatting instructions and propagating them into downstream generation.  
Its defining characteristic is selective attention to phrases that describe how the output should be structured rather than what it should contain.

---

## Functional Description
An Output Specification Head identifies explicit user constraints on output format and translates them into structural signals in the residual stream. It attends to tokens and phrases such as *“respond in JSON”*, *“give a list”*, *“write in code”*, *“use bullet points”*, or *“in exactly three sentences”*. These cues establish formatting rules that downstream heads and MLPs use to enforce schema consistency, list structure, or other layout requirements.

Key operations include:
- **Format cue detection:** identifies user-specified structural requirements.  
- **Structural-constraint propagation:** writes latent signals that sustain format expectations across the output.  
- **Compatibility checking:** aligns output schema with task mode and reasoning structure.  
- **Format switching:** adapts generation when the user changes formatting mid-prompt.

These heads operate across medium spans of the prompt and collaborate with formatting mechanisms to ensure structurally valid outputs.

---

## Attention Pattern
Typical behavior:

- strong attention to tokens like *JSON*, *list*, *bullet points*, *table*, *code*, *three sentences*  
- emphasis on phrasing near the beginning of the prompt where specs often appear  
- moderate long-range attention when users specify formatting later in multi-part prompts  
- attention bands highlighting structural keywords rather than semantic content

---

## Typical Depth Range
Output Specification Heads are mainly found in:

- [[Depth Model/Early]]

with format enforcement strengthened in [[Depth Model/Middle]] and finalized in [[Depth Model/Late]] formatting heads.

---

## Behavioral Examples

### Example 1: Detecting a JSON specification

**Input:**  
*Respond in JSON with the fields "name", "rating", and "summary".*

**Behavior:**  
The head attends to *Respond in JSON* and the field labels, extracting explicit schema constraints.

**Effect:**  
The model produces JSON-formatted output with the required fields.

---

### Example 2: Detecting bullet-point output

**Input:**  
*Give me the key takeaways as bullet points.*

**Behavior:**  
The head highlights *bullet points* and *key takeaways*, extracting a list-structured output spec.

**Effect:**  
The model outputs a bulleted list rather than prose.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Output Formatting & Rewrite** (PRIMARY) | [[Formatting Preparation\|Mechanisms-Formatting-Preparation]] | [[Output Schema Head\|Head-Types-Output-Schema-Head]], [[List Structure Head\|Head-Types-List-Structure-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task Mode Detection\|Mechanisms-Task-Mode-Detection]] | [[Instruction Head\|Head-Types-Instruction-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Task State MLP\|MLP-Types-Task-State-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes
- Ensures the model conforms to explicit user specifications regarding output format.  
- Works jointly with schema-enforcement and formatting mechanisms to maintain structural correctness.  
- Helps prevent drift from the requested format even during long or complex responses.
