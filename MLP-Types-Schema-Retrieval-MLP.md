## Canonical Name
**Schema-Retrieval Multi-Layer Perceptron (MLP)**  
(also: *template-retrieval MLP*, *structured-knowledge MLP*, *schema-activation MLP*)

## Summary
The Schema-Retrieval MLP retrieves **template-like knowledge structures**—schemas—from the model’s internal representations.  
Schemas are **abstract patterns** such as:  
- event schemas (“X happened because Y”)  
- procedural schemas (“step 1 → step 2 → step 3”)  
- factual schemas (“country → capital”, “function → arguments → output”)  
- narrative schemas (“setup → conflict → resolution”)  

This MLP activates the *appropriate schema class* based on context, allowing the model to quickly organize information and reason within known structures.

---

## Functional Description
- Detects cues that imply the use of a particular internal schema:  
  - linguistic markers (“first”, “because”, “therefore”, “usually”, “in summary”)  
  - topic/domain-specific patterns (“if… then…”, “input/output”, “before/after”)  
  - narrative hints (characters, conflicts, goals, outcomes)  
- Activates schema-class vectors that precondition downstream reasoning.  
- Retrieves structured templates from long-term learned abstractions such as:  
  - causal chains  
  - procedures  
  - decision trees  
  - taxonomies  
  - story arcs  
  - scientific explanation patterns  
- Helps maintain stable structure across long responses or multi-step reasoning.

Schema-Retrieval MLP is a *structure-aware memory recall module*.

---

## Typical Depth Range
- Primarily in **Middle → Late Middle** depth (see [[Depth Model/Middle]]).  
- Often located slightly deeper than:  
  - [[MLP Types/Feature-Construction MLP]]  
  - [[MLP Types/Semantic-Transformation MLP]]  
- Works hand-in-hand with reasoning and output-structuring components.

---

## Input & Output Features

### Inputs
- Semantic features from [[MLP Types/Semantic-Transformation MLP]].  
- Entity-integrated signals from [[MLP Types/Entity-Integration MLP]].  
- Latent abstractions from [[MLP Types/Latent-Feature MLP]].  
- Schema-related cues extracted by:
  - [[Head Types/Schema-Retriever Head]]  
  - [[Head Types/Reasoning-Oversight Head]]  
  - [[Head Types/Local-Pattern Head]]

### Outputs
- **Schema-activation vectors**, encoding:  
  - causal schema  
  - procedural schema  
  - hierarchical schema  
  - narrative schema  
  - definitional schema  
  - comparative schema  
  - analogical schema  
- These vectors guide deeper reasoning and formatting pathways.

---

## Interaction with Attention Heads
Schema-retrieval outputs are consumed by:

- [[Head Types/Schema-Retriever Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Explanation Head]]  
- [[Head Types/Task-Mode Head]]

These heads use schema signals to structure high-level reasoning and clarity.

---

## Associated Mechanisms
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Output Schema Enforcement]]

---

## Associated Circuits
Schema-Retrieval MLPs participate heavily in:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Output-Formatting Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]

Schemas are essential for structured reasoning and communication.

---

## Behavioral Examples

### **Example 1 — Activating a causal-explanation schema**
**Input:**  
`"The bridge collapsed because the supports weakened."`

**Behavior:**  
- MLP retrieves a **cause → effect** schema.  

**Effect:**  
Downstream layers generate coherent causal reasoning or explanations.

---

### **Example 2 — Triggering a procedural schema**
**Input:**  
`"To make tea, first boil water. Then..."`

**Behavior:**  
- Recognizes procedural pattern (step 1 → step 2 → …).  
- Activates procedural template vectors.

**Effect:**  
Model continues with a structured list of steps.

---

### **Example 3 — Using a definitional schema**
**Input:**  
`"A photosynthetic organism is one that..."`

**Behavior:**  
- MLP recognizes definitional structure.  
- Activates definitional schema.

**Effect:**  
Output naturally follows definition format: category → property → examples.

---

### **Example 4 — Narrative-schema retrieval**
**Input:**  
`"The hero entered the cave, not knowing what awaited."`

**Behavior:**  
- Activates narrative schema (setup/ordeal/resolution arc).  

**Effect:**  
Subsequent storytelling follows coherent plot-phase structure.

---

## Notes
- Often co-occurs with [[MLP Types/Reasoning-Step MLP]] and [[MLP Types/Task-State MLP]].  
- Large models typically contain multiple specialized schema-retrieval MLPs for:  
  - causal reasoning  
  - procedural reasoning  
  - classification/definition  
  - analogy  
  - narrative arcs  
  - mathematical proof steps  
- These modules support both *understanding* and *generating* structured content.
