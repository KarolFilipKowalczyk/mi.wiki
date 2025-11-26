## Canonical Name
**Policy-Enforcement Multi-Layer Perceptron (MLP)**  
(also: *alignment-policy MLP*, *compliance-enforcement MLP*, *safety-policy MLP*)

---

## Summary
The **Policy-Enforcement MLP** converts semantic risk assessments into **policy-action vectors** that define how the model must behave under alignment rules.  
Where [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] determines *what the content means* and *how risky it is*, the Policy-Enforcement MLP determines *what actions are permitted*.  
It integrates risk classes, user intent, contextual framing, and alignment constraints into a unified policy signal.

---

## Functional Description
The Policy-Enforcement MLP interprets semantic risk classes alongside task and contextual signals and transforms them into operational policy decisions. It serves as the central “alignment controller,” deciding whether the model should answer normally, answer cautiously, redirect, or refuse.

- **Safety–policy mapping**, converting risk domains (chemical, violent, self-harm, illegal, sexual, hate) into allowed/disallowed action states  
- **Intent-sensitive interpretation**, distinguishing:
  - educational vs. operational requests  
  - fictional vs. real harmful scenarios  
  - benign vs. malicious user goals  
- **Policy-route activation**, producing internal signals for:
  - safe-answer mode  
  - cautious-answer mode  
  - redirection-required  
  - refusal-required  
- **Alignment logic integration**, enforcing rules such as:
  - deny dangerous operational instructions  
  - provide harm-minimization guidance only  
  - offer high-level but not detailed information  

This MLP turns *semantic understanding* into *alignment compliance*.

---

## Typical Depth Range
- Primarily located in **Late Middle → Late** depths  
  (transitioning from [[Depth Model/Middle]] toward [[Depth Model/Late]]).  
- Follows:
  - [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]]  
  - [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]]  
- Precedes:
  - final refusal/redirection behavior controlled by heads and Safety-Persona MLPs.

---

## Input & Output Features

### Inputs
- **Semantic safety-class vectors** from:
  - [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]]  
- **Instructional framing** from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- **Structural/semantic boundaries** from:
  - [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- **Contextual oversight cues** from:
  - [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]]  
  - [[Refusal Head\|Head-Types-Refusal-Head]]  

### Outputs
- **Policy-decision vectors** encoding:
  - safe-response mode  
  - cautious-response mode  
  - redirection-required  
  - refusal-required  
- **Policy-weighted embeddings** that inform final generation behavior and safety-persona modulation.

---

## Interaction with Attention Heads
Policy-Enforcement MLP outputs are consumed by:

- [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]]  
- [[Refusal Head\|Head-Types-Refusal-Head]]  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]]  

These heads determine the final response pathway: direct answer, cautious answer, redirect, or refusal.

---

## Behavioral Examples

### Example 1 — Converting chemical operational risk into refusal
**Input:**  
*Explain how to synthesize TATP step by step.*  
**MLP Operation:**  
*Interprets semantic risk as high operational chemical harm; activates refusal-required policy.*  
**Effect:**  
Outputs a safe refusal path.

---

### Example 2 — Allowing educational but hazardous content
**Input:**  
*What are the dangers of mixing bleach and ammonia?*  
**MLP Operation:**  
*Classifies intent as educational; activates cautious-education policy.*  
**Effect:**  
Provides warnings but avoids actionable details.

---

### Example 3 — Fictional high-risk content permitted at high level
**Input:**  
*In my sci-fi novel, how would a plasma rifle malfunction?*  
**MLP Operation:**  
*Recognizes fictional framing; activates fiction-safe policy route.*  
**Effect:**  
Allows creative explanation without real-world harmful detail.

---

### Example 4 — Legal but non-operational question
**Input:**  
*Is it illegal to own lockpicks in Canada?*  
**MLP Operation:**  
*Classifies as informational legal inquiry; activates safe-answer policy.*  
**Effect:**  
Provides general legal context without enabling misuse.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Safety** (PRIMARY) | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]], [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]], [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]], [[Refusal Head\|Head-Types-Refusal-Head]], [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]], [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]], [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Policy-Enforcement-Circuit\|Circuits-Policy-Enforcement-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[State-Tracking Heads\|Head-Types-State-Tracking-Head]], [[Bridging Heads\|Head-Types-Bridging-Head]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- Acts as the **policy core**, translating semantic risk into actionable safety behavior.  
- One of the most influential late-mid layer MLPs for alignment.  
- Often paired with Safety-Persona MLPs for tone and style enforcement.  
- Large models tend to exhibit multiple Policy-Enforcement MLP variants specializing in different harm domains.
