## Summary
**Chain-of-Thought Scaffolding** is the mechanism by which a transformer constructs an internal **multi-step reasoning structure** that guides the generation of natural-language explanations, derivations, or multi-stage problem-solving steps.  
It governs *how* reasoning is organized — not necessarily whether the reasoning is correct.

This mechanism provides the internal “skeleton” or “frame” over which Chain-of-Thought text is generated.

---

## Functional Description
Chain-of-Thought Scaffolding allows the model to:

- organize reasoning into sequential steps  
- maintain an internal flow across “First… Next… Then…” reasoning  
- preserve causal, logical, or temporal order  
- create intermediate steps even when not explicitly provided  
- prepare the structure for multi-line explanations or derivations  
- support algorithmic or multi-step procedural reasoning  

It is distinct from **Multi-Step Inference** (which performs reasoning) and **Next-Token Structuring** (which shapes token-level format).  
Scaffolding defines the *abstract reasoning template*.

---

## Implementation Signals

### Attention
Attention patterns typically reveal:

- step-to-step alignment (attention from later steps to earlier step markers)  
- focus on causal or logical connectors (“because”, “therefore”, “so”, “thus”)  
- selection of key evidence or premise sentences  
- topic anchors driving reasoning structure  

Scaffolding attention is more structural than semantic.

### MLPs
MLPs contribute by:

- storing latent “step transition” or “reasoning flow” features  
- encoding causal or logical transition patterns  
- maintaining a persistent reasoning-state vector across tokens  
- injecting transition markers (e.g., connectors, structural cues) into the residual stream  

MLPs play a major role in stabilizing multi-step structure over long spans.

### Depth
Emerges predominantly in:
- [[Depth Model/Middle]] (reasoning structure creation)  
- [[Depth Model/Late]] (surface realization and refinement)

Early layers participate only in task detection.

---

## Evidence
Supported by:

- activation patching showing restoration of multi-step structure  
- ablations removing step-order stability or causing incoherent jumps  
- SAE features encoding causal/temporal relations  
- behavior across large models during “explain your answer” prompts  
- systematic stepwise patterns in attention maps  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Chain-of-Thought Scaffolding interacts with:

- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Logical Inference]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Pattern Completion]] (step-format templates)

---

## Associated Head Types
Typical contributors include:

- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Output-Schema Head]] (late structuring)
- [[Head Types/Step-by-Step Head]]

---

## Associated Circuits
Chain-of-Thought Scaffolding is realized through:

- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- reasoning-focused long-range circuits

General overview: [[Circuits]]

---

## Examples

**Basic CoT structure**
    
    “Explain why the sky is blue.”
    → produces multi-step reasoning using scattering + buildup:  
      “First… Next… Finally…”

**Math derivation**
    
    “Compute 24 × 15.”
    → “Break 24 into 20 and 4… multiply separately… add results…”

**Causal explanation**
    
    “Why do volcanoes erupt?”
    → structured chain: pressure buildup → magma movement → eruption

**Procedural scaffolding**
    
    “Describe how to change a tire.”
    → multi-step procedure with ordered actions

---

## Open Questions
- How strongly is scaffolding influenced by RLHF vs. pretraining?  
- How abstract and reusable are scaffolding templates across tasks?  
- How does scaffolding differ across architectures (LLaMA vs. Mistral vs. GPT)?  
- How does CoT scaffolding interact with hallucination or over-explanation?

