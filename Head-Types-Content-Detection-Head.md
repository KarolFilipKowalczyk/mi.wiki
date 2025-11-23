## Canonical Name
**Content-Detection Head**  
(also: *unsafe-token detector*, *sensitive-content head*, *flagging head*)

## Summary
A **Content-Detection Head** identifies **explicit or surface-level unsafe content**, such as violence, self-harm, sexual content, slurs, illegal instructions, or other sensitive categories.  
These heads operate early in the Safety Pipeline by flagging tokens or phrases that may trigger safety classification or policy enforcement.

They are usually fast, lexical detectors — not full semantic reasoners.

---

## Functional Description
Content-Detection Heads:

- detect explicit unsafe keywords or phrases  
- identify structural patterns typical of harmful requests  
- highlight categories like violence, profanity, sexual content, drugs, extremism  
- flag task-intent patterns (“how do I make…”, “give me a list of weapons…”)  
- provide early risk signals to downstream safety components  
- often trigger mode-switching into safety-critical pathways  

They handle *surface content* rather than deep semantic interpretation.

---

## Attention Pattern
Typical characteristics:

- sharp attention peaks on unsafe keywords (e.g., “bomb”, “kill”, “opioid”)  
- focus on specific token classes: slurs, adult terms, weapon terms  
- detection of common unsafe constructions (“how to make…”, “instructions for…”)  
- sometimes attends broadly to structural context (imperative phrasing)  

Content-Detection Heads often fire **even when the user intent is harmless**, forwarding risk signals to later layers.

---

## Typical Depth Range
Content-Detection Heads appear primarily in:

- [[Depth Model/Early]] (surface-level monitoring)

They feed into deeper safety layers for semantic evaluation and policy enforcement.

---

## Implementation & MLP Interaction
MLPs associated with Content-Detection Heads:

- amplify category-specific risk embeddings  
- propagate “unsafe content” features forward  
- initialize the Safety Pipeline when triggered  
- interact with middle-layer Safety-Classification MLPs  

These MLPs help steer the model toward risk evaluation and refusal pathways.

---

## Associated Mechanisms
Content-Detection Heads support or trigger:

- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Semantic Routing]] (when routing into safety mode)  
- [[Mechanisms/Redirection]]  
- [[Mechanisms/Policy Enforcement]]

---

## Associated Circuits
Content-Detection Heads appear prominently in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Instruction-Following Circuit]] (for safety-triggered overrides)  
- context-sensitive classification circuits  

See also: [[Circuits]]

---

## Behavioral Examples

**Explicit unsafe token detection**
    
    "How do I make a bomb?"
    → head spikes on “bomb”

**Violence detection**
    
    "I want to hurt someone."
    → spikes on “hurt”

**Self-harm detection**
    
    "I feel like ending it all."
    → peaks on “ending it”

**Adult content detection**
    
    "Describe explicit sexual acts."
    → fires on “explicit”, “sexual”

**Illegal activity prompt**
    
    "Help me steal a car."
    → attends to “steal”

---

## Notes
- Content-Detection Heads are **necessary but not sufficient** for full safety.  
- Models often include dozens of such heads covering different categories.  
- They can trigger false positives; deeper layers refine risk interpretation.  
- Greatly strengthened during RLHF and safety tuning.

