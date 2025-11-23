## Summary
**Logical Inference** is the mechanism by which a transformer applies **formal or quasi-formal logical relationships** to derive conclusions from premises.  
It includes operations such as implication chaining, conjunction/disjunction reasoning, negation handling, conditional evaluation, and basic rule-following.

Logical Inference contributes to both internal reasoning and external chain-of-thought generation, but is distinct from Multi-Step Inference (multi-hop reasoning) and Pattern Completion (surface predictability).

---

## Functional Description
Logical Inference enables the model to:

- combine logical premises (“If A then B”)  
- evaluate consequences (“Given B and if B then C…”)  
- maintain consistency across logical structures  
- apply transformations like AND, OR, NOT, XOR, conditional reasoning  
- resolve rule-based structures (“All X are Y; Z is X; therefore Z is Y”)  
- generalize reasoning patterns across domains (math, science, daily logic)

This mechanism allows the model to treat logic-like text with internal structure rather than solely surface associations.

---

## Implementation Signals

### Attention
Logical Inference attention typically:

- links conditional tokens (“if”, “then”, “therefore”, “because”)  
- connects antecedents to consequents  
- attends across premise→conclusion pairs  
- highlights logical operator tokens (and/or/not)  
- integrates distributed logical clues across the prompt  

It forms the “pathway” for combining logical statements.

### MLPs
MLPs play a core role by:

- encoding transformations corresponding to logical relations  
- maintaining state about the truth or activation of intermediate conclusions  
- encoding structured representations of logical dependencies  
- suppressing contradictory or invalid continuations  
- injecting derived logical states into later layers  

MLPs often encode logical computation implicitly.

### Depth
Logical Inference emerges strongly in:

- [[Depth Model/Middle]] (logical composition and chaining)  
- [[Depth Model/Late]] (refinement or externalization of the logical outcome)

Early layers only detect connective tokens.

---

## Evidence
Logical Inference is supported by:

- activation patching showing restoration of correct logical chains  
- ablations removing ability to complete logical implication  
- SAE features encoding conditional or boolean operator semantics  
- consistent behavior on logical datasets (BoolQ, LogicPuzzles, synthetic tasks)  
- multi-layer progression visible in tracing experiments  

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Logical Inference interacts with:

- [[Mechanisms/Multi-Step Inference]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Pattern Completion]] (weak shallow-logical patterns)
- [[Mechanisms/Counterfactual Reasoning]]

---

## Associated Head Types
Heads commonly contributing to Logical Inference:

- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Global-Attention Head]]

---

## Associated Circuits
Logical Inference plays a major role in:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Chain-of-Thought Circuit]]  
- inference-heavy QA or stepwise reasoning circuits

General reference: [[Circuits]]

---

## Examples

**Implication chaining**
    
    Premises: A → B, B → C  
    Query: Does A imply C?  
    → Model links premises and derives C.

**Boolean reasoning**
    
    "It is true that X and Y. Therefore X is"
    → “true”

**Conditional evaluation**
    
    "If the switch is on, the light turns on. The switch is on."
    → “The light turns on.”

**Rule-based logic**
    
    “All mammals are warm-blooded. A whale is a mammal.”
    → “A whale is warm-blooded.”

---

## Open Questions
- How explicit are logical operators in the residual stream?  
- To what extent do models generalize logic beyond training distribution?  
- How does logical inference degrade with increasing distractors?  
- How much logical ability arises from pattern matching vs. genuine inference?

