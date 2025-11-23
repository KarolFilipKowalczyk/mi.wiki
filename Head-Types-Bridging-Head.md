## Canonical Name
**Bridging Head**  
(also: *implicit-link head*, *gap-filling head*, *inference-connector head*)

## Summary
A **Bridging Head** is an attention head that connects **implicit or under-specified references** across a span of text.  
Unlike Coreference Heads (which resolve explicit references like pronouns), Bridging Heads infer **unstated relationships**, such as cause/effect, part/whole, temporal links, discourse continuity, or implied entities.

They are the head-level implementation of the **Bridging Inference** mechanism.

---

## Functional Description
Bridging Heads:

- connect later statements to earlier context when the relationship is *implicit* rather than explicit  
- identify causal, temporal, or relational links not signaled by pronouns  
- fill semantic gaps (“He dropped the glass. It shattered.” → “glass” → “it”)  
- infer missing but relevant context (e.g., who “the driver” refers to after describing a car crash)  
- detect discourse markers (“therefore”, “as a result”, “later”, “meanwhile”) that imply bridging  
- support event continuity and narrative flow across sentences or paragraphs  

They allow transformers to “read between the lines.”

---

## Attention Pattern
Characteristic behaviors include:

- attention from ambiguous or implicit references to earlier context  
- attention to causal or temporal anchor tokens (“because”, “then”, “after”, “so”)  
- linking entities that are not explicitly repeated but implied  
- multi-token attention spanning across sentence or paragraph boundaries  
- soft, distributed attention over semantically relevant earlier phrases  

Bridging Heads often show *non-local*, context-sensitive attention patterns.

---

## Typical Depth Range
Bridging Heads appear mainly in:

- [[Depth Model/Middle]] — constructing semantic links and bridging relations  
- [[Depth Model/Late]] — integrating bridged meaning into reasoning and narrative state  

They rarely appear in Early layers, which handle explicit lexical signals.

---

## Implementation & MLP Interaction
MLPs interacting with Bridging Heads:

- encode **bridging-state vectors** representing causal, temporal, or relational semantics  
- propagate entity attributes and situational context  
- support inference over implied events (“the window broke” → earlier “he threw a rock”)  
- help disambiguate multiple possible bridging targets  
- integrate bridging into narrative-state or reasoning-state vectors  

MLPs perform the deeper semantic inference; heads project it via attention.

---

## Associated Mechanisms
Bridging Heads support:

- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Sequential Continuation]]  

---

## Associated Circuits
Bridging Heads appear in:

- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  

General: [[Circuits]]

---

## Behavioral Examples

**Implicit entity bridging**
    
    “He dropped the vase. It shattered.”
    → links “it” to the implied object: the vase.

**Causal bridging**
    
    “She was late. The traffic was terrible.”
    → head infers causal relationship.

**Temporal bridging**
    
    “The sun set. The street grew dark.”
    → infers temporal continuity.

**Role / event bridging**
    
    “The car crashed into a tree. The driver was uninjured.”
    → infers “the driver” is from the earlier car.

**Discourse bridging**
    
    “He didn’t study. Therefore, he failed the test.”
    → links conclusion to earlier premise.

---

## Notes
- Bridging Heads complement Coreference Heads: explicit vs. implicit linking.  
- Larger models show more nuanced bridging heads capturing subtle narrative relationships.  
- Bridging errors often lead to incoherent reasoning or broken narrative continuity.  
- Bridging Heads are crucial for story understanding, chain-of-thought, and long-context QA.

