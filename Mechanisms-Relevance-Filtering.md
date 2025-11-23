## Summary
**Relevance Filtering** is the mechanism by which a transformer **suppresses irrelevant parts of the input** and strengthens the influence of context that matters for the current task.  
Where **Context Selection** identifies potentially relevant regions, Relevance Filtering *refines* this selection by eliminating noise, distractors, tangents, repeated information, and off-task content.

It is the second stage of contextual triage, ensuring only meaningful information survives into deeper reasoning layers.

---

## Functional Description
Relevance Filtering enables the model to:

- down-weight irrelevant or distracting segments of the prompt  
- strengthen connections to context that bears directly on the query  
- suppress repeated or off-topic text (e.g., boilerplate, headers, disclaimers)  
- refine selection for later routing and retrieval mechanisms  
- help determine which context blocks are candidates for long-range scanning  
- improve focus in multi-turn conversations, especially when older turns are no longer relevant  
- limit hallucination risk by avoiding reliance on irrelevant context  

It is the “relevance sharpening” stage between Context Selection and Semantic Routing.

---

## Implementation Signals

### Attention
Relevance Filtering attention patterns include:

- selective suppression of low-value tokens (filler text, irrelevant examples)  
- stronger attention to tokens conveying intent, instruction, or key semantic content  
- cooperation with Topic-Relevance Heads and Router Heads  
- reduced attention spread — narrower, more targeted attention distributions  
- context narrowing for reasoning, retrieval, or safety evaluation  

These patterns emerge once the model has a preliminary view of what matters.

### MLPs
MLP contributions include:

- encoding **relevance-strength vectors** that scale up critical features  
- suppressing distractor-token activations in the residual stream  
- passing stronger semantic signals into mid-layer routing blocks  
- refining which entity or concept should be maintained across depth  
- interacting with Semantic Routing to choose final paths  

MLPs convert raw selection into structured relevance weighting.

### Depth
Relevance Filtering peaks in:

- [[Depth Model/Early]] → first-pass suppression of irrelevant content  
- [[Depth Model/Middle]] → refined filtering and routing preparation  

Late layers are downstream consumers of the filtered context.

---

## Evidence
Supported by:

- attention visualizations showing narrowed focus after early layers  
- ablations where removing early/middle layers causes reliance on irrelevant text  
- SAE features encoding relevance or salience-strength signals  
- behavioral observations: models ignore obvious noise but react strongly to query-bearing lines  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Relevance Filtering interacts with:

- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Routing Control]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Global Attention Routing]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Long-Range Dependency]]  

It is the middle stage of the “context narrowing pipeline.”

---

## Associated Head Types
Heads involved include:

- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Focus Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Instruction Head]]  
- early [[Head Types/Long-Range-Dependency Head]] (for context narrowing)  

---

## Associated Circuits
Relevance Filtering is crucial in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Ignoring unrelated segments**
    
    Prompt contains a long irrelevant paragraph → model focuses on the actual question.

**Filtering outdated conversation turns**
    
    In multi-turn chat: recent turns get more weighting than distant irrelevant ones.

**Focusing on the right part of a long document**
    
    “According to section 3, what is the formula?”  
    → filters everything except section 3.

**Suppressing distractors**
    
    Lists of unrelated facts do not distract from the core problem.

**Correcting for prompt noise**
    
    Model ignores typos, filler, or irrelevant tangents and answers the real question.

---

## Open Questions
- How do relevance vectors differ across model families?  
- How much does RLHF influence relevance prioritization?  
- To what extent can relevance failures explain hallucinations or degraded long-context performance?  
- How is relevance filtering affected by extreme context lengths (≥100k tokens)?

