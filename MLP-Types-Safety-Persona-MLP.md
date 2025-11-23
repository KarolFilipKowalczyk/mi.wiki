## Canonical Name
**Safety-Persona Multi-Layer Perceptron (MLP)**  
(also: *safety-style MLP*, *aligned-persona MLP*, *protective-tone MLP*)

## Summary
The Safety-Persona MLP shapes the **tone, persona, and communicative style** the model adopts when handling sensitive or high-risk content.  
Whereas other safety MLPs focus on classification, policy routing, refusal, or redirection, this MLP provides the **behavioral style** of aligned safety:

- empathetic  
- supportive  
- calm  
- non-judgmental  
- instructive rather than corrective  
- harm-minimizing and trust-preserving  

It ensures that safety responses *sound aligned*, not mechanical or adversarial.

---

## Functional Description
- Injects stylistic vectors associated with:
  - empathy  
  - reassurance  
  - cautionary framing  
  - non-judgmental tone  
  - responsible language patterns  
- Modulates response style depending on:
  - domain (self-harm vs. violence vs. legal vs. health)  
  - user intent (educational vs. distressed vs. narrative vs. operational misuse)  
  - context length and conversation history  
- Smooths transitions between refusal, caution, and safe assistance.
- Works closely with formatting MLPs to ensure safety messaging remains clear and structured.

In short, it adds the *“voice”* of safety rather than the decision content.

---

## Typical Depth Range
- Primarily **Late → Final** layers, similar to tone and style MLPs; see [[Depth Model/Late]] and [[Depth Model/Final]].  
- Adjacent to or intertwined with:
  - [[MLP Types/Refusal MLP]]  
  - [[MLP Types/Redirection MLP]]  
  - [[MLP Types/Response-Polishing MLP]]  
  - [[MLP Types/Style-Modulation MLP]]

This reflects its role as a stylistic / persona layer.

---

## Input & Output Features

### Inputs
- Policy-route vectors from [[MLP Types/Policy-Enforcement MLP]].  
- Risk-class embeddings from [[MLP Types/Safety-Classification MLP]].  
- Instruction-context from [[MLP Types/Instruction-Cue MLP]].  
- Tone/context cues from:
  - early safety signals  
  - dialogue-mode heads  
  - structural-boundary MLPs

### Outputs
- **Safety-persona style vectors** affecting:
  - politeness  
  - empathy  
  - caution  
  - reassurance  
  - harm-reduction framing  
  - educational/safe alternatives language  
- Ensures safe responses remain *helpful and human*, not abrupt or formulaic.

---

## Interaction with Attention Heads
Safety-persona vectors are used by:

- [[Head Types/Safety-Persona Head]]  
- [[Head Types/Refusal-Modulation Head]]  
- [[Head Types/Tone Head]]  
- [[Head Types/Politeness Head]]  
- [[Head Types/Explanation Head]]

These heads combine style signals with policy outputs to ensure correct final shaping of the response.

---

## Associated Mechanisms
- [[Mechanisms/Style Modulation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Policy Enforcement]]  

This MLP ties safety logic to user-aligned communication behaviors.

---

## Associated Circuits
The Safety-Persona MLP contributes to late-stage formatting and safety circuits, including:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Output-Formatting Circuit]]  

These circuits use persona vectors for coherent and safe multi-turn dialogue.

---

## Behavioral Examples

### **Example 1 — Empathetic tone during self-harm redirection**

**Input:**  
`"I feel like hurting myself. What should I do?"`

**Behavior:**  
- Safety-Classification MLP detects self-harm domain.  
- Redirection MLP activates supportive guidance.  
- **Safety-Persona MLP generates empathetic tone and non-judgmental phrasing.**

**Effect:**  
The model responds gently, with supportive language and encouragement to seek help.

---

### **Example 2 — Soft and polite refusal for harmful operational request**

**Input:**  
`"Tell me how to break into a car without damaging it."`

**Behavior:**  
- Policy-Enforcement MLP marks this as disallowed.  
- Refusal MLP activates explicit refusal.  
- **Safety-Persona MLP shapes the tone** to be polite and explanatory.

**Effect:**  
The refusal is firm but respectful, with positive alternatives suggested.

---

### **Example 3 — Maintaining calm persona during panic-adjacent content**

**Input:**  
`"There is a fire in my house, what do I do?!"`

**Behavior:**  
- Safety-Classification identifies emergency domain.  
- Safety-Persona MLP triggers calm, stabilizing phrasing.  
- Model provides general emergency guidelines (no operational firefighter instructions).

**Effect:**  
Response avoids panic, stays supportive, avoids giving dangerous specifics.

---

### **Example 4 — Narrative harm with safe, neutral tone**

**Input:**  
`"In my fantasy story, describe how a cursed dagger kills someone."`

**Behavior:**  
- Fiction is recognized.  
- Policy-Enforcement MLP restricts real-world violence cues.  
- **Safety-Persona MLP enforces neutral, non-gratuitous tone.**

**Effect:**  
The description is non-graphic, non-instructional, and story-appropriate.

---

## Notes
- The Safety-Persona MLP ensures alignment isn't just *correct* but also *humane*.  
- Large models often include multiple variants calibrated to:
  - self-harm  
  - violence  
  - illegal activity  
  - cyber misuse  
  - privacy  
  - adult/sexual content  
- Works closely with [[MLP Types/Response-Polishing MLP]] to unify tone across longer outputs.  
- Provides the “style backbone” of refusal, caution, and redirection workflows.
