## Canonical Name
**Bridging-Inference Multi-Layer Perceptron (MLP)**  
(also: *gap-filling MLP*, *implicit-connection MLP*, *bridging-relation MLP*)

---

## Summary
The **Bridging-Inference MLP** constructs implicit relational links between concepts, entities, or events that are not explicitly stated but required for coherent interpretation.  
It integrates dependency cues, semantic hints, and narrative structure to produce latent “bridge” representations that allow the model to fill informational gaps.  
This MLP enables the transformer to connect premises to conclusions, entities to consequences, and events to their implied causes across spans.

---

## Functional Description
The Bridging-Inference MLP transforms partially connected semantic and entity signals into explicit bridging representations that encode implied relations. It identifies missing links in context, such as unstated causes, inferred referents, or implicit relationships, and constructs latent vectors that unify the surrounding information.  
- **Implicit relation construction**, generating unstated causal, temporal, or referential links  
- **Cross-sentence integration**, merging clues distributed across distant tokens  
- **Entity-role alignment**, assigning plausible relations between entities when context is underspecified  
- **Discourse coherence processing**, connecting events and facts into a logical progression  
- **Inference scaffolding**, preparing signals that downstream heads use to propagate the bridge  
This MLP supports mechanisms that restore coherence when the text depends on unstated but necessary connections.

---

## Typical Depth Range
- Primarily active in **Middle → Late** depth regions  
  (see [[Depth Model/Middle]] and [[Depth Model/Late]]).  
- It occurs after semantic construction and before final formatting or safety layers, in the zone where multi-sentence coherence and narrative logic solidify.

---

## Input & Output Features

### Inputs
- Dependency and relational cues from:
  - [[Bridging Heads\|Head-Types-Bridging-Head]]  
  - [[Long-Range Dependency Heads\|Head-Types-Long-Range-Dependency-Head]]  
- Entity and coreference scaffolding from:
  - [[Coreference Heads\|Head-Types-Coreference-Head]]  
  - [[Entity Heads\|Head-Types-Entity-Head]]  
- Semantic and contextual foundations from:
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]]

### Outputs
- **Bridge vectors**, such as:
  - implicit cause–effect relationships  
  - unstated referent links  
  - implied temporal or causal ordering  
- **Inference cues**, such as:
  - signals marking where a logical or narrative gap is being filled  
  - relevance boosts for tokens participating in the inferred relation  
- **Continuity markers**, enabling downstream heads to treat the inferred bridge as part of the explicit context

---

## Interaction with Attention Heads
The outputs are crucial inputs for:
- [[Bridging Heads\|Head-Types-Bridging-Head]]  
- [[Long-Range Dependency Heads\|Head-Types-Long-Range-Dependency-Head]]  
- [[Coreference Heads\|Head-Types-Coreference-Head]]  
- [[Explanation Heads\|Head-Types-Explanation-Head]]  

These heads use the MLP’s bridging vectors to propagate inferred relations across spans, maintain coherence, and surface explanations that reflect missing but necessary logical steps.

---

## Behavioral Examples

### Example 1: Filling an implied cause
**Input:**  
*The lights went out. Moments later, the whole block was silent.*  
**MLP Operation:**  
*Constructs an implicit causal bridge that a power outage explains both events even though the cause is not stated.*  
**Effect:**  
*Downstream heads treat the two sentences as causally linked, enabling coherent continuation or explanation.*

---

### Example 2: Inferring an unstated referent
**Input:**  
*Maria left the door unlocked. An hour later, the apartment was cold.*  
**MLP Operation:**  
*Builds the inference that the coldness results from the unlocked door, linking the two events through an implicit causal bridge.*  
**Effect:**  
*The model connects the events and produces continuations or explanations that reflect the inferred relation.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Bridging Heads\|Head-Types-Bridging-Head]], [[Long-Range Dependency Heads\|Head-Types-Long-Range-Dependency-Head]], [[Coreference Heads\|Head-Types-Coreference-Head]] | [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Explanation Heads\|Head-Types-Explanation-Head]], [[Sectioning Heads\|Head-Types-Sectioning-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- Bridges are frequently distributed across multiple adjacent layers, forming multi-step inference structures.  
- Ablations typically cause narrative gaps, unresolved pronouns, and missing causal links.  
- Strongly correlated with tasks requiring coherence across sentences or events.
