## Canonical Name
**Bridging-Inference Multi-Layer Perceptron (MLP)**  
(also: *implicit-inference MLP*, *gap-filling MLP*, *unstated-connection MLP*)

## Summary
The Bridging-Inference MLP performs **implicit logical inference** that connects ideas, entities, or events that are not explicitly linked in the text.  
Its role is to “fill in the gaps” of natural language—linking causes to effects, intentions to actions, references to roles, and events to consequences—using subtle contextual cues rather than explicit statements.

This MLP is essential for human-like understanding of unstated relationships, narrative flow, and common-sense reasoning.

---

## Functional Description
- Generates **bridging-feature vectors** that represent inferred relationships such as:
  - cause → effect  
  - action → intention  
  - event → consequence  
  - entity → typical role  
  - pronoun/description → implied referent  
  - premise → implied conclusion  
- Integrates:
  - world knowledge  
  - narrative logic  
  - causal heuristics  
  - discourse-level expectations  
- Helps engine interpret sentences that rely on *implication* rather than explicit description.

This MLP is a key engine for implicit reasoning inside the semantic pipeline.

---

## Typical Depth Range
- Located in **Middle → Upper Middle** depth (see [[Depth Model/Middle]]).  
- Sits downstream of:
  - [[MLP Types/Feature-Construction MLP]]  
  - [[MLP Types/Semantic-Transformation MLP]]  
  - [[MLP Types/Entity-Integration MLP]]  
- Often paired with late semantic and reasoning heads.

---

## Input & Output Features

### Inputs
- Constructed semantic features from [[MLP Types/Feature-Construction MLP]].  
- Contextually transformed meaning from [[MLP Types/Semantic-Transformation MLP]].  
- Entity-integrated vectors from [[MLP Types/Entity-Integration MLP]].  
- Long-range contextual evidence from:
  - [[Head Types/Bridging Head]]  
  - [[Head Types/Reasoning-Oversight Head]]  
  - [[Head Types/State-Tracking Head]]  

### Outputs
- **Inferred relational vectors**, representing:
  - unstated logical links  
  - inferred motivations or causal chains  
  - narrative coherence (what likely happened between events)  
  - implicit role assignments  
  - consistent scenario development  

These signals guide reasoning, context selection, and narrative continuity.

---

## Interaction with Attention Heads
Bridging-inference outputs feed into:

- [[Head Types/Bridging Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Implicit-RAG-Routing Head]]  
- [[Head Types/Reasoning-Oversight Head]]  

These heads use the inferred relations to track context and build consistent internal models of the text.

---

## Associated Mechanisms
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Abstraction Mapping]]  

---

## Associated Circuits
Critical in:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  

These circuits rely on inferred relationships to maintain narrative and logical coherence.

---

## Behavioral Examples

### **Example 1 — Inferring causal relationships**
**Input:**  
`"It started raining. The picnic was canceled."`

**Behavior:**  
- MLP infers *rain caused cancellation* despite no explicit connector.

**Effect:**  
Downstream systems treat the events as causally linked.

---

### **Example 2 — Inferring intentions from actions**
**Input:**  
`"Bob turned off the lights and grabbed his coat."`

**Behavior:**  
- Infers Bob is preparing to leave.  
- Integrates this latent intention into the context.

**Effect:**  
Model can answer “Where is Bob going?” with a reasonable inference.

---

### **Example 3 — Filling skipped narrative steps**
**Input:**  
`"Alice knocked on the door. A moment later, she was inside the house."`

**Behavior:**  
- Infers an unstated event: someone opened the door, or the door was unlocked.

**Effect:**  
Narrative remains logically coherent without explicit description.

---

### **Example 4 — Bridging entity roles across descriptions**
**Input:**  
`"The thief fled the scene. The man in the black hoodie wasn’t seen again."`

**Behavior:**  
- Infers that “the thief” = “the man in the black hoodie” even though not stated.

**Effect:**  
Coreference and reasoning layers treat them as the same entity.

---

## Notes
- Highly context-sensitive: the same sentence may trigger a different bridging inference depending on discourse.  
- Often polysemantic due to mixing entity logic, world knowledge, and temporal/causal structures.  
- Works closely with:
  - [[MLP Types/Entity-Integration MLP]]  
  - [[MLP Types/Latent-Feature MLP]]  
  - [[MLP Types/Semantic-Transformation MLP]]
- One of the most important MLPs for creating “implicit understanding” characteristic of large language models.
