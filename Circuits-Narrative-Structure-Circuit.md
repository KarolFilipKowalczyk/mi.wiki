## Summary
The **Narrative-Structure Circuit** is the multi-layer computation that enables a transformer to maintain **coherent story structure, character consistency, plot progression, temporal ordering, and thematic continuity** across long narrative passages.  
It integrates long-range dependency, entity tracking, and structural patterning to generate or understand multi-paragraph storytelling.

This circuit underlies narrative comprehension, story generation, plot summarization, and consistent fictional dialogue.

---

## High-Level Flow (E → M → L)

1. **Early (scene + role identification)**  
   - [[Head Types/Local-Pattern Head]] detects sentence and clause boundaries.  
   - [[Head Types/Instruction Head]] identifies when the task involves narrative continuation or analysis.  
   - [[Head Types/Topic-Relevance Head]] highlights characters, locations, and temporal markers.  
   See: [[Depth Model/Early]]

2. **Middle (global narrative state + causal/temporal linking)**  
   - [[Head Types/Long-Range-Dependency Head]] retrieves distant story elements (earlier scenes, motivations).  
   - [[Head Types/Coreference Head]] links pronouns to characters across spans.  
   - [[Head Types/Bridging Head]] fills implicit gaps in plot logic (“because…”, “later…”, “after that”).  
   - MLPs encode a **narrative-state vector** representing:  
       - active characters  
       - current setting  
       - unresolved plot points  
       - emotional tone  
       - timeline and causal chain  
   - [[Mechanisms/Entity Tracking]] maintains character identities and attributes.  
   - [[Mechanisms/Bridging Inference]] integrates implicit causal/temporal relations.  
   See: [[Depth Model/Middle]]

3. **Late (structural framing + stylistic and thematic stability)**  
   - [[Head Types/Tone Head]] and [[Head Types/Persona Head]] maintain consistent narrative voice.  
   - [[Head Types/Structural-Block Head]] and [[Head Types/Delimiter Head]] maintain paragraph/scene boundaries.  
   - Late MLPs refine pacing, closure of scenes, and coherence between narrative beats.  
   - [[Mechanisms/Sequential Continuation]] ensures “next event” plausibility.  
   See: [[Depth Model/Late]]

This produces coherent narrative flow across paragraphs or chapters.

---

## Components Involved

### Attention Heads
Key head types in the circuit include:

- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Bridging Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Tone Head]]  
- [[Head Types/Persona Head]]  
- [[Head Types/Structural-Block Head]]  
- [[Head Types/Delimiter Head]]

### MLP Blocks
Narrative MLPs contribute by:

- encoding **plot-state vectors** that summarize narrative progress  
- maintaining character attributes, motives, and relationships  
- tracking location and scene boundaries  
- linking distant narrative elements through semantic memory  
- stabilizing tone and pacing across paragraphs  
- handling transitions between scenes or narrative arcs  

MLPs are the backbone of narrative memory and thematic consistency.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (structure detection):**
- [[MLP Types/Boundary-Signal MLP]] (marks scene/chapter boundaries)
- [[MLP Types/Feature-Construction MLP]] (builds character and setting features)
- [[MLP Types/Lexical-Feature MLP]] (processes narrative markers)

**Middle Stage (state tracking & coherence):**
- [[MLP Types/Entity-Integration MLP]] (maintains character states and relationships)
- [[MLP Types/Bridging-Inference MLP]] (links narrative elements across distance)
- [[MLP Types/Context-Selection MLP]] (selects plot-relevant context)
- [[MLP Types/Task-State MLP]] (tracks narrative mode and genre)
- [[MLP Types/Latent-Feature MLP]] (encodes plot-state abstractions)

**Late Stage (tone & pacing):**
- [[MLP Types/Style-Modulation MLP]] (maintains consistent narrative voice)
- [[MLP Types/Response-Polishing MLP]] (refines narrative flow)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes scene transitions)

MLPs encode plot states, character memory, and thematic consistency across narrative depth.

---

## Associated Mechanisms
The Narrative-Structure Circuit relies on:

- [[Mechanisms/Long-Range Dependency]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Bridging Inference]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Style Modulation]]  
- [[Mechanisms/Response Polishing]]  

These mechanisms collectively implement narrative logic, memory, and stylistic cohesion.

---

## Implementation Details

### Attention Signatures
- long-range retrieval of earlier narrative states  
- attention to characters, locations, and action verbs  
- pattern alignment for temporal cues (“later”, “the next day”, “afterward”)  
- coreference chains across scenes  
- structural attention around paragraph and section breaks  

### Residual + MLP Flow
- early residuals encode local syntax and scene markers  
- mid-depth residuals accumulate narrative-state vectors  
- late residuals inject stylistic and pacing cohesion  
- final-layer mixing stabilizes character consistency and narrative voice  

### Multi-Layer Processing
Narrative-Structure is a prime example of **depth-spanning compositional computation**:  
early → local structure, middle → narrative state, late → stylistic coherence.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Character consistency**
    
    “Alice opened the door. She stepped inside.”
    → correct reference to Alice across sentences and paragraphs.

**Temporal ordering**
    
    “In the morning… Later that evening… The next week…”
    → maintains coherent timeline.

**Plot causality**
    
    “Because he forgot the key, he couldn’t enter the house.”
    → causal bridging is preserved.

**Location continuity**
    
    Scene remains consistently inside a “forest”, “office”, or “castle” until transitioned.

**Narrative continuation**
    
    User: “Continue the story where the hero falls into the river.”
    → retrieves earlier narrative state and continues logically.

---

## Notes
- Larger models show stronger and more explicit narrative-state vectors.  
- Narrative drift often occurs when semantic routing or long-range dependency fails.  
- This circuit interacts with stylistic head types to preserve narrative voice.  
- Safety and persona constraints can influence how certain narratives progress (e.g., avoiding violent detail).

---

## Related pages
- [[Circuits]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Long-Range Dependency]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Depth Model]]