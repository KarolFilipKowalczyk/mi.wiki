## Summary
**Context Selection** is the mechanism by which a transformer identifies **which parts of the input context are relevant** for the current token or task.  
It filters the vast search space of the prompt down to a manageable subset, allowing later mechanisms (reasoning, retrieval, safety, formatting) to operate on the right information.

This mechanism is the earliest and most fundamental stage of contextual processing in LLMs.

---

## Functional Description
Context Selection enables the model to:

- choose which tokens or regions of the prompt should influence the next computation  
- ignore large irrelevant sections (noise, digressions, repeated text)  
- identify context critical for solving the task (definitions, premises, instructions, entities)  
- bias attention toward task-relevant areas (instructions vs. examples vs. user message)  
- set up later stages such as Relevance Filtering, Semantic Routing, and Retrieval  
- support long-context reasoning by selecting candidate zones for global scanning  

It is the “attention triage” phase of transformer depth.

---

## Implementation Signals

### Attention
Context Selection is dominated by:

- early-layer **token-level salience detection**  
- near-diagonal attention with spikes to key tokens (definitions, entities, instructions)  
- attention to delimiters or markers indicating where task-critical content begins  
- focusing behavior that minimizes attention diffusion  
- cooperation with Instruction, Topic-Relevance, and Router Heads  

These patterns set the stage for structured mid-depth processing.

### MLPs
MLP contributions include:

- constructing **context-salience vectors** that encode which information is important  
- amplifying or suppressing token features related to relevance  
- passing early “importance signals” into mid-layer routing pathways  
- creating compressed summaries of locally relevant content  
- interacting with Relevance Filtering to refine selection  

MLPs stabilize early contextual choices through residual mixing.

### Depth
Context Selection is strongest in:

- [[Depth Model/Early]] — lexical and structural cue identification  
- [[Depth Model/Middle]] — refinement and routing handoff  

Late layers generally assume context selection has already occurred.

---

## Evidence
Supported by:

- attention visualization showing early emphasis on instructions, definitions, and entities  
- patching or ablating early layers causing catastrophic relevance failures  
- SAE features encoding “importance” or “salience” clusters  
- consistent early-layer behavior across transformer families  

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Context Selection interacts with:

- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Routing Control]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Global Attention Routing]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Long-Range Dependency]]  

It lays the foundation for hierarchical context processing.

---

## Associated Head Types
Head types that participate in Context Selection include:

- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Focus Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Task-Mode Head]]  
- [[Head Types/System-Prompt Head]]  
- early-layer [[Head Types/Router Head]]

---

## Associated Circuits
Context Selection contributes to:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Selecting instructions over examples**
    
    Prompt contains both instructions and several examples.
    Model selects instruction-bearing lines as most relevant.

**Filtering noise**
    
    User includes irrelevant text; model attends to task-relevant section only.

**Entity-context selection**
    
    “Tell me about the scientist mentioned earlier.”
    → model selects the right earlier description.

**Context switching**
    
    When the topic changes mid-prompt, selection shifts accordingly.

**Choosing the reasoning anchor**
    
    In math problems, selects the problem statement over irrelevant commentary.

---

## Open Questions
- How does early context selection scale with very long prompts?  
- How do models balance context selection with global-scanning heads?  
- To what extent can context-selection errors explain hallucinations?  
- How do RLHF and finetuning reshape early salience features?

