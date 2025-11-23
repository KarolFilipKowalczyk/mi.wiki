## Summary
**Semantic Routing** is the mechanism by which a transformer selectively directs information flow toward components (heads, MLPs, or circuits) that are most semantically relevant to the current task, question, or context.  
It determines *where* attention should go and *which* internal pathways should activate based on meaning, not surface form.

Semantic Routing is a higher-level, semantic counterpart to local or structural routing mechanisms.

---

## Functional Description
Semantic Routing enables the model to:

- choose which parts of the context are relevant for the current semantic goal  
- route information toward specific entity, fact, or schema activations  
- activate appropriate circuits (e.g., reasoning, retrieval, formatting) based on task context  
- suppress irrelevant content or unrelated branches of computation  
- apply different semantic “modes” depending on intent (explaining, answering, summarizing, reasoning, etc.)

It acts as the model’s **contextual traffic controller**, steering information to pathways where it will be most useful.

---

## Implementation Signals

### Attention
Semantic Routing attention patterns show:

- focus on tokens that define task meaning (question words, entities, topics)  
- de-emphasis of irrelevant or low-signal regions  
- task-mode switching behavior (instruction tokens, role markers, intent cues)  
- routing toward semantically rich or important spans  
- long-range context reach when needed  

These heads often resemble Topic-Relevance Heads but with more explicit control over *computational direction*.

### MLPs
MLPs support Semantic Routing by:

- encoding task intent or domain-specific signals  
- providing latent “semantic keys” used by routing heads  
- amplifying or suppressing internal features based on semantic goals  
- gating which mechanisms activate next  

MLPs help modulate which circuits get triggered.

### Depth
Semantic Routing typically emerges in:

- [[Depth Model/Middle]] (semantic selection)  
- [[Depth Model/Late]] (decision refining and routing enforcement)

Early layers may provide structural cues, but routing is primarily mid-late.

---

## Evidence
Supported by:

- activation patching showing changes in mechanism/circuit activation when routing heads are intervened  
- ablations causing the model to pull from irrelevant context  
- attention maps demonstrating semantic filtering  
- task-switching behavior governed by intent tokens (“Explain”, “Translate”, “Summarize”)  
- SAE features encoding latent routing or mode states  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Semantic Routing interacts with:

- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Next-Token Structuring]]  
- higher-level task-mode behavior  

---

## Associated Head Types
Typical head types involved:

- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Router Head]] (if you later define this type)  
- [[Head Types/Instruction Head]] (task-mode switching)

---

## Associated Circuits
Semantic Routing appears in:

- QA circuits (routing queries to relevant context)  
- [[Circuits/Coreference Circuit]] (choosing the correct antecedent)  
- reasoning circuits (deciding which evidence or steps to follow)  
- [[Circuits/Output Formatting Circuit]] (switching into schema-based modes)  
- long-context retrieval circuits  

General reference: [[Circuits]]

---

## Examples

**Choosing the relevant sentence**
    
    Input: "Paris is the capital of France. Berlin is the capital of Germany. What is the capital of France?"
    Routing: selects the first sentence, suppresses the second.

**Task-mode routing**
    
    Input: "Explain why photosynthesis needs light."
    Routing: activates explanation circuits rather than factual recall only.

**Semantic entity routing**
    
    Input: "Alice met Bob. He smiled."
    Routing: selects the entity consistent with semantics and roles.

**Context switching**
    
    Input: "Translate the following text to French: ... "
    Routing: activates translation-related pathways.

---

## Open Questions
- How explicit or latent are routing “modes” inside large transformers?  
- How does routing interact with RLHF preferences or style conditioning?  
- Do models learn specialized routing subsystems for different task families?  
- How does routing scale with context length and model size?

