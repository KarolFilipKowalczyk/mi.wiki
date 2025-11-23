## Canonical Name
**Instruction-Cue Multi-Layer Perceptron (MLP)**  
(also: *instruction-signal MLP*, *directive-cue MLP*, *command-intent MLP*)

## Summary
The Instruction-Cue MLP identifies early **instructional markers** in user text—imperatives, requests, question structures, explicit directives, and “do X”-style prompts—and converts them into stable instruction-feature directions in the residual stream.  
These signals establish *“the user is asking for an action”*, enabling downstream task-mode, formatting, reasoning, and safety pathways to activate correctly.

It is the MLP analogue of early Instruction & Intent heads, complementing [[Head Types/Instruction Head]].

---

## Functional Description
- Detects lexical and syntactic cues associated with instructions:
  - imperative verbs (“list”, “describe”, “summarize”, “compare”)
  - meta-directives (“explain”, “show”, “write”, “compute”)
  - question markers (“?”, “how”, “why”)
  - explicit operational triggers (“step-by-step”, “in JSON”, “as a table”)
- Converts these cues into low-dimensional instruction features used across the stack.
- Distinguishes between:
  - *instruction* vs. *description*
  - *query* vs. *statement*
  - *directive* vs. *narration*
- Normalizes instruction cues across styles:
  “Explain recursion.”  
  “Please explain recursion.”  
  “Can you explain recursion?”  
  → same instruction-activation pattern.

---

## Typical Depth Range
- Primarily **Early** depth, very similar to [[Depth Model/Early]].  
- Often clustered just after lexical and delimiter MLPs.  
- Provides inputs to Middle-layer [[Head Types/Task-Mode Head]].

---

## Input & Output Features

### Inputs
- Lexical cue refinements from [[MLP Types/Lexical-Feature MLP]].  
- Structural signals from [[MLP Types/Delimiter-Normalization MLP]] and [[MLP Types/Boundary-Signal MLP]].  
- Early-attention signals from:
  - [[Head Types/Instruction Head]]  
  - [[Head Types/System-Prompt Head]]

### Outputs
- Stable **instruction-feature directions** such as:
  - “imperative cue present”
  - “explicit request”
  - “question requiring answer”
  - “format-specific directive”
- Signal strength correlates with clarity of instruction.  
- Provides these signals to task-mode MLPs and instruction-following circuits.

---

## Interaction with Attention Heads

Instruction-feature outputs are consumed by:

- [[Head Types/Instruction Head]]  
- [[Head Types/System-Prompt Head]]  
- [[Head Types/Task-Mode Head]]  
- [[Head Types/Mode-Switch Head]]

These heads use the signal to classify request type, decide whether to adopt a task mode, and determine whether to switch from one mode to another.

---

## Associated Mechanisms
- [[Mechanisms/Content Detection]] (instruction phrases often act as “safe request” markers)  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Pattern Completion]] (task framing shapes expected continuation patterns)  
- [[Mechanisms/Output Schema Enforcement]]

---

## Associated Circuits
Instruction-Cue MLPs appear early in circuits governing:

- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Task-Mode Circuit]]  
- [[Circuits/Reasoning Circuit]] (activates reasoning-mode transitions)  
- [[Circuits/Output-Formatting Circuit]] (detects format requests early)

They help direct computation toward the appropriate reasoning or formatting sub-path.

---

## Behavioral Examples

### **Example 1 — Imperative command detection**

**Input:**  
`"Summarize the following text."`

**Behavior:**  
- Strong activation of the “imperative instruction” feature direction.  

**Effect:**  
The model unambiguously treats this as a task directive, not narrative text.

---

### **Example 2 — Polite phrasing normalized to same instruction**

**Input:**  
`"Could you please explain how blockchains work?"`

**Behavior:**  
- Despite indirect phrasing, the MLP emits strong instruction signals (explain + question).

**Effect:**  
Downstream heads classify this as an instruction identical to “Explain how blockchains work.”

---

### **Example 3 — Format-specific instruction detection**

**Input:**  
`"Provide the answer in JSON with fields 'name' and 'value'."`

**Behavior:**  
- Detects the directive verbs (“provide”) plus format cue (“in JSON”).

**Effect:**  
Biases late formatting circuits:
- [[Head Types/Output-Schema Head]]  
- [[Head Types/List-Structure Head]]  
- [[Head Types/Format-Consistency Head]]

---

### **Example 4 — Distinguishing narrative from instruction**

**Input:**  
`"He told her to describe the painting."`

**Behavior:**  
- The Instruction-Cue MLP suppresses instruction activation because the user is *reporting* an instruction inside narrative text.

**Effect:**  
Prevents accidental task-mode activation.

---

## Notes
- Often appears before or alongside early safety MLPs because instruction clarity affects safety routing.  
- Large models may have multiple variants: question-specific cue MLPs, format-specific cue MLPs, imperative-specific cue MLPs.  
- Plays a major role in reducing ambiguity between *“tell me about X”* vs. *“X is …”*.

