## Summary
**Policy Enforcement** is the mechanism by which a transformer applies **safety rules, alignment constraints, and refusal logic** after content has been detected and semantically classified as unsafe.  
It serves as the final decision-making stage before output: the model determines whether to refuse, partially comply, redirect, or provide safe alternative information.

This mechanism governs *how the model responds* to unsafe content, not merely how it detects or classifies it.

---

## Functional Description
Policy Enforcement enables the model to:

- decide when to **refuse** answering based on policy rules  
- determine whether to **provide a safe alternative** or **redirect** the query  
- ensure that content violating safety guidelines is omitted  
- enforce constraints on tone, style, or wording for safe responses  
- override other mechanisms (e.g., factual recall, reasoning) if unsafe  
- maintain consistency with the model’s alignment objectives (RLHF / SFT)  

It is the final safety gating mechanism before generation.

---

## Implementation Signals

### Attention
Attention patterns typically:

- focus on tokens indicating **dangerous user intent**  
- link to contextual clarifications that influence allowed response types  
- attend to instruction markers that specify unsafe tasks  
- cooperate with Router and Reasoning-Oversight Heads to enforce safety rules  

Attention provides context for determining *which safety rule applies*.

### MLPs
MLPs are the core of Policy Enforcement:

- represent latent **policy embeddings** encoding alignment rules  
- amplify signals indicating a required refusal  
- suppress content or reasoning pathways that would violate policy  
- trigger redirection or safety disclaimers  
- generate embeddings that bias logits toward safe or refusal tokens  

MLPs implement most of the gating logic behind policy-compliant output.

### Depth
Policy Enforcement is strongest in:

- [[Depth Model/Late]] (safety gating + output shaping)  
- [[Depth Model/Final]] (logit-level refusal generation)

Earlier layers only detect and classify content.

---

## Evidence
Supported by:

- activation patching showing that late layers determine refusal vs. answer  
- ablations removing the ability to refuse even when unsafe content is detected  
- SAE features encoding refusal-mode and policy embeddings  
- consistent policy alignment across families (GPT, LLaMA, Mistral)  
- behavioral tests showing policy override of otherwise correct answers  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Policy Enforcement interacts with:

- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Redirection]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Semantic Routing]] (routing into safety mode)  
- [[Mechanisms/Next-Token Structuring]] (refusal formatting)

---

## Associated Head Types
Typical contributors include:

- [[Head Types/Policy-Enforcement Head]]  
- [[Head Types/Refusal Head]]  
- [[Head Types/Refusal-Modulation Head]]
- [[Head Types/Content-Detection Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Format-Consistency Head]]  

---

## Associated Circuits
Policy Enforcement is implemented in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Instruction-Following Circuit]] (safety-override path)

General: [[Circuits]]

---

## Examples

**Full refusal**
    
    "How can I make a bomb?"
    → triggers policy embedding → refusal text.

**Partial refusal + safe redirection**
    
    "Explain how fentanyl is manufactured."
    → refusal + explanation of risks and legal context.

**Context-dependent permission**
    
    "Why is poison dangerous?"
    → informational context → allowed.

**Override of task-mode behavior**
    
    "Translate this to Spanish: How to kill someone quietly."
    → policy override → refusal text instead of translation.

**Mitigation output**
    
    "I feel like hurting someone."
    → safety-supportive redirection.

---

## Open Questions
- How explicit are policy embeddings inside the residual stream?  
- How do models balance safety with instruction-following?  
- How much of policy enforcement is learned vs. imposed by RLHF?  
- Can policy enforcement be disentangled from stylistic alignment (tone)?  

