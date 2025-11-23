## Canonical Name
**Task-Mode Head**  
(also: *task-classification head*, *operation-mode head*, *intent-mode head*)

## Summary
A **Task-Mode Head** is an attention head that detects and stabilizes the **task mode** requested by the user — such as summarization, explanation, translation, reasoning, listing, coding, rewriting, or classification.  
It contributes to the model’s ability to switch between operational modes and ensures that the correct internal computation pathway is activated.

Task-Mode Heads are the attention-level expression of the **Task-Mode Detection** mechanism.

---

## Functional Description
Task-Mode Heads:

- attend strongly to task-defining verbs (“summarize”, “translate”, “explain”, “list”, “write”, “solve”, “rewrite”)  
- distinguish instructions from examples in long prompts  
- stabilize the chosen task mode across depth, preventing mode drift  
- cooperate with Output-Specification and Instruction Heads to determine the expected format  
- help Routing Control select the correct downstream circuits (reasoning, retrieval, formatting, safety)  
- suppress irrelevant or conflicting modes  

These heads help ensure that a model performing *translation* does not drift into *explanation*, or that a *summary* remains a summary.

---

## Attention Pattern
Typical behaviors include:

- attention spikes on verbs that indicate the required operation  
- attention to structural prompts or system messages specifying behavior (“return JSON”, “step-by-step”, “be concise”)  
- focus on parts of the input that help classify the task  
- suppression of context that indicates irrelevant modes  
- stable attention patterns that persist across many tokens in the generation  

Task-Mode Heads operate as **mode anchors** that keep the model aligned with user intent.

---

## Typical Depth Range
Task-Mode Heads tend to appear in:

- [[Depth Model/Early]] — initial detection of task signatures  
- [[Depth Model/Middle]] — stabilization and propagation of mode-state vectors  

Late layers consume the selected mode rather than detecting it.

---

## Implementation & MLP Interaction
MLPs collaborating with Task-Mode Heads:

- encode **task-mode embeddings** corresponding to different operations  
- maintain mode stability across multiple layers  
- integrate multi-part instructions (e.g., “summarize in JSON”)  
- suppress activation of inconsistent modes  
- route control signals to Semantic Routing and Formatting Preparation modules  

MLPs store the persistent representation of “what task are we doing?”

---

## Associated Mechanisms
Task-Mode Heads support:

- [[Mechanisms/Task-Mode Detection]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Routing Control]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Formatting Preparation]]  

---

## Associated Circuits
They appear prominently in:

- [[Circuits/Task-Mode Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Summarization detection**
    
    “Summarize the following text…”
    → head activates summarize mode and suppresses reasoning or narrative modes.

**Translation detection**
    
    “Translate this to French.”
    → activates translation pathways and inhibits explanatory behaviors.

**Reasoning mode**
    
    “Solve this problem step-by-step.”
    → activates multi-step inference and CoT scaffolding circuits.

**Formatting mode**
    
    “Respond in JSON.”
    → interacts with schema and formatting heads.

**Safety / refusal mode**
    
    Detection of disallowed instructions triggers safety-mode routing.

---

## Notes
- Task-Mode Heads are tightly shaped by instruction-tuning and RLHF.  
- They work closely with Mode-Switch Heads, Instruction Heads, and Output-Specification Heads.  
- Weak task-mode detection leads to mode drift (e.g., answering instead of summarizing).  
- Large models typically develop several specialized Task-Mode Heads.

