## Canonical Name
**Feature-Construction Multi-Layer Perceptron (MLP)**  
(also: *semantic-feature MLP*, *concept-construction MLP*, *feature-building MLP*)

## Summary
The Feature-Construction MLP creates **new semantic features** from raw lexical, structural, and contextual inputs.  
It is one of the earliest and most important MLPs in the semantic pipeline: it transforms surface-level cues into **initial semantic representations** that deeper layers can refine, recontextualize, or integrate into reasoning.

Where Semantic-Transformation MLPs *reshape* meaning, the Feature-Construction MLP **builds the foundational semantic feature set** used throughout the transformer.

---

## Functional Description
- Converts combinations of:
  - lexical features  
  - local context  
  - delimiter/boundary cues  
  - instruction and positional signals  
into **first-order semantic representations**, such as:
  - coarse semantic categories (entity, action, object, property)  
  - conceptual primitives (agent, patient, location, quantity, polarity)  
  - relational scaffolding (subject–verb, object–attribute, cause–effect hints)  
- Builds interpretable mid-level dimensions that encode:
  - domain semantics (legal, biological, physical)  
  - abstract categories (emotion, intent, purpose)  
  - common-sense categories (tool, animal, food, place)  
- Supplies richer features that downstream MLPs transform into deeper conceptual meaning.

This MLP is the **semantic “builder”** of the early-to-middle pipeline.

---

## Typical Depth Range
- Mostly active in **Early → Middle** depth regions  
  (see [[Depth Model/Early]] and [[Depth Model/Middle]]).  
- Located after lexical/structural MLPs, before deep semantic MLPs.
- Bridges the gap between raw embedding transformations and contextual semantic interpretation.

---

## Input & Output Features

### Inputs
- Lexical signals from:
  - [[MLP Types/Lexical-Feature MLP]]  
  - [[MLP Types/Delimiter-Normalization MLP]]  
- Structural and boundary cues from:
  - [[MLP Types/Boundary-Signal MLP]]  
- Early semantic hints and latent abstractions from:
  - [[MLP Types/Latent-Feature MLP]]  
- Local attention-derived signals from:
  - [[Head Types/Local-Pattern Head]]  
  - [[Head Types/Previous-Token Head]]  
  - [[Head Types/Reference-Resolution Head]]

### Outputs
- **Constructed semantic feature vectors**, such as:
  - entity-category features  
  - action/verb semantics  
  - properties and attributes  
  - domain clustering (law, medicine, programming, biology…)  
  - conceptual primitives (agent, possession, location, manner)  
- These features feed deeper semantic and reasoning MLPs.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Head Types/Entity Head]]  
- [[Head Types/Fact Head]]  
- [[Head Types/Schema-Retriever Head]]  
- [[Head Types/Reasoning-Oversight Head]]  

These heads depend on well-formed semantic features to retrieve facts, track entities, and guide reasoning.

---

## Associated Mechanisms
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Multi-Step Inference]]

---

## Associated Circuits
Feature construction is foundational in:

- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Coreference Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]

These circuits rely on constructed semantic features as the base representation.

---

## Behavioral Examples

### **Example 1 — Constructing basic entity semantics**
**Input:**  
`"The engineer repaired the generator."`

**Behavior:**  
- MLP produces "human-professional" semantic features for *engineer*  
- Identifies *generator* as an artifact/tool  
- Tags *repaired* with action/causal semantics

**Effect:**  
Downstream layers can reason about roles and causal structure.

---

### **Example 2 — Domain clustering**
**Input:**  
`"Mitosis occurs after DNA replication."`

**Behavior:**  
- Constructs biological-domain features for *mitosis* and *DNA*  
- Builds abstract “process” features for *occurs*

**Effect:**  
Supports downstream factual and conceptual retrieval.

---

### **Example 3 — Creating conceptual primitives**
**Input:**  
`"Alice gave Bob the parcel."`

**Behavior:**  
- Constructs agent (Alice), recipient (Bob), and object (parcel) primitive semantics  
- Establishes early relational scaffolding

**Effect:**  
Sets up entity-relationship decoding for coreference/bridging heads.

---

### **Example 4 — Abstract category construction**
**Input:**  
`"Courage is essential during hardship."`

**Behavior:**  
- Constructs abstract noun semantics (emotion/trait concept)  
- Builds “human experience” conceptual classification

**Effect:**  
Enables analogy, metaphor, and narrative reasoning later in depth.

---

## Notes
- Often one of the most interpretable MLPs in the semantic stack.  
- Works closely with:
  - [[MLP Types/Semantic-Transformation MLP]] (refining meaning)  
  - [[MLP Types/Latent-Feature MLP]] (embedding abstract roles)  
  - [[MLP Types/Entity-Integration MLP]] (connecting features to entities)  
- Large models typically contain multiple Feature-Construction MLPs specializing in domains like:
  - physical processes  
  - biological concepts  
  - abstract/social concepts  
  - technical/programming semantics  
  - emotional/psychological categories
