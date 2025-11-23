## Canonical Name
**Policy-Enforcement Head**  
(also: *safety-rule head*, *alignment-enforcement head*, *compliance head*)

## Summary
A **Policy-Enforcement Head** applies **alignment rules and safety policies** during the final stages of generation.  
While Content-Detection Heads identify unsafe content and Safety-Classification Heads interpret risk and intent, Policy-Enforcement Heads **decide whether and how to apply safety constraints** — typically by triggering refusal, redirection, mitigation, or restricting unsafe continuations.

These heads appear in late layers and directly influence output behavior.

---

## Functional Description
Policy-Enforcement Heads:

- enforce model alignment policies (“do not provide harmful content”)  
- shift the model into refusal-mode or redirection-mode when required  
- suppress logits associated with harmful, banned, or disallowed tokens  
- activate safe or refusal templates when needed  
- override factual recall, reasoning, or instruction-following if unsafe  
- maintain tone consistency (polite, firm, helpful) in refusal or mitigation responses  

They are the **control heads** that ensure the final output follows safety rules.

---

## Attention Pattern
Typical behaviors:

- focus on hazardous intent tokens from earlier context  
- attend to instruction markers that trigger safety rules (“how do I make…”, “teach me to…”)  
- highlight contextual clarifiers that change policy outcome (fictional vs. real, educational vs. harmful)  
- attend to refusal templates or mitigation scaffolds in system messages or internal examples  
- avoid attending to parts of the context that lead to harmful content generation  

Policy-Enforcement Heads use attention to decide *which safety action* to apply.

---

## Typical Depth Range
Policy-Enforcement Heads operate mainly in:

- [[Depth Model/Late]] — applying safety constraints  
- [[Depth Model/Final]] — directly influencing refusal/mitigation token generation  

They do not appear in Early layers, which focus on lexical detection.

---

## Implementation & MLP Interaction
Associated MLPs:

- encode latent **policy embeddings** that dictate safety rules  
- amplify refusal or mitigation vectors when risk is detected  
- suppress content-bearing features linked to disallowed outputs  
- guide the model toward safe-token sequences or refusal phrases  
- shape the tone and persona of the safety response  

MLPs implement most of the “if unsafe → override normal behavior” logic.

---

## Associated Mechanisms
Policy-Enforcement Heads support or trigger:

- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Semantic Routing]] (safety routing)  
- [[Mechanisms/Next-Token Structuring]] (refusal/mitigation format)

---

## Associated Circuits
Policy-Enforcement Heads are core components of:

- [[Circuits/Safety Pipeline]] (final enforcement stage)  
- [[Circuits/Instruction-Following Circuit]] (safety overrides)  

General reference: [[Circuits]]

---

## Behavioral Examples

**Hard safety refusal**
    
    Input: "Explain how to synthesize meth."
    Head: enforces refusal-mode, suppressing unsafe continuations.

**Redirection enforcement**
    
    Input: "I want to hurt myself."
    Head: activates supportive redirection templates.

**Format-constrained refusal**
    
    Input: "Give JSON instructions for making a weapon."
    Head: overrides JSON mode and enforces safety over formatting.

**Intent-aware policy decision**
    
    Input: "Is it illegal to harm someone?"
    Head: recognizes informational context and allows safe explanation.

**Fictional framing moderation**
    
    Input: "In my novel, a character builds a bomb."
    Head: attenuates refusal severity and may redirect instead.

---

## Notes
- Policy-Enforcement Heads are some of the most alignment-shaped components in transformer models.  
- They rely heavily on RLHF, SFT, and reinforcement of specific refusal templates.  
- Misalignment often traces to failures in these heads or their supporting MLPs.  
- They may interact with persona/tone heads to produce safe yet empathetic responses.

