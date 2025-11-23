## Canonical Name
**Reasoning-Step Multi-Layer Perceptron (MLP)**  
(also: *step-transition MLP*, *logical-progression MLP*, *chain-of-thought-step MLP*)

## Summary
The Reasoning-Step MLP encodes **the boundaries, progression, and transitions between reasoning steps** inside the model.  
It tracks *which step the model is currently performing*, *what the next step should be*, and *how reasoning should unfold across depth*.  
This MLP allows the transformer to maintain coherent multi-step logic even when no chain-of-thought text is shown.

It is central to structured reasoning, mathematical derivations, causal chains, explanations, proofs, and multi-step procedural tasks.

---

## Functional Description
- Establishes and updates **internal reasoning-step markers**, such as:
  - step 1 → step 2 transitions  
  - sub-goals and intermediate states  
  - “we have established X; now infer Y”  
  - branching vs. linear reasoning  
- Converts semantic and task-state signals into a **stepwise latent structure**.
- Works like an internal program counter:
  - maintains progress across long reasoning chains  
  - reduces drift or jumping between unrelated steps  
  - ensures consistent continuation of partially completed logic  
- Allows the model to reason even without outputting explicit numbered steps.

It is the MLP that **keeps multi-step chains coherent**.

---

## Typical Depth Range
- Located in **Middle → Late Middle** depths (see [[Depth Model/Middle]]).  
- Typically deeper than:
  - [[MLP Types/Feature-Construction MLP]]  
  - [[MLP Types/Semantic-Transformation MLP]]  
- Often parallel with:
  - [[MLP Types/Task-State MLP]]  
  - [[MLP Types/Schema-Retrieval MLP]]

---

## Input & Output Features

### Inputs
- Task-state signals from [[MLP Types/Task-State MLP]].  
- Schema activations from [[MLP Types/Schema-Retrieval MLP]].  
- Semantic cues from [[MLP Types/Semantic-Transformation MLP]].  
- Entity and causal cues from:
  - [[MLP Types/Bridging-Inference MLP]]  
  - [[MLP Types/Entity-Integration MLP]]  
- Long-range context from:
  - [[Head Types/Reasoning-Oversight Head]]  
  - [[Head Types/Long-Range-Dependency Head]]

### Outputs
- **Reasoning-step vectors**, encoding:
  - current reasoning phase  
  - expected next inference  
  - step number or implicit step index  
  - whether a step is complete/incomplete  
  - which subgoal is active  
- These vectors guide downstream layers on how to continue the reasoning chain.

---

## Interaction with Attention Heads
Consumed by heads responsible for logical progression:

- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Explanation Head]]  
- [[Head Types/Task-Mode Head]]  
- [[Head Types/Completion-Stabilization Head]]  

These heads ensure the step structure is reflected in the output or internal reasoning trajectory.

---

## Associated Mechanisms
- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Reasoning-Step Tracking]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Task-State Tracking]]  
- [[Mechanisms/Abstraction Mapping]]

---

## Associated Circuits
The Reasoning-Step MLP is central to:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Output-Formatting Circuit]] (when steps should be explicit)  
- [[Circuits/Dialogue-Coherence Circuit]] (maintaining reasoning continuity across turns)

---

## Behavioral Examples

### **Example 1 — Mathematical reasoning progression**
**Input:**  
`"Solve 2x + 4 = 10 step by step."`

**Behavior:**  
- Internal step vector transitions: isolate variable → subtract → divide → verify.

**Effect:**  
The model produces a clean, linear derivation.

---

### **Example 2 — Logical inference chain**
**Input:**  
`"If all mammals breathe air, and dolphins are mammals, what follows?"`

**Behavior:**  
- Step 1: identify rule  
- Step 2: apply to dolphins  
- Step 3: produce conclusion  
These steps are encoded in reasoning-step vectors.

**Effect:**  
Model outputs a structured syllogistic inference.

---

### **Example 3 — Procedural reasoning with implicit steps**
**Input:**  
`"Outline the process of photosynthesis."`

**Behavior:**  
- Keeps track of sequential phases: light absorption → electron transport → Calvin cycle.

**Effect:**  
Output is ordered and does not skip or duplicate stages.

---

### **Example 4 — Multi-turn reasoning context**
**Dialogue:**  
User: `"Help me design a database schema."`  
Later: `"Now normalize it."`

**Behavior:**  
- The MLP retains prior reasoning steps and updates to “normalization phase.”

**Effect:**  
Model continues the reasoning chain instead of restarting.

---

## Notes
- Works tightly with [[MLP Types/Task-State MLP]] (what task?) and [[MLP Types/Schema-Retrieval MLP]] (what structure?).  
- Often polysemantic: overlapping directions encode different reasoning-step types.  
- Larger models typically have several reasoning-step MLP variants for:
  - mathematical reasoning  
  - code reasoning  
  - scientific explanation  
  - procedural task decomposition  
  - logical inference  
- Critical for maintaining coherent reasoning even when reasoning is *not explicitly written out*.
