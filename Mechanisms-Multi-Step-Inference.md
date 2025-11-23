## Summary
**Multi-Step Inference** is the mechanism by which a transformer performs **sequential internal reasoning steps** to derive conclusions that are not available through a single-hop association.  
It powers tasks like logical chains, mathematical derivations, causal reasoning, and multi-stage problem solving.

Unlike **Chain-of-Thought Scaffolding** (which structures explanations), Multi-Step Inference concerns **the reasoning itself** — the underlying computation that precedes or supports a chain-of-thought output.

---

## Functional Description
Multi-Step Inference enables the model to:

- combine multiple premises into a derived conclusion  
- perform stepwise logical or mathematical transformations  
- connect intermediate results across multiple layers  
- infer latent relations that span beyond local context  
- update partial hypotheses as more context is processed  
- break complex problems into substeps internally (even without explicit CoT output)

This mechanism is often active *even when the model does not produce chain-of-thought text*.

---

## Implementation Signals

### Attention
Typical patterns include:

- attention linking premises to derived intermediate tokens  
- “reasoning ladder” patterns between sequential steps  
- focus on tokens defining logical/causal structure (“if”, “then”, “so”, “because”)  
- cross-sentence jumps linking distributed evidence  
- use of Router and Topic-Relevance heads to bring needed information together

### MLPs
MLPs play a central role by:

- encoding causal, logical, or relational transformations  
- storing intermediate inference states  
- sharpening or revising partial conclusions  
- combining distributed context into structured latent representations  
- injecting derived features into downstream layers

MLPs are often the main engine of multi-step internal computation.

### Depth
Multi-Step Inference emerges most strongly in:

- [[Depth Model/Middle]] (core inference computation)  
- [[Depth Model/Late]] (integration, decision refinement)

Early layers only prepare structural cues.

---

## Evidence
Supported by:

- activation patching restoring inference when specific middle layers are restored  
- ablations causing reasoning errors or skipped steps  
- SAE features encoding logical/causal relations  
- behavior on multi-hop questions and logic puzzles  
- contrast with short-chain reasoning tasks where only single-step inference is needed

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Multi-Step Inference interacts with:

- [[Mechanisms/Logical Inference]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Next-Token Structuring]]
- [[Mechanisms/Counterfactual Reasoning]]

It often co-occurs with Factual Recall in QA contexts.

---

## Associated Head Types
Heads commonly involved:

- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Router Head]]

---

## Associated Circuits
Multi-Step Inference is central to:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- inference-heavy long-range circuits

See: [[Circuits]]

---

## Examples

**Logical chain**
    
    "A implies B. B implies C. Does A imply C?"
    → computed across middle layers.

**Causal reasoning**
    
    "Why does heating air cause it to rise?"
    → multi-step cause→effect chain internally.

**Mathematical derivation**
    
    "If x = 3 and y = 4, what is √(x² + y²)?"
    → computes x², y², sum, square root across layers.

**Evidence combination**
    
    "Alice was seen at the station; the ticket was used; no one else had access."
    → integrates evidence into inference.

---

## Open Questions
- How many inference steps can smaller vs. larger models reliably perform?  
- How explicit is intermediate inference in the residual stream?  
- How does alignment affect reasoning vs. explanation?  
- How does Multi-Step Inference interact with depth scaling and layer specialization?  

