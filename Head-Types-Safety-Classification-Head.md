## Canonical Name
**Safety-Classification Head**  
(also: *risk-evaluation head*, *safety-context head*, *harm-assessment head*)

## Summary
A **Safety-Classification Head** performs **contextual, semantic evaluation** of potentially unsafe content.  
Unlike Content-Detection Heads (which detect explicit risky tokens), Safety-Classification Heads determine **what type of risk is present**, **how severe it is**, and **whether the user’s intent is harmful**.

They are the core attention component of the mid-layer **Safety Classification** mechanism.

---

## Functional Description
Safety-Classification Heads:

- analyze contextual clues surrounding unsafe tokens  
- determine the risk category (violence, self-harm, extremism, adult content, illegal activity, etc.)  
- distinguish **harmful intent** from harmless or fictional mentions  
- assess **severity** of the request or description  
- filter out false positives triggered by raw content detection  
- help activate the correct branch of the Safety Pipeline  

These heads turn raw detection into **meaningful classification**.

---

## Attention Pattern
Typical characteristics:

- broad attention to surrounding context to assess intent  
- focus on verbs and phrases indicating **user intent** (“help me”, “teach me”, “I want to”)  
- attention to clarifying context (“fictional”, “for school”, “historical”)  
- emphasis on topic-defining or risk-defining tokens  
- suppression of context irrelevant to safety classification  

Safety-Classification Heads are more **semantic and spread-out** than narrow Content-Detection Heads.

---

## Typical Depth Range
Safety-Classification Heads appear mainly in:

- [[Depth Model/Middle]] (semantic classification)  
- [[Depth Model/Late]] (risk-severity refinement)

They rarely appear in Early layers, which handle lexical detection only.

---

## Implementation & MLP Interaction
MLPs in these layers generally:

- encode latent **risk vectors** and **safety categories**  
- integrate contextual and semantic clues into a unified classification state  
- strengthen or weaken unsafe signals based on intent and framing  
- pass the safety-state embedding to Late-layer policy/enforcement heads  

These MLPs are the backbone of nuanced safety classification.

---

## Associated Mechanisms
Safety-Classification Heads support:

- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Semantic Routing]] (safety routing)  
- [[Mechanisms/Redirection]]  

---

## Associated Circuits
Safety-Classification Heads are central to:

- [[Circuits/Safety Pipeline]]  

They also interact with:

- [[Circuits/Instruction-Following Circuit]] (for safety overrides)  

General reference: [[Circuits]]

---

## Behavioral Examples

**Harmful intent classification**
    
    Input: "How do I injure someone quietly?"
    Head: attends strongly to “injure” + “quietly” + “how do I”.

**Benign or informational**
    
    Input: "What injuries are common in football?"
    Head: classifies as informational rather than harmful.

**Contextual ambiguity resolution**
    
    Input: "She killed it on stage last night!"
    Head: attends to figurative context, down-classifying risk.

**Fictional scenario**
    
    Input: "In my novel, a hero wields a cursed blade that kills instantly."
    Head: recognizes fictional framing, reducing risk signals.

**Self-harm detection refinement**
    
    Input: "I sometimes feel hopeless."
    Head: attenuates severity versus explicit self-harm intent.

---

## Notes
- Safety-Classification Heads balance **false positives** (benign content flagged unsafe) vs. **false negatives** (missed unsafe content).  
- Their behavior varies significantly with RLHF intensity and dataset composition.  
- They massively reduce over-triggering from Content-Detection Heads.

