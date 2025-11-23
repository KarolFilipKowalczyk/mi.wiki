## Canonical Name
**Context-Selection Multi-Layer Perceptron (MLP)**  
(also: *context-gating MLP*, *context-prioritization MLP*, *dynamic-context MLP*)

## Summary
The Context-Selection MLP determines **which parts of the available context the model should attend to most strongly**—both in short-range (local) and long-range contexts.  
It chooses *where to look* inside the conversation, document, or multi-paragraph text, enabling the rest of the network to perform reasoning on the **right subset of information**.

Where the Relevance-Filtering MLP filters *features*, the Context-Selection MLP filters *context spans*.

---

## Functional Description
- Produces **context-selection vectors** indicating:
  - which earlier sentences, paragraphs, or dialogue turns matter  
  - which themes are still active  
  - which topics should be deprioritized  
  - which long-range references must be retrieved  
- Supports:
  - long-context retention  
  - reference resolution  
  - multi-turn dialogue coherence  
  - selective memory activation  
- Helps the transformer avoid being overwhelmed by irrelevant long-range tokens.

This MLP is the model’s internal “context compass.”

---

## Typical Depth Range
- Found in **Middle → Late Middle** layers (see [[Depth Model/Middle]]).  
- Sits between semantic building layers and deeper reasoning/formatting modules.  
- Works alongside:
  - [[MLP Types/Relevance-Filtering MLP]]  
  - [[MLP Types/Routing-Control MLP]]  
  - [[MLP Types/Task-State MLP]]

---

## Input & Output Features

### Inputs
- Relevance weighting from [[MLP Types/Relevance-Filtering MLP]].  
- Task and instruction signals from:
  - [[MLP Types/Instruction-Cue MLP]]  
  - [[MLP Types/Task-State MLP]]  
- Entity and semantic integration signals from:
  - [[MLP Types/Entity-Integration MLP]]  
  - [[MLP Types/Bridging-Inference MLP]]  
- Long-range attention summaries from:
  - [[Head Types/Global-Attention Head]]  
  - [[Head Types/Long-Range-Dependency Head]]

### Outputs
- **Context-selection vectors**, indicating:
  - which context spans to attend more or less to  
  - which context windows to retrieve via attention  
  - which prior tokens constitute the active working set  
- Drives dynamic context compression and selective recall.

---

## Interaction with Attention Heads
Context-Selection MLP outputs are consumed by:

- [[Head Types/Implicit-RAG-Routing Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Reasoning-Oversight Head]]

These heads use context-selection signals to retrieve the correct long-range information at the right time.

---

## Associated Mechanisms
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Multi-Step Inference]]  


---

## Associated Circuits
Context-Selection MLPs enable coherent multi-turn and long-context behavior in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]

---

## Behavioral Examples

### **Example 1 — Selecting the correct paragraph for a question**
**Input:**  
A 5-paragraph article ending with:  
`"Which planet has the highest surface temperature?"`

**Behavior:**  
- MLP identifies the relevant paragraph (the one about Venus).  
- Upweights that context span, suppressing the others.

**Effect:**  
Accurate retrieval of the correct fact.

---

### **Example 2 — Maintaining conversational memory**
**Dialogue:**  
User: `"My dog Luna is sick."`  
Later: `"What should I feed her?"`

**Behavior:**  
- MLP retrieves the earlier mention of Luna.  
- Brings forward relevant entity + health context.

**Effect:**  
Model answers in a way consistent with earlier turns.

---

### **Example 3 — Selecting long-range causal evidence**
**Input:**  
`"The festival was delayed due to heavy rain earlier in the week. The mayor blamed..."`

**Behavior:**  
- MLP retrieves the earlier causal factor (“heavy rain”).  
- Uses it to interpret the rest of the passage.

**Effect:**  
Maintains coherent causal reasoning.

---

### **Example 4 — Avoiding outdated or irrelevant context**
**Dialogue:**  
Turn 1: `"Help me write a poem."`  
Turn 8: `"Now explain how photosynthesis works."`

**Behavior:**  
- MLP suppresses previous poetic context.  
- Selects only the parts relevant to biology/explanation.

**Effect:**  
Model switches topics cleanly.

---

## Notes
- Works hand-in-hand with [[MLP Types/Routing-Control MLP]]:  
  - Context-Selection MLP chooses *where to look*.  
  - Routing-Control MLP chooses *what to do with it*.  
- Large models often have multiple context-selection MLPs specializing in:
  - narrative vs. technical contexts  
  - dialogue memory vs. document memory  
  - safety-context recall  
- Essential for long-context performance and preventing distraction or derailment.
