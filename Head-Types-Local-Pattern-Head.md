## Canonical Name
**Local-Pattern Head**  
(also: *n-gram head*, *micro-pattern head*, *short-range pattern head*)

## Summary
A **Local-Pattern Head** attends to a small window of nearby tokens (typically 1–5 positions back) to detect short, repeated, or structurally meaningful patterns.  
Its job is *recognition*, not continuation: identifying token-level motifs that other mechanisms (Pattern Completion, Induction) build upon.

Local-Pattern Heads are among the earliest and most consistent attention head types across models.

---

## Functional Description
These heads detect:
- repeated micro-patterns (“ha ha ha”)  
- delimiter-driven structures (“- item”, `<tag>`)  
- common n-gram or subword sequences  
- shallow stylistic fragments  
- local syntactic cues (“of the”, “and the”, “he is”)  

They provide the *input features* higher-level mechanisms rely on.

---

## Attention Pattern
Local-Pattern Heads show:
- diagonal attention, often softer than Previous-Token Heads  
- attention spread over *multiple* recent tokens (1–5 positions)  
- preference for tokens that share structure, casing, punctuation, or rhythm  

More diffuse than strict t−1 heads, but still highly local.

---

## Typical Depth Range
Most commonly found in:

- [[Depth Model/Early]]  
- [[Depth Model/Middle]]

They are part of the earliest functional scaffolding of transformer computation.

---

## Implementation & MLP Interaction
MLPs often:
- encode n-gram or delimiter features  
- produce early structural embeddings  
- reinforce adjacency pattern detection  
- supply shape cues to mid-depth mechanisms  

**Related MLP Types:**
- [[MLP Types/Lexical-Feature MLP]]
- [[MLP Types/Feature-Construction MLP]]
- [[MLP Types/Boundary-Signal MLP]]
- [[MLP Types/Representation-Compression MLP]]

These MLP interactions help the head contribute to combined mechanisms.

---

## Associated Mechanisms
Local-Pattern Heads support or enable:

- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Induction]] (setup cues)  
- [[Mechanisms/Next-Token Structuring]]

---

## Associated Circuits
They appear early in circuits that depend on structural or repeated cues:

- [[Circuits/Induction Circuit]]  
- [[Circuits/Structural Alignment Circuit]]  
- [[Circuits/Output Formatting Circuit]]  

Always in the **setup** or **input-signal** portion of a circuit, never the final stage.

More circuits:  
- [[Circuits]]

---

## Behavioral Examples

**Detecting repetition**
    
    Input: "ha ha ha"
    Head:  attends to all previous "ha" tokens

**Detecting list patterns**
    
    Input:
      - item
    Head:  highlights the dash and whitespace structure

**Detecting n-grams**
    
    Input: "of the house"
    Head:  attends strongly to "of" and "the"

**Detecting structural tokens**
    
    Input: "<tag>value</tag>"
    Head:  picks up the angled brackets as repeated structural cues

---

## Notes
- Present in nearly all transformer models, even very small ones.  
- Provide essential signals for mechanisms that require pattern similarity.  
- Often co-occur with Previous-Token Heads in early layers.
