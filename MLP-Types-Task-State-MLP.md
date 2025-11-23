## Canonical Name
**Task-State Multi-Layer Perceptron (MLP)**  
(also: *task-mode MLP*, *operation-state MLP*, *instruction-state MLP*)

## Summary
The Task-State MLP maintains and updates the model’s **internal task state**—a latent representation of *what task the model is currently performing* and *what stage of that task it is in*.  
It enables the transformer to remain consistent across multi-step instructions, structured reasoning, multi-turn dialogues, and procedural outputs.

This MLP is crucial for maintaining **mode awareness** such as:
- *summarizing*,  
- *explaining*,  
- *listing*,  
- *translating*,  
- *reasoning step-by-step*,  
- *writing in JSON*,  
and transitioning between these when the prompt changes.

---

## Functional Description
- Encodes **task intent** and **current task phase** into latent vectors.  
- Maintains internal state across:
  - multi-sentence instructions  
  - structured procedures  
  - chain-of-thought / multi-step reasoning  
  - format-specific tasks (JSON, code, tables)  
- Updates the task state when:
  - user issues a new instruction  
  - a subtask begins or ends  
  - narrative/format mode changes  
- Helps ensure output remains aligned with the intended mode even after many tokens.

It acts as the model’s **working-memory controller for task execution**.

---

## Typical Depth Range
- Concentrated in **Middle → Late Middle** layers (see [[Depth Model/Middle]]).  
- Often sits just above semantic interpretation layers and just below formatting/response layers.  
- Works closely with reasoning, structure, and schema MLPs.

---

## Input & Output Features

### Inputs
- Instruction cues from [[MLP Types/Instruction-Cue MLP]].  
- Schema activations from [[MLP Types/Schema-Retrieval MLP]].  
- Semantic transformations from [[MLP Types/Semantic-Transformation MLP]].  
- Entity and contextual information from [[MLP Types/Entity-Integration MLP]].  
- Task-related signals from:
  - [[Head Types/Task-Mode Head]]  
  - [[Head Types/Reasoning-Oversight Head]]  
  - [[Head Types/Local-Pattern Head]]

### Outputs
- **Task-state vectors**, encoding:
  - current task mode (summary/explanation/listing/translation/etc.)  
  - task substage  
  - reasoning phase  
  - formatting expectations  
  - constraints from user instructions  
- These vectors determine how later layers interpret and shape the output.

---

## Interaction with Attention Heads
Consumed by heads responsible for:
- [[Head Types/Task-Mode Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Completion-Stabilization Head]]  
- [[Head Types/Explanation Head]]

These heads translate the task-state vector into coherent continuation behavior.

---

## Associated Mechanisms
- [[Mechanisms/Task-State Tracking]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Formatting Preparation]]

---

## Associated Circuits
Heavily involved in:
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Output-Formatting Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Task-Mode Circuit]]

These circuits rely on stable task-state tracking to remain aligned across long outputs.

---

## Behavioral Examples

### **Example 1 — Maintaining task mode across long outputs**
**Input:**  
`"Summarize the following article in two paragraphs."`

**Behavior:**  
- Initializes “summary mode” and “two-paragraph format” in task state.  
- Maintains these constraints across the output.

**Effect:**  
The model produces exactly two paragraphs, remaining in summary mode.

---

### **Example 2 — Switching modes mid-response**
**Input:**  
`"Explain the process, then list the three main factors."`

**Behavior:**  
- MLP first activates “explanation mode.”  
- After detecting the transition phrase, it switches to “list mode.”

**Effect:**  
Output cleanly transitions from prose explanation → numbered list.

---

### **Example 3 — Maintaining reasoning-state for multi-step inference**
**Input:**  
`"Solve the equation step by step."`

**Behavior:**  
- Task-state MLP activates chain-of-thought phase markers.  
- Ensures multi-step reasoning persists across the derivation.

**Effect:**  
Output follows a coherent step sequence without drifting.

---

### **Example 4 — Persistent task mode in multi-turn dialogue**
**Dialogue:**  
User: `"Help me debug this Python script."`  
Later: `"Now explain why the bug happens."`

**Behavior:**  
- Maintains long-term “debugging task” context.  
- Updates subtask to “explain cause.”

**Effect:**  
The model provides a causal explanation consistent with prior debugging steps.

---

## Notes
- Works closely with [[MLP Types/Reasoning-Step MLP]] to encode substep transitions.  
- Often polysemantic: one direction may encode several related task states.  
- Large models typically contain multiple Task-State MLPs specializing in:
  - prose tasks vs. technical tasks  
  - reasoning vs. formatting  
  - multi-turn vs. single-turn tasks  
- Critical for ensuring the model “sticks to the plan” across long outputs or dialogue contexts.
