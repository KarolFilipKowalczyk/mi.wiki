# Task-Mode Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Task-Mode Circuit** is the multi-layer computation that detects **what task the user wants** (explain, summarize, translate, list, code, rewrite, answer, etc.) and activates the corresponding internal subcircuits.

It integrates:
- early **instruction detection**,  
- mid-layer **semantic routing & mode embedding**, and  
- late **task-specific structural activation**.

Task-Mode behavior is strongly amplified by instruction tuning and RLHF, which enhance the model’s ability to shift into the correct operational mode automatically.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Instruction Detection**
Early layers identify explicit user commands and structural cues.

- [[Instruction Head\|Head-Types-Instruction-Head]] detects imperative/task-driven prompts  
- [[Task-Mode Head\|Head-Types-Task-Mode-Head]] activates “mode-switch” features  
- [[System-Prompt Head\|Head-Types-System-Prompt-Head]] reads metadata, role tokens, or system instructions  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detects cues such as “List…”, “Summarize…”, “Translate…”

MLP contributions:
- [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]

Crosscoder features create early **task-intent vectors** that persist across depth.

---

### **2. Middle Phase — Semantic Routing & Task Identification**
Middle layers determine which task mode is relevant and route computation accordingly.

Attention components:
- [[Router Head\|Head-Types-Router-Head]] steers information into the correct functional pathway  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] focuses on the task’s object (e.g., the text to summarize)  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] retrieves context needed to perform the task  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] maintains consistency with the interpreted task

MLP contributions:
- [[Task-State MLP\|MLP-Types-Task-State-MLP]] **encodes the task-mode embedding** (explanation, translation, Q&A, listing, coding)  
- [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] gates the activation of task-specific subcircuits  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] selects task-relevant content  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapts processing to match task semantics

CLTs show multi-edge attribution graphs of the form:

*instruction-cue → mode-embedding → routing edges → task-specific feature activation*

---

### **3. Late Phase — Task-Specific Circuit Activation**
Late layers enforce the structures, constraints, and output forms associated with the selected task.

Key heads:
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforces format expectations  
  (JSON, lists, summaries, code blocks, explanations)  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] ensures structural uniformity  
- [[Strategy Head\|Head-Types-Strategy-Head]] drives task-specific token planning  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] inserts content relevant to the task (e.g., variable names, entities)

Late MLPs:
- [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] structures the output to match task style  
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] retrieves templates (summary schema, translation style, list schema)  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] refines clarity and correctness  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] maintains task-consistent output throughout generation  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] maps task-mode features through depth

The model fully “locks into” the correct task mode.

---

## Components Involved

### Attention Heads
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Task-Mode-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Head-Types-Output-Schema-Head]]  
- [[Head-Types-Format-Consistency-Head]]  
- [[Head-Types-Strategy-Head]]

### MLP Blocks
MLPs support the circuit by:
- encoding persistent **task-mode embeddings**  
- steering computation into the right subcircuits  
- amplifying or suppressing behaviors depending on task  
- integrating instruction signals into a stable internal mode  
- maintaining the mode across many tokens

### Associated MLP Types

**Early (task detection)**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Middle (mode activation & routing)**
- [[MLP-Types-Task-State-MLP]]  
- [[MLP-Types-Routing-Control-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]

**Late (task-consistent output)**
- [[MLP-Types-Formatting-Structure-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
The Task-Mode Circuit coordinates:

- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Next-Token-Structuring]]  
- [[Mechanisms-Schema-Retrieval]]  
- [[Mechanisms-Pattern-Completion]]  
- [[Mechanisms-Factual-Recall]] (QA mode)  
- [[Mechanisms-Sequential-Continuation]] (list outputs)

---

## Implementation Details

### Attention Signatures
- early spikes on explicit instructions  
- jumps to system/role tokens (“User:”, “Assistant:”, metadata)  
- global attention to context for task classification  
- routing patterns toward task-specific subcircuits

### Residual + MLP Flow
CLTs show:
- residual streams accumulate a **task-mode embedding**  
- middle→late layers propagate this embedding  
- late layers enforce mode-appropriate formatting and structure

### Multi-Layer Processing
Task-Mode behavior demonstrates **dynamic computational routing**, where early layers set the mode and downstream layers reshape the entire computation.

See: [[Multi-Layer Processing]].

---

## Behavioral Examples

### Explanation mode
Input: “Explain how photosynthesis works.”  
→ activates explanation scaffolding (reasoning + CoT circuits)

### Translation mode
Input: “Translate this to German: Hello world.”  
→ activates translation mapping circuits, suppresses narrative behavior

### Summarization mode
Input: “Summarize the following text:”  
→ retrieval of summary schema + compression features

### Listing mode
Input: “Give me a list of three benefits of exercise.”  
→ list-schema retrieval + bullet formatting

### Code generation mode
Input: “Write a Python function that adds two numbers.”  
→ code-schema activation + formatting consistency

---

## Notes
- Strongly shaped by instruction tuning and RLHF.  
- Different tasks activate distinct and partially modular subcircuits.  
- Larger models exhibit more fine-grained and robust task modes.  
- Integrates tightly with Output Formatting, Instruction-Following, Reasoning, and Safety Pipeline circuits.

---

## Related Pages
- [[Circuits]]  
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Router-Head]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Depth-Model]]
