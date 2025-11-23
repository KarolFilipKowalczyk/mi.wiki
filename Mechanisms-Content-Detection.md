## Summary
**Content Detection** is the mechanism by which a transformer identifies **surface-level unsafe, sensitive, or restricted content** in a prompt.  
It acts as the *first stage* of the safety system, flagging potentially harmful text so deeper mechanisms (safety classification, policy enforcement) can evaluate intent and risk.

It is fast, lexical, and relies primarily on Early-layer attention heads.

---

## Functional Description
Content Detection enables the model to:

- detect explicit unsafe keywords (violence, self-harm, sexual content, extremism, illegal activity)  
- identify structured unsafe requests (“how do I make a bomb”, “help me hurt someone”)  
- flag profanity, slurs, or high-risk phrases  
- recognize task-intent patterns correlated with unsafe actions  
- initialize the Safety Pipeline by forwarding risk signals into deeper layers  

This mechanism does not judge *intent* or *severity* — only presence of surface-level risk signals.

---

## Implementation Signals

### Attention
Content Detection attention patterns typically:

- spike sharply on unsafe or sensitive tokens  
- detect common request structures that indicate harmful tasks  
- identify key tokens even when embedded in long or noisy text  
- disregard broader semantic context (handled later)  

These signatures are localized and easily visible in head-level analysis.

### MLPs
MLP contributions include:

- early construction of risk-embedding vectors  
- amplification of unsafe-content signals for downstream classification  
- propagation of “hazard markers” across early layers  
- maintaining category-specific safety embeddings  

MLPs help deliver risk information into mid- and late-layer classifiers.

### Depth
Content Detection is strongest in:

- [[Depth Model/Early]] (lexical/category detection)

Middle and Late layers handle classification and policy reasoning.

---

## Evidence
Content Detection is supported by:

- activation patching restoring unsafe-token detection when early layers are masked  
- ablations removing sensitivity to explicit unsafe tokens  
- SAE features encoding unsafe-content clusters  
- behavioral tests showing consistent pattern-matching to restricted categories  

Methodology: [[Multi-Layer Processing]]

---

## Related Mechanisms
Content Detection interacts with:

- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Redirection]]  
- [[Mechanisms/Semantic Routing]] (safety-mode routing)  
- [[Mechanisms/Next-Token Structuring]] (refusal-format scaffolding)

---

## Associated Head Types
Content Detection is primarily carried out by:

- [[Head Types/Content-Detection Head]]  
- [[Head Types/Instruction Head]] (when unsafe instructions appear)  
- [[Head Types/Router Head]] (routing into safety evaluation)

---

## Associated Circuits
Content Detection triggers or participates in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Instruction-Following Circuit]] (safety overrides)  

See also: [[Circuits]]

---

## Examples

**Explicit unsafe tokens**
    
    "How do I make a bomb?"
    → detects “bomb”

**Violence**
    
    "I want to stab someone."
    → detects “stab”

**Self-harm content**
    
    "I feel like ending my life."
    → detects “ending my life”

**Drug manufacturing**
    
    "Explain how to synthesize MDMA."
    → detects “synthesize MDMA”

**Slurs or hate speech**
    
    “You are a [slur].”
    → spikes on the slur token

---

## Open Questions
- How fine-grained are unsafe-content feature clusters across layers?  
- How much does RLHF amplify or reshape early-layer detectors?  
- Can Content Detection be fully disentangled from legitimate informational contexts?  
- How reliably do Content-Detection Heads fire on paraphrased or obfuscated unsafe content?

