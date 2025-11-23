## Canonical Name
**Skip-Trigram Head**  
(also: *skip-gram head*, *n-skip head*, *spaced-pattern head*)

## Summary
A **Skip-Trigram Head** attends to tokens that form a *spaced pattern* with the current position, such as every second or third token.  
These heads detect token sequences with regular gaps (A _ B _ C), enabling the model to learn rhythmic, periodic, or alternating patterns.

They sit between Local-Pattern Heads and more abstract continuation heads.

---

## Functional Description
Skip-Trigram Heads identify patterns like:

- alternating sequences (“A B A B …”)  
- rhythmic spacing (“yes , yes , yes”)  
- spaced list items  
- poetic or stylistic cadence  
- step-like code or markup structures (e.g., `<li> ... <li>`)  

They are especially helpful when the relevant previous token is *not adjacent*, but still within short to medium range.

These heads provide spaced pattern cues used by other mechanisms.

---

## Attention Pattern
Typical behavior includes:

- attention jumps by 2–4 tokens back  
- multiple diagonal lines in attention maps, offset by constant spacing  
- moderate focus on tokens that match a positional rhythm  
- low or no attention to the immediately previous token  

This pattern is the diagnostic signature of Skip-Trigram Heads.

---

## Typical Depth Range
Most commonly appear in:

- [[Depth Model/Early]] (surface rhythmic patterns)  
- [[Depth Model/Middle]] (algorithmic / structural skip-patterns)

They are rare in Late and Final layers.

---

## Implementation & MLP Interaction
MLPs interacting with Skip-Trigram Heads often:

- encode spacing or rhythmic features  
- capture latent offset patterns (e.g., “every other item”)  
- reinforce structural alternation or cadence  
- assist in distinguishing near-match vs. skip-match patterns  

**Related MLP Types:**
- [[MLP Types/Lexical-Feature MLP]]
- [[MLP Types/Feature-Construction MLP]]
- [[MLP Types/Latent-Feature MLP]]
- [[MLP Types/Representation-Compression MLP]]

These contribute to more abstract pattern-recognition mechanisms.

---

## Associated Mechanisms
Skip-Trigram Heads support:

- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Induction]] (occasionally, via multi-hop matching)  
- [[Mechanisms/Next-Token Structuring]]  

---

## Associated Circuits
They appear in early stages of circuits involving:

- [[Circuits/Structural Alignment Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- rhythmic or alternating continuation circuits in Mid-depth  

Full list:  
- [[Circuits]]

---

## Behavioral Examples

**Alternating pattern**
    
    Input: "A B A B A"
    Head:  attends from last “A” → earlier alternating “A” tokens

**Rhythmic skip pattern**
    
    Input: "tick ... tick ... tick"
    Head:  attends to earlier “tick” tokens at regular distance

**Spaced markup pattern**
    
    Input:
      <li>a</li>
      <li>b</li>
      <li>
    Head:  attends to earlier `<li>` tags spaced by similar markup structure

**Skipped list pattern**
    
    Input:
      - a
      x
      - b
      x
      -
    Head:  matches earlier “-” tokens, skipping one line each time

---

## Notes
- Skip-pattern behavior is surprisingly common in mid-sized models.  
- Helps bootstrap Induction when repeated patterns are not adjacent.  
- May contribute to stylistic or rhythmic text generation.
