## Summary
**Semantic Transformation** is the mechanism by which a transformer **modifies, enriches, or reinterprets** the meaning of tokens and features as they propagate through depth.  
Where **Feature Construction** creates new features, Semantic Transformation **changes the semantic value** of existing ones — sharpening, contextualizing, or re-mapping them to better reflect the intended meaning.

This mechanism turns shallow lexical signals into richer, context-aware semantic representations.

---

## Functional Description
Semantic Transformation enables the model to:

- contextualize word meanings based on surrounding sentences  
- resolve polysemy (“bank” → riverbank vs. financial)  
- convert literal signals into conceptual interpretations  
- adjust meaning based on discourse cues (contrast, emphasis, modality)  
- map low-level features into higher-level semantic structures  
- blend multiple contextual signals into a unified meaning  
- reinterpret ambiguous or metaphorical text  
- sharpen signals for retrieval, reasoning, or safety

It is the principal mechanism behind the **deepening semantic content** seen in middle layers.

---

## Implementation Signals

### Attention
Attention supports semantic transformation by:

- emphasizing context-bearing tokens (modifiers, verbs, discourse markers)  
- attending to long-range elements that clarify meaning  
- aligning semantically related spans for integrated processing  
- suppressing irrelevant or misleading contextual cues  
- coordinating disambiguation with Bridging and Coreference Heads  

Attention positions the correct “inputs” for semantic reinterpretation.

### MLPs
MLPs perform the actual transformation:

- reshape semantic vectors to reflect context  
- apply non-linear remapping of meaning (e.g., sentiment → intensity)  
- integrate attributes, roles, and world knowledge into token meaning  
- correct ambiguities (semantic, syntactic, contextual)  
- transform literal forms into domain-specific meaning representations  
- propagate context-adjusted semantics forward across depth

MLPs are the core engines of semantic reinterpretation.

### Depth
Semantic Transformation peaks in:

- [[Depth Model/Middle]] — deep contextual representation building  
- smaller contributions in Early layers (lexical normalization)  
- Late layers rely on transformed meaning rather than modifying it

---

## Evidence
Supported by:

- **SAEs** revealing semantic clusters (emotion, topic, role, stance) that sharpen across layers  
- **activation patching** showing meaning shifts when restoring mid-layer MLPs  
- **representation probing** demonstrating improved semantic separability in middle layers  
- **logit lens analysis** showing progressive semantic refinement  
- **polysemy resolution** improves strongly across depth

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Semantic Transformation interacts with:

- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Representation Compression]]  
- [[Mechanisms/Early Knowledge Activation]]  

---

## Associated Head Types
Head types participating include:

- [[Head Types/Entity Head]]  
- [[Head Types/Fact Head]]  
- [[Head Types/Bridging Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Focus Head]]  

---

## Associated Circuits
Semantic Transformation appears prominently in:

- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Reasoning Circuit]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Polysemy resolution**
    
    “The bank raised interest rates.”  
    → transforms “bank” toward *financial institution* meaning.

**Contextual reinterpretation**
    
    “He spoke coldly.”  
    → transforms lexical “cold” into emotional tone.

**Role-based semantic shaping**
    
    “The surgeon prepared the instruments.”  
    → transforms noun semantics into occupational schema.

**Negation handling**
    
    “This is not helpful.”  
    → transforms underlying sentiment direction.

**Metaphorical transformation**
    
    “He carried the weight of responsibility.”  
    → shifts from literal → abstract.

---

## Open Questions
- How interpretable are semantic transformations across depth?  
- How do semantic shifts interact with long-range dependencies?  
- To what extent is semantic transformation domain-specific vs. universal?  
- How do these transformations scale with model size?  

