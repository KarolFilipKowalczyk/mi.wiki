## Summary
**Long-Range Dependency** is the mechanism by which a transformer maintains, carries forward, and uses information that appears **far earlier in the context**, often across dozens or hundreds of tokens.  
It provides the internal scaffolding that enables models to preserve coherence, retrieve remote details, maintain entity identity, and integrate distant context into reasoning.

This mechanism is essential for long-context QA, narrative coherence, document reasoning, and multi-turn conversational memory.

---

## Functional Description
Long-Range Dependency enables the model to:

- preserve semantic information from far-back context despite positional distance  
- maintain entity identity, attributes, and relationships across long spans  
- use earlier context as evidence for later inference or answering  
- support narrative and dialogue coherence over extended sequences  
- combine distant cause/effect or premise/conclusion relations  
- survive interruptions, distractors, and topic shifts  

It complements but is distinct from:

- **Long-Range Retrieval** – *retrieving* distant content  
- **Entity Tracking** – maintaining *entity identity*  
- **Bridging Inference** – filling *implicit gaps* between distant segments  
- **Factual Recall** – retrieving *internal* (non-contextual) knowledge

Long-Range Dependency is the underlying memory *capability*; retrieval is the *application* of that capability.

---

## Implementation Signals

### Attention
Long-Range Dependency typically exhibits:

- **global attention jumps**: later tokens attend to earlier paragraphs or turns  
- **semantic anchoring patterns**: attention to entity-defining or topic-defining earlier tokens  
- **cross-span stitching**: attention linking multiple distant mentions  
- **relevance filtering**: suppression of unrelated earlier context  
- cooperation with Router, Topic-Relevance, and Long-Range-Dependency Heads  

These attention patterns distribute memory access across depth.

### MLPs
MLPs play a critical role by:

- encoding **context-summary vectors** that survive across layers  
- storing latent entity or topic states when explicit attention is not possible  
- mapping query tokens to earlier semantic anchors  
- helping disambiguate multiple distant candidate spans  
- integrating earlier semantic context with new inputs  

MLPs allow the model to carry forward long-range information even when not explicitly attended in every layer.

### Depth
Long-Range Dependency emerges primarily in:

- [[Depth Model/Middle]] — establishing semantic anchors and state propagation  
- [[Depth Model/Late]] — resolving which distant information is required for the answer  

Early layers contribute only through local pattern recognition.

---

## Evidence
Evidence for Long-Range Dependency includes:

- activation patching restoring long-span reasoning only when middle layers are preserved  
- ablations of global-attention heads breaking long-context QA  
- SAE features encoding multi-token entity or topic state vectors  
- performance on long-context benchmarks (Needle-in-a-Haystack, L-Eval, LooGLE)  
- clear cross-layer attention chains in long narrative or document reasoning tasks  

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Long-Range Dependency interacts tightly with:

- [[Mechanisms/Entity Tracking]] — maintaining entity identity across spans  
- [[Mechanisms/Bridging Inference]] — connecting distant implicit relations  
- [[Mechanisms/Semantic Routing]] — selecting relevant long-range context  
- [[Mechanisms/Sequential Continuation]] — preserving narrative or procedural flow  
- [[Mechanisms/Factual Recall]] — combining context with internal knowledge  

It underpins all long-context reasoning.

---

## Associated Head Types
Head types supporting Long-Range Dependency include:

- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Name-Mover Head]] (late retrieval)

---

## Associated MLP Types
MLP types that maintain or propagate long-range contextual state:

- [[MLP Types/Entity-Integration MLP]] (maintains persistent entity or topic states when attention cannot span the entire context)  
- [[MLP Types/Semantic-Transformation MLP]] (integrates distant semantic information into current-layer representations)  
- [[MLP Types/Context-Selection MLP]] (selects which far-back segments are contextually relevant for the current token)  
- [[MLP Types/Routing-Control MLP]] (gates long-range information flow between narrative segments or dialogue turns)  
- [[MLP Types/Representation-Compression MLP]] (compresses long-range information into stable latent vectors carried across depth)

These MLPs collectively provide the memory substrate that allows transformers to retain and integrate distant information.

---

## Associated Circuits
Long-Range Dependency is a foundational mechanism for:

- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- narrative reasoning and dialogue coherence circuits

General reference: [[Circuits]]

---

## Examples

**Long-context QA**
    
    “In the first paragraph, what city did Alice live in?”
    → requires memory of a distant earlier statement.

**Narrative event linking**
    
    “Later, she returned to the cabin she visited at the start.”
    → preserves earlier narrative state.

**Cross-turn conversation**
    
    User: “My dog’s name is Milo.”  
    …  
    User: “What is my dog’s name?”  
    → retrieves earlier conversational memory.

**Procedural consistency**
    
    “First mix the ingredients. Later, bake the mixture.”
    → links earlier instructions to later actions.

**Topic continuity**
    
    Long essay or document where topic/theme must remain consistent.

---

## Open Questions
- How far can models maintain semantic long-range dependencies without explicit architectural support?  
- How do different attention patterns (dense, sparse, local+global) change long-range capacity?  
- To what extent do MLPs vs. attention carry long-range memory?  
- How do long-range dependencies interact with hallucination or contextual drift in large models?  
