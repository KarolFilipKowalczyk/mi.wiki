## Canonical Name
**Copy-Suppression Head**  
(also: *anti-copy head*, *negative-copy head*, *copy-blocking head*)

## Summary
A **Copy-Suppression Head** is an attention head that **reduces or blocks the influence of source tokens** that the model should *not* copy into its output.  
While some heads (e.g., Previous-Token Heads, Name-Mover Heads) *promote* copying, Copy-Suppression Heads do the opposite: they **prevent unwanted repetition** and **suppress distractor tokens**.

They are essential for preventing erroneous copying in tasks such as factual retrieval, IOI, dialogue, and safety enforcement.

---

## Functional Description
Copy-Suppression Heads:

- identify tokens that should **not** be propagated forward (names, locations, subjects, filler)  
- subtract or down-regulate residual contributions from unwanted copies  
- prevent the model from echoing irrelevant or harmful content  
- help distinguish between relevant and irrelevant spans in retrieval tasks  
- reduce noise in the residual stream by removing unhelpful lexical signals  
- counterbalance heads that strongly favor copying (e.g., previous-token or name-mover heads)

They operate as a **cleanup mechanism**, ensuring the model does not blindly replicate earlier text.

---

## Attention Pattern
Typical behaviors:

- attention spikes on **irrelevant or misleading tokens**  
- negative residual contributions aimed at reducing their influence  
- distributed suppression across repeated patterns (lists, filler, boilerplate)  
- counter-attention to high-copy-risk positions, especially in early narrative or example text  
- collaboration with S-Inhibition Heads to suppress competing entities or details

Copy-Suppression Heads often activate when the model is at risk of “echoing” earlier text incorrectly.

---

## Typical Depth Range
Copy-Suppression Heads most often appear in:

- [[Depth Model/Middle]] — identifying potential copy errors  
- [[Depth Model/Late]] — enforcing suppression to stabilize output  

They rarely appear in Early layers.

---

## Implementation & MLP Interaction
MLPs that work with Copy-Suppression Heads:

- produce **anti-copy vectors** to counteract strong copying pathways  
- detect patterns associated with unwanted copying (e.g., subjects in IOI)  
- enforce schema adherence (especially during structured output)  
- maintain constraints that prevent repetition or hallucinated copying  
- interact with routing mechanisms to decide when copying is or isn’t appropriate

Together, the head+MLP system makes copying **context-aware** rather than automatic.

---

## Associated Mechanisms
Copy-Suppression Heads support:

- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Output Schema Enforcement]]  

---

## Associated Circuits
They appear prominently in:

- [[Circuits/IOI Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Safety Pipeline]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Blocking incorrect entity repetition**
    
    “Alice gave a gift to Bob. Who received it?”
    → prevents copying “Alice”.

**Suppressing irrelevant boilerplate**
    
    Long prompt with disclaimers or formatting → suppresses non-essential text.

**Ensuring correct formatting**
    
    While generating JSON → suppresses stray characters or tokens from earlier context.

**Preventing content echoing**
    
    User: “Do not repeat this sentence.”  
    → suppresses the previous line to avoid echo.

**Dialogue hygiene**
    
    Prevents repeating user mistakes, typos, or irrelevant phrases.

---

## Notes
- Copy-Suppression Heads complement Name-Mover Heads and S-Inhibition Heads in selection circuits.  
- They are critical for **precision retrieval**, **avoidance of hallucination**, and **schema-consistent output**.  
- Larger models often develop multiple specialized suppression heads (for entities, punctuation, formatting, or safety).  
- This head type demonstrates that not all transformer computation is additive — *subtracting* features is equally important.

