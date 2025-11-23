## Canonical Name
**Boundary-Signal Multi-Layer Perceptron (MLP)**  
(also: *structural-boundary MLP*, *segment-shift MLP*, *semantic-boundary MLP*)

## Summary
The Boundary-Signal MLP converts **higher-level structural cues**—topic shifts, paragraph breaks, section changes, list-item transitions, and semantic segmentation—into **abstract boundary features** in the residual stream.  
Unlike the [[MLP Types/Delimiter-Normalization MLP]], which normalizes *surface-level* punctuation and formatting, the Boundary-Signal MLP extracts *semantic and structural signals* that may not be tied to explicit delimiters at all.

It provides the model with a robust, context-aware understanding of “this is the start of a new unit,” enabling document-aware reasoning and stable multi-block output.

---

## Functional Description
- Learns latent patterns associated with **topic boundaries**, **argument transitions**, and **narrative stage changes**.
- Converts implicit signals (shift in subject, tone, time, enumeration context) into explicit structural-boundary feature directions.
- Strengthens or suppresses surface boundaries based on semantic context:
  - e.g., newline that *does not* indicate a new topic  
  - paragraph continuation without delimiter  
  - mid-sentence conceptual shifts
- Supports reasoning heads and structural circuits by marking “scope resets” or “context changes.”

This MLP operates one level above raw punctuation, capturing conceptual transitions rather than literal formatting.

---

## Typical Depth Range
- **Early → Middle** depth transition zone  
  (boundary semantics often appear toward the upper end of Early or the lower end of Middle; see [[Depth Model/Early]] and [[Depth Model/Middle]]).
- Slightly deeper than the [[MLP Types/Delimiter-Normalization MLP]], reflecting increased abstraction.

---

## Input & Output Features

### Inputs
- Normalized delimiter features from [[MLP Types/Delimiter-Normalization MLP]].
- Local lexical cues from [[MLP Types/Lexical-Feature MLP]].
- Early structural attention signals from:
  - [[Head Types/Boundary Head]]  
  - [[Head Types/Relative-Position Head]]  
- Contextual embedding shifts (topic change, section cues, enumeration context).

### Outputs
- A clean **semantic-boundary feature direction** indicating:
  - paragraph or section break  
  - topic shift  
  - change in narrative phase  
  - list-item transition  
  - transition between reasoning steps  
- Strengthened or attenuated boundary vectors depending on context.
- Boundary features that generalize across formatting styles and document types.

---

## Interaction with Attention Heads

Boundary-Signal MLP activations are consumed by:

- [[Head Types/Boundary Head]] — improves accuracy of segment detection.  
- [[Head Types/Sectioning Head]] — for structural hierarchy and section boundaries.  
- [[Head Types/Relative-Position Head]] — for tracking where segments begin and end.  
- [[Head Types/Structural-Block Head]] — for multi-paragraph, multi-block generation.  

It helps these heads interpret context **even when explicit delimiters are absent**.

---

## Associated Mechanisms

Boundary-Signal MLP contributes directly to:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Output Schema Enforcement]]

These mechanisms require reliable structural segmentation signals.

---

## Associated Circuits

This MLP plays a foundational role in:

- [[Circuits/Structural-Alignment Circuit]] — aligning logical units with output formatting.  
- [[Circuits/Task-Mode Circuit]] — detecting transitions between subtasks or stages.  
- [[Circuits/Reasoning Circuit]] — identifying where reasoning steps begin or end.  
- [[Circuits/Narrative-Structure Circuit]] — tracking narrative phases, chapters, or timeline shifts.

---

## Behavioral Examples

### **Example 1 — Topic shift in prose without explicit punctuation**

**Input:**  
`"Quantum mechanics describes small systems.  
In modern computing research, however, we..."`

**Behavior:**  
- The MLP detects a **topic shift** (“quantum mechanics” → “computing research”).  
- Even if separated only by a newline, it generates a strong semantic-boundary feature.

**Effect:**  
Downstream heads treat these sentences as belonging to distinct conceptual units.

---

### **Example 2 — Section change indicated implicitly by phrasing**

**Input:**  
`"Let’s summarize the findings.  
Next, we examine the implications for policy."`

**Behavior:**  
- Phrases like “Next,” or “we examine” activate a **semantic transition** boundary direction.

**Effect:**  
Formatting circuits produce a new paragraph or section naturally.

---

### **Example 3 — List progression from context, not punctuation**

**Input:**  
`"First, gather materials. Then prepare the workspace. Finally, assemble the parts."`

**Behavior:**  
- “First / Then / Finally” shifts trigger list-item boundary features.  
- No bullets or numbers are needed.

**Effect:**  
The model recognizes this as a three-step procedure and can rewrite it as a structured list if requested.

---

### **Example 4 — Narrative phase transitions**

**Input:**  
`"Alice searched the forest for hours.  
But as night fell, she realized she was not alone."`

**Behavior:**  
- The boundary MLP detects a **tone/phase shift** (“searching” → “danger rising”).  
- Produces a boundary feature unrelated to punctuation.

**Effect:**  
Narrative-structure circuits interpret the moment as a new narrative stage.

---

## Notes
- Whereas the Delimiter-Normalization MLP handles **surface syntax**, the Boundary-Signal MLP handles **semantic structure**.  
- Often part of a chain with:  
  1) Lexical-Feature MLP →  
  2) Delimiter-Normalization MLP →  
  3) **Boundary-Signal MLP**  
- Large models often have several Boundary-Signal MLPs specializing in topic boundaries, enumerations, narrative transitions, or reasoning-step segmentation.
- Critical for long-context coherence and multi-block response formatting.
