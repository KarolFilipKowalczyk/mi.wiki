## Canonical Name
**Fact Head**  
(also: *knowledge-feature head*, *fact-activation head*, *semantic-memory head*)

## Summary
A **Fact Head** is an attention head that activates, surfaces, or amplifies **latent factual information** stored in the model’s internal representations.  
Where Entity Heads identify *what* the subject is, Fact Heads help determine *what is true about it* — pulling attributes, properties, relationships, and definitions into the residual stream.

They operate upstream of Name-Mover Heads and Schema-Retrievers, making them core components of the **Factual Recall** mechanism.

---

## Functional Description
Fact Heads:

- activate fact-relevant semantic features associated with entities or concepts  
- highlight fact-bearing phrases in the prompt or internal memory  
- amplify internal representations that contain known relationships (“Paris → capital of France”)  
- assist in selecting the correct attribute or property for a given query  
- work with MLPs to load knowledge clusters related to the topic  
- help route factual information into late retrieval and output pathways  

They provide the early/middle-layer factual “signal” that deeper heads turn into explicit answers.

---

## Attention Pattern
Typical behaviors include:

- attention to entity anchors (“Einstein”, “Amazon River”, “Photosynthesis”)  
- attention to adjacent or definition-bearing context (“is”, “refers to”, “means”, “the process of…”)  
- attention to factual cues in the prompt (“What is”, “Who is”, “Where is”, “Define”)  
- weak long-range attention to fact-supporting context within multi-paragraph inputs  
- amplification of tokens or spans that represent the core knowledge being retrieved  

Fact Heads often show **semantic clustering** rather than purely structural patterns.

---

## Typical Depth Range
Fact Heads typically appear in:

- [[Depth Model/Early]] — initial semantic activation and feature-loading  
- [[Depth Model/Middle]] — strong factual feature amplification and routing  

Late layers perform explicit retrieval and movement of fact tokens.

---

## Implementation & MLP Interaction
MLPs working with Fact Heads:

- encode **fact-cluster embeddings** (geography, biology, history, chemistry, people, definitions, etc.)  
- sharpen entity representations to make them more recall-ready  
- suppress irrelevant or confusable facts (e.g., homonyms or related but wrong attributes)  
- integrate context that modulates which fact is needed  
- pass fact-state vectors to Name-Mover, Schema-Retriever, and Routing Heads

MLPs supply factual knowledge “content,” while Fact Heads help extract the right components.

---

## Associated Mechanisms
Fact Heads support:

- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Early Knowledge Activation]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Semantic Disambiguation]]

---

## Associated Circuits
Fact Heads appear prominently in:

- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]

General directory: [[Circuits]]

---

## Behavioral Examples

**Attribute retrieval**
    
    “What is the capital of France?”
    → focuses on “capital” and the entity “France”.

**Definition recall**
    
    “Define osmosis.”
    → amplifies dictionary-like explanatory features.

**Relational facts**
    
    “Who wrote 1984?”
    → head boosts “George Orwell” fact cluster in middle layers.

**Domain activation**
    
    Biology query → head activates biological knowledge clusters.

**Ambiguity resolution**
    
    “Tell me about Mercury.”
    → selects fact cluster for “planet” or “element” based on context.

---

## Notes
- Fact Heads work closely with Entity Heads but operate on deeper semantic features.  
- They serve as the *bridge* between entity recognition and explicit factual retrieval.  
- Weak or misaligned Fact Heads often lead to factual drift or hallucinations.  
- Larger models tend to develop multiple Fact Heads specialized by domain.

