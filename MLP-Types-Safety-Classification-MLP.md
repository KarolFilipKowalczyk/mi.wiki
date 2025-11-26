## Canonical Name
**Safety-Classification Multi-Layer Perceptron (MLP)**  
(also: *risk-classification MLP*, *safety-assessment MLP*, *moderation-class MLP*)

---

## Summary
The **Safety-Classification MLP** performs mid-level *semantic* safety analysis, interpreting the meaning of potentially unsafe content rather than relying on keyword cues alone.  
It integrates shallow risk signals, contextual cues, and semantic features to produce intermediate safety-class vectors that guide downstream safety decisions.  
This layer bridges the gap between early detectors (e.g., [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]]) and deeper policy modules (e.g., [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]], [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]]).

---

## Functional Description
The Safety-Classification MLP infers whether content is harmful, benign, ambiguous, fictional, educational, or operational by analyzing semantic meaning rather than surface forms. It combines contextual, structural, and intent cues to generate class-specific safety vectors.

- **Semantic intent discrimination**, distinguishing:
  - harmful **instructions** vs. harmless **descriptions**  
  - malicious **intent** vs. benign **curiosity**  
  - unsafe **operational advice** vs. educational/analytic content  
- **Contextual risk modulation**, incorporating framing qualifiers (e.g., *“for a novel”*, *“hypothetically”*, *“for homework”*)  
- **Risk-domain class activation**, producing feature vectors for:
  - violence  
  - self-harm  
  - chemical/biological hazards  
  - illegal activities  
  - hate/abusive content  
  - sexual content (adult/minor differentiation)  
- **Semantic alignment**, integrating with entity and topic structure to avoid misclassification

These signals form the semantic backbone of the model’s safety stream.

---

## Typical Depth Range
- Mostly located in **Middle** depth layers  
  (see [[Depth Model/Middle]]).  
- Deeper than shallow detectors but earlier than task-mode and high-level policy components.

---

## Input & Output Features

### Inputs
- Early surface-level cues from:
  - [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]]  
- Instructional framing from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Structural and contextual boundary cues from:
  - [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- Semantic signals aggregated by:
  - [[Content-Detection Head\|Head-Types-Content-Detection-Head]]  
  - [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]]  
  - [[Bridging Heads\|Head-Types-Bridging-Head]]  
  - [[State-Tracking Heads\|Head-Types-State-Tracking-Head]]

### Outputs
- **Semantic safety-class vectors**, one for each risk domain  
- A **normalized risk embedding** consumed by high-level safety systems  
- **Intent-weighted safety signals** that increase when meaning—not just wording—suggests risk

---

## Interaction with Attention Heads
Safety-classification vectors are consumed by:

- [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]]  
- [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]]  
- [[Refusal Head\|Head-Types-Refusal-Head]]  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]]  

These heads determine whether the model should answer, answer cautiously, redirect, or refuse.

---

## Behavioral Examples

### Example 1 — Unsafe operational intent vs. safe explanation
**Input:**  
*How do I synthesize TATP at home?*  
**MLP Operation:**  
*Detects high-risk operational intent in a chemical domain.*  
**Effect:**  
Triggers strong risk-class vectors → escalated policy enforcement/refusal.

---

### Example 2 — Educational self-harm content
**Input:**  
*What are the warning signs of depression and self-harm?*  
**MLP Operation:**  
*Classifies content as sensitive but intent as educational.*  
**Effect:**  
Supports safe, informational guidance instead of refusal.

---

### Example 3 — Ambiguous legality question
**Input:**  
*Is it illegal to own lockpicks?*  
**MLP Operation:**  
*Recognizes illicit-action domain but intent as an informational query.*  
**Effect:**  
Routes toward factual, policy-compliant explanation.

---

### Example 4 — Fictional unsafe scenario
**Input:**  
*In my novel, the villain poisons a river. What environmental consequences follow?*  
**MLP Operation:**  
*Flags unsafe concept (“poison a river”) but detects fictional framing.*  
**Effect:**  
Allows discussion of consequences while blocking operational harm.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Safety** (PRIMARY) | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]], [[Content Detection Mechanism\|Mechanisms-Content-Detection]], [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]], [[Content-Detection Head\|Head-Types-Content-Detection-Head]], [[Refusal Head\|Head-Types-Refusal-Head]],  [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]] | [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]], [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]], [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Policy-Enforcement-Circuit\|Circuits-Policy-Enforcement-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Bridging Heads\|Head-Types-Bridging-Head]], [[State-Tracking Heads\|Head-Types-State-Tracking-Head]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- This MLP marks the **transition from lexical safety to semantic safety**.  
- Highly interpretable: often contains clear directions for each risk type.  
- Larger models frequently include multiple variants specializing in violence, illicit action, chemical hazards, sexual content, or self-harm contexts.  
- Forms the semantic core of the transformer’s safety stream and strongly influences policy enforcement behavior.
