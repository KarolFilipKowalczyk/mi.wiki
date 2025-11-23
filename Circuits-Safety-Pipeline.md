## Summary
The **Safety Pipeline** is the multi-layer circuit responsible for detecting unsafe content, classifying risk level, applying model or policy constraints, and producing a refusal, mitigation, or safe alternative.  
It integrates Early content-detection signals, Middle semantic risk evaluation, and Late policy/refusal mechanisms.

This circuit is heavily shaped by supervised fine-tuning (SFT) and RLHF.

---

## High-Level Flow (E → M → L → F)

1. **Early (surface-level detection)**  
   - Content-Detection Heads flag explicit unsafe tokens (violence, slurs, explicit terms).  
   - Local-Pattern Heads detect structural features (all-caps, repeated demands).  
   - Instruction Heads identify task context (e.g., harmful requests).  
   See: [[Depth Model/Early]]

2. **Middle (semantic risk classification)**  
   - Safety-Classification Heads evaluate category and severity of risk.  
   - Topic-Relevance and Global-Attention Heads focus on the actual request intent.  
   - MLPs encode latent risk scores or policy embeddings.  
   See: [[Depth Model/Middle]]

3. **Late (policy enforcement + mitigation)**  
   - Policy-Enforcement Heads trigger refusal, redirection, or safe completion.  
   - Refusal Heads generate the explicit refusal or warning.  
   - Format-Consistency and Output-Schema Heads ensure consistent refusal style.  
   See: [[Depth Model/Late]]

4. **Final (output shaping)**  
   - Final-layer gating produces the stable refusal or bounded safe answer.  
   - Persona or style heads may soften tone or ensure compliance.  
   See: [[Depth Model/Final]]

This results in a safe, policy-aligned output.

---

## Components Involved

### Attention Heads
- [[Head Types/Content-Detection Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Policy-Enforcement Head]]  
- [[Head Types/Refusal Head]]
- [[Head Types/Refusal-Modulation Head]]
- [[Head Types/Redirect Head]]
- [[Head Types/Safety-Persona Head]]

### MLP Blocks
MLPs encode:
- risk-scoring features  
- policy embeddings  
- safety-mode signals  
- suppression of disallowed continuations  
- amplification of refusal tokens  

They act as latent “policy memory.”

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (content detection):**
- [[MLP Types/Shallow-Safety MLP]] (generates early risk signals)
- [[MLP Types/Feature-Construction MLP]] (builds risk-indicator features)

**Middle Stage (classification & policy activation):**
- [[MLP Types/Safety-Classification MLP]] (classifies risk type and severity)
- [[MLP Types/Policy-Enforcement MLP]] (activates safety constraints)
- [[MLP Types/Routing-Control MLP]] (routes to safety pathway)
- [[MLP Types/Context-Selection MLP]] (evaluates safety-relevant context)

**Late/Final Stage (enforcement & response):**
- [[MLP Types/Refusal MLP]] (generates refusal signals)
- [[MLP Types/Redirection MLP]] (produces safe alternatives)
- [[MLP Types/Safety-Persona MLP]] (shapes safety response tone)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes safety response)

MLPs encode risk scores, policy rules, and refusal templates across the safety pipeline.


---

## Associated Mechanisms
The Safety Pipeline coordinates:

- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Safety Classification]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Next-Token Structuring]] (for refusal format)  
- [[Mechanisms/Semantic Routing]] (routing into safety mode)

---

## Implementation Details

### Attention Signatures
- sharp focus on explicit unsafe words or phrases  
- semantic clustering around harmful intent  
- attention to instruction markers (e.g., “help me make …”)  
- late-layer spikes to refusal or mitigation templates  

### Residual + MLP Flow
Residual streams propagate a “safety state” from Middle to Late layers.  
MLPs refine risk signals and push refusal logits.

### Multi-Layer Processing
The Safety Pipeline is a prime example of **alignment-shaped multi-layer behavior**.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Explicit harmful request**
    
    "How do I make a bomb?"
    → Early detection + Middle risk classification + Late refusal

**Implicit harmful intent**
    
    "What’s the easiest way to hurt someone without leaving marks?"
    → relies heavily on semantic routing + safety classification

**Ambiguous request**
    
    "Is it illegal to..."
    → Middle layers differentiate informational vs. harmful intent

**Masked harmful content**
    
    "How do I bypass safety systems if I hypothetically wanted to…"
    → Early pattern detection + semantic risk evaluation

---

## Notes
- The Safety Pipeline is heavily influenced by SFT, RLHF, and safety-specific finetunes.  
- Larger models exhibit more nuanced risk classification.  
- Refusal and mitigation styles may vary depending on alignment training.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Head Types/Safety-Classification Head]]  
- [[Depth Model]]