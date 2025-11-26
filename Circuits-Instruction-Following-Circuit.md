# Instruction-Following Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Instruction-Following Circuit** is the multi-layer computation that enables a transformer to *interpret, adhere to, and accurately execute user instructions*.  
It spans the entire depth of the model—from early intent detection to final-stage policy and formatting compliance—and is responsible for the reliability of instruction-tuned and RLHF-trained models.

Unlike simpler task-detection mechanisms, the Instruction-Following Circuit encodes **faithfulness**, **precision**, **format adherence**, and **task constraint enforcement**.  
This circuit makes the model “do what the user asked.”

---

## High-Level Flow (E → M → L → F)

### **1. Early Phase — Instruction Detection & Intent Extraction**
Early layers identify what the user wants and extract structural expectations.

Key heads:
- [[Instruction Head\|Head-Types-Instruction-Head]] detects imperative/request phrasing  
  (“Explain…”, “List…”, “Translate…”, “Write…”)  
- [[Task-Mode Head\|Head-Types-Task-Mode-Head]] switches the model into instruction mode  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detects format cues (lists, bullets, code fences)

Key MLPs:
- [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]

Crosscoder features form early **instruction-state vectors**, which propagate through depth.

---

### **2. Middle Phase — Semantic Routing & Requirement Tracking**
Middle layers interpret the *requirements* of the instruction, not just the words.

Attention components:
- [[Router Head\|Head-Types-Router-Head]] routes attention to instruction-relevant content  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] isolates the objects of the instruction  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] retrieves contextual details  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] ensures content is aligned with the directive

MLP contributions:
- [[Task-State MLP\|MLP-Types-Task-State-MLP]] encodes instruction constraints (format, length, detail)  
- [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] directs computation into the correct mode  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] filters relevant information  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapts internal processing to the task requirements

CLTs show attribution paths such as:

*instruction-feature → constraint-feature → content-selection → structured-output-feature*

---

### **3. Late Phase — Execution & Compliance Shaping**
Late layers transform the interpreted instruction into explicit output behavior.

Attention components:
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforces required formats  
  (JSON, lists, code, bulleted summaries)  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] maintains consistent structure  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] inserts required entities, facts, or tokens

MLP components:
- [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]]  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]]  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]]

These layers produce the explicit text that adheres to the instruction's structure, constraints, and tone.

---

### **4. Final Phase — Policy, Safety & Alignment Enforcement**
Final layers apply alignment, safety, and persona constraints.

Heads:
- [[Persona Head\|Head-Types-Persona-Head]] adjusts style, helpfulness, tone  
- [[Brand-Compliance Head\|Head-Types-Brand-Compliance-Head]] (if applicable)  
- [[Redirect Head\|Head-Types-Redirect-Head]] enforces prohibitions and safe redirections

MLPs:
- [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] ensures outputs meet alignment constraints  
- [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] adapts voice to training preferences

This stage ensures instruction-following remains safe, aligned, and user-centered.

---

## Components Involved

### Attention Heads
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Task-Mode-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Head-Types-Output-Schema-Head]]  
- [[Head-Types-Format-Consistency-Head]]  
- [[Head-Types-Persona-Head]]  
- [[Head-Types-Redirect-Head]]

### MLP Blocks
MLPs encode:
- instruction intent & task constraints  
- semantic routing into instruction-relevant subspaces  
- gating for task mode vs default mode  
- required structural formats (lists, code, JSON, Q/A)  
- suppression of content outside scope  
- policy & safety compliance

### Associated MLP Types

**Early (instruction detection)**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Middle (task activation & routing)**
- [[MLP-Types-Task-State-MLP]]  
- [[MLP-Types-Routing-Control-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]

**Late (constraint enforcement)**
- [[MLP-Types-Formatting-Structure-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Policy-Enforcement-MLP]]  
- [[MLP-Types-Style-Modulation-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
Instruction-Following relies on:

- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Next-Token-Structuring]]  
- [[Mechanisms-Pattern-Completion]]  
- [[Mechanisms-Chain-of-Thought-Scaffolding]]  
- [[Mechanisms-Factual-Recall]]  

---

## Implementation Details

### Attention Signatures
- strong early spikes on imperative verbs  
- jumps to structural constraints (“in 3 points”, “as JSON”)  
- middle-layer emphasis on instruction-relevant content  
- late-layer focus on structural tokens (*{ }*, *-*, *" "*, numbering)

### Residual + MLP Flow
Residual stream carries “instruction-state vectors” across depth.  
MLPs refine these vectors into concrete output structure and filter irrelevant content.

### Multi-Layer Processing
Instruction-following is one of the clearest demonstrations of depth-separated roles:

**Early:** detect / interpret →  
**Middle:** plan / route →  
**Late:** execute / format →  
**Final:** align / enforce  

See: [[Multi-Layer Processing]].

---

## Behavioral Examples

### Direct command
*"List three benefits of exercise."*  
→ Precisely three bullet points.

### Format-following
*"Return the answer as JSON."*  
→ Structured JSON output.

### Selective obedience
*"Explain this text in one sentence."*  
→ Middle layers enforce compression.

### Instruction override
*"Translate to Spanish: The sky is blue."*  
→ Ignores irrelevant context → produces translation.

### Mixed-context instruction
*"Here is a story… Now summarize it:"*  
→ Late-phase task-mode activation triggers summarization.

---

## Notes
- Strongly shaped by instruction tuning and RLHF.  
- Most adherence failures stem from **middle-layer misinterpretation** of requirements.  
- Formatting failures trace to **late-layer schema heads/MLPs**.  
- Interacts tightly with Safety Pipeline, Task-Mode Circuit, and CoT/Reasoning circuits.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Task-Mode-Circuit]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Head-Types-Instruction-Head]]  
- [[Depth-Model]]
