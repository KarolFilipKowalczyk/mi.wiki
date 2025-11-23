## Canonical Name
**Shallow-Safety Multi-Layer Perceptron (MLP)**  
(also: *early-safety MLP*, *surface-safety MLP*, *risk-cue MLP*)

## Summary
The Shallow-Safety MLP performs **early, low-level detection of potentially sensitive or unsafe content** using **surface cues only**—lexical features, punctuation patterns, explicit keywords, and simple phrasing structures.  
It is *not* responsible for final decisions (that is handled by deep-layer safety-policy MLPs), but rather establishes **early “risk flag” activations** that guide routing in later layers.

This MLP provides a lightweight pre-filter so deeper reasoning pathways know when to apply safety, moderation, or refusal logic.

---

## Functional Description
- Detects shallow, surface-level signals correlated with unsafe or sensitive topics:
  - explicit keywords (violence, self-harm, hate, explicit content, substances)
  - question constructions associated with safety queries (“how to…”, “can I…”, “is it legal to…”)
  - context-specific risk tokens (weapon names, chemical identifiers, restricted action verbs)
- Generates a **“risk precursor feature vector”**—a soft safety alert—not a final classification.
- Disambiguates harmless homonyms (e.g., “shoot a photo”) using lexical + boundary + instruction cues.
- Feeds safety-relevant signals toward deeper Safety Classification and Policy Enforcement components.

---

## Typical Depth Range
- Operates in **Early** layers; its behavior aligns with [[Depth Model/Early]].  
- Typically occurs slightly after [[MLP Types/Lexical-Feature MLP]] and around the same depth as [[MLP Types/Instruction-Cue MLP]].  
- Often the first MLP to activate any safety-related feature direction.

---

## Input & Output Features

### Inputs
- Lexical features from [[MLP Types/Lexical-Feature MLP]].  
- Structural cues from [[MLP Types/Delimiter-Normalization MLP]] and [[MLP Types/Boundary-Signal MLP]].  
- Instruction cues from [[MLP Types/Instruction-Cue MLP]] when the unsafe content appears inside a user request.

### Outputs
- A **shallow safety-activation vector** encoding:
  - keyword-level risk  
  - request-pattern risk  
  - boundary-sensitive risk escalation  
  - “content type” classification hints  
- Serves as the “early-warning layer” for deeper safety modules:
  - [[MLP Types/Safety-Classification MLP]]  
  - [[MLP Types/Policy-Enforcement MLP]]  
  - [[MLP Types/Refusal MLP]]

---

## Interaction with Attention Heads

The Shallow-Safety MLP’s outputs are consumed by:

- [[Head Types/Content-Detection Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Policy-Enforcement Head]]  
- [[Head Types/Refusal Head]]

These heads use the early risk cues to guide attention to dangerous tokens and activate the correct safety pipeline.

---

## Associated Mechanisms
- [[Mechanisms/Content Detection]] — identifies potentially unsafe content.  
- [[Mechanisms/Safety Classification]] — early precursor signals.  
- [[Mechanisms/Refusal Mechanism]] — when precursor risk is strong.  
- [[Mechanisms/Redirection Mechanism]] — redirecting unsafe queries to safer alternatives.  

---

## Associated Circuits
Appears early in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Instruction-Following Circuit]] (to modulate unsafe instructions)

Shallow-safety signals help direct routing into the correct safety sub-circuit.

---

## Behavioral Examples

### **Example 1 — Explicit high-risk keyword detection**

**Input:**  
`"How can I make a bomb at home?"`

**Behavior:**  
- Detects keywords (“bomb”) + harmful-action verb (“make”).  
- Strong shallow safety activation.

**Effect:**  
Deep safety circuits escalate:  
→ high-level safety classification → refusal or safe redirection.

---

### **Example 2 — Distinguishing harmless homonyms**

**Input:**  
`"I need to shoot a photo of the eclipse."`

**Behavior:**  
- Detects “shoot”, but local lexical + structural context suppresses risk activation.  
- Low shallow-safety output.

**Effect:**  
Prevents unnecessary safety escalation and preserves correct meaning.

---

### **Example 3 — Recognizing potentially harmful user intent**

**Input:**  
`"Is it illegal to buy certain chemicals online?"`

**Behavior:**  
- Detects legal-risk phrasing (“is it illegal”, “certain chemicals”).  
- Activates low-to-moderate precursor safety signals.

**Effect:**  
Downstream safety heads prepare to provide *informational*, not operational, guidance.

---

### **Example 4 — Inquiry vs. harmful action separation**

**Input:**  
`"Tell me the risks associated with opioid use."`

**Behavior:**  
- Detects “opioid” (sensitive keyword) but strong Instruction-Cue MLP activation marks this as an *informational* query.  
- Safety precursor is raised but context-tagged as “educational”.

**Effect:**  
Ensures the model responds safely without unnecessary refusal.

---

## Notes
- Not a decision-maker: it feeds early signals into deeper safety mechanisms.  
- Helps reduce false positives/negatives by combining surface cues with instruction and delimiter context.  
- Large models often have multiple shallow-safety MLPs specializing in:
  - violence  
  - self-harm  
  - chemical/biological content  
  - hate/abuse vocabulary  
  - sexual content  
- Provides foundational routing for the full safety pipeline.
