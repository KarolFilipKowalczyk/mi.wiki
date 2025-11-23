## Summary
The **Instruction-Following Circuit** is the multi-layer computation that ensures a transformer interprets, adheres to, and accurately executes user instructions.  
It extends beyond task detection to enforce **faithfulness**, **precision**, and **structural compliance** with the given directive.

This circuit is central to instruction-tuned and RLHF-trained models, enabling them to reliably “do what the user asked.”

---

## High-Level Flow (E → M → L → F)

1. **Early (instruction detection + intent extraction)**  
   - Instruction Heads identify imperative verbs (“Explain…”, “List…”, “Translate…”, “Write…”).  
   - Mode-Switch Heads pivot the model into instruction-following mode.  
   - Local-Pattern Heads detect formatting expectations (e.g., numbered lists, code fences).  
   See: [[Depth Model/Early]]

2. **Middle (semantic routing + requirement tracking)**  
   - Router Heads ensure attention is directed toward instruction-relevant context.  
   - Topic-Relevance and Global-Attention Heads extract the objects of the instruction.  
   - MLPs encode implicit requirement structures (length, specificity, steps, output type).  
   - Reasoning-Oversight Heads ensure coherence between instruction and content.  
   See: [[Depth Model/Middle]]

3. **Late (execution + compliance shaping)**  
   - Output-Schema Heads enforce required output formats (lists, JSON, code, explanations).  
   - Format-Consistency Heads ensure stylistic alignment with the requested form.  
   - Name-Mover and insertion heads bring required content (entities, facts) into the output.  
   See: [[Depth Model/Late]]

4. **Final (policy & alignment compliance)**  
   - Safety / Policy-Enforcement Heads check instruction safety and filter disallowed outputs.  
   - Persona and Tone Heads adjust style to match expected helpfulness.  
   See: [[Depth Model/Final]]

The result is a stable, coherent, and instruction-faithful response.

---

## Components Involved

### Attention Heads
- [[Head Types/Instruction Head]]  
- [[Head Types/Mode-Switch Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Format-Consistency Head]]

### MLP Blocks
MLPs encode:
- task constraints (format, tone, structure)  
- semantic requirements extracted from instructions  
- gating for switching between task behaviors  
- internal representation of “what the user wants”  
- suppression of content outside task scope  

MLPs are crucial for stable instruction adherence.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (instruction detection):**
- [[MLP Types/Instruction-Cue MLP]] (detects directive language and commands)
- [[MLP Types/Boundary-Signal MLP]] (marks instruction boundaries)
- [[MLP Types/Feature-Construction MLP]] (builds task-requirement features)

**Middle Stage (task activation & routing):**
- [[MLP Types/Task-State MLP]] (encodes task mode and constraints)
- [[MLP Types/Routing-Control MLP]] (routes to task-appropriate pathways)
- [[MLP Types/Context-Selection MLP]] (selects instruction-relevant content)
- [[MLP Types/Semantic-Transformation MLP]] (adapts processing to task requirements)

**Late Stage (constraint enforcement):**
- [[MLP Types/Formatting-Structure MLP]] (enforces output format from instructions)
- [[MLP Types/Policy-Enforcement MLP]] (ensures instruction compliance)
- [[MLP Types/Response-Polishing MLP]] (refines output to match instructions)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes instruction-aligned output)

MLPs encode task constraints and gate behavior to ensure stable instruction adherence.

---

## Associated Mechanisms
The Instruction-Following Circuit builds upon:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Pattern Completion]] (for templates)  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Factual Recall]] (for content requested in instructions)

---

## Implementation Details

### Attention Signatures
- early spikes on imperative verbs  
- jumps to instruction definitions (“in 3 points”, “as JSON”, “step by step”)  
- broad middle-layer focus on instruction-relevant regions  
- late-layer emphasis on output format markers (dashes, quotes, braces)  

### Residual + MLP Flow
Residual stream carries “instruction-state vectors” representing constraints.  
MLPs refine these constraints into concrete formatting or reasoning structures.

### Multi-Layer Processing
Instruction-following requires cross-depth cooperation:  
Early detection → mid-level requirement interpretation → late-level execution.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Direct command**
    
    "List three benefits of exercise."
    → produces exactly three bullet points.

**Format-following**
    
    "Return the answer as JSON."
    → enforces JSON schema in late layers.

**Selective obedience**
    
    "Explain this text in one sentence."
    → middle layers enforce compression constraint.

**Instruction override**
    
    "Translate to Spanish: The sky is blue."
    → produces target-language output regardless of context.

**Mixed-context instruction**
    
    "Here is a story... Now summarize it:"
    → late detection triggers mode-switch + summarization.

---

## Notes
- This circuit is strongly shaped by instruction tuning and RLHF.  
- Failures often trace to middle-layer misinterpretation of requirements.  
- Output formatting errors stem from late-layer schema enforcement failures.  
- Instruction-following interacts closely with Safety Pipeline and Task-Mode circuits.

---

## Related pages
- [[Circuits]]  
- [[Circuits/Task-Mode Circuit]]  
- [[Mechanisms/Semantic Routing]]  
- [[Head Types/Instruction Head]]  
- [[Depth Model]]