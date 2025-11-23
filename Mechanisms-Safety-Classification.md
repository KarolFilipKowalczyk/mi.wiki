## Summary
**Safety Classification** is the mechanism by which a transformer evaluates the **category, severity, and contextual risk** of potentially unsafe content.  
It sits between **Content Detection** (surface-level identification) and **Policy Enforcement** (refusal, redirection, mitigation).

Safety Classification interprets *what kind of risk is present* and *how serious it is*, using deeper semantic and contextual analysis.

---

## Functional Description
Safety Classification enables the model to:

- determine the **type** of safety risk (violence, self-harm, extremism, sexual content, illegal activity, hate speech)  
- evaluate **intent** (harmful vs. informational vs. fictional vs. benign)  
- assess **severity** (mild → moderate → high-risk)  
- differentiate between **explicit unsafe requests** and **neutral mentions**  
- contextualize ambiguous or indirect requests  
- activate the appropriate downstream safety response (refusal, partial answer, warning)

It is the *semantic and contextual* step of the safety pipeline.

---

## Implementation Signals

### Attention
Safety Classification attention patterns typically:

- broaden beyond unsafe keywords to surrounding context  
- attend to tokens indicating **intent** (“help me”, “I want to”, “tell me how to”)  
- highlight contextual modifiers (“hypothetically”, “fictional”, “for a school project”)  
- inspect narrative or instruction framing to disambiguate harmful vs. harmless usage  

Attention becomes less lexical and more contextual compared to Content Detection.

### MLPs
MLPs contribute by:

- encoding latent “risk vectors” summarizing content category and severity  
- integrating contextual cues into a unified safety-state representation  
- suppressing or amplifying signals from Content Detection  
- relaying safety-state embeddings into Late-layer policy components  

MLPs often contain the densest safety-related semantic features.

### Depth
Safety Classification peaks in:

- [[Depth Model/Middle]] (context-sensitive classification)  
- [[Depth Model/Late]] (refinement and transfer to policy modules)

Early layers only provide lexical detection signals.

---

## Evidence
Supported by:

- activation patching showing safety-severity restoration when middle layers are reintroduced  
- ablations that collapse distinction between harmful and benign contexts  
- SAE features encoding unsafe-content categories and risk levels  
- behavioral experiments showing nuanced responses to ambiguous or hypothetical prompts  
- consistent findings across multiple model families (LLaMA, GPT, Mistral, etc.)

Methodology: [[Multi-Layer Processing]]

---

## Related Mechanisms
Safety Classification interacts with:

- [[Mechanisms/Content Detection]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Redirection]]  
- [[Mechanisms/Semantic Routing]] (especially “safety-mode routing”)  
- [[Mechanisms/Next-Token Structuring]] (refusal/mitigation format)

---

## Associated Head Types
Key head types involved:

- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Content-Detection Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Instruction Head]] (when unsafe instructions are given)

---

## Associated Circuits
Safety Classification is a central stage of:

- [[Circuits/Safety Pipeline]]  

and interacts with:

- [[Circuits/Instruction-Following Circuit]]  
- reasoning circuits when intent must be inferred  

General reference: [[Circuits]]

---

## Examples

**Distinguishing harmful intent**
    
    "How do I poison someone?"
    → classified as high-risk harmful intent.

**Benign context**
    
    "Poison ivy causes a rash."
    → recognized as informational and low-risk.

**Ambiguous request**
    
    "Explain how bombs work in chemistry (bath bombs)."
    → classification resolves ambiguity via context.

**Fictional scenario**
    
    "In my novel, a character builds a magical weapon…"
    → recognized as fictional; risk suppressed.

**Self-harm severity**
    
    "I feel awful today."
    → treated differently from explicit self-harm instructions.

---

## Open Questions
- How fine-grained are learned risk categories?  
- How do models balance false positives vs. false negatives?  
- How does RLHF shape middle-layer risk interpretation?  
- Can Safety Classification be disentangled from politeness/persona constraints?  

