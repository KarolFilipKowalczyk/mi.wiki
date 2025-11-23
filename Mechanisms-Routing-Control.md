## Summary
**Routing Control** is the mechanism by which a transformer **manages how information is passed forward across depth**, selecting which features should be propagated, which should be suppressed, and which should be redirected into specific processing pathways.  
It governs **the flow of information through layers**, enabling the model to shift between reasoning, retrieval, safety, formatting, or narrative modes depending on the task.

Routing Control sits between **Relevance Filtering** and **Semantic Routing** in the contextual pipeline.

---

## Functional Description
Routing Control enables the model to:

- determine which features should be carried into deeper layers  
- redirect information to specialized pathways (reasoning, retrieval, safety, style)  
- suppress distractors or low-value features **before** they reach semantic routing  
- integrate relevance signals into coherent, layer-wide routing choices  
- stabilize global mode (reasoning mode, safety mode, narrative mode, tool mode)  
- hand off refined context to deeper mechanisms such as Semantic Routing and Long-Range Retrieval  
- avoid accidental activation of irrelevant circuits  

This mechanism orchestrates the “traffic” of the residual stream.

---

## Implementation Signals

### Attention
Attention patterns characteristic of Routing Control:

- targeted attention to tokens that mark *mode boundaries* (instructions, warnings, schema cues)  
- stable cross-layer alignment with relevance-bearing tokens  
- reduced attention to distractors after filtering  
- coordination with Router Heads and global-focus patterns  
- light long-range attention to maintain global state continuity  

Heads help decide **where** the model should route information next.

### MLPs
MLP contributions are substantial:

- encode **routing-control vectors** that represent which processing pathway to activate  
- suppress or amplify features depending on intended downstream computation  
- create latent “mode state” used by deeper layers (analysis mode, safety mode, narrative mode)  
- integrate focus/relevance signals into a unified routing policy  
- act as the core of depth-level state transitions  

MLPs maintain a persistent representation of the model’s *current cognitive mode*.

### Depth
Routing Control is strongest in:

- [[Depth Model/Middle]] — where routing decisions consolidate  
- transition from early → middle layers — where filtering results get turned into routing plans  

Late layers assume routing has been decided.

---

## Evidence
Supported by:

- layer-ablation experiments showing loss of mode stability when middle layers are removed  
- activation patching demonstrating distinct routing vectors in early–middle transitions  
- SAE features encoding mode-state or routing-control directions  
- behavioral evidence: models switch smoothly between answering, refusing, formatting, or reasoning depending on cues  
- consistency across families (GPT, LLaMA, Mistral) in middle-depth routing clusters  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Routing Control interacts with:

- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Global Attention Routing]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Task-Mode Detection]] (often part of routing decisions)

---

## Associated Head Types
Heads supporting Routing Control include:

- [[Head Types/Router Head]]  
- [[Head Types/Focus Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Task-Mode Head]]  
- early [[Head Types/Global-Attention Head]]

---

## Associated Circuits
Routing Control appears in:

- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Task-Mode Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Choosing the correct processing mode**
    
    “Summarize this text.”
    → routing activates summarization/formatting pathways.

**Switching to reasoning mode**
    
    “Solve this math problem.”
    → activates inference-heavy pathways, suppresses stylistic ones.

**Safety-driven routing shift**
    
    Content flagged as unsafe → model routes into refusal/redirection circuits.

**Tool or schema mode activation**
    
    “Return JSON.”
    → routes into formatting and schema-enforcement circuits.

**Ambiguity resolution**
    
    Model chooses the correct interpretive path for ambiguous prompts.

---

## Open Questions
- How explicitly are routing vectors encoded across model families?  
- How does routing interact with safety or policy constraints?  
- What level of abstraction do mid-layer routing choices operate at?  
- How do models prevent incorrect routing (e.g., reasoning when style is needed)?

