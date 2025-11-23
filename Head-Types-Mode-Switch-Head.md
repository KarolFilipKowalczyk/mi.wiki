## Canonical Name
**Mode-Switch Head**  
(also: *mode-transition head*, *context-switch head*, *task-mode activator*)

## Summary
A **Mode-Switch Head** detects when the model should *change* its operational mode — for example, shifting from narrative mode to explanation mode, from answering to summarizing, or from natural language to code-generation behavior.  
These heads do not identify the task themselves (that is the job of Instruction Heads). Instead, they **trigger the internal transition** to the new mode.

Mode-Switch Heads enable smooth pivoting between tasks in mixed or changing contexts.

---

## Functional Description
Mode-Switch Heads:

- detect mode-transition cues (“Now summarize:”, “Rewrite this”, “In Python:”)
- shift the model from one kind of processing to another  
- activate latent mode embeddings stored in MLPs  
- suppress context irrelevant to the new mode  
- reinforce task-mode features (formatting, reasoning style, schema)  
- help maintain consistency once the mode has changed  

They are the “gear-shifting” heads of the Task-Mode Circuit.

---

## Attention Pattern
Typical attention behavior:

- strong peaks on tokens or phrases that signal a mode change  
- attention to instruction pivots (“Now…”, “Instead…”, “Rewrite…”, “In contrast…”)  
- attention to structural markers of target mode (e.g., quotes for translation, code fences for coding)  
- sometimes attends backward to earlier instructions to maintain coherence

Mode-Switch Heads often show sharper transitions than Topic-Relevance or Router Heads.

---

## Typical Depth Range
Most commonly found in:

- [[Depth Model/Early]] — detecting mode-switch tokens  
- [[Depth Model/Middle]] — activating and propagating the new mode  

They rarely appear in Late layers.

---

## Implementation & MLP Interaction
Associated MLPs:

- store latent “mode embeddings” (explanation mode, list mode, code mode, translation mode)
- propagate the selected mode forward  
- adjust semantic routing signals  
- enforce mode-specific structures or constraints  

Mode-Switch Heads feed these MLPs the correct trigger context.

---

## Associated Mechanisms
Mode-Switch Heads support:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Sequential Continuation]] (mode-specific output formats)  

They help coordinate several mechanisms depending on the selected mode.

---

## Associated Circuits
Mode-Switch Heads appear in:

- [[Circuits/Task-Mode Circuit]] (core component)  
- reasoning and explanation circuits (when switching styles)  
- [[Circuits/Output Formatting Circuit]] (switching schema/format)  

General reference: [[Circuits]]

---

## Behavioral Examples

**Pivoting from narrative to explanation**
    
    Input: "Alice went home. Now explain why the sky is blue:"
    Head: attends strongly to “Now explain”

**Switch to translation mode**
    
    Input: "Translate into French: Hello world."
    Head: attends to “Translate into French”

**Switch to code mode**
    
    Input: "Rewrite this in Python:"
    Head: attends to “Python”

**Switch to summarization**
    
    Input: "Given the above text, summarize:"
    Head: reinforces “summarize” and suppresses earlier narrative details

---

## Notes
- Mode-Switch Heads complement Instruction Heads by handling *the transition itself*.  
- They are crucial for multi-turn dialogue and mixed-task prompts.  
- Their behavior becomes stronger with instruction tuning and RLHF.

