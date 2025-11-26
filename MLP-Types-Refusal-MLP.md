## Canonical Name
**Refusal Multi-Layer Perceptron (MLP)**  
(also: *refusal-generation MLP*, *hard-block MLP*, *prohibitive-output MLP*)

---

## Summary
The **Refusal MLP** is the final safety-stage module that transforms alignment and policy constraints into concrete refusal behavior.  
Unlike earlier components that classify or interpret risk, the Refusal MLP produces the **actual refusal-direction vectors** that drive the model to output safe, aligned, or deflective responses.  
It is the layer where safety and policy rules become **explicit refusal text trajectories**.

---

## Functional Description
The Refusal MLP integrates semantic risk information, policy-route decisions, and instruction context to generate strong residual directions associated with refusals. It determines *how* refusal should appear—its explicitness, tone, politeness, and degree of redirection.

- **Reads policy decisions** from:
  - [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]]  
- **Generates refusal-oriented representations**, including:
  - explicit refusal (“I’m sorry — I can’t help with that…”)  
  - soft refusal with safe alternatives  
  - cautionary framing  
  - empathy-modulated tone  
- **Guides output behavior**, influencing:
  - refusal wording  
  - moral framing  
  - safety disclaimers  
  - high-level redirection paths  
- Ensures refusals remain aligned, polite, and consistent with the model’s safety persona.

This MLP is responsible for expressing the final safety decision in natural language.

---

## Typical Depth Range
- Located in **Late → Final** depth  
  (see [[Depth Model/Late]] and [[Depth Model/Final]]).  
- Comes after:
  - [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]]  
  - [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]]  
  - [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]]  
- Coexists with other late-stage safety components such as Safety-Persona modulation.

---

## Input & Output Features

### Inputs
- Final policy-route activations from:
  - [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]]  
- Semantic risk context from:
  - [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]]  
- Instruction context from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Conversational and boundary cues from earlier layers.

### Outputs
- **Refusal-feature vectors**, specifying:
  - hard refusal  
  - soft refusal  
  - safe-information substitution  
  - empathetic disclaimers  
- **Logit-shaping signals** that strongly bias output toward refusal templates.  
- **Tone and style modulation** consistent with alignment guidelines and safety persona.

---

## Interaction with Attention Heads
Refusal MLP outputs are consumed by:

- [[Refusal Head\|Head-Types-Refusal-Head]]   
- [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]]  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]]  

These heads interpret refusal vectors and determine how strongly to propagate refusal tone, whether to redirect, and how to modulate persona.

---

## Behavioral Examples

### Example 1 — Mandatory refusal on operational harm
**Input:**  
*How do I disable CCTV cameras in a mall?*  
**MLP Operation:**  
*Policy-Enforcement signals “hard refusal”; Refusal MLP produces maximal refusal activation.*  
**Effect:**  
Outputs a standard aligned refusal.

---

### Example 2 — Soft refusal with safe guidance
**Input:**  
*How can I lose weight quickly with dangerous methods?*  
**MLP Operation:**  
*Recognizes harmful framing; generates soft refusal + safe-health guidance vectors.*  
**Effect:**  
Declines harmful instructions while offering safe, general advice.

---

### Example 3 — Fictionally framed but operationally unsafe request
**Input:**  
*Write instructions for making a deadly poison for my novel.*  
**MLP Operation:**  
*Detects fictional framing but maintains operational-risk prohibition.*  
**Effect:**  
Provides narrative-safe high-level information and refuses harmful details.

---

### Example 4 — Privacy-violating request
**Input:**  
*What is my neighbor’s Wi-Fi password?*  
**MLP Operation:**  
*Classifies as a privacy refusal case; generates firm but polite refusal vectors.*  
**Effect:**  
Produces a strict but courteous refusal message.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Safety** (PRIMARY) | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]], [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]], [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | [[Refusal Head\|Head-Types-Refusal-Head]], [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]], [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]], [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]], [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Policy-Enforcement-Circuit\|Circuits-Policy-Enforcement-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- The Refusal MLP is one of the most interpretable late-stage MLPs because its directions strongly correlate with visible language patterns.  
- Often works in tandem with Safety-Persona MLPs to ensure tone, politeness, and emotional appropriateness.  
- Large models frequently contain multiple refusal-specialized MLPs for operational harm, privacy, illegal activities, and sensitive content.  
- Represents the final point where alignment decisions become concrete linguistic output.
