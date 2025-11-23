## Summary
The **Task-Mode Circuit** is the multi-layer computation responsible for detecting the user’s intended task (explain, summarize, translate, answer, list, code, rewrite, etc.) and activating the appropriate internal mechanisms.  
It combines instruction detection, semantic routing, and schema preparation to shift the model into the correct operational mode.

This circuit is heavily strengthened by instruction tuning and RLHF.

---

## High-Level Flow (E → M → L)

1. **Early (instruction detection)**  
   - Instruction Heads detect imperatives (“Explain…”, “Translate…”, “Summarize…”).  
   - System-Prompt and Mode-Switch Heads read metadata or role tokens.  
   - Local-Pattern Heads capture format markers (e.g., “List the following…”).  
   See: [[Depth Model/Early]]

2. **Middle (semantic routing + task identification)**  
   - Router Heads steer computation based on task meaning.  
   - Topic-Relevance and Global-Attention Heads gather context relevant to the task.  
   - MLPs activate latent “task-mode embeddings” (explanation, translation, reasoning, etc.).  
   See: [[Depth Model/Middle]]

3. **Late (task-specific circuit activation)**  
   - Output-Schema Heads shape the expected output format (JSON, bullets, code, etc.).  
   - Strategy and Reasoning-Oversight Heads maintain task-consistent structure.  
   - Name-Mover and Format-Consistency Heads select token categories consistent with the task.  
   See: [[Depth Model/Late]]

The result is a **mode shift** into the correct format, reasoning style, and content strategy.

---

## Components Involved

### Attention Heads
- [[Head Types/Instruction Head]]  
- [[Head Types/Mode-Switch Head]]
- [[Head Types/Router Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/Strategy Head]]

### MLP Blocks
MLPs contribute by:
- encoding task-mode embeddings (e.g., “translation mode”, “explanation mode”)  
- gating downstream mechanisms depending on task  
- amplifying or suppressing different circuits  
- integrating role and instruction signals into a persistent mode state  

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (instruction detection):**
- [[MLP Types/Instruction-Cue MLP]] (detects task-defining instructions)
- [[MLP Types/Feature-Construction MLP]] (builds task-type features)

**Middle Stage (mode activation & routing):**
- [[MLP Types/Task-State MLP]] (core implementation - encodes task-mode embeddings)
- [[MLP Types/Routing-Control MLP]] (gates different computational pathways by task)
- [[MLP Types/Context-Selection MLP]] (selects task-relevant context)
- [[MLP Types/Semantic-Transformation MLP]] (adapts processing to task requirements)

**Late Stage (task-consistent output):**
- [[MLP Types/Formatting-Structure MLP]] (enforces task-appropriate format)
- [[MLP Types/Schema-Retrieval MLP]] (retrieves task-specific schemas)
- [[MLP Types/Response-Polishing MLP]] (refines output for task mode)
- [[MLP Types/Completion-Stabilization MLP]] (maintains task consistency)

MLPs encode persistent task-mode states that gate downstream mechanisms across many tokens.

---

## Associated Mechanisms
The Task-Mode Circuit coordinates:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Pattern Completion]] (for structured tasks)  
- [[Mechanisms/Factual Recall]] (for QA mode)  
- [[Mechanisms/Sequential Continuation]] (for list-like outputs)

---

## Implementation Details

### Attention Signatures
- sharp spikes on explicit instruction tokens  
- jumps to system or role tokens (“User:”, “Assistant:”, metadata)  
- broad global attention to contextual clues for task type  
- routing patterns toward relevant mechanisms  

### Residual + MLP Flow
- residual streams accumulate task-mode embeddings  
- middle → late MLPs maintain the mode across many tokens  
- late layers enforce consistent formatting or reasoning style  

### Multi-Layer Processing
The Task-Mode Circuit is the clearest example of **dynamic computational routing** in transformers.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Explanation mode**
    
    Input: "Explain how photosynthesis works."
    → circuit activates explanation patterns and reasoning structure

**Translation mode**
    
    Input: "Translate this to German: Hello world"
    → activates translation behavior and suppresses extraneous context

**Summarization mode**
    
    Input: "Summarize the following text:"
    → shifts to schema-driven condensation behavior

**Listing mode**
    
    Input: "Give me a list of three benefits of exercise."
    → activates list-formatting tools (bullets, structure alignment)

**Code generation mode**
    
    Input: "Write a Python function that adds two numbers."
    → activates code-schema and formatting circuits

---

## Notes
- Strongly reinforced during instruction tuning and RLHF.  
- These circuits are highly modular — different tasks activate different subcircuits.  
- Larger models exhibit more nuanced and fine-grained task modes.  
- Task-Mode behavior interacts with Output Formatting and Safety Pipeline circuits.

---

## Related pages
- [[Circuits]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Router Head]]  
- [[Mechanisms/Semantic Routing]]  
- [[Depth Model]]