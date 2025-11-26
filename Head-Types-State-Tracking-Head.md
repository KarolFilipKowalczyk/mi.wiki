## Canonical Name
**State-Tracking Head**  
(also: *entity-state head*, *status-tracking head*, *property-tracking head*)

---

## Summary
A **State-Tracking Head** maintains and updates information about an entity’s properties, roles, or status as a sequence unfolds.  
It enables coherent long-range reasoning by carrying forward changes to an entity—such as location, possession, emotional state, or narrative status—across multiple mentions.  
Its defining characteristic is targeted attention to the most recent, state-relevant mention of an entity.

---

## Functional Description
A State-Tracking Head preserves evolving attributes of an entity by attending to prior mentions that encode its most up-to-date state. It incorporates signals from coreference, bridging, and long-range dependency heads to identify which earlier mention contains the relevant state information. By injecting updated entity-state features into the residual stream, it allows the model to maintain continuity across scenes, actions, or narrative developments.

Key operations include:
- **State retrieval**: attends to the entity’s latest mention containing updated attributes.  
- **Property propagation**: carries forward details such as location, status, or possession.  
- **Change detection**: identifies when an entity undergoes a transition and updates the tracked representation.  
- **Continuity maintenance**: ensures entity behavior and attributes remain coherent throughout discourse.

These heads operate over medium-to-long ranges and form a key part of the larger entity-tracking pathway.

---

## Attention Pattern
Typical behavior:

- strong attention to the most recent mention of an entity with updated state information  
- secondary attention to earlier mentions when needed for stability or fallback  
- weak attention to unrelated or stale entity mentions  
- long but selective diagonals reflecting state transitions over time

---

## Typical Depth Range
State-Tracking Heads are mainly found in:

- [[Depth Model/Middle]]

with final consolidation occurring in [[Depth Model/Late]] for narrative or logical consistency.

---

## Behavioral Examples

### Example 1: Tracking location changes

**Input:**  
*Alice left the kitchen and walked into the garden. She sat down.*

**Behavior:**  
*She* attends to the mention of Alice entering *the garden*, retrieving the most recent state.

**Effect:**  
The model correctly infers that she sat down *in the garden*.

---

### Example 2: Tracking possession

**Input:**  
*Bob picked up the keys. Later, he dropped them.*

**Behavior:**  
*them* attends to *the keys* and to Bob’s earlier interaction indicating current possession.

**Effect:**  
The model interprets *them* as referring to the keys Bob was holding.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Coreference Head\|Head-Types-Coreference-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Bridging Head\|Head-Types-Bridging-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |

---

## Notes
- Essential for narrative tasks that require remembering changes in location, possession, or status.  
- Works jointly with coreference and long-range dependency heads to maintain a coherent discourse model.  
- One of the most important contributors to multi-sentence world-state consistency.
