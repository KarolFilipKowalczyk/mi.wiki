## Canonical Name
**Boundary-Signal Multi-Layer Perceptron (MLP)**  
(also: *structural-boundary MLP*, *segment-shift MLP*, *semantic-boundary MLP*)

---

## Summary
The **Boundary-Signal MLP** extracts higher-level structural cues—topic shifts, paragraph transitions, list-item boundaries, and semantic segmentation—and converts them into abstract boundary features.  
Unlike the [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], which handles *surface-form* punctuation, the Boundary-Signal MLP identifies *semantic* or *contextual* transitions that may occur even without explicit delimiters.  
It provides the model with a context-aware understanding of segment boundaries, supporting stable multi-block reasoning and coherent document structure.

---

## Functional Description
The Boundary-Signal MLP learns patterns associated with structural transitions that indicate a change in topic, narrative phase, reasoning stage, or section. It strengthens or weakens surface-boundary cues depending on semantic context, ensuring that true conceptual transitions are differentiated from incidental formatting.

- **Topic-boundary detection**, signaling shifts in subject matter  
- **Semantic-phase transitions**, such as changes in tone, argument stage, or timeline  
- **Implicit boundary inference**, detecting structural breaks without punctuation  
- **List progression recognition**, marking transitions between procedural steps  
- **Boundary refinement**, boosting meaningful boundaries and down-weighting spurious ones  

These abstract boundary vectors provide reliable segmentation cues to downstream structural and contextual components.

---

## Typical Depth Range
- Primarily active in the **Early → Middle** transition zone  
  (see [[Depth Model/Early]] and [[Depth Model/Middle]]).  
- Typically appears slightly deeper than [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], reflecting greater semantic abstraction.

---

## Input & Output Features

### Inputs
- Surface boundary cues from:
  - [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]]  
- Lexical and token-category cues from:
  - [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]]  
- Early structural attention from:
  - [[Boundary Head\|Head-Types-Boundary-Head]]  
  - [[Relative-Position Head\|Head-Types-Relative-Position-Head]]  
- Contextual semantic shifts detected from early layer representations.

### Outputs
- **Semantic boundary vectors**, indicating:
  - topic or subject-shift boundaries  
  - section or paragraph transitions  
  - list-item or reasoning-step transitions  
  - narrative-phase changes  
- **Boundary-strength adjustments**, amplifying or attenuating delimiter signals depending on context.  
- **Format-invariant segmentation cues**, generalizing across prose, lists, code, and narrative structures.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Boundary Head\|Head-Types-Boundary-Head]]  
- [[Sectioning Head\|Head-Types-Sectioning-Head]]  
- [[Relative-Position Head\|Head-Types-Relative-Position-Head]]  
- [[Structural-Block Head\|Head-Types-Structural-Block-Head]]  

These heads use the boundary vectors to maintain structural hierarchy, scope, and coherent segmentation across the sequence.

---

## Behavioral Examples

### Example 1 — Topic shift without explicit punctuation
**Input:**  
*Quantum mechanics describes small systems. In modern computing research, however, we…*  
**MLP Operation:**  
*Detects a semantic shift (“quantum mechanics” → “computing research”) and emits a strong boundary feature.*  
**Effect:**  
*Downstream heads treat the sentences as distinct conceptual units.*

---

### Example 2 — Implicit section change via phrasing
**Input:**  
*Let’s summarize the findings. Next, we examine the implications for policy.*  
**MLP Operation:**  
*Recognizes cue words (“Next”) as indications of a section-level transition.*  
**Effect:**  
*Structural alignment circuits generate a new section boundary.*

---

### Example 3 — List progression without bullets
**Input:**  
*First, gather materials. Then prepare the workspace. Finally, assemble the parts.*  
**MLP Operation:**  
*Identifies ordering phrases (“First / Then / Finally”) as list-item transitions.*  
**Effect:**  
*The model can rewrite or structure these as a list even without explicit formatting.*

---

### Example 4 — Narrative-phase transition
**Input:**  
*Alice searched the forest for hours. But as night fell, she realized she was not alone.*  
**MLP Operation:**  
*Recognizes a tone shift from exploration → danger.*  
**Effect:**  
*The narrative-structure circuit interprets the moment as a scene transition.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Structural & Boundary** (PRIMARY) | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | [[Boundary Head\|Head-Types-Boundary-Head]], [[Sectioning Head\|Head-Types-Sectioning-Head]], [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]], [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |

---

## Notes
- Sits between surface delimiter processing and higher-level semantic interpretation.  
- Often co-occurs with Delimiter-Normalization and Structural-Block MLPs in multi-layer boundary pipelines.  
- Larger models may feature multiple variants specializing in topic shifts, narrative transitions, or procedure-step boundaries.  
- Critical for maintaining coherent multi-block structure in long-form outputs.
