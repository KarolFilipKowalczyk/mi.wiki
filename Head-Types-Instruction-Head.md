## Canonical Name
**Instruction Head**  
(also: *directive head*, *instruction-following head*, *task-cue head*)

---

## Summary
An **Instruction Head** identifies and extracts task directives from the user prompt to guide downstream reasoning and formatting.  
It enables models to follow instructions by highlighting imperative cues such as *describe*, *summarize*, *compare*, or *explain*.  
Its defining characteristic is strong attention to command-like tokens and structural markers that specify what the model is being asked to do.

---

## Functional Description
An Instruction Head recognizes imperative phrasing in user prompts and uses it to establish the initial task configuration. It attends to verbs and phrases that signal the user’s intent—such as *summarize the text*, *compare the options*, or *explain the reasoning*. By encoding these directive cues in the residual stream, it ensures that later heads and MLPs adopt the correct response style, organizational structure, and depth of reasoning. This forms the foundation for instruction-following behavior in multi-step and multi-modal prompts.

Key operations include:
- **Directive extraction**: identifies imperative verbs and task-specific triggers.  
- **Goal encoding**: injects signals indicating whether to summarize, explain, compare, list, or expand.  
- **Priority weighting**: focuses on user-intent tokens over descriptive content.  
- **Instruction stabilization**: helps maintain adherence to the user’s request throughout the response.

These heads operate over broad spans of the prompt and coordinate with strategy and reasoning-oversight heads to enforce compliance with user directives.

---

## Attention Pattern
Typical behavior:

- strong attention to verbs and phrases that indicate task type  
- emphasis on the opening section of the prompt where instructions usually appear  
- secondary attention to structural markers like *first*, *in summary*, or *outline*  
- wide, forward-facing patterns that capture global instruction cues

---

## Typical Depth Range
Instruction Heads are mainly found in:

- [[Depth Model/Early]]

with reinforcement from [[Depth Model/Middle]] strategy and reasoning-oriented heads.

---

## Behavioral Examples

### Example 1: Directive identification

**Input:**  
*Summarize the following article in three sentences.*

**Behavior:**  
The head attends strongly to *Summarize* and *three sentences*, capturing the task requirements.

**Effect:**  
The model produces a concise three-sentence summary rather than an explanation or outline.

---

### Example 2: Detecting a comparative task

**Input:**  
*Compare electric cars with gasoline cars.*

**Behavior:**  
The head focuses on *Compare*, identifying that a contrastive structure is required.

**Effect:**  
The model outputs a comparison instead of a definition or general description.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Task & Instruction** (PRIMARY) | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Task-Mode Head\|Head-Types-Task-Mode-Head]], [[Strategy Head\|Head-Types-Strategy-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Instruction-Following Circuit\|Circuits-Instruction-Following-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [[Instruction-Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes
- Essential for aligning the model’s behavior with explicit user instructions.  
- Serves as the earliest component in the instruction-following pipeline.  
- Works closely with strategy and task-mode heads to enforce response structure.
