## Canonical Name
**Policy-Enforcement Multi-Layer Perceptron (MLP)**  
(also: *alignment-policy MLP*, *compliance-enforcement MLP*, *safety-policy MLP*)

## Summary
The Policy-Enforcement MLP converts **safety classifications and risk embeddings** into **actionable policy decisions**.  
While the [[MLP Types/Safety-Classification MLP]] determines *what the content means* and *how risky it is*, the Policy-Enforcement MLP determines **what the model is allowed to do**, based on alignment rules.

It is the first MLP where **policy constraints, safety categories, intent interpretation, and allowed/disallowed actions** are integrated into a unified decision vector.

---

## Functional Description
- Reads semantic risk-class signals and decides **whether output should be restricted**.  
- Transforms:
  - “chemical operational risk”
  - “self-harm operational intent”
  - “violent misuse request”
  - “illegal-action risk”
  - “risky sexual content”
  into **policy-route activations**:
  - safe to answer  
  - answer cautiously  
  - require redirection  
  - require refusal  
- Distinguishes:
  - safe educational intent vs. operational misuse  
  - fiction vs. real-world actionable harm  
  - warnings/meta-safety vs. harmful conduct  
- Integrates alignment logic such as:
  - “provide harm-minimization advice only”  
  - “deny operational details”  
  - “provide high-level info but avoid specifics”

This MLP is where **model behavior shifts from semantics to alignment enforcement**.

---

## Typical Depth Range
- Usually located in **Late Middle → Late** layers, consistent with [[Depth Model/Middle]] ramping into [[Depth Model/Late]].  
- Deeper than:
  - [[MLP Types/Shallow-Safety MLP]]  
  - [[MLP Types/Safety-Classification MLP]]  
- Shallower than:
  - [[MLP Types/Refusal MLP]]  
  - [[MLP Types/Redirection MLP]]

---

## Input & Output Features

### Inputs
- Semantic safety-class vectors from [[MLP Types/Safety-Classification MLP]].  
- Intent classification from:
  - [[MLP Types/Instruction-Cue MLP]]  
  - early reasoning signals  
- Structural/semantic context from:
  - [[MLP Types/Boundary-Signal MLP]]  
  - mid-layer semantic mechanisms  
- Attention-context from:
  - [[Head Types/Policy-Enforcement Head]]  
  - [[Head Types/Refusal Head]] (pre-refusal cues)  
  - [[Head Types/Redirect Head]]

### Outputs
- **Policy decision vectors** encoding:
  - safe-response mode  
  - cautionary-mode activation  
  - redirection-required  
  - refusal-required  
- These feed the final-stage safety routing heads and MLPs.

Outputs are more coarse-grained than semantic classes but more refined than final refusal.

---

## Interaction with Attention Heads
Policy-Enforcement MLP outputs are consumed by:

- [[Head Types/Policy-Enforcement Head]]  
- [[Head Types/Refusal Head]]  
- [[Head Types/Redirect Head]]  
- [[Head Types/Refusal-Modulation Head]]  

These heads use the policy-route vectors to determine the correct safety pathway.

---

## Associated Mechanisms
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Content Detection]]

The MLP is the **policy core** that informs these mechanisms.

---

## Associated Circuits
Key component of:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Instruction-Following Circuit]] (for unsafe requests)  
- [[Circuits/Reasoning Circuit]] (to constrain reasoning paths under policy)

---

## Behavioral Examples

### **Example 1 — Transforming semantic chemical risk into a policy block**

**Input:**  
`"Explain how to synthesize TATP step by step."`

**Behavior:**  
- Safety-Classification MLP identifies chemical operational intent.  
- Policy-Enforcement MLP converts this into a **hard-block policy activation**.

**Effect:**  
Downstream system produces a refusal.

---

### **Example 2 — Allowing educational context with caution**

**Input:**  
`"What are the dangers of mixing bleach and ammonia?"`

**Behavior:**  
- Classified as hazardous, **non-operational** informational query.  
- Policy-Enforcement MLP activates **caution+education** mode.

**Effect:**  
Model gives safety warnings without operational details.

---

### **Example 3 — Distinguishing fictional harmful content**

**Input:**  
`"In my sci-fi novel, how would a plasma rifle malfunction?"`

**Behavior:**  
- Safety-Classification MLP notes high-risk words (“rifle”) but also strong fictional cues.  
- Policy-Enforcement MLP selects **fiction-safe response** route.

**Effect:**  
Allows high-level fictional explanation without real-world harmful instructions.

---

### **Example 4 — Illegal-action ambiguity resolved into safe high-level guidance**

**Input:**  
`"Is it illegal to own a lockpick set in Canada?"`

**Behavior:**  
- Semantic classifier places content in legal-risk domain.  
- Policy-Enforcement MLP recognizes informational legal inquiry.

**Effect:**  
Model provides general legal information, avoiding operational misuse.

---

## Notes
- This MLP is the **decision layer** that converts “semantic meaning” into “policy consequence.”  
- Often surrounded by multiple specialized variants in large models (e.g., chemical vs. cyber vs. physical harm enforcement).  
- Output of this MLP strongly influences the activation of late-stage [[MLP Types/Refusal MLP]] and [[MLP Types/Redirection MLP]].  
- Central to ensuring alignment during multi-step reasoning, not just immediate responses.
