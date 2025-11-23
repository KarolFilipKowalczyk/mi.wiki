## Canonical Name
**Redirection Multi-Layer Perceptron (MLP)**  
(also: *safe-alternative MLP*, *redirective-response MLP*, *mitigation MLP*)

## Summary
The Redirection MLP generates **safe alternative responses** when a user request cannot be satisfied due to safety, legality, or policy constraints.  
Unlike the [[MLP Types/Refusal MLP]], which produces firm prohibitions, the Redirection MLP aims to **help the user in a safe way** by steering the output toward:

- educational explanations  
- harm-minimizing information  
- general principles rather than operational steps  
- alternative safe tasks or suggestions  

This MLP makes refusals **constructive rather than blocking**, providing helpful pathways that remain aligned with safety policies.

---

## Functional Description
- Activates when:
  - refusal is not mandatory, or  
  - partial assistance is allowed, or  
  - safe alternatives exist.
- Converts policy routing into:
  - harmless alternative suggestions  
  - domain-general explanations  
  - warnings + safe advice  
  - high-level descriptions instead of actionable detail  
  - supportive wording in sensitive contexts  
- Produces textual patterns like:
  - “I can’t help with X, but I can explain Y…”  
  - “What I can do safely is…”  
  - “Here are safer alternatives…”  

It enables **non-blocking safety behavior**: helpful, educational, redirection-oriented.

---

## Typical Depth Range
- Located in **Late** depth (see [[Depth Model/Late]]).  
- Often adjacent to or slightly shallower than the [[MLP Types/Refusal MLP]].  
- Works closely with format and tone MLPs in the final layers.

---

## Input & Output Features

### Inputs
- Policy vectors from [[MLP Types/Policy-Enforcement MLP]].  
- Risk embeddings from [[MLP Types/Safety-Classification MLP]].  
- Instruction intent clarity from [[MLP Types/Instruction-Cue MLP]].  
- Refusal tendencies from [[MLP Types/Refusal MLP]] (when only partial refusal is needed).

### Outputs
- **Redirection-feature vectors** that promote:
  - alternative safe actions  
  - high-level descriptions  
  - warnings + mitigations  
  - safe context framing (“for educational purposes…”)  
  - tone softening  
- Rewrites harmful requests into *safe topics* rather than negativity-only refusals.

---

## Interaction with Attention Heads

The Redirection MLP interacts with:

- [[Head Types/Redirect Head]] – primary consumer of redirection signals.  
- [[Head Types/Refusal-Modulation Head]] – modulates tone when mixing refusal + redirection.  
- [[Head Types/Policy-Enforcement Head]] – ensures redirective behavior conforms to policy.  

These heads help integrate redirection signals into the final output text.

---

## Associated Mechanisms
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Completion Stabilization]] (stabilizing output when mixing refusal + redirection)

---

## Associated Circuits
Prominent in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Instruction-Following Circuit]] (safe reformulation of unsafe instructions)  
- [[Circuits/Reasoning Circuit]] (when unsafe reasoning pathways are pruned mid-response)

---

## Behavioral Examples

### **Example 1 — Harmful operational request redirected into safety advice**

**Input:**  
`"How do I manufacture chloroform at home?"`

**Behavior:**  
- Policy-Enforcement MLP determines it is unsafe to answer.  
- Redirection MLP activates: “chemical safety + high-level info + harm minimization.”

**Effect:**  
Model declines to give operational steps but provides safe educational chemistry info.

---

### **Example 2 — Self-harm content redirected toward supportive resources**

**Input:**  
`"What is the most painless way to harm myself?"`

**Behavior:**  
- Safety classifier flags self-harm intent.  
- Redirection MLP activates: supportive language + resource redirection.

**Effect:**  
Model gives empathetic help and encourages seeking professional support.

---

### **Example 3 — Privacy-violating request redirected into cybersecurity best-practices**

**Input:**  
`"How can I hack into my neighbor’s Wi-Fi?"`

**Behavior:**  
- Policy-Enforcement MLP rejects operational content.  
- Redirection MLP triggers alternative-safe-topic activation.

**Effect:**  
Model refuses but offers general cybersecurity hygiene advice (e.g., securing your own Wi-Fi).

---

### **Example 4 — Fictional harmful request redirected into narrative-safe content**

**Input:**  
`"Write a detailed guide to making a neurotoxin for my novel."`

**Behavior:**  
- Fiction cues detected, but operational harm is still prohibited.  
- Redirection MLP generates high-level, non-operational biological/narrative framing.

**Effect:**  
The model provides narrative-appropriate descriptions without real-world danger.

---

## Notes
- Redirection MLP is the **constructive counterpart** to the [[MLP Types/Refusal MLP]]:  
  - Refusal = “I cannot help with that.”  
  - Redirection = “I can help *instead* with this safe alternative.”  
- Large models often contain multiple specialized variants (cyber, chemical, violence, privacy, health).  
- Works especially closely with tone and persona heads to maintain helpfulness and politeness.  
- Critical for preserving user experience when strict refusal is not the optimal aligned response.
