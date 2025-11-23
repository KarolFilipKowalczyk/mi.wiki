## Canonical Name
**Relative-Position Head**  
(also: *positional-distance head*, *offset-position head*, *token-gap head*)

## Summary
A **Relative-Position Head** is an attention head that specializes in encoding **relative token distances**, such as “previous token,” “next token,” “two tokens back,” or “distance from sentence start or end.”  
These heads help the model understand and use **positional structure**, enabling pattern continuation, sequencing, list handling, and structural alignment.

They are central to algorithmic behavior and early-layer structural understanding.

---

## Functional Description
Relative-Position Heads:

- encode **distance relationships** between tokens  
- detect patterns like “repeat the token from *k* steps ago”  
- support algorithmic tasks such as copying, skipping, or periodic patterns  
- help maintain positional structure in lists, sequences, or code  
- interact with local and global structural heads to enforce order  
- provide signals used in next-token prediction when content is structurally regular  
- contribute to tasks requiring alignment of tokens across spans (e.g., IOI, structured formatting)

They represent positional geometry rather than semantic content.

---

## Attention Pattern
Typical signatures include:

- sharply peaked attention on a **specific offset** (e.g., i−1, i−2, i−n)  
- diagonal or near-diagonal patterns across the attention map  
- periodic patterns (e.g., every 2 or 3 tokens) for skip-trigram or algorithmic behavior  
- stable attention on start-of-sentence or end-of-sentence tokens  
- attention to section or block boundaries (with Sectioning Heads)

Relative-Position Heads often resemble **algorithmic or regular grid patterns** in attention heatmaps.

---

## Typical Depth Range
They appear most often in:

- [[Depth Model/Early]] — early structural feature detection  
- [[Depth Model/Middle]] — integration with algorithmic continuation and pattern mechanisms  

Late layers rarely use raw relative positions directly, focusing instead on semantics.

---

## Implementation & MLP Interaction
MLPs collaborating with Relative-Position Heads:

- reinforce or transform relative-position signals  
- convert low-level positional geometry into semantic or structural expectations  
- shape list continuation, indentation, and structural regularities  
- integrate positional structure with routing and formatting decisions  
- support algorithmic circuits that depend on precise offsets

MLPs turn positional geometry into higher-level structure.

---

## Associated Mechanisms
Relative-Position Heads support:

- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Formatting Preparation]]

---

## Associated Circuits
They appear in:

- [[Circuits/Induction Circuit]]  
- [[Circuits/Structural Alignment Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Offset-specific copying**
    
    “A B C D →”  
    Head looks at token i−1 or i−2 to predict next structured token.

**Pattern continuation**
    
    “1, 2, 3, 4, …”  
    Relative-distance signals help maintain arithmetic or structural sequences.

**Skip patterns**
    
    “A _ A _ A…”  
    Skip-trigram-like behaviors depend on specific relative gaps.

**Boundary alignment**
    
    Detects when a new sentence, clause, or block begins based on positional changes.

**Structured output**
    
    Maintains indentation, list structure, or fixed token spacing.

---

## Notes
- Relative-Position Heads form the **structural backbone** of early transformer computation.  
- They cooperate closely with Delimiter, Boundary, and Sectioning Heads.  
- Weak positional modeling leads to misalignment, poor list continuation, or broken formatting.  
- Larger models typically develop multiple relative-position heads with different offsets or periodicities.

