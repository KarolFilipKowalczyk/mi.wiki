## Canonical Name
**State-Tracking Head**  
(also: *dialogue-state head*, *entity-state head*, *context-state head*)

## Summary
A **State-Tracking Head** is an attention head that maintains **persistent state information** across multiple tokens, sentences, or turns.  
Unlike Coreference Heads (explicit linking) or Bridging Heads (implicit linking), State-Tracking Heads follow the **ongoing state of entities, topics, goals, or scenarios** across depth and sequence length.

They are central to maintaining **consistency** in reasoning, narrative structure, and multi-turn dialogues.

---

## Functional Description
State-Tracking Heads:

- track **attributes** of entities (location, emotional state, role, status)  
- preserve **topic state** across several sentences or turns  
- carry forward **constraints** (“the container is empty”, “the door is locked”)  
- maintain **dialogue state** (unfinished questions, prior commitments, preferences)  
- help disambiguate references by using accumulated state information  
- stabilize long-range meaning through continuity of context  

They provide **temporal memory** for higher-level reasoning and narrative coherence.

---

## Attention Pattern
Typical signatures include:

- attention to earlier tokens that encode evolving state (attributes, conditions, scenario markers)  
- attention to the assistant’s *own earlier outputs* to maintain consistency  
- long-range attention arcs connecting state-bearing tokens across scenes or turns  
- distributed attention to multiple earlier locations storing partial state  
- alignment with entity or scenario anchors  

State-Tracking Heads often show **multi-span, low-entropy attention**—broad but purposeful.

---

## Typical Depth Range
These heads appear mostly in:

- [[Depth Model/Middle]] — integrating state over context  
- [[Depth Model/Late]] — enforcing consistent behavior in outputs  

They seldom appear in Early layers, which focus on lexical or structural cues.

---

## Implementation & MLP Interaction
MLPs collaborating with State-Tracking Heads:

- encode **state vectors** representing entity attributes, topic information, or scenario context  
- refine and propagate state across many layers  
- integrate new observations into existing state (state update)  
- support long-range memory by compressing earlier content into persistent representations  
- stabilize state representation against drift or overwriting  

MLPs provide the “state memory,” while attention heads retrieve and update it.

---

## Associated Mechanisms
State-Tracking Heads support:

- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Context Selection]]

---

## Associated Circuits
State-Tracking Heads appear in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Tracking an evolving scenario**
    
    “The bottle is empty. He fills it with water. Now it is heavy.”
    → tracks state of “bottle”.

**Dialogue preference tracking**
    
    User: “My favorite drink is green tea.”  
    Later: “Recommend a tea.”  
    → uses stored preference.

**Character attribute tracking**
    
    “The knight is wounded.”  
    Later actions reflect injury.

**Logical state updates**
    
    “The door is locked.” → “He unlocks it.” → “He enters the room.”
    → updates state vector.

**Topic continuity**
    
    Maintains the topic of discussion across multi-paragraph explanations.

---

## Notes
- State-Tracking Heads are crucial for narrative consistency and multi-turn coherence.  
- They work closely with Coreference, Bridging, Long-Range-Dependency, and Focus Heads.  
- Weak or absent state-tracking leads to contradictions, forgotten details, or narrative drift.  
- Larger models tend to develop several specialized state-tracking heads (objects, emotions, roles, tasks).

