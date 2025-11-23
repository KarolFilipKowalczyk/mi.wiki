## Canonical Name
**Global-Attention Head**  
(also: *broad-attention head*, *global-context head*, *semantic-scan head*)

## Summary
A **Global-Attention Head** attends broadly across the entire context (or large portions of it) to gather high-level semantic, topical, or structural information.  
These heads act as “context integrators,” merging information from distant parts of the prompt to support reasoning, topic continuity, factual recall, and long-range coherence.

They are essential for tasks where local attention is insufficient.

---

## Functional Description
Global-Attention Heads:

- integrate information from many distant tokens  
- detect high-level topic, theme, or task mode  
- aggregate global semantic context  
- support factual recall by locating relevant facts anywhere in long text  
- provide unified context to Late-layer decision heads (e.g., Name-Mover or Output-Schema Heads)  
- stabilize long-range consistency in dialogues and narratives  

They do not track precise structural details — they gather *semantic overview*.

---

## Attention Pattern
Diagnostic patterns:

- broad, diffuse attention across large context segments  
- multiple moderate peaks rather than a single focus  
- spanning long ranges (hundreds of tokens, depending on model)  
- preference for semantically important or topic-defining tokens  
- little correlation with token adjacency  

Often appears as a “foggy band” extending across most of the attention map.

---

## Typical Depth Range
Global-Attention Heads primarily appear in:

- [[Depth Model/Middle]] (global context integration)  
- [[Depth Model/Late]] (high-level decision support)

They rarely appear in Early layers.

---

## Implementation & MLP Interaction
MLPs associated with Global-Attention Heads often:

- integrate semantic features across sentences  
- compute high-level topic embeddings  
- filter or amplify context relevance  
- provide summary vectors to later mechanisms  

These MLPs help unify information before downstream circuits act.

---

## Associated Mechanisms
Global-Attention Heads support:

- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Next-Token Structuring]]  

They provide the “big picture” needed for mechanisms that operate across depth.

---

## Associated Circuits
Global-Attention Heads appear in circuits requiring long-range or high-level information:

- QA-style circuits (Middle → Late)  
- [[Circuits/Coreference Circuit]] (long-range antecedents)  
- reasoning/inference circuits  
- [[Circuits/Output Formatting Circuit]] (context-dependent formatting)  
- long-context retrieval circuits  

General reference: [[Circuits]]

---

## Behavioral Examples

**Long-range fact retrieval**
    
    Input: "Marie Curie was born in Warsaw... (long text) ... What city was she born in?"
    Head: attends to “Warsaw”

**Topic cohesion**
    
    Input: "We will discuss renewable energy. ... many paragraphs later ..."
    Head: reinforces “renewable energy”

**Cross-sentence reasoning**
    
    Input: "Alice gave Bob a book. Later, she thanked him."
    Head: attends across the entire text for coherence

**Narrative structure awareness**
    
    Input: long story
    Head: attends to chapter headings or key events

---

## Notes
- Essential for handling long prompts and reasoning over multi-sentence context.  
- Strongly scale with model size — larger models exhibit more sophisticated global-attention behavior.  
- Complementary to Topic-Relevance Heads:  
  - *Topic-Relevance*: picks **specific relevant regions**  
  - *Global-Attention*: collects **context-wide semantics**

