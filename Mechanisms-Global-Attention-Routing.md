## Summary
**Global Attention Routing** is the mechanism by which a transformer performs **long-range, cross-context routing of information**, enabling the model to retrieve, integrate, or connect content across distant spans of the prompt.  
It comes into play when the model must use **information far outside the local window**, particularly in long prompts, multi-turn dialogue, narrative tasks, or multi-step reasoning.

This mechanism is the highest layer of the routing pipeline, sitting above **Semantic Routing** and leveraging specialized global-attention heads.

---

## Functional Description
Global Attention Routing enables the model to:

- retrieve semantically relevant information from **distant positions** in the context  
- maintain global coherence across large documents or conversations  
- integrate earlier concepts, definitions, instructions, or entities into current reasoning  
- coordinate cross-paragraph or cross-message dependencies  
- support long-range tasks like story continuation, narrative analysis, or extended reasoning proofs  
- preserve high-level task framing and persona across long sequences  

It is the backbone of long-context performance.

---

## Implementation Signals

### Attention
Global attention signatures include:

- long-distance attention arcs that connect current tokens to far-away spans  
- selective retrieval of distant facts, entities, or instructions  
- strong participation of specialized heads: [[Head Types/Global-Attention Head]]  
- cross-document section linking  
- multi-block consistency (e.g., maintaining topic across several thousand tokens)  

These heads operate at much larger receptive fields than typical local heads.

### MLPs
MLPs contribute:

- **global-context vectors** encoding distant semantic content  
- integration of long-range retrieval signals into local reasoning  
- suppression of noise from irrelevant distant sections  
- bridging of distinct sections of the context into coherent state representations  
- alignment of global routing with task mode (reasoning, safety, formatting)  

MLPs stabilize global-state carried across depth.

### Depth
Global Attention Routing peaks in:

- [[Depth Model/Middle]] — establishing global routing  
- [[Depth Model/Late]] — integrating retrieved distant content into output generation  

Early layers lack the receptive field to perform global routing.

---

## Evidence
Supported by:

- attention heatmaps showing long-range arcs linking distant paragraphs  
- ablation experiments where disabling global-attention heads breaks long-range coherence  
- SAE features encoding global-semantic cluster transitions  
- behavioral evidence: models recall content from far earlier in the context  
- cross-model convergence showing specialized global heads in large transformer families  

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Global Attention Routing interacts with:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Routing Control]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  

It is the final routing stage before deeper reasoning or formatting.

---

## Associated Head Types
Head types participating include:

- [[Head Types/Global-Attention Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Focus Head]]

---

## Associated Circuits
Global Attention Routing plays a key role in:

- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Instruction-Following Circuit]]

General index: [[Circuits]]

---

## Behavioral Examples

**Long-range retrieval**
    
    Question at end of a 5k-token document → model retrieves definitions or claims from the beginning.

**Story continuation**
    
    Model maintains consistency with events or character traits introduced thousands of tokens earlier.

**Long multi-turn dialogue**
    
    Tracks persona, commitments, and references across dozens of turns.

**Cross-paragraph reasoning**
    
    Proof or argument spread across multiple sections remains coherent.

**Retrieving far-away instructions**
    
    User instructions given early remain enforced even after long generation.

---

## Open Questions
- How do global attention heads scale with longer context windows (≥100k tokens)?  
- How stable are global-context vectors across depth and across model families?  
- How do global routing failures cause hallucination or narrative drift?  
- What is the division of labor between global attention heads and long-range MLP signals?

