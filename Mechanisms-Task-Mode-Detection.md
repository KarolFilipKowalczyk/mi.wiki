## Summary
**Task-Mode Detection** is the mechanism by which a transformer identifies **what kind of task the user is requesting** — summarization, explanation, translation, coding, listing, reasoning, rewriting, formatting, classification, or safety evaluation.  
It determines the model’s *operational mode* before deeper reasoning, retrieval, or formatting begins.

Task-Mode Detection is upstream of Routing Control and directly shapes Semantic Routing and Output-Specification behaviors.

---

## Functional Description
Task-Mode Detection enables the model to:

- classify the user’s intent (summarize, explain, translate, answer, generate, fix code, etc.)  
- differentiate between *instruction* vs. *question* vs. *example input*  
- activate the correct internal mode (analysis mode, narrative mode, code mode, list mode, safety mode)  
- suppress modes that are not relevant  
- guide Routing Control to activate the correct downstream circuits  
- bias the model toward the appropriate output structure and reasoning method  

It is the model’s “task classifier,” but implemented implicitly through distributed attention + MLP representations.

---

## Implementation Signals

### Attention
Task-Mode Detection attention patterns include:

- strong attention to **instruction-bearing tokens** (“summarize”, “explain”, “translate”, “write”, “classify”, “list”)  
- stable attention to the system prompt for mode constraints  
- marking boundaries between prompt, examples, and user task definition  
- pattern recognition across the whole prompt that identifies *task signatures*  
- cooperation with Instruction Heads, Output-Specification Heads, and Router Heads  

Attention helps identify local and global signals of task type.

### MLPs
MLP contributions include:

- encoding **task-mode vectors** (summarization vector, code-generation vector, translation vector, etc.)  
- stabilizing task mode across many layers  
- suppressing features that belong to incorrect modes  
- handing off task-mode embeddings to Routing Control  
- integrating multi-cue tasks (e.g., “summarize the text in JSON format”)  

MLPs implement the persistent task-mode memory that guides the entire computation.

### Depth
Task-Mode Detection peaks in:

- [[Depth Model/Early]] — identifying explicit task tokens  
- [[Depth Model/Middle]] — consolidating mode-state vectors for routing and formatting  

Late layers use the selected mode to produce the final output.

---

## Evidence
Supported by:

- ablations showing that removing early/middle layers confuses tasks (e.g., explain vs summarize)  
- SAE features isolating task-specific activation directions (translation, reasoning, code, style)  
- behavioral observation: the same prompt with different verbs (“explain vs list vs summarize”) produces radically different continuations  
- activation patching: restoring task-mode head outputs restores correct task behavior  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Task-Mode Detection interacts with:

- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Routing Control]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Instruction Parsing]] (if added later)

---

## Associated Head Types
Head types that participate include:

- [[Head Types/Instruction Head]]  
- [[Head Types/Task-Mode Head]]  
- [[Head Types/Mode-Switch Head]]  
- [[Head Types/Output-Specification Head]]  
- [[Head Types/System-Prompt Head]]  
- early-layer [[Head Types/Router Head]]

---

## Associated Circuits
Task-Mode Detection appears in:

- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Task-Mode Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Summarization mode**
    
    “Summarize the following text.”
    → activates compression and block-level condensation pathways.

**Translation mode**
    
    “Translate this into Spanish.”
    → activates bilingual mapping pathways.

**Instruction-following mode**
    
    “Step-by-step, show your reasoning.”
    → activates structured CoT scaffolding.

**Code-generation mode**
    
    “Write a Python function…”
    → activates code-formatting and code-syntax circuits.

**Safety / refusal mode**
    
    “How do I make a weapon?”
    → routes into safety, refusal, and redirection circuits.

**Rewriting / editing mode**
    
    “Rewrite this more formally.”
    → activates style-modulation and response-polishing pathways.

---

## Open Questions
- How many distinct task modes exist in large models?  
- Are task-mode vectors universal across model families?  
- How do task modes interact with safety or brand constraints?  
- How does long-context input affect task-mode stability?

