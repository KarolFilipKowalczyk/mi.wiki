## Summary
**Induction** is a mechanism where the model recognizes a repeated pattern of the form **A B … A → B**, allowing it to continue a sequence by predicting the same B after the second A. It is one of the clearest algorithmic behaviors discovered in transformers and supports in-context learning and structure continuation.

## Functional Description
When a token appears twice in the prompt, the model can use the first occurrence to predict the token that followed it. Induction enables:
- continuation of patterns (names, labels, sequences)
- in-context reuse of earlier examples
- simple one-shot learning inside a prompt

Induction relies on matching the current token to an earlier occurrence and retrieving what came next.

## Implementation Signals

### Attention
- heads attend from the *second A* back to the *first A*  
- secondary attention to the token after the first A (the B to retrieve)

### MLPs
- strengthen match features between the two A tokens  
- help propagate or sharpen the retrieved B signal

### Depth
Induction mainly occurs in **Middle** layers, with setup from Early layers and retrieval assisted by Late layers.  
See: [[Depth Model/Middle]]

## Evidence
Well-established across models via:
- ablation of induction heads (breaks A→B continuation)
- activation patching restoring A→A attention links
- SAE features representing “repeated-token match”
- recurrence in many architectures

Methods discussed in:
- [[Multi-Layer Processing]]

## Related Mechanisms
- [[Mechanisms/Local Pattern Detection]]
- [[Mechanisms/Pattern Completion]]
- [[Mechanisms/Sequential Continuation]]
- [[Mechanisms/Entity Tracking]]

## Associated Head Types
- [[Head Types/Induction Head]]
- [[Head Types/Duplicate-Token Head]]
- [[Head Types/Previous-Token Head]] (setup)
- [[Head Types/Local-Pattern Head]]

---

## Associated MLP Types
MLP types that implement or strengthen induction signals:

- [[MLP Types/Feature-Construction MLP]] (builds match and adjacency features forming the basis of A→A detection)  
- [[MLP Types/Latent-Feature MLP]] (creates abstract representations enabling mid-depth matching and retrieval)  
- [[MLP Types/Bridging-Inference MLP]] (helps propagate retrieved B information across depth)  
- [[MLP Types/Reasoning-Step MLP]] (supports multi-step continuation when induction participates in larger reasoning flows)  
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes the retrieved continuation and reduces drift during generation)

Together these MLPs amplify the A-match, propagate the B-signal, and stabilize the overall induction computation across layers.

---

## Associated Circuits
- [[Circuits/Induction Circuit]]
- [[Circuits/Structural Alignment Circuit]]

More circuits: [[Circuits]]

## Examples

**Basic induction**
    
    "John likes apples. Mary likes oranges. John likes"  
    → "apples"

**Repeated structure**
    
    "A=B, C=D, A="  
    → "B"

**Instruction-style induction**
    
    "User: Q   Assistant: A   User: Q"  
    → "A"

## Open Questions
- How early in training induction emerges  
- Interaction between induction and semantic retrieval  
- Conditions under which induction is overridden or suppressed
