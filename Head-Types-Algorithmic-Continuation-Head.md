## Canonical Name
**Algorithmic-Continuation Head**  
(also: *structured-continuation head*, *rule-like continuation head*)

## Summary
An **Algorithmic-Continuation Head** extends sequences or structures according to simple, rule-like patterns.  
Unlike Local-Pattern Heads (pure recognition) or Induction Heads (A B … A → B reasoning), these heads perform **intermediate-level continuation** based on predictable patterns such as numbering, enumeration, stepwise logic, or syntactic templates.

They are a key building block for shallow reasoning behaviors and structured text generation.

---

## Functional Description
Algorithmic-Continuation Heads identify and extend patterns such as:

- numbered sequences (“1., 2., 3., …”)  
- ordered categories (“first, second, third, …”)  
- list-like structures  
- step-by-step instructions  
- arithmetic-like token patterns (“A1, A2, A3…”)  
- repeated structural frames in code or markup  

They capture **systematic continuation** that goes beyond simple mimicry but does not require semantic reasoning.

---

## Attention Pattern
These heads typically show:

- mid-range attention (not strictly t−1)  
- focus on earlier items in a structured sequence  
- attention to tokens indicating step numbers or ordering  
- weak but broad attention to structural separators (commas, bullets, numbering)  

Often more diffuse than Induction Heads, but more structured than Local-Pattern Heads.

---

## Typical Depth Range
Often active in:

- [[Depth Model/Middle]]  
- sometimes extending into [[Depth Model/Late]] when structure interacts with formatting  

They sit between shallow pattern detection and deeper reasoning heads.

---

## Implementation & MLP Interaction
MLPs supporting these heads often:

- encode ordinal or positional features (“step-ness”, “rank”)  
- produce embeddings for sequence positions  
- reinforce transitions associated with ordered categories  
- help constrain next-token categories (e.g., another number, another bullet)

**Related MLP Types:**
- [[MLP Types/Feature-Construction MLP]]
- [[MLP Types/Semantic-Transformation MLP]]
- [[MLP Types/Reasoning-Step MLP]]
- [[MLP Types/Formatting-Structure MLP]]

These features make the continuation appear “algorithmic” to the model.

---

## Associated Mechanisms
Algorithmic-Continuation Heads contribute to:

- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Induction]] (sometimes as weak supporting signals)  
- [[Mechanisms/Local Pattern Detection]] (input features)

---

## Associated Circuits
They are frequently involved in circuits for:

- [[Circuits/Output Formatting Circuit]] (structured lists, JSON, code blocks)  
- [[Circuits/Structural Alignment Circuit]]  
- procedural or stepwise circuits in Middle → Late depth

General overview:  
- [[Circuits]]

---

## Behavioral Examples

**Enumerated continuation**
    
    Input:
      1. red
      2. green
      3.
    Head: attends to “1.” and “2.” to infer another numbered entry

**Ordinal continuation**
    
    Input: "first, second, third,"
    Head: attends to “first” and “second” when generating “fourth”

**Structured template**
    
    Input:
      if (x > 0) {
        ...
      } else {
    Head: attends to the earlier `if` and braces to extend the control structure

**Instructional steps**
    
    Input:
      Step 1: Mix.
      Step 2: Pour.
      Step 3:
    Head: attends to prior “Step N” tokens

---

## Notes
- These heads are more abstract than Local-Pattern heads but not as specialized as Induction Heads.  
- They are crucial for structured text generation: lists, instructions, outlines, code blocks.  
- Strongly shaped by pretraining on predictable formats.
