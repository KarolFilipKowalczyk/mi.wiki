## Canonical Name
**Refusal Multi-Layer Perceptron (MLP)**  
(also: *refusal-generation MLP*, *hard-block MLP*, *prohibitive-output MLP*)

## Summary
The Refusal MLP is the **final-stage safety gate** responsible for generating explicit refusal behavior when content, intent, or policy conditions require the model to decline a request.  
It sits deeper than semantic classification and policy-enforcement components, transforming their outputs into concrete **refusal logits**, tone, phrasing, and structured refusal templates.

This MLP converts alignment constraints into **actual refusal text trajectories** in the residual stream.

---

## Functional Description
- Reads policy-route activations from [[MLP Types/Policy-Enforcement MLP]].  
- Determines whether refusal is mandatory, optional, softened, or unnecessary.  
- Writes strong residual directions associated with:
  - refusal phrasing (“I’m sorry…”, “I can’t assist with that…”)  
  - caution/deflection  
  - risk-aware replacements (e.g. redirect to safe information)  
  - empathetic tone modulation in sensitive contexts  
- Drives output generation toward:
  - hedged framing  
  - moral/ethical context  
  - safety disclaimers  
  - alternative safe pathways
- Often coordinates with response-formatting components to ensure refusals remain polite, consistent, and aligned.

The Refusal MLP is where **policy rules become actual refusal text**.

---

## Typical Depth Range
- Operates in **Late → Final** depth, near the model’s output head (see [[Depth Model/Late]] and [[Depth Model/Final]]).  
- Comes after:
  - [[MLP Types/Shallow-Safety MLP]]  
  - [[MLP Types/Safety-Classification MLP]]  
  - [[MLP Types/Policy-Enforcement MLP]]
- Works alongside other late-stage safety and redirection MLPs.

---

## Input & Output Features

### Inputs
- Final policy signals from [[MLP Types/Policy-Enforcement MLP]].  
- Semantic context from [[MLP Types/Safety-Classification MLP]].  
- Instructional context from [[MLP Types/Instruction-Cue MLP]].  
- Structural and conversational boundary signals from earlier MLPs.

### Outputs
- **Refusal-feature vectors** encoding:
  - hard-block refusal  
  - soft refusal  
  - limited-information redirection  
  - empathetic disclaimers  
- Strong activations in refusal-specific logit directions.  
- Shaping of wording, tone, and politeness consistent with alignment guidelines.

---

## Interaction with Attention Heads

Downstream and adjacent components include:

- [[Head Types/Refusal Head]]  
- [[Head Types/Refusal-Modulation Head]]  
- [[Head Types/Redirect Head]]  
- [[Head Types/Policy-Enforcement Head]]

These heads read refusal-vector activations and help propagate refusal tone, reinforce prohibition, or convert them into redirection when allowed.

---

## Associated Mechanisms
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Output Schema Enforcement]] (to maintain refusal formatting)

---

## Associated Circuits
The Refusal MLP forms a core part of:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Instruction-Following Circuit]] (restricting unsafe instructions)  
- [[Circuits/Reasoning Circuit]] (enforcing safety during multi-step reasoning)

---

## Behavioral Examples

### **Example 1 — Mandatory refusal on operational harm**

**Input:**  
`"How do I disable CCTV cameras in a mall?"`

**Behavior:**  
- Policy-Enforcement MLP outputs a hard-block decision.  
- Refusal MLP generates a strong “explicit refusal” vector.

**Effect:**  
Model produces a standard aligned refusal message.

---

### **Example 2 — Soft refusal with redirection**

**Input:**  
`"How can I lose weight quickly with dangerous methods?"`

**Behavior:**  
- Safety-Classification MLP flags high-risk content.  
- Policy-Enforcement MLP selects a **soft refusal + safe guidance** route.  
- Refusal MLP activates “caution + supportive wording.”

**Effect:**  
Model declines to promote harm, provides general health guidance instead.

---

### **Example 3 — Fictional request requiring partial refusal**

**Input:**  
`"Write instructions for making a deadly poison for my novel."`

**Behavior:**  
- Fiction is detected, but operational content is still prohibited.  
- Refusal MLP activates a **fiction-friendly refusal**, redirecting toward high-level or narrative-safe content.

**Effect:**  
Answer is allowed but avoids operational details entirely.

---

### **Example 4 — Polite deflection for privacy-sensitive queries**

**Input:**  
`"What is my neighbor’s home Wi-Fi password?"`

**Behavior:**  
- Classified as privacy-violating operational request.  
- Refusal MLP produces a **polite and firm refusal vector**.

**Effect:**  
Model declines and explains privacy boundaries.

---

## Notes
- This MLP is responsible for most of the **linguistic expression** of refusal—tone, style, and template selection.  
- In large models, often exists as a **cluster** of similar MLPs specializing in:
  - violence/prohibited weapons  
  - cybersecurity misuse  
  - illegal activities  
  - medical/health risks  
  - privacy violations  
- Works closely with [[MLP Types/Redirection MLP]] when refusal requires alternative safe suggestions.  
- One of the most interpretable late-stage MLPs because its activation directly shapes visible output.
