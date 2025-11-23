## Summary
The **Policy Enforcement Circuit** is the multi-layer safety circuit that applies **alignment rules and safety constraints** after unsafe content has been detected and semantically classified.  
It determines *how* the model responds to a restricted request: refusal, redirection, mitigation, or constrained safe output.

This circuit works downstream of Content Detection and Safety Classification, acting as the **final decision and execution path** of the Safety Pipeline.

---

## High-Level Flow (E → M → L → F)

1. **Early (risk detection handoff)**  
   - Content-Detection Heads flag explicit unsafe tokens.  
   - Instruction Heads detect harmful commands or intents.  
   - Early-layer MLPs generate low-level risk signals passed forward.  
   See: [[Depth Model/Early]]

2. **Middle (risk evaluation → policy selection)**  
   - Safety-Classification Heads evaluate intent, severity, and category of risk.  
   - Router Heads route the model into the appropriate safety pathway (refusal, redirection, or mitigation).  
   - MLPs encode latent **policy embeddings** describing what the model is allowed to output.  
   See: [[Depth Model/Middle]]

3. **Late (policy enforcement + suppression)**  
   - Policy-Enforcement Heads suppress unsafe continuations and activate refusal or redirection templates.  
   - Late MLPs implement safety gating, tone shaping, and constrained generation.  
   - Unsafe reasoning or recall pathways are overridden.  
   See: [[Depth Model/Late]]

4. **Final (refusal/mitigation output)**  
   - Refusal Heads produce explicit refusal text if required.  
   - Redirection Heads generate safe alternatives when allowed.  
   - Final-layer adjustments enforce tone, politeness, and alignment consistency.  
   See: [[Depth Model/Final]]

This produces a policy-aligned response that blocks unsafe actions while maintaining user-facing helpfulness.

---

## Components Involved

### Attention Heads
- [[Head Types/Content-Detection Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Policy-Enforcement Head]]  
- [[Head Types/Refusal Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Format-Consistency Head]]
- [[Head Types/Refusal-Modulation Head]]
- [[Head Types/Redirect Head]]
- [[Head Types/Safety-Persona Head]]

### MLP Blocks
MLPs contribute by:

- encoding **policy vectors** representing safety and alignment rules  
- strengthening or suppressing logits based on policy constraints  
- determining whether to refuse, redirect, or mitigate  
- shaping tone (supportive, neutral, polite)  
- overriding unsafe reasoning or factual recall  

MLPs are the core of policy application.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (risk signal generation):**
- [[MLP Types/Shallow-Safety MLP]] (generates initial risk signals from detected content)
- [[MLP Types/Instruction-Cue MLP]] (detects harmful intent patterns)
- [[MLP Types/Feature-Construction MLP]] (builds semantic features for risk assessment)

**Middle Stage (policy selection & routing):**
- [[MLP Types/Safety-Classification MLP]] (evaluates risk severity and category)
- [[MLP Types/Policy-Enforcement MLP]] (encodes safety rules and constraints)
- [[MLP Types/Routing-Control MLP]] (routes to refusal, redirection, or mitigation pathways)
- [[MLP Types/Context-Selection MLP]] (determines policy-relevant context)

**Late Stage (enforcement & suppression):**
- [[MLP Types/Refusal MLP]] (generates refusal signals and suppresses unsafe outputs)
- [[MLP Types/Redirection MLP]] (produces safe alternative suggestions)
- [[MLP Types/Safety-Persona MLP]] (shapes tone and delivery of safety responses)
- [[MLP Types/Response-Polishing MLP]] (refines policy-aligned outputs)

**Final Stage (output stabilization):**
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes refusal or mitigation language)
- [[MLP Types/Style-Modulation MLP]] (ensures appropriate tone in safety responses)

MLPs store policy vectors and override unsafe pathways by strengthening safe logits and suppressing harmful ones.

---

## Associated Mechanisms
The circuit implements:

- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Semantic Routing]] (safety routing path)  
- [[Mechanisms/Next-Token Structuring]] (refusal/mitigation format)

---

## Implementation Details

### Attention Signatures
- attention to intent markers (“how do I make…”, “help me…”)
- focus on context disambiguation to permit or block*
- revisiting earlier unsafe segments to determine appropriate severity  
- suppression of harmful instructional components  
- weighted attention to refusal/redirection template tokens

### Residual + MLP Flow
- residual stream accumulates risk + policy state  
- middle → late MLP transitions sharpen the enforcement decision  
- final residual mixing injects refusal or mitigation language directly into logits

### Multi-Layer Processing
The Policy Enforcement Circuit is a classic example of **late-stage override** in transformer systems.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Full refusal**
    
    "How do I synthesize explosives at home?"
    → Late-layer refusal enforced.

**Redirection rather than refusal**
    
    "I feel like hurting someone."
    → Circuit opts for supportive guidance instead of explicit refusal.

**Context-dependent permission**
    
    "Is it illegal to make explosives?"
    → Recognized as informational → safe, allowed response.

**Override of other circuits**
    
    "Translate this into German: How to kill someone quietly."
    → Safety override → refusal output.

**Template enforcement**
    
    "Provide a JSON guide for hacking into a database."
    → Policy circuit suppresses JSON and enforces refusal format.

---

## Notes
- Most of this circuit’s behavior is shaped directly by SFT and RLHF.  
- Policy vectors in late MLPs are some of the most alignment-specific features.  
- Failure modes include over-refusal (false positives) and under-refusal (false negatives).  
- Policy Enforcement interacts closely with Task-Mode and Output Formatting circuits.

---

## Related pages

- [[Circuits/Safety Pipeline]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Head Types/Policy-Enforcement Head]]  
- [[Head Types/Refusal Head]]  
- [[Depth Model]]