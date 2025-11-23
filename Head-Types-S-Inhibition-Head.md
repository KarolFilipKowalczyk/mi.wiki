## Canonical Name
**S-Inhibition Head**  
(also: *subject-inhibition head*, *name-suppression head*, *anti-name head*)

## Summary
An **S-Inhibition Head** is an attention head that **suppresses incorrect or competing candidate entities** during factual or role-based retrieval.  
It plays a crucial role in circuits where the model must **choose the correct entity** among several plausible alternatives—most famously in the **IOI (Indirect Object Identification)** circuit.

While Name-Mover Heads *promote* a particular entity token into the output pathway, S-Inhibition Heads *inhibit* the wrong ones.

This selective suppression is essential for precise factual and relational reasoning.

---

## Functional Description
S-Inhibition Heads:

- down-weight activation pathways for **incorrect entity candidates**  
- suppress names or entities that appear earlier or in misleading contexts  
- help eliminate distractor tokens in ambiguous or competitive environments  
- filter out entities that are not the correct answer in retrieval tasks  
- support circuits that demand one-of-N or best-choice selection  
- stabilize output by preventing wrong entities from propagating into late layers  

They effectively serve as a **negative filter** in entity-choice circuits.

---

## Attention Pattern
Typical S-Inhibition behaviors include:

- strong attention on distractor entity tokens (to identify them for suppression)  
- negative residual contributions directed toward those tokens  
- anti-correlation with Name-Mover Heads  
- attention patterns that highlight incorrect roles (e.g., subjects when objects are needed)  
- distributed inhibition across several candidate spans when multiple distractors are present  

S-Inhibition Heads frequently appear in **middle→late layers** where entity selection sharpens.

---

## Typical Depth Range
S-Inhibition Heads appear primarily in:

- [[Depth Model/Middle]] — identifying distractors  
- [[Depth Model/Late]] — actively suppressing incorrect entities  

Final layers focus on routing selected entities rather than suppressing alternatives.

---

## Implementation & MLP Interaction
MLPs cooperating with S-Inhibition Heads:

- reinforce suppression of incorrect candidate tokens  
- create “anti-entity” vectors that reduce logit contributions for distractors  
- propagate negative selection signals into name-mover pathways  
- sharpen competitive entity-selection by magnifying contrast  
- stabilize decisions across multi-layer retrieval circuits  

MLPs help implement **contrastive filtering** that complements entity recall.

---

## Associated Mechanisms
S-Inhibition Heads support:

- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Relevance Filtering]]  

---

## Associated Circuits
S-Inhibition Heads play a defining role in:

- [[Circuits/IOI Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Suppressing wrong names**
    
    “Alice gave Bob a book. Who received it?”  
    → S-Inhibition Heads suppress “Alice” to allow “Bob” to be selected.

**Eliminating distractors**
    
    “John spoke to Michael while David waited.”  
    → suppresses irrelevant entities depending on the query.

**Role-based suppression**
    
    In IOI: suppresses *subjects* when the correct answer is the *indirect object*.

**Preventing hallucinated entities**
    
    Model avoids producing entities mentioned earlier but not relevant to the answer.

---

## Notes
- S-Inhibition Heads are crucial for avoiding *wrong-name hallucinations*.  
- They complement Name-Mover Heads (positive selection) and Copy-Suppression Heads (negative copying).  
- Larger models often develop multiple, specialized S-Inhibition Heads for different domains (dialogue, tasks, biographies, narrative roles).  
- These heads demonstrate how suppression is as important as promotion in transformer computation.

