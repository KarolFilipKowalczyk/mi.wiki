## Canonical Name
**Topic-Mode Multi-Layer Perceptron (MLP)**  
(also: *topic-state MLP*, *domain-mode MLP*, *topic-clustering MLP*)

## Summary
The Topic-Mode MLP determines the model’s **current topical regime or domain mode**—such as scientific, legal, medical, conversational, narrative, technical, mathematical, or creative writing.  
It adjusts the internal representation so that reasoning, vocabulary choices, retrieval preferences, and stylistic expectations **match the active topic**.

This MLP is essential for **domain adaptation**, stable topic adherence, and smooth topic transitions.

---

## Functional Description
- Produces **topic-mode feature vectors** that represent:
  - domain (science, math, literature, law, medicine, programming…)  
  - genre (narrative, exposition, instructions, explanation)  
  - register (informal vs. academic)  
  - subtopics (astronomy vs. biology, frontend vs. backend development, etc.)  
- Activates appropriate “topic engines” inside the network:
  - scientific reasoning circuits  
  - narrative/storytelling circuits  
  - formal explanation patterns  
  - mathematical derivation templates  
- Provides global topic structure so downstream layers know:
  - which facts to retrieve  
  - which schemas apply  
  - what style of reasoning is expected  
  - which contextual signals to prioritize  

This MLP acts as **the domain selector** for the model.

---

## Typical Depth Range
- Located in **Middle → Late Middle** depth (see [[Depth Model/Middle]]).  
- Works alongside:
  - [[MLP Types/Context-Selection MLP]]  
  - [[MLP Types/Relevance-Filtering MLP]]  
  - [[MLP Types/Routing-Control MLP]]  
  - [[MLP Types/Schema-Retrieval MLP]]

---

## Input & Output Features

### Inputs
- Semantic cues from [[MLP Types/Semantic-Transformation MLP]].  
- Entity/context embeddings from [[MLP Types/Entity-Integration MLP]].  
- Task-state direction from [[MLP Types/Task-State MLP]].  
- Instruction phrasing and meta-cues from [[MLP Types/Instruction-Cue MLP]].  
- Topic-sensitive attention inputs from [[Head Types/Global-Attention Head]].

### Outputs
- **Topic-mode vectors** encoding:
  - the active topic/domain  
  - subtopic refinements  
  - expected type of reasoning (e.g., narrative vs. mathematical)  
  - topic-consistent vocabulary patterns  
- These vectors influence semantic expansion, retrieval, and style modules.

---

## Interaction with Attention Heads
Consumed by:

- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Explanation Head]]  
- [[Head Types/Output-Schema Head]]  

These heads use topic-mode signals to tailor the internal reasoning and output style to the subject matter.

---

## Associated Mechanisms
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Output Schema Enforcement]]

---

## Associated Circuits
Topic-mode MLPs are core components of:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Output-Formatting Circuit]]

These circuits adapt their behavior based on detected topic.

---

## Behavioral Examples

### **Example 1 — Latching onto the correct scientific subdomain**
**Input:**  
`"Explain how CRISPR-Cas9 edits DNA."`

**Behavior:**  
- Activates biology/genetics topic-mode vector.  
- Suppresses unrelated scientific domains (physics, astronomy).

**Effect:**  
Model stays tightly within the biological domain.

---

### **Example 2 — Switching from technical to narrative mode**
**Input:**  
`"Now write a short story about a programmer."`

**Behavior:**  
- Topic-mode switches from “technical” to “narrative/fiction.”  
- Reweights entity, reasoning, and vocabulary patterns.

**Effect:**  
Model produces a story instead of technical documentation.

---

### **Example 3 — Maintaining domain across multi-turn conversation**
**Dialogue:**  
User: `"Tell me about the laws of thermodynamics."`  
Later: `"And how does entropy relate to information?"`

**Behavior:**  
- Topic-mode MLP keeps the model in physics/information-theory mode.  
- Stabilizes vocabulary and conceptual direction.

**Effect:**  
Coherent domain-consistent explanation across turns.

---

### **Example 4 — Fine-grained subtopic adaptation**
**Input:**  
`"Compare React and Vue for frontend development."`

**Behavior:**  
- Activates programming → web development → frontend subtopic vector.

**Effect:**  
Model focuses on frameworks, rendering models, ecosystem differences.

---

## Notes
- Works closely with:
  - [[MLP Types/Relevance-Filtering MLP]] (deciding relevance *within* the topic)  
  - [[MLP Types/Routing-Control MLP]] (choosing which computation style matches the topic)  
  - [[MLP Types/Context-Selection MLP]] (retrieving topic-relevant context)  
- Large models may contain topic-mode MLP variants for:
  - STEM domains  
  - humanities  
  - fiction/narrative  
  - technical programming  
  - safety-sensitive content  
- Essential for preventing domain drift and maintaining consistent subject focus.
