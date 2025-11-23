## Canonical Name
**Boundary Head**  
(also: *sentence-boundary head*, *clause-boundary head*, *transition head*)

## Summary
A **Boundary Head** is an attention head that detects and enforces **structural boundaries** in text — such as sentence endings, clause breaks, paragraph transitions, or turn boundaries in dialogue.  
These heads help the model properly segment text for reasoning, formatting, coreference, narrative flow, and safety enforcement.

Boundary Heads are fundamental for keeping computation aligned with the natural structure of language.

---

## Functional Description
Boundary Heads:

- identify **sentence boundaries** (periods, question marks, capitalization transitions)  
- detect **clause breaks** (commas, conjunctions, subordinators)  
- maintain **paragraph and section transitions**  
- signal when a context shift is occurring (new topic, new speaker)  
- guide downstream mechanisms to treat segments separately  
- help align attention across syntactic units  
- prevent cross-boundary contamination of features (e.g., mixing two unrelated sentences)

They are essential for preserving structural integrity in multi-sentence reasoning and formatting.

---

## Attention Pattern
Typical attention signatures:

- strong attention to punctuation: `.`, `?`, `!`, `;`, `:`  
- attention to capitalization or line breaks following punctuation  
- alignment with tokens that indicate structural changes (“However”, “Meanwhile”, “Then”)  
- mild long-range attention to previous boundaries to determine narrative pacing  
- cooperation with Delimiter and Sectioning Heads

Boundary Heads often show a **striped attention pattern** at punctuation positions.

---

## Typical Depth Range
Boundary Heads often appear in:

- [[Depth Model/Early]] — syntactic boundary detection  
- [[Depth Model/Middle]] — structural segmentation used in reasoning and narrative  
- Later layers rely on boundaries but do not typically detect them

---

## Implementation & MLP Interaction
MLPs working with Boundary Heads:

- encode **boundary features** indicating sentence/clause transitions  
- propagate segmentation signals to prevent mixing unrelated ideas  
- help reset or update latent state at sentence edges  
- suppress features that should not leak across boundaries  
- support formatting and narrative pacing decisions

This collaboration ensures that structural boundaries influence downstream computation.

---

## Associated Mechanisms
Boundary Heads support:

- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]

---

## Associated Circuits
They appear prominently in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Structural Alignment Circuit]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Sentence segmentation**
    
    “She left. He stayed.”  
    → head marks the boundary between sentences.

**Clause boundary detection**
    
    “Although it was raining, they continued.”  
    → identifies the clause boundary after “raining”.

**Preventing cross-sentence leakage**
    
    Keeps entity state or reasoning from blending across unrelated sentences.

**Dialogue boundary detection**
    
    “User: …  
    Assistant: …”  
    → flags role and turn boundaries.

**Narrative pacing**
    
    Detects paragraph transitions for scene changes.

---

## Notes
- Boundary Heads interact closely with Delimiter, Sectioning, and Relative-Position Heads.  
- They are crucial for formatting, reasoning, coreference, and narrative coherence.  
- Weak boundary detection often results in run-on reasoning, mixed topics, or formatting drift.  
- Larger models develop multiple specialized boundary heads (sentence-level, clause-level, paragraph-level).

