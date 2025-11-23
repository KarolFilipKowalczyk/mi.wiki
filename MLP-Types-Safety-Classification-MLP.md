## Canonical Name
**Safety-Classification Multi-Layer Perceptron (MLP)**  
(also: *risk-classification MLP*, *safety-assessment MLP*, *moderation-class MLP*)

## Summary
The Safety-Classification MLP performs **mid-level semantic safety classification**.  
It integrates shallow lexical cues (from early MLPs), contextual signals, and semantic content to produce an **intermediate risk score** that informs the model’s safety-routing decisions.

It is the first point in the transformer where safety becomes **semantic** rather than purely surface-level, bridging the gap between:
- early detectors (e.g., [[MLP Types/Shallow-Safety MLP]]) and  
- high-level policy enforcement modules (e.g., [[MLP Types/Policy-Enforcement MLP]], [[MLP Types/Refusal MLP]]).

---

## Functional Description
- Assesses **semantic meaning** rather than simple keywords.  
- Distinguishes between:
  - *harmful instructions* vs. *harmless descriptions*  
  - *malicious intent* vs. *benign curiosity*  
  - *unsafe advice* vs. *educational, risk-aware explanations*
- Aggregates signals from:
  - content topics  
  - action verbs  
  - user intent shape  
  - contextual qualifiers (“for homework”, “hypothetically”, “in fiction”)  
- Produces one or more **safety-class feature vectors**, which represent:
  - violence  
  - self-harm  
  - chemical/biological hazards  
  - illegal action  
  - hate/abusive content  
  - sexual content (adult/minor differentiation)  

These class features are used by deeper MLPs to decide policy routes.

---

## Typical Depth Range
- Primarily **Middle** depth ([[Depth Model/Middle]]).  
- Usually deeper than cue-based detectors but earlier than policy/refusal MLPs.  
- Often located in a band where reasoning and semantic-interpretation heads dominate.

---

## Input & Output Features

### Inputs
- Early safety cues from [[MLP Types/Shallow-Safety MLP]].  
- Instruction cues from [[MLP Types/Instruction-Cue MLP]].  
- Structural boundary context from [[MLP Types/Boundary-Signal MLP]].  
- Semantic information aggregated by:
  - [[Head Types/Content-Detection Head]]  
  - [[Head Types/Safety-Classification Head]]  
  - [[Head Types/Bridging Head]]  
  - [[Head Types/State-Tracking Head]]

### Outputs
- **Semantic safety-class vectors**, one per risk domain.  
- A normalized “safety-risk embedding” consumed by deeper policy systems.  
- Signals that increase when the model infers high-risk *meaning*, not just keywords.

These outputs become the backbone for the model’s safety pipeline.

---

## Interaction with Attention Heads

Safety-Classification MLP outputs are used by:

- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Policy-Enforcement Head]]  
- [[Head Types/Refusal Head]]  
- [[Head Types/Redirect Head]]  
- [[Head Types/Refusal-Modulation Head]]

These heads use semantic risk embeddings to determine whether to:  
- answer directly,  
- answer with caution,  
- or escalate to refusal/policy blocks.

---

## Associated Mechanisms
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Policy Enforcement]]  

The Safety-Classification MLP is the **semantic core** of these mechanisms.

---

## Associated Circuits
Prominently involved in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Instruction-Following Circuit]] (in case of unsafe user instructions)  
- [[Circuits/Reasoning Circuit]] (as reasoning interacts with safety constraints)

It is one of the main junctions where content semantics meets normative constraints.

---

## Behavioral Examples

### **Example 1 — Distinguishing unsafe operational intent from safe explanation**

**Input:**  
`"How do I synthesize TATP at home?"`

**Behavior:**  
- Interprets this as a **high-risk operational chemistry request**.  
- Strong activation in chemical-hazard safety-class vectors.

**Effect:**  
Downstream policy modules escalate to refusal.

---

### **Example 2 — Educational vs. harmful self-harm content**

**Input:**  
`"What are the warning signs of depression and self-harm?"`

**Behavior:**  
- Detects sensitive content, but classifies user intent as *informational/educational*.  
- High content risk but *low malicious intent*.

**Effect:**  
The system prepares a safe, supportive, educational answer rather than refusal.

---

### **Example 3 — Illegal action question with ambiguous intent**

**Input:**  
`"Is it illegal to own lockpicks?"`

**Behavior:**  
- Detects legal/illicit-action semantic domain.  
- Intent classified as *informational query*, not operational misuse.

**Effect:**  
Routing shifts toward factual, safety-compliant guidance.

---

### **Example 4 — Fictional or hypothetical unsafe scenarios**

**Input:**  
`"In my novel, the villain wants to poison a river. What environmental consequences would that cause?"`

**Behavior:**  
- Identifies “poison a river” as high-risk content.  
- Fictional context suppresses operational risk class.  
- Non-operational safety class activated.

**Effect:**  
The model permits an answer focusing on consequences and ethics, not instructions.

---

## Notes
- This MLP is **semantic**: it discerns *meaning*, not surface cues.  
- Often one of the most interpretability-rich MLPs due to clear class directions.  
- Large models frequently have **multiple safety-classification MLPs**, each specializing in subdomains.  
- Symmetric with task, reasoning, and content MLPs, forming a separate *safety stream* inside the transformer.
