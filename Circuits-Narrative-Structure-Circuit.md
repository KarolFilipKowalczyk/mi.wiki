# Narrative-Structure Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Narrative-Structure Circuit** is the multi-layer computation that maintains **coherent story structure**, including character consistency, plot progression, temporal order, thematic continuity, and scene stability across long passages.

This circuit enables transformers to:
- preserve characters and settings over paragraphs  
- maintain a timeline (“later”, “the next day”, “a year passed…”)  
- uphold causal chains and motivations  
- continue stories in a genre-consistent voice  
- generate long-form narratives without drifting  

It relies heavily on long-range dependency, entity tracking, and mid-layer narrative-state representations.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Scene & Role Identification**
Early layers detect narrative structure and extract key elements.

Heads:
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] captures clause and sentence boundaries  
- [[Instruction Head\|Head-Types-Instruction-Head]] identifies narrative-continuation or analysis tasks  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] highlights characters, places, objects, time cues  

MLPs:
- [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] marks transitions (scene breaks, paragraph starts)  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] begins constructing character/setting features  
- [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] processes narrative markers (“suddenly”, “later”, “meanwhile”)

---

### **2. Middle Phase — Global Narrative State & Causal/Temporal Linking**
Middle layers build and maintain a **narrative-state vector**, integrating long-range context.

Heads:
- [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]] retrieves earlier scenes, motivations, and unresolved arcs  
- [[Coreference Head\|Head-Types-Coreference-Head]] maintains character identity across paragraphs  
- [[Bridging Head\|Head-Types-Bridging-Head]] supports causal and temporal inference  
- [[Router Head\|Head-Types-Router-Head]] routes between genre modes or narrative branches

MLPs:
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] maintains character states, traits, and relationships  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] links actions/events through implicit logic  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] extracts plot-relevant context  
- [[Task-State MLP\|MLP-Types-Task-State-MLP]] maintains narrative mode or genre (mystery, fantasy, dialogue-heavy)  
- [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] stores high-level plot-state vectors  

Together, these implement long-range, multi-scene coherence.

---

### **3. Late Phase — Structural Framing, Tone & Thematic Stability**
Late layers shape narrative style, pacing, and closure.

Heads:
- [[Tone Head\|Head-Types-Tone-Head]] maintains narrative emotion and mood  
- [[Persona Head\|Head-Types-Persona-Head]] enforces consistent narrative voice  
- [[Structural-Block Head\|Head-Types-Structural-Block-Head]] controls paragraph scene boundaries  
- [[Delimiter Head\|Head-Types-Delimiter-Head]] stabilizes formatting between scenes or chapters

MLPs:
- [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] maintains tone and genre voice  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] smooths pacing and transitions  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] ensures coherent scene closure

Late layers ensure the narrative retains flow, consistency, and thematic continuity.

---

## Components Involved

### Attention Heads
Key heads include:
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Head-Types-Bridging-Head]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Tone-Head]]  
- [[Head-Types-Persona-Head]]  
- [[Head-Types-Structural-Block-Head]]  
- [[Head-Types-Delimiter-Head]]

### MLP Blocks
Narrative-oriented MLPs encode:
- plot-state vectors  
- character memory and attributes  
- setting/location persistence  
- timeline advancement  
- scene transitions  
- emotional tone and thematic constraints  

MLPs act as the backbone of long-form narrative memory and progression.

### Associated MLP Types

**Early**
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Lexical-Feature-MLP]]

**Middle**
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Task-State-MLP]]  
- [[MLP-Types-Latent-Feature-MLP]]

**Late**
- [[MLP-Types-Style-Modulation-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]] (maintains narrative-state consistency)

---

## Associated Mechanisms
The Narrative-Structure Circuit uses:

- [[Mechanisms-Long-Range-Dependency]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Bridging-Inference]]  
- [[Mechanisms-Sequential-Continuation]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Style-Modulation]]  
- [[Mechanisms-Response-Polishing]]  

Together, they maintain plot logic, character stability, and thematic coherence.

---

## Implementation Details

### Attention Signatures
- strong long-range attention to earlier story segments  
- focus on characters, locations, and temporally relevant words  
- attention alignment on cues like *“later”*, *“the next morning”*, *“months passed”*  
- coreference chains linking characters across chapters  
- attention to paragraph/scene boundaries for pacing

### Residual + MLP Flow
- early residuals encode scene markers and roles  
- middle residuals accumulate narrative-state vectors (characters, setting, unresolved beats)  
- late residuals shape tone, pacing, and stylistic stability  
- final-layer mixing stabilizes narrative voice and plot consistency

### Multi-Layer Processing
Narrative-Structure is a textbook example of **depth-stratified compositional computation**:  
Early → structural cues  
Middle → narrative-state construction  
Late → stylistic/thematic coherence  

See: [[Multi-Layer Processing]].

---

## Behavioral Examples

*“Alice opened the door. She stepped inside.” — maintains character identity across sentences.*

*“In the morning… Later that night… The next week…” — maintains temporal progression.*

*“Because he forgot the key, he couldn’t enter the house.” — preserves causal linkage.*

*Scene remains consistently in a location (“forest”, “apartment”, “castle”) until transitioned.*

*“Continue the story where the hero falls into the river.” — retrieves earlier plot state and continues appropriately.*

---

## Notes
- Larger models form clearer and more stable narrative-state vectors.  
- Narrative drift arises when long-range dependency or semantic routing breaks down.  
- Stylistic circuits (tone, persona) influence narrative voice and genre presentation.  
- Alignment training may constrain depiction of violence or harmful detail in narratives.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Long-Range-Retrieval-Circuit]]  
- [[Circuits-Dialogue-Coherence-Circuit]]  
- [[Circuits-Entity-Tracking-Circuit]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Long-Range-Dependency]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Depth-Model]]
