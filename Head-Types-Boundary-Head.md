## Canonical Name
**Boundary Head**  
(also: *segment head*, *block-detection head*, *section-break head*)

---

## Summary
A **Boundary Head** detects major transitions in text such as paragraph breaks, section changes, and shifts between conceptual units.  
It enables the model to keep information properly segmented, improving coherence, summarization quality, and structural parsing.  
Its defining role is writing medium-scale boundary signals that later heads use to maintain document-level organization.

---

## Functional Description
Boundary Heads identify transitions between larger text segments—paragraphs, sections, and conceptual blocks—and encode these transitions in the residual stream. They distinguish meaningful structural breaks from superficial formatting and help maintain context scoping across long sequences.

Key operations include:
- **Segment Transition Detection**: recognizes paragraph breaks, section shifts, and large-scale boundaries.  
- **Context Resetting**: signals when prior context should be down-weighted due to a new conceptual block.  
- **Structural Cohesion Marking**: marks which tokens belong to the same high-level unit.  
- **Boundary Propagation**: passes boundary flags forward to guide downstream structural heads.

Boundary Heads operate on wider context windows than delimiter heads and specialize in content-level rather than purely symbolic segmentation.

---

## Attention Pattern
Typical behavior:

- strong attention to paragraph breaks, double newlines, and heading markers  
- selective attention backward to the start of the current block  
- reduced attention across detected boundaries  
- clear map signature showing strong vertical attention bands at large structural breaks

This produces a recognizable “section wall” pattern across attention matrices.

---

## Typical Depth Range
Boundary Heads are mainly found in:

- [[Depth Model/Early]]

with some [[Depth Model/Middle]] activity when coordinating with sectioning or long-range structural heads.

---

## Behavioral Examples

### Example 1: Paragraph separation
**Input:**  
*Introduction: ... ↵↵ Methods: ...*

**Behavior:**  
The head marks the double newline as a boundary separating conceptual sections.

**Effect:**  
Downstream components restrict cross-paragraph mixing and preserve section context.

---

### Example 2: Topic shift detection
**Input:**  
*The device measures voltage. — Now, let’s discuss software reliability.*

**Behavior:**  
The head identifies the topic shift cue as a structural break.

**Effect:**  
Later layers adjust relevance weighting, preventing unrelated context bleed-through.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Structural & Boundary** (PRIMARY) | [[Context Selection\|Mechanisms-Context-Selection]] | [[Delimiter Head\|Head-Types-Delimiter-Head]], [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Output Formatting & Rewrite** (SECONDARY) | [[Formatting Preparation\|Mechanisms-Formatting-Preparation]] | [[Structural-Block Head\|Head-Types-Structural-Block-Head]], [[List-Structure Head\|Head-Types-List-Structure-Head]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Notes
- Distinguished from delimiter heads by its focus on semantic, not symbolic, transitions.  
- Especially important for long-context models that process multi-section documents.  
- Often cooperates with sectioning and global-attention heads to maintain hierarchical structure.
