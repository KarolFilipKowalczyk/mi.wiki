## Canonical Name
**Entity-Integration Multi-Layer Perceptron (MLP)**  
(also: *entity-binding MLP*, *entity-unification MLP*, *role-integration MLP*)

## Summary
The Entity-Integration MLP **binds semantic features to specific entities** and merges multi-token information into unified entity representations.  
It is responsible for taking fragmented cues—names, pronouns, descriptions, roles, attributes, and contextual references—and integrating them into **coherent, persistent entity vectors** that can be used throughout the sequence for reasoning, reference resolution, and narrative/state tracking.

It is the layer where “Alice”, “she”, “the engineer”, and “the person who repaired the generator” begin to converge into a unified entity representation.

---

## Functional Description
- Merges semantic features into stable **entity embeddings**, including:
  - identity  
  - attributes (profession, traits, properties)  
  - roles (agent, patient, owner, location)  
  - temporal state (current goal, previous action)  
- Integrates:
  - noun phrases  
  - pronouns  
  - descriptions  
  - relational cues (“X gave Y a Z”)  
- Helps track entities across long sequences by:
  - compressing dispersed cues into a consistent latent representation  
  - stabilizing entity identity even when references change (synonyms, pronouns, role shifts)  
  - supporting downstream coreference and bridging inference

This MLP is central to **entity coherence and reasoning**.

---

## Typical Depth Range
- Predominantly in **Middle** layers (see [[Depth Model/Middle]]).  
- Often co-located with:
  - [[MLP Types/Semantic-Transformation MLP]]  
  - [[MLP Types/Latent-Feature MLP]]  
  - [[MLP Types/Bridging-Inference MLP]]  

These layers together form the semantic–entity reasoning core.

---

## Input & Output Features

### Inputs
- Constructed semantic features from [[MLP Types/Feature-Construction MLP]].  
- Latent abstractions from [[MLP Types/Latent-Feature MLP]].  
- Pronoun and reference signals from:
  - [[Head Types/Coreference Head]]  
  - [[Head Types/Reference-Resolution Head]]  
- Dependency and relational cues from:
  - [[Head Types/Bridging Head]]  
  - [[Head Types/State-Tracking Head]]  

### Outputs
- **Entity-integrated vectors** that encode:
  - unified identity across the sequence  
  - role-merged semantics (who did what to whom)  
  - context-dependent attributes  
  - stable latent signatures for future reference  
- These vectors feed reasoning, narrative, and memory-related MLPs.

---

## Interaction with Attention Heads
Downstream heads that rely heavily on entity integration include:

- [[Head Types/Coreference Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Schema-Retriever Head]]  

These heads depend on coherent entity vectors for inference, reference resolution, and retrieval.

---

## Associated Mechanisms
- [[Mechanisms/Entity Integration]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Multi-Step Inference]]  

---

## Associated Circuits
Entity-Integration MLPs play key roles in:

- [[Circuits/Coreference Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]

They allow entity meanings to persist over long spans.

---

## Behavioral Examples

### **Example 1 — Name + pronoun integration**
**Input:**  
`"Alice arrived early. She made coffee for everyone."`

**Behavior:**  
- MLP integrates *Alice* and *She* into a unified entity representation.  
- Merges attributes (arrival → helpful action).

**Effect:**  
Downstream reasoning and narrative circuits treat both references as the same person.

---

### **Example 2 — Entity-role binding**
**Input:**  
`"The engineer repaired the generator."`

**Behavior:**  
- Integrates the semantic role of *engineer* as agent and *generator* as patient/object.  
- Stores these roles for later inference.

**Effect:**  
Role-aware reasoning (e.g., “Who fixed the machine?”) becomes possible.

---

### **Example 3 — Distributed descriptions merged into one entity**
**Input:**  
`"Bob, a tall researcher from Berlin, finished the experiment."`

**Behavior:**  
- MLP merges “tall”, “researcher”, “from Berlin”, and action context into one entity vector.

**Effect:**  
Later references (“the researcher”, “he”, “the man from Berlin”) resolve correctly.

---

### **Example 4 — Cross-sentence entity integration**
**Input:**  
`"The key was missing. The security guard found it near the stairwell."`

**Behavior:**  
- MLP links “the key” and “it”, forming a persistent entity.  
- Updates entity state: “missing” → “found near stairwell”.

**Effect:**  
Enables temporal/state reasoning across the narrative.

---

## Notes
- Often coexists with [[MLP Types/Bridging-Inference MLP]] for establishing entity relationships not explicitly stated.  
- Entity integration is essential for long-range coherence in stories, factual reasoning, instructions, and conversations.  
- Large models may have multiple specialized versions for narrative entities, factual entities, task-state tracking, or domain-specific roles (medical, legal, coding, etc.).
