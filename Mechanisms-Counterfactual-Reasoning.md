## Summary
**Counterfactual Reasoning** is the mechanism by which a transformer evaluates or constructs statements about **alternative possibilities**, **hypothetical scenarios**, or **what would occur if some condition were different from reality**.  
This includes “what-if” reasoning, causal inversion, hypothetical substitution, and conditional-world simulation.

It is one of the highest-level semantic mechanisms and depends heavily on inference, semantic routing, and abstract world modeling.

---

## Functional Description
Counterfactual Reasoning enables the model to:

- evaluate hypothetical events (“If X had happened, then Y would have followed”)  
- imagine alternative scenarios by modifying key variables  
- reason under false premises (“Suppose the moon were twice as massive…”)  
- differentiate between actual facts and imagined conditions  
- propagate hypothetical changes through causal chains  
- answer counterfactual queries in QA or reasoning tasks  
- simulate alternate states of entities, roles, or worlds  

This mechanism is distinct from **Logical Inference** (formal relationships) and **Factual Recall** (known facts).  
It concerns *non-actual worlds* and causal imagination.

---

## Implementation Signals

### Attention
Attention behaviors commonly include:

- focus on tokens such as “if”, “suppose”, “imagine”, “what if”, “had”, “were”  
- strong attention to the clause introducing the hypothetical condition  
- links between changed variables and their downstream consequences  
- reduced attention to actual-world factual cues (suppressed facts)  
- cross-sentence scanning for causal dependencies relevant to the hypothetical change  

Attention distinguishes hypothetical vs. actual contexts.

### MLPs
MLPs contribute by:

- encoding latent causal relations among events or variables  
- modifying entity or world-state representations under hypothetical changes  
- generating inferred consequences of altered premises  
- suppressing or overriding factual recall when it conflicts with counterfactual conditions  
- storing “counterfactual mode” signals across layers  

MLPs do much of the heavy lifting for causal/world-state manipulation.

### Depth
Counterfactual Reasoning typically emerges in:

- [[Depth Model/Middle]] (hypothetical setup + causal propagation)  
- [[Depth Model/Late]] (integration + output reasoning structure)

Early layers provide structural cues only.

---

## Evidence
Supported by:

- activation patching showing that middle layers drive hypothetical-world consistency  
- ablations causing models to revert to factual recall instead of counterfactual interpretation  
- SAE features reflecting causal or world-state representational changes  
- behavioral experiments (e.g., “If gravity suddenly doubled…”) showing reasoning under altered rules  
- multi-layer consistency in counterfactual QA tasks  

Methodology: [[Multi-Layer Processing]]

---

## Related Mechanisms
Counterfactual Reasoning interacts with:

- [[Mechanisms/Logical Inference]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Factual Recall]] (which must be suppressed or modified)  
- [[Mechanisms/Semantic Disambiguation]]

---

## Associated Head Types
Common contributors:

- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Instruction Head]] (counterfactual prompts often include directive language)

---

## Associated Circuits
Counterfactual Reasoning is realized in:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- hypothetical or scenario-based QA circuits  
- causal propagation circuits  

See: [[Circuits]]

---

## Examples

**Simple counterfactual**
    
    "If the Earth were twice as large, gravity would…"
    → reasoning about gravitational change, not the real Earth.

**Role-reversal counterfactual**
    
    "If Alice had taken Bob's place in the race..."
    → projects alternate outcomes based on changed roles.

**Causal inversion**
    
    "If the match had not been cancelled..."
    → infers how downstream events change.

**Physics/world-model modification**
    
    "Suppose water expanded when cooled instead of contracted."
    → updates physical behavior hypothetical consequences.

---

## Open Questions
- How robust are counterfactual representations to conflicting factual data?  
- To what degree do models maintain consistent altered-world states?  
- Are counterfactual causal chains stored persistently or recomputed each token?  
- How does model scale influence counterfactual coherence?  

