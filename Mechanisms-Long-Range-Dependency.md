## Summary
**Long-Range Dependency** is the mechanism by which a transformer maintains and uses information from **distant earlier tokens**, often spanning dozens or hundreds of positions.  
It enables models to preserve coherence, track entities, resolve references across long spans, and answer questions based on remote context.

This mechanism underlies long-context QA, multi-paragraph understanding, narrative consistency, and multi-turn dialogue memory.

---

## Functional Description
Long-Range Dependency enables the model to:

- preserve entity identity and attributes across large distances  
- integrate earlier facts or statements into later reasoning  
- maintain topic coherence in long sequences  
- reference details from previous paragraphs or turns  
- connect distant causes and effects in narratives  
- follow instructions or constraints stated far earlier in the input  

It is foundational for long-context tasks where information is not locally available.

---

## Implementation Signals

### Attention
Long-Range Dependency attention patterns typically show:

- **global attention jumps** from later tokens to distant earlier segments  
- alignment with earlier entity mentions or problem-defining parts of the input  
- attention to question anchors or long-range contextual cues  
- interaction with Topic-Relevance and Router Heads for relevance filtering  
- decreased reliance on diagonal/near-diagonal attention  

These patterns support scanning, anchoring, and retrieval across wide spans.

### MLPs
MLPs contribute by:

- encoding **context-summary vectors** that carry condensed information forward  
- maintaining latent representations of entities, facts, or topics across layers  
- mapping queries (later tokens) to earlier semantic anchors  
- suppressing irrelevant long-range context  
- supporting disambiguation of multiple distant candidate references  

MLPs handle the indirect propagation of long-range information among layers.

### Depth
Long-Range Dependency emerges strongly in:

- [[Depth Model/Middle]] — formation of long-range anchors  
- [[Depth Model/Late]] — resolving which distant information to use  

Early layers handle only local cues.

---

## Evidence
Supported by:

- activation patching showing long-range behavior restored by middle layers  
- ablation experiments where removing global-attention heads breaks long-context tasks  
- SAE features encoding long-range entity/state vectors  
- performance on long-context benchmarks (Needle-in-a-Haystack, L-Eval, LooGLE)  
- analysis of cross-token attention maps revealing distant linking patterns  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Long-Range Dependency interacts with:

- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Factual Recall]] (when combined with external or internal knowledge)  

---

## Associated Head Types
Typical contributors include:

- [[Head Types/Global-Attention Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Name-Mover Head]] (late-stage retrieval)  

---

## Associated Circuits
Long-Range Dependency appears prominently in:

- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- narrative and dialogue-coherence circuits  

General: [[Circuits]]

---

## Examples

**Long-context QA**
    
    "In the first paragraph, what was the main issue?"
    → depends on recalling remote context.

**Narrative coherence**
    
    "Later, she returned to the house she visited at the start."
    → links narrative events separated by long spans.

**Cross-turn memory**
    
    User: “My dog’s name is Milo.”  
    Later: “What is my dog’s name?”  
    → retrieves earlier user statement.

**Procedural dependencies**
    
    "First preheat the oven. Later, bake the mixture."
    → preserves earlier instructions.

**Thematic consistency**
    
    Long essays or dialogue requiring consistent tone, perspective, or topic.

---

## Open Questions
- How far can long-range dependencies be preserved without specialized attention mechanisms?  
- How do different architectures (dense-attention vs. sparse, vs. MoE) handle long-range behavior?  
- To what extent do models maintain *semantic* vs. *lexical* long-range coherence?  
- How does long-range dependency interact with hallucination or contextual forgetting?

