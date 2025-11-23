## Canonical Name
**Implicit-RAG-Routing Head**  
(also: *latent-retrieval head*, *implicit-memory-routing head*, *pseudo-RAG head*)

## Summary
An **Implicit-RAG-Routing Head** is an attention head that routes the model toward **latent knowledge sources** that behave similarly to Retrieval-Augmented Generation (RAG) — but *without* an external database.  
It identifies when the model needs information not present in the local context and routes computation toward **semantic memory clusters**, long-range features, or knowledge-bearing representations inside the model itself.

These heads support retrieval-like behavior by coordinating global attention, topic grounding, and deep semantic routing.

---

## Functional Description
Implicit-RAG-Routing Heads:

- detect when **local context is insufficient** and internal knowledge must be used  
- direct attention toward tokens that help determine retrieval target (topic, entity)  
- route the residual stream into **semantic memory pathways** for factual or conceptual recall  
- amplify latent features that contain information relevant to the query  
- interact with global attention heads to enable long-range dependency retrieval  
- assist mid-depth layers in activating factual, definitional, or procedural memory  
- help choose the correct *knowledge cluster* (science, geography, law, medicine, etc.)

They function as **internal retrieval planners** — deciding *what to retrieve*.

---

## Attention Pattern
Typical signatures:

- attention to *topic-defining* tokens (“photosynthesis”, “Napoleon”, “evaporation”)  
- attention to implicit query cues (“explain”, “why”, “how”, “what is”)  
- long-range attention arcs when earlier content is relevant for retrieval  
- cooperation with Entity, Fact, and Schema-Retriever Heads  
- distributed attention across several semantically related spans

Implicit-RAG-Routing Heads exhibit **wide semantic attention**, not strictly local or positional.

---

## Typical Depth Range
These heads usually appear in:

- [[Depth Model/Middle]] — identifying retrieval targets and planning routing  
- [[Depth Model/Late]] — reinforcing the selected semantic memory cluster  

They typically do not appear in very early layers.

---

## Implementation & MLP Interaction
MLPs that interact with Implicit-RAG-Routing Heads:

- encode **topic-state vectors** that guide semantic memory access  
- strengthen or weaken retrieval pathways depending on task  
- integrate head-level routing with semantic transformation features  
- suppress irrelevant or misleading knowledge clusters  
- prepare deeper layers for Name-Mover and Fact-activation behaviors

MLPs act as the *semantic-memory dispatcher* that collaborates with routing heads.

---

## Associated Mechanisms
Implicit-RAG-Routing Heads support:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Early Knowledge Activation]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Long-Range Dependency]]  

---

## Associated Circuits
They appear prominently in:

- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Implicit knowledge retrieval**
    
    “What is the function of mitochondria?”
    → head routes toward biological memory cluster.

**Long-range factual recall**
    
    When the answer is not present in prompt → routes to latent semantic memory.

**Implicit RAG behavior**
    
    Answer resembles retrieval from an external database, but uses internal memory only.

**Entity-cluster selection**
    
    Query: “Who wrote Hamlet?”  
    → routes to latent “Shakespeare” cluster.

**Conceptual retrieval**
    
    “Explain the role of catalysts.”  
    → routes to chemistry-specific latent abstractions.

---

## Notes
- This head type emerges strongly in large models with robust semantic memory.  
- It is key to **knowledge-intensive tasks** without explicit external retrieval.  
- Works in tandem with Global-Attention Heads to identify long-range dependencies.  
- Shows how internal memory routing can mimic external RAG behavior.

