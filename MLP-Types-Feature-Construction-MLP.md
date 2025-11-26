## Canonical Name
**Feature-Construction Multi-Layer Perceptron (MLP)**  
(also: *semantic-feature MLP*, *concept-construction MLP*, *feature-building MLP*)

---

## Summary
The **Feature-Construction MLP** builds the transformer’s first stable **semantic feature representations** from lexical, structural, and early contextual inputs.  
It transforms surface-level cues into **core semantic features**—entity types, actions, attributes, relationships, and domain categories—which deeper layers later refine through semantic transformation and integration.

This MLP is the semantic “foundation builder” of the model.

---

## Functional Description
The Feature-Construction MLP converts raw lexical and structural signals into interpretable semantic features such as:

- **Coarse semantic categories:**  
  entity, action, object, property, quantity, polarity  
- **Early conceptual roles:**  
  agent, patient, location, instrument, recipient  
- **Basic relational scaffolding:**  
  subject–verb, object–modifier, event–participant  
- **Domain clustering:**  
  biology, law, medicine, programming, physics, social/emotional concepts  
- **Common-sense categories:**  
  tool, animal, building, food, profession, process  

These features form the initial semantic substrate for later MLPs that refine and contextualize meaning.

---

## Typical Depth Range
- Located in **Early → Middle** depth  
  (see [[Depth Model/Early]] and [[Depth Model/Middle]]).  
- Sits after lexical/boundary MLPs and before semantic-integration and reasoning-oriented MLPs.

---

## Input & Output Features

### Inputs
- Lexical cues from:
  - [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]]  
  - [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]]  
- Structural boundary features from:
  - [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- Early abstraction signals from:
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
- Local attention cues from:
  - [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]]  
  - [[Previous-Token Head\|Head-Types-Previous-Token-Head]]  
  - [[Bridging Head\|Head-Types-Bridging-Head]]  

### Outputs
- **Constructed semantic feature vectors**, including:
  - entity-type semantics  
  - verb/action semantics  
  - attribute/property features  
  - domain clustering  
  - conceptual primitives (agent, recipient, location, possession, manner)  

These features become inputs to Semantic-Integration, Semantic-Transformation, Entity-Integration, and reasoning-support layers.

---

## Interaction with Attention Heads
Constructed semantic features are consumed by:

- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  
- [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  

These heads rely on well-formed semantic features to track structure, retrieve context, and guide narrative or analytical reasoning.

---

## Behavioral Examples

### Example 1 — Constructing basic entity semantics
**Input:**  
*“The engineer repaired the generator.”*  
**Behavior:**  
- Engineer → professional human entity  
- Generator → mechanical artifact  
- Repaired → action with causal semantics

---

### Example 2 — Domain clustering
**Input:**  
*“Mitosis occurs after DNA replication.”*  
**Behavior:**  
Builds biological-domain features and process semantics.

---

### Example 3 — Creating conceptual primitives
**Input:**  
*“Alice gave Bob the parcel.”*  
**Behavior:**  
Agent → Alice  
Recipient → Bob  
Object → parcel  
Establishes give-event semantic structure.

---

### Example 4 — Abstract category construction
**Input:**  
*“Courage is essential during hardship.”*  
**Behavior:**  
Constructs abstract-emotion and human-experience semantic categories.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Semantic & Structure** (PRIMARY) | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]], [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]], [[Abstraction Mapping Mechanism\|Mechanisms-Abstraction-Mapping]] | [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]], [[Bridging Head\|Head-Types-Bridging-Head]], [[Explanation Head\|Head-Types-Explanation-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]], [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[State-Tracking Head\|Head-Types-State-Tracking-Head]], [[Global-Attention Head\|Head-Types-Global-Attention-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |

---

## Notes
- One of the most interpretable MLPs in the semantic pipeline.  
- Works closely with Semantic-Transformation and Entity-Integration MLPs.  
- Large models often include multiple Feature-Construction MLPs specializing in different semantic domains.  
- Provides the essential semantic substrate needed for reasoning, retrieval, narrative structure, and long-context coherence.
