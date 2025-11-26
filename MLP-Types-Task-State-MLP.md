## Canonical Name
**Task-State Multi-Layer Perceptron (MLP)**  
(also: *task-mode MLP*, *operation-state MLP*, *instruction-state MLP*)

---

## Summary
The **Task-State MLP** encodes the model’s current task mode—such as summarizing, explaining, listing, translating, or reasoning step-by-step—into stable latent vectors.  
These vectors maintain consistency across long outputs or multi-turn interactions, ensuring the model stays aligned with the requested operation.  
It serves as a task-control hub that stabilizes mode transitions triggered by instructions, topic cues, or structural prompts.

---

## Functional Description
The Task-State MLP transforms instruction cues, contextual signals, and semantic structure into compact representations describing the active task and its substage. It updates these internal states as instructions shift, subtasks begin or end, or the output format changes.

- **Mode activation**, marking summary, explanation, list, translation, or reasoning modes  
- **Substage encoding**, capturing progress within multi-step or multi-part tasks  
- **Format-state tracking**, marking expectations such as JSON, table, or code outputs  
- **Task transition control**, switching modes when new directives appear  
- **Coherence maintenance**, preserving mode stability across long continuations  

These vectors guide downstream reasoning, formatting, and structural modules to remain task-aligned.

---

## Typical Depth Range
- Primarily active in **Middle** depth regions  
  (see [[Depth Model/Middle]]).  
- Positioned after instruction-cue and semantic-integration MLPs but before late formatting behavior.

---

## Input & Output Features

### Inputs
- Instructional signals from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Semantic and contextual features from:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]
- Entity and discourse cues from:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]]  
- Task-oriented attention from:
  - [[Task-Mode Head\|Head-Types-Task-Mode-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]

### Outputs
- **Task-state vectors**, such as:
  - summary mode  
  - explanation mode  
  - listing mode  
  - translation mode  
  - step-by-step reasoning mode  
- **Substage cues**, such as:
  - “in-progress explanation”  
  - “list phase active”  
  - “reasoning step ongoing”  
- **Formatting expectations**, aligning with schema- or structure-sensitive heads.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Task-Mode Head\|Head-Types-Task-Mode-Head]]  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  

These heads read the task-state vector to maintain coherent operation and decide when to transition between explanation, reasoning, list production, or structured output.

---

## Behavioral Examples

### Example 1 — Maintaining task mode across long outputs
**Input:**  
*Summarize the following article in two paragraphs.*  
**MLP Operation:**  
*Activates a summary-mode state and encodes a two-paragraph formatting expectation.*  
**Effect:**  
*The model maintains summary mode and produces a length-constrained two-paragraph output.*

---

### Example 2 — Switching modes mid-response
**Input:**  
*Explain the process, then list the three main factors.*  
**MLP Operation:**  
*Initializes explanation mode, then transitions to list mode when the instruction shift is detected.*  
**Effect:**  
*The model cleanly shifts from prose explanation to a structured list.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Instruction & Intent** (PRIMARY) | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Task-Mode Head\|Head-Types-Task-Mode-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]], [[Instruction Head\|Head-Types-Instruction-Head]] | [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Output-Schema Head\|Head-Types-Output-Schema-Head]], [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |

---

## Notes
- Strongly influences stability in multi-step reasoning, list generation, and structured outputs.  
- Often co-occurs with Topic-Mode and Instruction-Cue MLPs to jointly define the operational context.  
- Larger models may distribute task-state tracking across multiple adjacent layers for finer granularity.  
