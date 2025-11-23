## Canonical Name
**Instruction Head**  
(also: *task-detection head*, *directive head*, *mode-switch head*)

## Summary
An **Instruction Head** identifies tokens or phrases that specify the user’s intent — such as *“explain”*, *“translate”*, *“summarize”*, *“list”*, *“fix this code”*, or system/role directives.  
These heads detect *what the task is*, allowing the model to activate the relevant internal mechanisms and circuits.

Instruction Heads are essential for chat-style LLMs and instruction-tuned models.

---

## Functional Description
Instruction Heads:

- detect imperative or directive tokens in user prompts  
- identify the beginning of the user’s instruction  
- interpret phrases like *“Write a poem…”*, *“Explain why…”*, *“Translate this…”*  
- distinguish task types (explanation, reasoning, translation, summarization, coding)  
- help shift the model into the appropriate computational “mode”  
- downweight irrelevant context when a clear instruction appears  

They don’t *perform* the task — they enable the model to know **which task to perform**.

---

## Attention Pattern
Common characteristics:

- strong attention to instruction-defining tokens  
- focus on initial prompt instructions, even if far from the current position  
- attention to special markers like “User:”, “Assistant:”, system messages, metadata  
- often ignores preceding narrative if a clear directive appears later  

These heads often exhibit sharply peaked attention toward the task-defining region.

---

## Typical Depth Range
Instruction Heads primarily appear in:

- [[Depth Model/Early]] (detecting imperative tokens)  
- [[Depth Model/Middle]] (task-mode integration)

Some models also show Late-stage refinement for instruction-following consistency.

---

## Implementation & MLP Interaction
MLPs associated with Instruction Heads often:

- encode task-mode embeddings (explain, translate, summarize, code)  
- propagate “instruction detected” signals forward  
- influence Semantic Routing and Next-Token Structuring  
- suppress tokens inconsistent with the requested format  

These interactions enable rapid task switching.

---

## Associated Mechanisms
Instruction Heads are central to:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Sequential Continuation]] (when tasks have list-like output)  
- [[Mechanisms/Factual Recall]] (for QA tasks)

---

## Associated Circuits
Instruction Heads appear in:

- task-mode circuits (explanation, translation, rewrite, summarization)  
- [[Circuits/Output Formatting Circuit]] (task-specific schema activation)  
- QA and reasoning circuits (routing questions to the correct context)

General reference: [[Circuits]]

---

## Behavioral Examples

**Basic instruction detection**
    
    Input: "Explain how photosynthesis works."
    Head: attends strongly to “Explain”.

**Instruction appearing late**
    
    Input: "Here is some background... Now summarize this:"
    Head: jumps to “summarize” tokens.

**Task-switching**
    
    Input: "Translate this to French: Hello, world."
    Head: attends to “Translate”.

**Special role markers**
    
    Input:
      System: "You are an assistant."
      User: "Write a bulleted list..."
    Head: attends to the user directive over prior text.

---

## Notes
- Instruction Heads are central to instruction-tuned LLMs.  
- They provide the trigger for Semantic Routing and task-specific circuits.  
- Their presence is highly strengthened during RLHF and supervised fine-tuning.

