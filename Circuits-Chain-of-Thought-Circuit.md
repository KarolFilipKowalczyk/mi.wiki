## Summary
The **Chain-of-Thought (CoT) Circuit** is the multi-layer computation that generates **step-by-step natural-language reasoning**, such as explanations, derivations, proofs, justifications, and multi-stage problem-solving.  
It is distinct from the Reasoning Circuit: the Reasoning Circuit performs inference, while the **CoT Circuit produces the *linguistic articulation* of that reasoning**.

This circuit shapes multi-line explanations, intermediate steps, skip-logic cues, and structured reasoning scaffolds (“First…”, “Next…”, “Therefore…”).

---

## High-Level Flow (E → M → L)

1. **Early (reasoning-trigger detection)**  
   - Instruction Heads detect explanation cues (“Explain…”, “Why…”, “Show your work”).  
   - Mode-Switch Heads shift into reasoning/explanation mode.  
   - Local-Pattern Heads detect step markers and formatting cues.  
   See: [[Depth Model/Early]]

2. **Middle (step generation & flow control)**  
   - Algorithmic-Continuation Heads propagate ordered reasoning structure.  
   - Reasoning-Oversight Heads ensure coherence between steps.  
   - Topic-Relevance and Router Heads bring relevant facts or context into each step.  
   - MLPs encode latent reasoning scaffolds (e.g., cause→effect, step→step).  
   See: [[Depth Model/Middle]]

3. **Late (explanation shaping + surface realization)**  
   - Output-Schema and Format-Consistency Heads maintain list/step formatting.  
   - Name-Mover Heads insert facts, variable names, or formulas.  
   - Late MLPs refine the explanation style and provide linguistic polish.  
   See: [[Depth Model/Late]]

The result is a **natural-language chain of reasoning**, often multi-line and multi-step.

---

## Components Involved

### Attention Heads
- [[Head Types/Instruction Head]]  
- [[Head Types/Mode-Switch Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Router Head]]
- [[Head Types/Strategy Head]]
- [[Head Types/Step-by-Step Head]]  
- [[Head Types/Output-Schema Head]]
- [[Head Types/Strategy Head]]
- [[Head Types/Step-by-Step Head]]

### MLP Blocks
MLPs contribute by:
- storing abstract step-transition features  
- encoding templates for explanation structure  
- maintaining chain-of-thought across long spans  
- generating semantic “scaffolding vectors” for step boundaries  
- refining the reasoning tone (clarity, explicitness, confidence)

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (reasoning mode activation):**
- [[MLP Types/Instruction-Cue MLP]] (detects explanation/reasoning intent)
- [[MLP Types/Boundary-Signal MLP]] (marks step boundaries)
- [[MLP Types/Task-State MLP]] (activates reasoning/explanation mode)

**Middle Stage (step generation & scaffolding):**
- [[MLP Types/Reasoning-Step MLP]] (generates step-transition features)
- [[MLP Types/Feature-Construction MLP]] (builds logical/causal features)
- [[MLP Types/Bridging-Inference MLP]] (connects reasoning steps)
- [[MLP Types/Semantic-Transformation MLP]] (adapts reasoning for explanation)
- [[MLP Types/Schema-Retrieval MLP]] (retrieves explanation templates)

**Late Stage (linguistic articulation):**
- [[MLP Types/Formatting-Structure MLP]] (structures step-by-step format)
- [[MLP Types/Style-Modulation MLP]] (shapes explanation tone and clarity)
- [[MLP Types/Response-Polishing MLP]] (refines reasoning language)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes multi-step output)

MLPs store reasoning scaffolds and shape natural-language articulation of inference chains.

---

## Associated Mechanisms
The CoT Circuit implements or interacts with:

- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Logical Inference]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Pattern Completion]] (for step formatting)

---

## Implementation Details

### Attention Signatures
- stepwise alignment: attention from “Next” → “First”, “Then” → “Next”  
- causal/justification links: attention to “because”, “so”, “therefore”  
- jumps to earlier problem statements or premises  
- long-range context integration for multi-step reasoning

### Residual + MLP Flow
Residual stream carries the evolving “reasoning trace” across layers.  
MLPs refine the linguistic structure and maintain step boundaries.

### Multi-Layer Processing
CoT is deeply depth-segmented:  
- Early detects explanation mode  
- Middle builds logical/causal transitions  
- Late produces polished reasoning text  

See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Natural-language reasoning**
    
    "Why do objects fall?"
    → “First, gravity acts… Next… Therefore…”

**Math explanation**
    
    “Compute 12 × 7.”
    → “12 × 7 = 84 because 12 × (10 − 3) = 120 − 36…”

**Logic chain**
    
    “If A implies B and B implies C…”
    → generates explicit intermediate inference steps.

**Procedure explanation**
    
    “Explain how to fix a flat tire.”
    → multi-step instruction sequence.

---

## Notes
- Chain-of-Thought mainly affects the **form** of reasoning, not correctness.  
- CoT depends strongly on instruction tuning and RLHF preferences.  
- Errors often stem from Middle-layer inference faults, not the CoT surface generator.  
- CoT style varies across model families (concise, verbose, technical, pedagogical).

---

## Related pages
- [[Circuits]]  
- [[Circuits/Reasoning Circuit]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Depth Model]]