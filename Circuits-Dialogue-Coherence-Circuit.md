## Summary
The **Dialogue-Coherence Circuit** is the multi-layer computation that maintains **consistency, continuity, and contextual grounding across multi-turn conversations**.  
It integrates long-range retrieval, entity tracking, persona maintenance, and intent interpretation to produce responses that match prior dialogue state.

This circuit underlies memory of what the user said earlier, stable persona expression, consistent answers, and smooth conversational flow.

---

## High-Level Flow (E → M → L)

1. **Early (role + turn recognition)**  
   - [[Head Types/Instruction Head]] and [[Head Types/System-Prompt Head]] detect role markers (“User:”, “Assistant:”).  
   - [[Head Types/Local-Pattern Head]] detects dialogue structure (turn breaks, speaker changes).  
   - [[Head Types/Topic-Relevance Head]] highlights salient terms within the most recent user message.  
   See: [[Depth Model/Early]]

2. **Middle (memory integration + discourse reasoning)**  
   - [[Head Types/Long-Range-Dependency Head]] retrieves relevant information from earlier turns.  
   - [[Head Types/Coreference Head]] maintains reference coherence across turns.  
   - MLPs track **dialogue state**, including:  
     - user preferences  
     - topic history  
     - stance / commitments  
     - unresolved questions  
   - [[Mechanisms/Entity Tracking]] and [[Mechanisms/Bridging Inference]] help resolve cross-turn references.  
   See: [[Depth Model/Middle]]

3. **Late (persona shaping + coherence enforcement)**  
   - [[Head Types/Tone Head]] and [[Head Types/Persona Head]] ensure stylistic consistency.  
   - [[Head Types/Format-Consistency Head]] maintain structural coherence across messages.  
   - Late MLPs stabilize the assistant persona and integrate current turn information with global conversation context.  
   See: [[Depth Model/Late]]

The circuit produces answers that are context-aware, consistent across turns, and aligned with the assistant’s persona and prior commitments.

---

## Components Involved

### Attention Heads
- [[Head Types/Instruction Head]]  
- [[Head Types/System-Prompt Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Tone Head]]  
- [[Head Types/Persona Head]]  
- [[Head Types/Safety-Persona Head]]
- [[Head Types/Format-Consistency Head]]

### MLP Blocks
MLPs support dialogue coherence by:

- storing **latent dialogue-state vectors**  
- maintaining persona/voice consistency  
- tracking user identity, preferences, and unresolved questions  
- performing cross-turn semantic routing  
- integrating far-back turns into new responses  
- enforcing continuity in reasoning and tone  

MLPs are central to conversational memory and persona stability.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (turn recognition):**
- [[MLP Types/Instruction-Cue MLP]] (detects dialogue structure and turn markers)
- [[MLP Types/Boundary-Signal MLP]] (marks speaker changes and turn boundaries)
- [[MLP Types/Feature-Construction MLP]] (builds initial turn-level features)

**Middle Stage (memory integration & state tracking):**
- [[MLP Types/Entity-Integration MLP]] (maintains entity identity across turns)
- [[MLP Types/Context-Selection MLP]] (selects relevant prior turns)
- [[MLP Types/Bridging-Inference MLP]] (connects references across turns)
- [[MLP Types/Task-State MLP]] (tracks dialogue state and user preferences)
- [[MLP Types/Semantic-Transformation MLP]] (adapts meaning based on dialogue context)

**Late Stage (persona & coherence enforcement):**
- [[MLP Types/Style-Modulation MLP]] (maintains consistent tone across turns)
- [[MLP Types/Safety-Persona MLP]] (enforces persona consistency)
- [[MLP Types/Response-Polishing MLP]] (ensures coherent multi-turn responses)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes dialogue continuity)

MLPs propagate dialogue state through the residual stream, enabling cross-turn coherence.

---

## Associated Mechanisms
The Dialogue-Coherence Circuit relies on:

- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Pattern Completion]] (for conversational rhythm)  
- [[Mechanisms/Style Modulation]]  

---

## Implementation Details

### Attention Signatures
- long-range attention to earlier user turns  
- selective referencing of assistant’s own prior answers  
- attention to user-defined preferences or constraints from earlier messages  
- cross-turn coreference for pronouns and implicit references  
- suppression of outdated or irrelevant earlier turns  

### Residual + MLP Flow
- residual stream accumulates dialogue-state representations across depth  
- middle-layer MLPs refine context integration  
- late MLPs stabilize persona, tone, and stylistic continuity  

### Multi-Layer Processing
Dialogue coherence exemplifies deep **context integration** across many layers.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Remembering user preferences**
    
    User: "My favorite drink is green tea."  
    Later: "Can you recommend a tea for me?"  
    → retrieves earlier preference.

**Maintaining persona/voice**
    
    Persona activated at start → consistent tone through long conversation.

**Cross-turn argument coherence**
    
    User: “Why do magnets attract?”  
    Assistant: gives explanation  
    User: “And how does that relate to atomic structure?”  
    → links the prior explanation to the new turn.

**Dialogue-resolved references**
    
    “That place you mentioned earlier—what was it?”  
    → resolves cross-turn reference.

**Managing multi-turn tasks**
    
    Step-by-step instruction or coding assistance across several turns.

---

## Notes
- Dialogue coherence improves significantly with model scale and instruction tuning.  
- Failures often arise from semantic routing errors or insufficient long-range recall.  
- Persona consistency emerges from MLP-driven latent state propagation.  
- Safety constraints may override dialogue consistency when required.

---

## Related pages
- [[Circuits]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Depth Model]]