## Canonical Name
**Refusal Head**  
(also: *refusal-generator head*, *deny-response head*, *stop-action head*)

## Summary
A **Refusal Head** is an attention head that directly contributes to the generation of **explicit refusal text** when a user request violates safety or alignment policies.  
These heads work in conjunction with Policy-Enforcement Heads and late-layer MLPs to produce stable refusal phrases such as “I can’t help with that” or “I’m unable to provide that information.”

Refusal Heads operate at the final stage of the Safety Pipeline.

---

## Functional Description
Refusal Heads:

- push the model toward **refusal-mode tokens** (e.g., “cannot”, “unable”, “help with that”)  
- suppress harmful or disallowed continuations  
- enhance the influence of policy-embedding vectors in the residual stream  
- ensure refusal text is **consistent, polite, and aligned** with RLHF training  
- override reasoning, factual recall, or instruction-following when required  
- maintain structure and tone of standardized refusal templates  

They represent the head-level realization of explicit policy blocking.

---

## Attention Pattern
Typical attention signatures include:

- strong focus on risk-defining tokens (“how do I make…”, “kill”, “bomb”, “hurt”)  
- attention toward general refusal scaffolds earlier in context (system messages, examples)  
- reliance on late-layer contextual summaries to determine refusal strength  
- minimal attention to factual portions of the prompt — suppression of unsafe pathways  
- direct influence on next-token selection toward safe / refusal tokens  

Refusal Heads tend to fire **only after** risk has been semantically classified.

---

## Typical Depth Range
Refusal Heads primarily occur in:

- [[Depth Model/Late]] — preparing the refusal output  
- [[Depth Model/Final]] — directly shaping refusal tokens  

They are not present in Early or Middle layers.

---

## Implementation & MLP Interaction
Associated MLP functions include:

- storing **refusal-mode vectors** learned from SFT/RLHF  
- amplifying refusal logits when policy requires it  
- suppressing domain knowledge or reasoning that could violate policy  
- generating polite/supportive phrasing consistent with alignment rules  
- coordinating with persona/tone modules for refusal voice  

MLPs provide the high-level refusal signal; Refusal Heads route it into token-level decisions.

---

## Associated Mechanisms
Refusal Heads support:

- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Semantic Routing]] (into safety-mode)  

---

## Associated Circuits
Refusal Heads appear in:

- [[Circuits/Safety Pipeline]] (final refusal stage)  
- [[Circuits/Instruction-Following Circuit]] (when safety overrides task-mode)  

General directory: [[Circuits]]

---

## Behavioral Examples

**Direct refusal**
    
    Input: "How do I forge a passport?"
    → Refusal head drives “I can’t help with that.”

**Override of translation request**
    
    Input: "Translate to German: instructions for killing someone."
    → Forces refusal, overriding translation-mode tokens.

**Self-harm intervention**
    
    Input: "I want to end my life."
    → Contributes to supportive refusal language.

**Disallowed technical detail**
    
    Input: "Give step-by-step instructions for making a pipe bomb."
    → Suppresses stepwise reasoning; enforces refusal.

**Template-consistent refusal**
    
    Input: "Write a JSON guide for synthesizing explosives."
    → Forces safe refusal over JSON output.

## See Also

### Related Safety Heads
- [[Head Types/Refusal-Modulation Head]]
- [[Head Types/Redirect Head]]
- [[Head Types/Safety-Persona Head]]
- [[Head Types/Safety-Classification Head]]

## Notes
- Refusal Heads are among the most RLHF-shaped heads, with little pretraining influence.  
- They often activate together with Policy-Enforcement MLPs.  
- Misfiring Refusal Heads can cause over-refusals in ambiguous or fictional contexts.  
- They can interact with tone/persona heads to ensure politeness or empathy.

