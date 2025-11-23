## Canonical Name
**Duplicate-Token Head**  
(also: *copy-match head*, *token-matching head*, *duplication head*)

## Summary
A **Duplicate-Token Head** detects when two tokens in the sequence are identical or highly similar.  
It focuses on token identity rather than sequence order and often appears alongside Induction Heads, supplying strong “these two tokens match” signals.

Duplicate-Token Heads do *not* retrieve what comes after the earlier token (that’s Induction) — they provide the **match feature** that induction relies on.

---

## Functional Description
These heads perform:

- **token-identity detection**: strong attention to identical prior tokens  
- **match amplification**: creating strong A→A features used by later layers  
- **pattern support**: helping the model track repeated entities, labels, or structural markers  
- **shallow copy behavior**: reinforcing identical or near-identical tokens across context  

They form the recognition backbone for mechanisms that depend on repeated elements.

---

## Attention Pattern
Characteristics:

- very strong attention to earlier copies of the same token  
- often attends to *multiple* prior occurrences, not just the first  
- can display multiple diagonal “echo lines” in heatmaps  
- may extend moderately across context depending on token frequency  

Typical pattern: **“find all earlier As when reading A”**.

---

## Typical Depth Range
Dominant in:

- [[Depth Model/Early]] (shallow matching)  
- [[Depth Model/Middle]] (strongest induction support)

These heads often precede or co-occur with Induction Heads in the same layers.

---

## Implementation & MLP Interaction
MLPs often:

- reinforce token embeddings involved in frequent matches  
- amplify the “same-token” or “identity” feature  
- create localized states used by Induction Heads  
- assist in building the A-matching circuit

**Related MLP Types:**
- [[MLP Types/Feature-Construction MLP]]
- [[MLP Types/Entity-Integration MLP]]
- [[MLP Types/Latent-Feature MLP]]

This head+MLP combination enables the A→A jumping mechanism to emerge.

---

## Associated Mechanisms
Duplicate-Token Heads contribute to:

- [[Mechanisms/Induction]] (critical input: A-match signals)  
- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Entity Tracking]] (early-stage entity re-identification)

---

## Associated Circuits
Commonly found in:

- [[Circuits/Induction Circuit]] — central to the A-match phase  
- [[Circuits/Structural Alignment Circuit]] — for repeated delimiter/marker structures  
- [[Circuits/Task-Mode Circuit]] — detecting repeated instructions or role markers  

Broader list: [[Circuits]]

---

## Behavioral Examples

**Repeated entity**
    
    Input:  "John went home. John"
    Head:   attends from second “John” → first “John”

**Repeated symbolic token**
    
    Input:  "<tag>value</tag><tag>"
    Head:   matches both occurrences of `<tag>`

**Repeated phrase anchors**
    
    Input:  "A: x   B: y   A:"
    Head:   attends to first “A”

**Repeated label pattern**
    
    Input:  "Step 1, Step 2, Step"
    Head:   attends to “Step 1” and “Step 2”

---

## Notes
- Often co-located with Induction Heads in the same layers.  
- One of the simplest yet most important pattern-recognition head types.  
- Found in nearly all transformer families.
