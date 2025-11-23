## Canonical Name
**Entity Head**  
(also: *entity-recognition head*, *entity-feature head*, *entity-activation head*)

## Summary
An **Entity Head** is an attention head that specializes in detecting, highlighting, and semantically encoding **entities** in the input — such as people, locations, organizations, objects, and concepts.  
It helps the model identify “what the sentence is about,” enabling downstream mechanisms like factual recall, schema retrieval, entity tracking, and coreference resolution.

Entity Heads are the attention-level interface to **Early Knowledge Activation** and **Factual Recall**.

---

## Functional Description
Entity Heads:

- recognize entity tokens (names, places, objects, domain-specific concepts)  
- activate early semantic features tied to those entities  
- disambiguate entity senses (e.g., “Apple” → fruit vs. company)  
- help identify which part of a sentence is the entity anchor for retrieval  
- highlight the parts of context that should feed into later knowledge mechanisms  
- support entity-level routing into deeper memory circuits  

These heads ensure that entities are recognized as *units of meaning*, not just tokens.

---

## Attention Pattern
Typical behaviors include:

- sharp attention peaks on entity tokens, especially proper nouns  
- attention to context around the entity (appositives, descriptors)  
- linking entity mentions across a short distance  
- increased attention to entity-bearing spans in queries (“Who is…”, “Where is…”)  
- distributed attention to supporting context when the entity is implicit  

These heads frequently show crisp, localized attention on noun phrases.

---

## Typical Depth Range
Entity Heads appear primarily in:

- [[Depth Model/Early]] — strong lexical-semantic entity recognition  
- [[Depth Model/Middle]] — shaping entity embeddings for routing  

Late layers often use the embeddings but do not contribute to recognition.

---

## Implementation & MLP Interaction
Associated MLP roles:

- encode **entity-category embeddings** (person, location, organization, object, concept)  
- support sense disambiguation for polysemous entities  
- activate semantic clusters used later for factual recall  
- propagate entity information into long-range tracking features  
- prepare entity-state vectors for retrieval circuits  

MLPs transform entity detection into semantic knowledge state.

---

## Associated Mechanisms
Entity Heads support:

- [[Mechanisms/Early Knowledge Activation]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Coreference]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Semantic Disambiguation]]

---

## Associated Circuits
They appear prominently in:

- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Entity recognition**
    
    “Marie Curie discovered radium.”
    → head highlights “Marie Curie” and “radium”.

**Entity disambiguation**
    
    “Apple stock rose today.”
    → attends to “Apple” and context → company sense.

**Supporting factual retrieval**
    
    “Who is Ada Lovelace?”
    → head focuses on entity tokens and primes deeper recall.

**Composite entity phrases**
    
    “The Grand Canyon National Park”
    → highlights multi-token entity span.

**Implicit entities**
    
    “The inventor of the telephone…”
    → head selects entity-defining phrase for later retrieval.

---

## Notes
- Entity Heads are a core component of the model’s semantic foundation.  
- They strongly shape what the model treats as “important information.”  
- Errors in entity recognition lead to failures in retrieval, summarization, or narrative coherence.  
- Larger models often develop dozens of Entity Heads specializing by domain (tech, chemistry, geography, etc.).

