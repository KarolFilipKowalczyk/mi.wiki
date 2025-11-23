## Summary
**Abstraction Mapping** is the mechanism by which a transformer converts **concrete, surface-level representations** into **higher-level abstract concepts**.  
It builds mappings such as:

- entity → category  
- event → concept  
- specific example → general rule  
- concrete phrase → abstract relation  
- literal meaning → thematic/semantic abstraction  

Where Feature Construction adds new features, and Semantic Transformation refines meaning, **Abstraction Mapping elevates meaning** into more general, conceptual representations.

---

## Functional Description
Abstraction Mapping enables the model to:

- identify general categories or concepts from specific instances  
- map entities onto broader semantic classes (animal, tool, profession, emotion)  
- extract rules or patterns from examples  
- compress concrete actions into abstract descriptions (“ran quickly” → “was in a hurry”)  
- generalize from narrative or conversational details  
- create higher-level features that enable reasoning and summarization  
- support CoT by abstracting away irrelevant surface detail

It is a major contributor to conceptual reasoning and summarization capabilities.

---

## Implementation Signals

### Attention
Attention participates by:

- highlighting key contextual cues necessary for abstraction  
- linking multiple instances that collectively define a higher-level pattern  
- focusing on modifiers that indicate categorical or thematic meaning  
- selecting the correct span(s) from which abstractions should be drawn  
- coordinating with Focus and Topic-Relevance Heads to prioritize abstractable content

Attention chooses **what gets abstracted**.

### MLPs
MLPs perform the abstraction:

- generate **category-level representations** (e.g., “dog” → “animal”)  
- compress fine-grained features into higher-level semantic vectors  
- integrate multiple concrete clues into a single abstraction direction  
- map contextual signals into high-level roles, themes, or functions  
- propagate abstracted representations across depth for reasoning or summarization

MLPs decide **how the abstraction is formed**.

### Depth
Abstraction Mapping primarily occurs in:

- [[Depth Model/Middle]] — creation of conceptual and categorical features  
- [[Depth Model/Late]] — high-level abstraction for summarization, reasoning, and planning

Early layers rarely perform meaningful abstraction.

---

## Evidence
Supported by:

- SAE feature clusters showing categorical, role, and thematic features  
- activation patching revealing abstraction collapse when specific MLPs are removed  
- linear probes showing middle layers encode category-level features distinctly  
- summarization and reasoning behavior that depends on abstraction rather than literal tokens  
- long-range reasoning experiments showing abstraction precedes logical inference

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Abstraction Mapping interacts with:

- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Representation Compression]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]

---

## Associated Head Types
Heads involved in abstraction include:

- [[Head Types/Entity Head]]  
- [[Head Types/Fact Head]]  
- [[Head Types/Schema-Retriever Head]]  
- [[Head Types/Explanation Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Focus Head]]

---

## Associated Circuits
Abstraction Mapping appears prominently in:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]

General reference: [[Circuits]]

---

## Behavioral Examples

**Category abstraction**
    
    “The golden retriever barked.”  
    → maps “golden retriever” → “dog” → “animal”.

**Role abstraction**
    
    “The surgeon prepared the instruments.”  
    → maps “surgeon” → “medical professional”.

**Event abstraction**
    
    “He sprinted to the station.”  
    → maps “sprinted” → “was in a hurry”.

**Conceptual summarization**
    
    long narrative → “The team collaborated to solve the problem.”

**Thematic abstraction**
    
    “She bought flowers for her friend’s birthday.”  
    → maps action to “kindness”, “gift-giving”, “celebration”.

---

## Open Questions
- How far can abstraction go in purely unsupervised settings?  
- Are abstraction pathways shared or domain-specific?  
- How do abstraction layers interact with reasoning and retrieval?  
- Can abstraction errors explain certain hallucination patterns?  

