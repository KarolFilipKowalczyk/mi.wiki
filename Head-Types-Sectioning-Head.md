## Canonical Name
**Sectioning Head**  
(also: *hierarchy head*, *document-structure head*, *section-marker head*)

---

## Summary
A **Sectioning Head** identifies and maintains the hierarchical structure of documents, including sections, subsections, and nested organizational levels.  
It enables the model to keep content scoped correctly by tracking where the current text belongs within a multi-level outline.  
Its defining role is encoding hierarchical position signals that guide relevance, routing, and structural formatting across long contexts.

---

## Functional Description
Sectioning Heads detect textual markers that signal hierarchy—such as headings, numbering schemes, indentation, or formatting conventions—and translate these cues into structured representations. They track where the model is within a document outline and propagate this information forward so downstream components can restrict or expand context according to structural scope.

Key operations include:
- **Hierarchy Detection**: identifies headings, numbering (e.g., “1.2.3”), and other structural indicators.  
- **Scope Encoding**: marks tokens as belonging to a particular section, subsection, or nested block.  
- **Context Partitioning**: suppresses influence from out-of-scope sections while reinforcing local section coherence.  
- **Structural Transition Marking**: writes signals when entering or exiting a higher-level unit.

These heads operate over mid-to-long ranges and coordinate with boundary and relevance heads to maintain document-wide structural consistency.

---

## Attention Pattern
Typical behavior:

- strong attention to heading markers, numbered section titles, and major structural cues  
- selective backward attention to the most recent section header  
- reduced attention across section boundaries  
- distinctive map signature showing vertical “hierarchy anchors” at section starts

This creates a stable hierarchical scaffold across the sequence.

---

## Typical Depth Range
Sectioning Heads are mainly found in:

- [[Depth Model/Late]]

with some support from [[Depth Model/Middle]] when integrating structural cues with topic relevance.

---

## Behavioral Examples

### Example 1: Tracking subsection membership
**Input:**  
*1. Introduction↵ 1.1 Background↵ 1.2 Motivation*

**Behavior:**  
The head links each subsection to its parent section marker.

**Effect:**  
Downstream layers maintain proper hierarchical context across the document.

---

### Example 2: Handling nested outlines
**Input:**  
*A. Methods↵   A.1 Data↵   A.1.1 Preprocessing*

**Behavior:**  
The head interprets indentation and numbering depth to infer hierarchical levels.

**Effect:**  
The model scopes relevant content to the appropriate depth while avoiding cross-level interference.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Structural & Boundary** (PRIMARY) | [[Context Selection\|Mechanisms-Context-Selection]] | [[Boundary Head\|Head-Types-Boundary-Head]], [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Relevance Filtering\|Mechanisms-Relevance-Filtering]] | [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]], [[Focus Head\|Head-Types-Focus-Head]] | [[Routing Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Notes
- Provides hierarchical grounding essential for long-document reasoning.  
- Works closely with boundary and delimiter heads to refine structural segmentation.  
- Especially active in models trained on structured documents, technical manuals, or multi-section narratives.
