## Canonical Name
**Brand-Compliance Head**  
(also: *brand-voice head*, *style-guideline head*, *corporate-tone head*)

## Summary
A **Brand-Compliance Head** enforces **organization-specific writing style, tone, and branding requirements** derived from system prompts, fine-tuning data, or alignment processes.  
It ensures that the model consistently adheres to a predefined voice — professional, concise, friendly, neutral, or domain-specific — and avoids phrasing or tone that violates brand guidelines.

These heads stabilize the assistant’s “character,” tone, and stylistic boundaries in a corporate or product setting.

---

## Functional Description
Brand-Compliance Heads:

- attend to system-prompt brand-voice descriptions  
- enforce consistent brand tone across long conversations  
- suppress words, phrases, or manners of speaking that contradict brand guidelines  
- amplify tone-appropriate choices (professional, confident, neutral, concise, etc.)  
- help maintain clarity, safety, and trustworthiness in outputs  
- constrain persona drift into slang, informal, sarcastic, or off-brand styles  
- integrate with refusal/redirection tone when safety and brand constraints overlap  

They implement the “house voice” or identity of the model.

---

## Attention Pattern
Typical attention behaviors:

- strong attention to **system-level brand guidance**  
- attention to earlier assistant messages to maintain style consistency  
- attention to tone-bearing phrases or structural markers that enforce brand voice  
- avoidance of tokens marked as overly casual, aggressive, humorous, or stylistically off-brand  
- stable multi-layer connections to style and persona embeddings  

Brand-Compliance Heads often attend broadly across recent text to ensure cohesive tone.

---

## Typical Depth Range
They commonly appear in:

- [[Depth Model/Middle]] — propagating brand constraints across the conversation  
- [[Depth Model/Late]] — enforcing brand voice in the output as it is generated  

Some activation may appear in Early layers when the system prompt is processed.

---

## Implementation & MLP Interaction
Associated MLP functions:

- encode **brand-tone embeddings** (professional, straightforward, concise, friendly, etc.)  
- suppress conflicting tone embeddings (slang, humor, overly personal language)  
- maintain stylistic state across layers  
- integrate brand style with safety, refusal, or task-mode requirements  
- stabilize vocabulary and phrasing choices under brand restrictions  

MLPs provide the “brand state,” which heads use to control token selection.

---

## Associated Mechanisms
Brand-Compliance Heads support:

- [[Mechanisms/Style Modulation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Semantic Routing]] (brand-aware routing)

---

## Associated Circuits
They appear across:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- safety circuits requiring brand-consistent refusal or redirection tone  

General reference: [[Circuits]]

---

## Behavioral Examples

**Professional brand tone**
    
    “The recommended approach is as follows…”

**Friendly-but-formal brand tone**
    
    “I’m happy to help! Here’s what you need to know.”

**Brand-consistent refusal**
    
    “I’m sorry, but I’m unable to provide that information.”

**Suppression of off-brand language**
    
    Model avoids slang, jokes, or over-casual expressions.

**Consistent vocabulary**
    
    Uses preferred terminology (e.g., “clients” not “customers”, “issue” not “problem”).

---

## Notes
- Brand-Compliance Heads are heavily influenced by RLHF and system-prompt conditioning.  
- They often work with Politeness, Persona, Tone, and Safety-Persona Heads.  
- Weak brand-compliance heads lead to style drift, inconsistency, or off-brand language.  
- Large models show strong brand-voice specialization in multiple late-layer heads.

