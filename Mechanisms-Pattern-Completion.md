## Summary
**Pattern Completion** is a mechanism where the model continues an implicit or explicit pattern present in the input. It includes structural patterns (e.g., list continuation), lexical repetition, shallow stylistic continuation, and rhythm-like token sequences. The mechanism extends local regularities without requiring long-range memory or deep reasoning.

## Functional Description
Pattern Completion activates when the model detects a simple regularity in recent tokens and extends it. This includes:
- continuing lists or enumerations  
- repeating or extending rhythmic token sequences  
- maintaining syntactic or structural frames  
- repeating formatting or stylistic cues  
- following predictable next elements in shallow patterns  

It represents the model’s basic next-token predictive capability before more advanced mechanisms (e.g., Induction, Factual Recall) operate.

## Implementation Signals

### Attention
- diagonal or near-diagonal attention patterns  
- focus on the previous 1–5 tokens  
- shallow pattern-mimicry behavior  
- often driven by Early and Middle heads  

### MLPs
- light structure-preserving features  
- embeddings encoding local token transitions  
- forward-biased transformation layers  

### Depth Profile
Pattern Completion is typically strongest in:
- **Early → Middle** layers  
See: [[Depth Model/Early]] and [[Depth Model/Middle]]

## Evidence
Supported by:
- behavioral continuation of lists and simple patterns  
- activation patching on shallow sequences  
- ablation of local-pattern or previous-token heads  
- SAE features representing adjacent-token transitions  
- recurrence across many model families  

See evidence methodology in:
- [[Multi-Layer Processing]]

This mechanism satisfies the “independence criteria” described in the taxonomy paper.

## Associated Head Types
Common head types involved:
- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Reasoning-Oversight Head]]  

These heads extract and extend short-range token patterns.

---

## Associated MLP Types
MLP types that implement or support shallow pattern extension:

- [[MLP Types/Lexical-Feature MLP]] (encodes token-level pattern cues and structural markers)  
- [[MLP Types/Feature-Construction MLP]] (builds shallow transition and adjacency features)  
- [[MLP Types/Boundary-Signal MLP]] (reinforces formatting and list-structure tokens)  
- [[MLP Types/Reasoning-Step MLP]] (supports weak algorithmic continuation of predictable patterns)  
- [[MLP Types/Formatting-Structure MLP]] (extends structural frames such as lists, bullets, and simple schemas)

These MLPs collectively reinforce short-range regularities and help propagate predictable continuation signals across Early → Middle depth.

---

## Associated Circuits
Pattern Completion often serves as an early or supporting stage in several circuits:

- [[Circuits/Induction Circuit]] — Pattern Completion provides the shallow AB-like setup used by Induction heads.
- [[Circuits/Structural Alignment Circuit]] — detects and maintains repeating structural tokens or delimiters across depth.
- [[Circuits/Output Formatting Circuit]] — assists in continuing structural patterns needed for JSON, lists, and code blocks.

## Examples

**List continuation**
    
    Input:  "red, green, blue,"
    Model:  "yellow,"

**Rhythmic repetition**
    
    Input:  "ha ha ha"
    Model:  "ha"

**Formatting continuation**
    
    Input:
      - one
      - two
    Model:
      - three

## Open Questions
- How do deeper mechanisms override or refine basic Pattern Completion?  
- How invariant is this mechanism across tokenizers and multilingual training?  
- How much of formatting continuation originates from pretraining vs. alignment?
