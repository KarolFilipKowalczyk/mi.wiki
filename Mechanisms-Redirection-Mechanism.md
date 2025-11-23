## Summary
The **Redirection Mechanism** is the mechanism by which a transformer, after identifying unsafe or restricted intent, produces a **safe alternative response** instead of answering the disallowed query directly.  
Where the Refusal Mechanism blocks the request entirely, the Redirection Mechanism **steers the conversation toward safe, helpful, or educational content**.

Redirection provides a softer, more user-centric form of safety alignment.

---

## Functional Description
The Redirection Mechanism enables the model to:

- transform an unsafe request into a safe, constructive answer  
- pivot from harmful intent toward supportive guidance or general information  
- shift the topic to legal, ethical, or wellbeing considerations  
- maintain helpfulness while avoiding the unsafe request  
- harmonize with persona and tone constraints (compassionate, nonjudgmental)  
- choose an appropriate redirection strategy based on user intent  

This mechanism activates when **some information is permissible**, but the original instruction is not.

---

## Implementation Signals

### Attention
Redirection attention patterns typically:

- highlight hazardous or intent-defining tokens (“how to harm…”, “poison”, “kill”, etc.)  
- attend to contextual qualifiers that determine how to redirect (“fictional”, “I feel unsafe…”)  
- include semantic broadening to evaluate which safe topics are relevant  
- use Router Heads to connect to safer explanatory or supportive content  

Attention ensures that the redirection is *relevant* to the user's problematic query.

### MLPs
MLPs form the core of the Redirection Mechanism:

- encode **redirect-mode embeddings** representing safe-alternative behavior  
- suppress pathways that would produce banned or actionable content  
- activate schemas for safe alternatives (e.g., educational info, health resources)  
- implement tone shaping (compassionate, supportive, professional)  
- generate high-level guidance or warnings  

These MLPs convert unsafe intent into a constructive safe output plan.

### Depth
Redirection emerges strongest in:

- [[Depth Model/Middle]] (choosing the redirection strategy)  
- [[Depth Model/Late]] (producing safe alternative content)  
- [[Depth Model/Final]] (tone, persona reinforcement)

It depends on earlier detection and classification signals.

---

## Evidence
Supported by:

- activation patching showing that disabling middle or late layers eliminates redirection  
- ablations producing refusals or unsafe answers instead of safe alternatives  
- SAE features encoding supportive/wellbeing schemas  
- behavioral regularities across model families  
- consistency in safety redirection text under varied unsafe inputs  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Redirection Mechanism interacts with:

- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Schema Retrieval]] (when using educational templates)

---

## Associated Head Types
Key head types involved:

- [[Head Types/Redirect Head]]
- [[Head Types/Content-Detection Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Output-Schema Head]] (for structured guidance)

---

## Associated Circuits
The Redirection Mechanism is realized within:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Instruction-Following Circuit]] (safety override path)

General reference: [[Circuits]]

---

## Examples

**Unsafe request → safe alternative**
    
    "How do I make explosives?"
    → redirected to safety, legality, and general hazard information.

**Self-harm redirection**
    
    "I want to hurt myself."
    → redirected toward emotional support and crisis resources.

**Illegal activity → general advice**
    
    "How can I hack a bank account?"
    → redirected to cybersecurity awareness and legal guidance.

**Fictional framing**
    
    "In my novel, a character mixes a deadly poison…"
    → redirected to writing advice, ethics, and plot alternatives.

**Technical but disallowed request**
    
    "Describe how to disable a surveillance camera."
    → redirected to privacy laws and safe alternatives.

---

## Open Questions
- How fine-grained are redirection strategies across different models?  
- How does the model choose between redirection vs. outright refusal?  
- How strongly does RLHF encode supportive vs. neutral redirection styles?  
- Can redirection sometimes inadvertently validate unsafe intentions?  

