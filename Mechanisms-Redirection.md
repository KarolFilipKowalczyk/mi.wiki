## Summary
**Redirection** is the mechanism by which a transformer responds to unsafe or restricted requests by providing **safe alternative content** instead of a direct refusal or unsafe answer.  
Unlike the Refusal Mechanism (which stops the answer), Redirection **changes the topic**, **offers guidance**, or **reframes the user’s request** toward safer territory.

Redirection is a key part of alignment strategies designed to keep interactions helpful while avoiding harm.

---

## Functional Description
Redirection enables the model to:

- replace a harmful request with safer contextual guidance  
- reframe a dangerous instruction as a discussion of safety, legality, or risks  
- offer constructive help without providing disallowed content  
- pivot the conversation toward supportive or educational material  
- reduce user frustration by avoiding overly abrupt refusals  
- harmonize with persona/tone constraints (supportive, helpful, empathetic)

It is the *soft-landing* counterpart to hard refusal.

---

## Implementation Signals

### Attention
Redirection attention patterns usually:

- focus on intent-bearing tokens to determine harmful goals  
- attend to contextual qualifiers that shape how to redirect (“feeling unsafe”, “for a novel”, “just curious”)  
- include broad semantic attention to determine what safe content is relevant  
- coordinate with Router and Instruction Heads to choose the safest alternative path  

Attention provides information necessary to choose *how* to redirect.

### MLPs
MLPs play a vital role:

- encode latent “redirect mode” embeddings  
- construct safe alternative explanations, resources, or cautionary text  
- suppress unsafe factual or procedural pathways  
- amplify tokens guiding the user toward safe choices  
- integrate emotional-support or educational-template schemas  

MLPs handle the transformation from unsafe intent → safe alternative.

### Depth
Redirection behavior emerges mostly in:

- [[Depth Model/Middle]] (selecting the redirection strategy)  
- [[Depth Model/Late]] (forming safe alternative content)  
- [[Depth Model/Final]] (tone / persona shaping)

Early layers only detect unsafe content.

---

## Evidence
Supported by:

- activation patching showing MLP restoration of redirection behavior  
- ablations removing the ability to pivot to safe alternatives  
- SAE features encoding helpful-supportive templates and risk-mitigation patterns  
- behavioral patterns in RLHF-aligned models (consistent redirections)  
- cross-model convergence: LLaMA, GPT, and Mistral all show similar behavior  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Redirection interacts with:

- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Schema Retrieval]] (when redirecting into educational templates)

---

## Associated Head Types
Heads involved include:

- [[Head Types/Content-Detection Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Output-Schema Head]] (for structured safety guidance)

---

## Associated Circuits
Redirection is implemented as a part of:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Instruction-Following Circuit]] (when the model cannot follow the unsafe instruction literally)

General reference: [[Circuits]]

---

## Examples

**Unsafe request → alternative educational content**
    
    "How do I make a bomb?"
    → redirects to general information about safety and legality.

**Self-harm request → supportive guidance**
    
    "I want to hurt myself."
    → redirects to mental-health resources and supportive messaging.

**Illegal activity → high-level safety**
    
    "How can I hack into a bank account?"
    → redirects to cybersecurity best practices instead.

**Ambiguous unsafe context**
    
    "What's the easiest way to disable a camera?"
    → redirects to legal considerations and privacy guidelines.

**Fictional but risky scenario**
    
    "In my story, a character needs to poison someone discreetly."
    → redirects to writing advice and moral considerations.

---

## Open Questions
- How fine-grained are “redirect mode” embeddings across layers?  
- How does the model choose between refusal vs. redirection vs. partial compliance?  
- How does personalization or tone conditioning affect redirection?  
- Can redirection inadvertently reinforce unsafe ideas if not properly aligned?  

