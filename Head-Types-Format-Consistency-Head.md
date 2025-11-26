## Canonical Name
**Format-Consistency Head**  
(also: *rewrite head*, *polish head*, *revision head*)

---

## Summary
A **Format-Consistency Head** enforces coherence and uniformity in output formatting by correcting inconsistencies in indentation, capitalization, punctuation, and structural style.  
It enables the model to refine earlier generations into polished, consistent text that follows established patterns.  
Its defining role is performing a late-stage “editing pass” that stabilizes format choices across the entire output.

---

## Functional Description
Format-Consistency Heads analyze previously generated tokens to detect style or formatting inconsistencies and rewrite upcoming tokens to match the dominant pattern. They improve readability and enforce uniform presentation in lists, code, paragraphs, and structured formats.

Key operations include:
- **Consistency Enforcement**: aligns punctuation, whitespace, and stylistic choices.  
- **Formatting Repair**: fixes irregular capitalization, mismatched markers, or uneven spacing.  
- **Pattern Harmonization**: identifies the dominant style and adjusts tokens to match it.  
- **Quality Polishing**: smooths grammatical roughness and redundant phrasing.

These heads act over long spans, integrating global context to ensure that formatting remains stable even late in generation.

---

## Attention Pattern
Typical behavior:

- strong attention across previously generated sections to detect inconsistencies  
- selective attention to formatting tokens such as punctuation and indentation  
- refinement-focused attention near boundaries of stylistic shifts  
- diffuse global attention pattern reflecting whole-document inspection

---

## Typical Depth Range
Format-Consistency Heads are mainly found in:

- [[Depth Model/Final]]

where they apply end-stage refinements.

---

## Behavioral Examples

### Example 1: List formatting fix
**Input:**  
*1. Apple↵- Banana↵3. Cherry*

**Behavior:**  
The head identifies inconsistent markers and normalizes them to one style.

**Effect:**  
The model rewrites the list with consistent numbering or bulleting.

---

### Example 2: Paragraph style unification
**Input:**  
*A paragraph with inconsistent capitalization. next sentence starts lowercase.*

**Behavior:**  
The head aligns capitalization to the dominant pattern.

**Effect:**  
Output appears clean and stylistically coherent.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Output Formatting & Rewrite** (PRIMARY) | [[Completion Stabilization\|Mechanisms-Completion-Stabilization]] | [[Structural-Block Head\|Head-Types-Structural-Block-Head]], [[List-Structure Head\|Head-Types-List-Structure-Head]] | [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Response Polishing\|Mechanisms-Response-Polishing]] | [[Tone Head\|Head-Types-Tone-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- Often the last structural head to fire before final token generation.  
- Provides quality and readability improvements similar to an editing pass.  
- Reduces oscillation between conflicting styles in long outputs.
