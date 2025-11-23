## Summary
The **Reasoning Circuit** is the multi-layer computation that enables transformers to perform **multi-step inference**, **logical relations**, **causal reasoning**, **structured explanation**, and **stepwise problem solving**.  
It integrates early pattern cues, mid-layer inference mechanisms, and late-layer explanation scaffolding to produce coherent reasoning traces.

This circuit interacts heavily with Semantic Routing, Entity Tracking, and Chain-of-Thought behaviors.

---

## High-Level Flow (E → M → L)

1. **Early (pattern & task cues)**  
   - Instruction and Mode-Switch Heads detect reasoning triggers (“Explain…”, “Why…”, “Show the steps…”).  
   - Local-Pattern Heads detect list/step indicators.  
   - Early MLPs prepare structural scaffolding (step markers, causal tokens).  
   See: [[Depth Model/Early]]

2. **Middle (inference & step construction)**  
   - Reasoning-Oversight Heads maintain logical consistency across steps.  
   - Algorithmic-Continuation Heads propagate step structure (“First…”, “Next…”).  
   - Topic-Relevance and Router Heads direct computation toward key facts.  
   - MLPs encode latent inference features (cause→effect, premise→conclusion).  
   See: [[Depth Model/Middle]]

3. **Late (integration & explanation shaping)**  
   - Output-Schema and Format-Consistency Heads maintain structured explanation.  
   - Name-Mover Heads may insert retrieved facts or key terms.  
   - Late MLPs shape the reasoning chain into coherent narrative form.  
   See: [[Depth Model/Late]]

This produces structured reasoning with logical progression and contextual grounding.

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

### MLP Blocks
MLPs contribute by:
- representing causal, logical, or relational features  
- linking premises to conclusions  
- maintaining reasoning scaffolds across tokens  
- reinforcing explanation structure or step counts  
- integrating multi-step context into final answers  

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (scaffolding & task detection):**
- [[MLP Types/Instruction-Cue MLP]] (detects reasoning task intent)
- [[MLP Types/Boundary-Signal MLP]] (marks step/list boundaries)
- [[MLP Types/Feature-Construction MLP]] (builds problem-defining semantic features)

**Middle Stage (inference & step construction):**
- [[MLP Types/Reasoning-Step MLP]] (core implementation of step-by-step inference)
- [[MLP Types/Bridging-Inference MLP]] (links premises to conclusions)
- [[MLP Types/Semantic-Transformation MLP]] (transforms representations for logical operations)
- [[MLP Types/Feature-Construction MLP]] (constructs relational and causal features)
- [[MLP Types/Schema-Retrieval MLP]] (retrieves reasoning templates and patterns)
- [[MLP Types/Task-State MLP]] (maintains reasoning mode state)

**Late Stage (explanation shaping & output):**
- [[MLP Types/Formatting-Structure MLP]] (structures step-by-step explanations)
- [[MLP Types/Response-Polishing MLP]] (refines reasoning clarity)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes final reasoning output)
- [[MLP Types/Style-Modulation MLP]] (shapes explanation tone)

MLPs encode causal, logical, and relational features that accumulate across layers to produce coherent reasoning chains.

---

## Associated Mechanisms
The Reasoning Circuit depends on or activates:

- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Logical Inference]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Counterfactual Reasoning]]

It is one of the most mechanism-rich circuits.

---

## Implementation Details

### Attention Signatures
- distinctive “ladder” patterns across steps (First → Next → Finally)  
- attention to causal tokens (“because”, “therefore”, “so”, “thus”)  
- cross-sentence reasoning jumps linking premises and conclusions  
- sustained focus on problem-defining sentences  

### Residual + MLP Flow
Residual pathways accumulate stepwise reasoning results.  
MLPs refine relational and causal structure across depth.

### Multi-Layer Processing
The Reasoning Circuit heavily exemplifies **depth-separated responsibilities**:  
structure in Early layers → inference in Middle → explanation in Late.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Causal reasoning**
    
    "Why does salt melt ice?"
    → selects cause, explains thermal process step-by-step.

**Logical structure**
    
    "If A implies B and B implies C, what follows?"
    → produces multi-step logical chain A→B→C.

**Math reasoning (simple)**
    
    "A rectangle is 4m by 3m. What is the area?"
    → states the formula, computes, explains.

**Structured explanation**
    
    "Explain the steps to change a tire."
    → produces multi-step procedure with ordered steps.

---

## Notes
- The Reasoning Circuit strengthens significantly with scale and instruction tuning.  
- It is deeply intertwined with Chain-of-Thought behavior but not identical to it.  
- Incorrect reasoning often corresponds to failures in the Middle-layer inference path.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Logical Inference]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Depth Model]]