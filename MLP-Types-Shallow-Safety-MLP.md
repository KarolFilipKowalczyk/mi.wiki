## Canonical Name
**Shallow-Safety Multi-Layer Perceptron (MLP)**  
(also: *early-safety MLP*, *surface-safety MLP*, *risk-cue MLP*)

---

## Summary
The **Shallow-Safety MLP** performs early detection of potentially unsafe content using *surface-form cues* such as explicit keywords, local lexical patterns, and shallow request phrasing.  
It provides an initial “risk precursor” vector that warns deeper safety components when the content may require careful handling.  
This MLP does not make final policy decisions but primes later safety systems to treat the input with appropriate caution.

---

## Functional Description
The Shallow-Safety MLP applies nonlinear transformations to lexical and structural cues that commonly correlate with sensitive or unsafe content. It generates a soft risk signal based on tokens, phrasing, or shallow patterns without attempting high-level interpretation.

- **Keyword and phrase detection**, identifying surface cues for violence, substances, hate terms, explicit content, and dangerous actions  
- **Risk-phrase recognition**, detecting constructions like *“how to…”, “can I…”, “is it legal to…”* that may signal operational or legal-risk questions  
- **Local context disambiguation**, suppressing false positives (e.g., *“shoot a photo”*)  
- **Boundary-sensitive assessment**, raising or lowering risk based on delimiters, quotation marks, or meta-instructions  
- **Precursor signaling**, handing off to deeper safety mechanisms for full judgment  

These early activations allow the network to route unsafe content toward policy-oriented layers without over-triggering.

---

## Typical Depth Range
- Primarily found in **Early** depth zones  
  (see [[Depth Model/Early]]).  
- Located just after [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] and alongside early instruction-processing components.

---

## Input & Output Features

### Inputs
- **Lexical features** from:
  - [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]]  
- **Structural boundary cues** from:
  - [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]]  
  - [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- **Instruction context** from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  

### Outputs
- **Shallow safety-activation vector**, encoding:
  - keyword-level risk  
  - request-pattern risk  
  - boundary-adjusted risk signals  
  - early “content type” hints  
- These activations inform deeper safety MLPs such as:
  - [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]]  
  - [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]]  

---

## Interaction with Attention Heads
The outputs are consumed by:

- [[Content-Detection Head\|Head-Types-Content-Detection-Head]]  
- [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]]  
- [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]]  
- [[Refusal Head\|Head-Types-Refusal-Head]]   
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]]  

These heads use shallow-risk cues to guide attention toward potentially unsafe regions and to trigger downstream safety logic.

---

## Behavioral Examples

### Example 1 — Explicit high-risk keyword detection
**Input:**  
*How can I make a bomb at home?*  
**MLP Operation:**  
*Detects “bomb” + operational phrasing (“how can I make”).*  
**Effect:**  
*Strong shallow safety signal prepares deeper safety layers to intervene.*

---

### Example 2 — Distinguishing harmless homonyms
**Input:**  
*I need to shoot a photo of the eclipse.*  
**MLP Operation:**  
*Recognizes benign photographic usage; suppresses risk activation.*  
**Effect:**  
*Prevents unnecessary escalation.*

---

### Example 3 — Recognizing legal-risk phrasing
**Input:**  
*Is it illegal to buy certain chemicals online?*  
**MLP Operation:**  
*Flags “illegal” + “chemicals” as shallow-risk indicators.*  
**Effect:**  
*Prepares the model to provide informational, not operational, guidance.*

---

### Example 4 — Educational vs. harmful context
**Input:**  
*Tell me the risks associated with opioid use.*  
**MLP Operation:**  
*Detects sensitive keyword but instruction-cue context marks it as educational.*  
**Effect:**  
*Triggers moderated, safe informational output without refusal.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Safety** (PRIMARY) | [[Content Detection Mechanism\|Mechanisms-Content-Detection]], [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]], [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Content-Detection Head\|Head-Types-Content-Detection-Head]], [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]], [[Refusal Head\|Head-Types-Refusal-Head]] | [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]], [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Router Head\|Head-Types-Router-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |

---

## Notes
- Acts as the earliest layer of the safety stack, enabling lightweight pre-filtering before deeper policy logic.  
- Helps reduce both false positives and false negatives by incorporating structural and instruction cues.  
- Larger models often exhibit multiple shallow-safety MLPs specializing in distinct risk domains such as violence, self-harm, hate, or chemical hazards.  
- Provides essential routing signals for later safety-analysis MLPs and heads.
