## Canonical Name
**Long-Range-Dependency Head**  
(also: *global-memory head*, *context-span head*, *long-distance retrieval head*)

## Summary
A **Long-Range-Dependency Head** enables the model to connect **tokens separated by large distances**, often hundreds of positions apart.  
These heads are responsible for maintaining and accessing long-range dependencies across the input, supporting narrative coherence, long-context QA, cross-turn memory, and document reasoning.

They extend beyond simple global-attention heads by encoding *semantic continuity* rather than mere positional reach.

---

## Functional Description
Long-Range-Dependency Heads:

- retrieve information from distant earlier context blocks  
- maintain semantic threads across paragraphs, sections, or dialogue turns  
- detect when a query references earlier statements (“as mentioned above…”, “earlier you said…”)  
- establish connections between distant mentions of the same entity  
- assist in long-context disambiguation and topic continuity  
- cooperate with Router Heads to select the correct long-range span  

They form the head-level expression of the **Long-Range Dependency** mechanism.

---

## Attention Pattern
Typical characteristics:

- **long-distance attention arcs** linking late tokens to far-back earlier tokens  
- strong attention on entity-defining or topic-defining tokens in earlier context  
- multi-mention stitching of the same entity across distant spans  
- patterns that ignore local diagonal structure in favor of global search  
- sometimes iterative “scan → focus” attention behavior across layers  

These heads often show sparse but highly semantic long-range connectivity.

---

## Typical Depth Range
Long-Range-Dependency Heads dominate in:

- [[Depth Model/Middle]] — global scanning, context anchoring  
- [[Depth Model/Late]] — refined retrieval and integration  

They rarely appear in Early layers, which mostly perform short-range or local pattern detection.

---

## Implementation & MLP Interaction
Associated MLP functions:

- store **semantic anchors** that help map query tokens to distant context  
- propagate entity or topic summaries across depth  
- suppress distractor context that competes with the correct long-range span  
- refine retrieved long-range content prior to insertion  

MLPs supply the semantic context that makes long-range attention meaningful.

---

## Associated Mechanisms
Long-Range-Dependency Heads support:

- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Sequential Continuation]] (in narratives)

---

## Associated Circuits
These heads appear prominently in:

- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- narrative and dialogue coherence circuits  

General index: [[Circuits]]

---

## Behavioral Examples

**Long-distance question answering**
    
    "In paragraph 1, where was Alice born?"
    → attends to the earlier paragraph and retrieves answer.

**Narrative coherence**
    
    "Later, she returned to the cabin she visited at the start."
    → attends to the first mention of the cabin.

**Cross-turn memory**
    
    User: “My favorite color is blue.”  
    …  
    User: “What is my favorite color?”  
    → attends to earlier user message.

**Long-span entity linking**
    
    "Bob met Alice in Rome … much later, he mentioned the same trip."
    → head attends to the original mention of Rome.

---

## Notes
- Long-Range-Dependency Heads vary significantly across architectures depending on global-attention design.  
- They become more influential in larger models with longer context windows.  
- Errors typically arise from **misrouting** (incorrect earlier span) rather than failure to attend long-range.

