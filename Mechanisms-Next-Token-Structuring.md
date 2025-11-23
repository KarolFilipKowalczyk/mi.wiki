## Summary
**Next-Token Structuring** is a mechanism where the model shapes the set of *plausible next tokens* by enforcing structural, grammatical, or contextual constraints before prediction.  
Unlike Pattern Completion (which extends a visible pattern), Next-Token Structuring determines *what is allowed or expected* next, creating a constrained “template” for the next-token distribution.

---

## Functional Description
The mechanism formalizes the model’s ability to:
- narrow the logits to tokens compatible with grammar or syntax  
- enforce formatting expectations (lists, indentation, punctuation, brackets)  
- maintain contextually appropriate continuation (e.g., question → answer, JSON → key or value)  
- preserve discourse structure (dialogue turn-taking, headings, enumerations)

It provides **structural priors** that shape predictions even before semantic mechanisms (e.g., knowledge retrieval) act.

---

## Implementation Signals

### Attention
- attends to structural cues in nearby context  
- emphasizes delimiters, punctuation, list markers, or indentation tokens  
- may focus on sentence starts, section markers, or special tokens

### MLPs
- compute latent “next-token categories” (e.g., must-close bracket, must-open list item)  
- push logits toward allowed formats  
- suppress incompatible token classes

### Depth
Typically appears across **Middle → Late** layers where structural decisions are integrated.  
See: [[Depth Model/Middle]] and [[Depth Model/Late]]

---

## Evidence
Observed via:
- activation patching showing structural constraint signals  
- logit lens inspection revealing category-shaped next-token distributions  
- ablations disrupting schema consistency (e.g., broken JSON)  
- SAE features representing formatting or grammatical expectations

More detail in:
- [[Multi-Layer Processing]]

---

## Related Mechanisms
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Induction]]  
- [[Mechanisms/Output Schema Enforcement]] (related but stronger)

---

## Associated Head Types
- [[Head Types/Delimiter Head]]  
- [[Head Types/Boundary Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/Algorithmic-Continuation Head]] (when structuring involves predictable format)

---

## Associated MLP Types
MLP types that enforce or shape structural next-token expectations:

- [[MLP Types/Formatting-Structure MLP]] (creates and reinforces formatting templates such as lists, brackets, or JSON schemas)  
- [[MLP Types/Context-Selection MLP]] (selects which structural mode—list, dialogue, JSON—should constrain the next token)  
- [[MLP Types/Routing-Control MLP]] (directs the model into the correct structural pathway based on preceding context)  
- [[MLP Types/Boundary-Signal MLP]] (amplifies punctuation, delimiter, and structural boundary cues that constrain next-token choices)  
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes structured outputs and prevents drift from expected token categories)

Together, these MLPs define the latent constraints and structural expectations that shape the model’s next-token distribution.

---

## Associated Circuits
Commonly participates in:
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Structural Alignment Circuit]]  
- [[Circuits/Task-Mode Circuit]] (when structuring depends on task context)

General overview:
- [[Circuits]]

---

## Examples

**Structural expectation**
    
    Input: "{"
    Model: strongly expects: "\"key\":"

**Sentence continuation**
    
    Input: "Because it rained,"
    Model: expects a clause beginning with “we / they / the”

**List or enumeration**
    
    Input:
      - item 1
      - item 2
    Model: prepares logits for another list item token "-"

**Dialogue continuation**
    
    Input: "User: Hello\nAssistant:"
    Model: prepares logits consistent with an assistant response

---

## Open Questions
- How Next-Token Structuring interacts with Late-layer formatting heads  
- Whether structuring mechanisms evolve with larger models  
- To what degree structuring is learned from syntax vs. from general predictive pressure
