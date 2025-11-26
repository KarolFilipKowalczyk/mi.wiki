## Canonical Name
**Mode-Switch Head**  
(also: *mode-transition head*, *processing-mode head*, *style-shift head*)

---

## Summary
A **Mode-Switch Head** detects when the model must transition from one processing mode to another—for example, from explanation to summarization, from narrative to analysis, or from natural language to code.  
It enables dynamic adaptation by identifying cues in the prompt or generated text that signal a shift in how the model should structure, interpret, or generate content.  
Its defining characteristic is selective attention to discourse markers, task cues, or formatting transitions that indicate the need to change modes.

---

## Functional Description
A Mode-Switch Head manages transitions between different operational modes by scanning for linguistic and structural cues that indicate a shift in the required task behavior. It integrates semantic indicators, question type changes, structural boundaries, and explicit user directives to determine when the active processing mode should change. After detecting a mode-change event, the head writes a mode-transition signal into the residual stream that biases downstream components toward a new processing style.

Key operations include:
- **Mode-transition detection:** identifies linguistic or structural cues that require switching from one processing regime to another.  
- **Semantic cue integration:** interprets transitions such as explanation → summary, description → instruction, or narrative → reasoning.  
- **Task-adjustment signaling:** writes latent vectors that guide downstream heads and MLPs to adopt the new processing mode.  
- **Continuity enforcement:** ensures that mode transitions occur cleanly and without abrupt shifts in coherence.

These heads operate over medium ranges and coordinate with instruction and task-mode heads to maintain overall task alignment.

---

## Attention Pattern
Typical behavior:

- strong attention to discourse markers like *however*, *in summary*, *next*, or *now instead*  
- selective attention to structural shifts such as new sections, bullet lists, or code blocks  
- integration of global task cues (e.g., switching from answering to summarizing)  
- mixed long-range and local patterns depending on whether the cue is local or global

---

## Typical Depth Range
Mode-Switch Heads are mainly found in:

- [[Depth Model/Middle]]

with support from [[Depth Model/Early]] directive-processing heads and refinement in [[Depth Model/Late]] reasoning heads.

---

## Behavioral Examples

### Example 1: Switching from explanation to summarization

**Input:**  
*Explain how electric cars work. Now summarize the key points.*

**Behavior:**  
The head attends to *Now summarize*, detecting a mode transition from explanation to summary.

**Effect:**  
The model stops explaining and produces a concise summary instead.

---

### Example 2: Switching into code-generation mode

**Input:**  
*Describe the algorithm. Now give me the Python code.*

**Behavior:**  
The head focuses on *give me the Python code*, recognizing a shift into code-generation mode.

**Effect:**  
The model transitions cleanly from natural-language description to code output.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Instruction & Intent** (PRIMARY) | [[Semantic Routing\|Mechanisms-Semantic-Routing]] | [[Instruction Head\|Head-Types-Instruction-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Routing Control MLP\|MLP-Types-Routing-Control-MLP]], [[Topic Routing MLP\|MLP-Types-Topic-Routing-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]], [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task Mode Detection\|Mechanisms-Task-Mode-Detection]] | [[Strategy Head\|Head-Types-Strategy-Head]] | [[Task State MLP\|MLP-Types-Task-State-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes
- Essential for handling prompts with multiple parts or mid-prompt instruction shifts.  
- Helps maintain coherence when user intent changes abruptly.  
- Supports adaptive reasoning by enabling the model to move between explanation, summarization, listing, coding, and narrative modes.
