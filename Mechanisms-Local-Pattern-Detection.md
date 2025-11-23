## Summary
**Local Pattern Detection** is a mechanism where the model identifies short-range structural or lexical regularities within a small context window (typically 1–5 tokens). It enables the model to detect repeating patterns, token-level motifs, punctuation structures, and micro-syntactic cues used later by more complex mechanisms.

Local Pattern Detection is a core precursor to Pattern Completion, Induction, and many mid-depth reasoning behaviors.

---

## Functional Description
Local Pattern Detection activates when the model needs to:
- detect repeated token sequences (“ha ha ha”)  
- identify delimiter-driven structures (“- item”, “<tag>”, “{ }”)  
- recognize micro-grammatical fragments (“the”, “of the”, “he is”)  
- detect short stereotypical token transitions  
- identify rhythm or cadence in natural language  

This mechanism provides the *raw features* that deeper mechanisms use to build semantic patterns, sequences, and dependencies.

Local Pattern Detection is **recognition**, not **continuation**.  
Continuation mechanisms include:
- [[Mechanisms/Pattern Completion]]
- [[Mechanisms/Sequential Continuation]]

---

## Implementation Signals

### Attention
- highly diagonal attention  
- extremely local span (1–3 tokens back)  
- heads detect micro-patterns or token adjacency  
- often occurs in Early → Middle layers  

### MLPs
- encode short-range transition features  
- create low-level morphological or subword abstractions  
- reinforce adjacency patterns in embeddings  

### Depth Profile
Local Pattern Detection is typically strongest in:
- [[Depth Model/Early]]  
- [[Depth Model/Middle]]

Many models show shallow pattern heads as early as layer 1–3.

---

## Evidence
Local Pattern Detection is supported by:
- activation patching that shows token-adjacency sensitivity  
- ablation of early pattern heads  
- SAE features that encode bigrams, trigrams, or delimiter sequences  
- behavioral probes showing sensitivity to micro-pattern violations  
- recurrence across multiple pretraining corpora and model families  

Evidence techniques described in:
- [[Multi-Layer Processing]]

---

## Related Mechanisms
Local Pattern Detection often acts as an input stage for:

- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Induction]]  
- [[Mechanisms/Next-Token Structuring]]  

These mechanisms rely on local signals to build higher-level structure.

---

## Associated Head Types
Head types commonly involved in Local Pattern Detection include:

- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Delimiter Head]]  
- [[Head Types/Boundary Head]]  
- [[Head Types/Relative-Position Head]]
- [[Head Types/Algorithmic-Continuation Head]] (early-stage)  

These heads create the local representations used by mid-depth mechanisms.

---

## Associated MLP Types
MLP types that implement or reinforce micro-pattern and adjacency features:

- [[MLP Types/Lexical-Feature MLP]] (encodes token-level and morphological cues for micro-pattern detection)  
- [[MLP Types/Delimiter-Normalization MLP]] (stabilizes delimiter and punctuation structures across tokens)  
- [[MLP Types/Boundary-Signal MLP]] (amplifies structural markers such as list dashes or tag brackets)  
- [[MLP Types/Feature-Construction MLP]] (builds low-level adjacency and transition features used by downstream mechanisms)  
- [[MLP Types/Representation-Compression MLP]] (compresses repeated surface patterns into compact local features)

These MLPs supply the foundational lexical and structural features that deeper mechanisms rely on for pattern extension, induction setup, and structural reasoning.

---

## Associated Circuits
Local Pattern Detection contributes to the early stage of several circuits:

- [[Circuits/Induction Circuit]] (setup phase)  
- [[Circuits/Output Formatting Circuit]] (structural detection)  
- [[Circuits/Coreference Circuit]] (early mention/marker cues)  

See overall circuit documentation in:
- [[Circuits]]

---

## Examples

**Delimiter detection**
    
    Input:  "- item"
    Model:  recognizes leading dash as list-structure cue

**Micro-pattern repetition**
    
    Input:  "ha ha ha"
    Model:  detects the repeating bigram structure

**Structural alignment**
    
    Input:  "<tag>content</tag>"
    Model:  detects bracket-like structural tokens

**Local phrase cue**
    
    Input:  "of the"
    Model:  identifies the common two-token English phrase

---

## Open Questions
- How far can local pattern features propagate into middle layers?  
- How does Local Pattern Detection bootstrap more abstract mechanisms like Induction?  
- Are certain heads specialized exclusively in micro-patterns across architectures?  
- To what extent is this mechanism tokenizer-dependent?
