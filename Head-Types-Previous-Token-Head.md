## Canonical Name
**Previous-Token Head**  
(also called *Prev-Token*, *t−1 Head*, or *Shift Head*)

## Summary
A **Previous-Token Head** is an attention head that primarily attends to the **immediately preceding token**.  
It provides the model with a clean, shifted representation of the last token, enabling short-range predictions, shallow pattern continuation, and the setup stages for deeper mechanisms such as Induction.

This is one of the most universal and early-emerging head types across transformer models.

---

## Functional Description
The primary functions of Previous-Token Heads include:

- providing a shifted copy of the previous token’s embedding  
- enabling simple token-to-token transitions  
- supporting pattern detection (e.g., “A B C” → expect something similar next)  
- enabling shallow next-token logic  
- supplying early mechanisms with adjacency information  
- providing input for Induction and Sequential Continuation mechanisms  

These heads operate primarily on **local context**, not long-range dependencies.

---

## Attention Pattern
Previous-Token Heads exhibit:

- a sharp diagonal attention peak at **position i − 1**  
- occasionally softening over 1–3 previous tokens  
- minimal long-range attention  
- highly stable behavior across layers and models  

This pattern often appears as a strong diagonal line in attention heatmaps.

---

## Typical Depth Range
Strongest in:

- [[Depth Model/Early]]  
- [[Depth Model/Middle]]

They frequently appear in the first few transformer layers.

---

## Implementation & MLP Interaction
Associated MLP roles:

- reinforce adjacency features  
- apply simple structural transformations  
- support Pattern Completion when combined with other heads  
- detect or sharpen local token identity cues  

**Related MLP Types:**
- [[MLP Types/Lexical-Feature MLP]]
- [[MLP Types/Feature-Construction MLP]]
- [[MLP Types/Representation-Compression MLP]]

These MLP interactions help the head contribute to combined mechanisms.

---

## Associated Mechanisms

Previous-Token Heads contribute to:

- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Induction]] (setup stage)  
- [[Mechanisms/Next-Token Structuring]]  

They provide the **local predecessor information** required by many mechanisms.

---

## Associated Circuits

These heads commonly appear in the early stages of several circuits:

- [[Circuits/Induction Circuit]] — sets up AB → AB completion cues  
- [[Circuits/Structural Alignment Circuit]] — helps detect repeated structural fragments  
- [[Circuits/Output Formatting Circuit]] — participates in shallow formatting continuation  

More circuit patterns can be found under:
- [[Circuits]]

---

## Behavioral Examples

**Direct adjacency extraction**
    
    Input:  "x y"
    Head:   attends from "y" → "x"

**Pattern setup**
    
    Input:  "A B A"
    Head:   captures the second "A" for later induction

**Formatting consistency**
    
    Input:
      - item
    Head:   reinforces the dash as preceding structure

---

## See Also

### Related Heads
- [[Head Types/Relative-Position Head]]
- [[Head Types/Induction Head]]

---

## Notes
- One of the most architecture-invariant head types.  
- Often appears even in undertrained or very small models.  
- Crucial for bootstrapping more complex mechanisms such as Induction and Sequential Continuation.
