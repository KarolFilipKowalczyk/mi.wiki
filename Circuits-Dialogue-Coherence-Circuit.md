# Dialogue Coherence Circuit

_Last Verified: 2025-11 • Status: Characterized_

**Note:** This page integrates the formerly separate "Narrative Structure Circuit" into the Dialogue Coherence Circuit. Narrative structure is now described as a specialized form of coherence tracking—dialogue represents turn-based conversational narrative, while story generation represents longer-form narrative coherence.

---

## Summary
The **Dialogue Coherence Circuit** is the multi-layer computation that maintains **continuity, consistency, and contextual grounding across multi-turn conversations and narrative passages**.  

This circuit ensures that:
- **In conversations:** The assistant responds in a way that matches prior dialogue state, preserves persona, and respects past user information
- **In narratives:** Characters, settings, plot progression, temporal order, and thematic continuity remain consistent across long passages

This circuit enables:
- memory of earlier turns or story events  
- consistent answers and narrative elements across time  
- cross-turn/cross-scene reference resolution  
- stable tone and persona expression  
- coherent multi-turn reasoning and task progression  
- character and setting consistency over paragraphs  
- maintenance of timelines and causal chains  
- genre-consistent voice in long-form generation  

It forms the backbone of conversational LLM behavior and narrative generation capability.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Role, Turn, Scene & Boundary Recognition**
Early layers detect the structural markers of conversation or narrative.

#### For Dialogue:
Heads:
- [[Instruction Head\|Head-Types-Instruction-Head]] identifies conversational commands  
- [[System-Prompt Head\|Head-Types-System-Prompt-Head]] reads assistant/user role metadata  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detects turn boundaries  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] highlights salient terms in the latest message

#### For Narrative:
Heads:
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] captures clause, sentence, and scene boundaries  
- [[Instruction Head\|Head-Types-Instruction-Head]] identifies narrative-continuation or analysis tasks  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] highlights characters, places, objects, time cues  

MLPs (shared across both modes):
- [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] builds turn/scene-structure features  
- [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] marks speaker changes or scene transitions  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] constructs early discourse/narrative cues  
- [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] processes markers ("suddenly", "later", "meanwhile", "next")

---

### **2. Middle Phase — Memory Integration, State Tracking & Causal/Temporal Linking**
Middle layers gather long-range context and produce a **dialogue-state vector** or **narrative-state vector**.

#### Core Operations (Both Modes):
Heads:
- [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]] retrieves information from distant turns or earlier scenes, motivations, and unresolved arcs  
- [[Coreference Head\|Head-Types-Coreference-Head]] links entities across messages or story segments  
- [[Entity-Head\|Head-Types-Entity-Head]] tracks character/entity identity and properties  
- [[State-Tracking Head\|Head-Types-State-Tracking-Head]] maintains evolving character/entity states  
- [[Router Head\|Head-Types-Router-Head]] directs computation to context-relevant pathways  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] selects earlier messages/scenes relevant to the current generation

MLPs:
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] maintains entity/character identity across turns or scenes  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] selects which prior turns/events matter  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] resolves cross-turn/cross-scene references and logical/causal links  
- [[Task-State MLP\|MLP-Types-Task-State-MLP]] maintains dialogue mode (teaching, coding, chatting) or narrative mode (genre, style)  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapts meaning based on multi-turn/multi-scene history  
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] retrieves conversation patterns or narrative templates

#### Dialogue-Specific Operations:
This stage integrates memory, preferences, commitments, unresolved questions, and context needed for coherent responses.

#### Narrative-Specific Operations:
This stage integrates character motivations, plot arcs, causal chains, temporal progression, and thematic continuity. The model maintains representations of:
- Who is present in the current scene
- What has happened so far
- Unresolved conflicts or questions
- Temporal relationships between events
- Character goals and emotional states

---

### **3. Late Phase — Persona Shaping, Tone, Coherence Enforcement & Narrative Consistency**
Late layers maintain stylistic and persona consistency, ensure narrative coherence, and stabilize output.

Heads:
- [[Tone Head\|Head-Types-Tone-Head]] maintains emotional tone and genre-appropriate voice  
- [[Persona Head\|Head-Types-Persona-Head]] enforces the assistant's voice or narrative perspective  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] ensures safety-aligned tone  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] maintains structural consistency (paragraphs, list continuity, scene formatting)  
- [[Sectioning Head\|Head-Types-Sectioning-Head]] manages scene transitions and structural boundaries

MLPs:
- [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] produces stable tone and genre-consistent voice  
- [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] maintains aligned persona  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] refines conversational flow or narrative prose  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes multi-turn/multi-scene continuity and prevents narrative drift

Late layers unify current-turn/current-scene semantics with global conversation history or narrative arc.

---

## Components Involved

### Attention Heads
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-System-Prompt-Head]]  
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Entity-Head]]  
- [[Head-Types-State-Tracking-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Tone-Head]]  
- [[Head-Types-Persona-Head]]  
- [[Head-Types-Safety-Persona-Head]]  
- [[Head-Types-Format-Consistency-Head]]  
- [[Head-Types-Sectioning-Head]]

### MLP Blocks
MLPs encode and maintain:
- **Turn/scene structure** and boundaries  
- **Entity/character identity** across context  
- **Dialogue/narrative state vectors** (who, what, when, why)  
- **Context relevance** signals  
- **Cross-turn/cross-scene references** and causal links  
- **Task/genre mode** persistence  
- **Tone and persona** consistency  
- **Temporal and causal chains**  
- **Unresolved plot/conversation threads**

### Associated MLP Types

**Early (boundary & structure detection)**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Lexical-Feature-MLP]]

**Middle (memory integration & state tracking)**
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Task-State-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]  
- [[MLP-Types-Semantic-Integration-MLP]]

**Late (consistency & stabilization)**
- [[MLP-Types-Style-Modulation-MLP]]  
- [[MLP-Types-Safety-Persona-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]

---

## Associated Mechanisms
The Dialogue Coherence Circuit coordinates:

- [[Mechanisms-Coreference]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Long-Range-Dependency]]  
- [[Mechanisms-Context-Selection]]  
- [[Mechanisms-Bridging-Inference]]  
- [[Mechanisms-Multi-Layer-Processing]]

---

## Implementation Details

### Attention Signatures
- **Long-range jumps** back to previous turns or key story moments  
- **Entity-focused patterns** linking mentions of the same character/entity  
- **Boundary sensitivity** around turn markers or scene transitions  
- **Temporal ordering** patterns (before, after, meanwhile)  
- **Causal chain patterns** (because, therefore, as a result)

### Residual + MLP Flow
The residual stream carries a **dialogue-state** or **narrative-state vector** that accumulates:
- Who is involved (entities, characters, speakers)
- What has been said/what has happened (facts, events, commitments)
- Current emotional/tonal register
- Unresolved threads or questions
- Temporal position in the conversation/story

MLPs continuously update and refine this state vector across depth.

See: [[Multi-Layer Processing|Multi-Layer-Processing]]

---

## Behavioral Examples

### Dialogue: Multi-turn memory
**Turn 1:** *"My name is Sarah and I love hiking."*  
**Turn 2:** *"What should I do this weekend?"*  
**Turn 3 Response:** *"Since you love hiking, Sarah, you might enjoy exploring [nearby trail]."*

→ Circuit maintains name and preference across turns.

### Dialogue: Persona consistency
**Turn 1:** *"Please be concise."*  
**Turn 2:** *"Explain machine learning."*  
**Turn 3 Response:** *(Brief, direct explanation)*

→ Circuit preserves conciseness instruction.

### Narrative: Character consistency
**Paragraph 1:** *"Elena was a cautious person, always planning ahead."*  
**Paragraph 3:** *"When the opportunity arose, Elena carefully considered all possible outcomes before deciding."*

→ Circuit maintains Elena's cautious personality trait.

### Narrative: Temporal coherence
**Scene 1:** *"The sun was setting as Maria left the café."*  
**Scene 2:** *"By the time she reached home, darkness had fallen completely."*

→ Circuit tracks temporal progression from sunset to night.

### Narrative: Plot consistency
**Chapter 1:** *"The ancient key was hidden in the library."*  
**Chapter 3:** *"Marcus remembered the key from the library and realized it might open the locked door."*

→ Circuit maintains plot elements and causal connections.

---

## Notes
- Strongly benefits from long context windows and attention span.  
- Failure modes include forgetting earlier turns/events, contradicting prior statements, losing character traits, or temporal inconsistencies.  
- Enhanced by conversational fine-tuning, instruction following training, and RLHF for coherence.  
- The same core mechanisms serve both dialogue and narrative coherence—the difference is primarily in structure (turn-based vs. scene-based) and content domain (conversation vs. story).  
- This circuit is one of the most context-dependent in the model, relying heavily on long-range dependency mechanisms.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Coreference]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Long-Range-Dependency]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Entity-Head]]  
- [[Depth-Model]]

---

## Historical Note
This page previously existed as two separate circuits: "Dialogue Coherence Circuit" (conversation tracking) and "Narrative Structure Circuit" (story coherence). They have been merged as they rely on the same underlying mechanisms for maintaining coherence across extended context, with dialogue representing turn-based conversational narrative and stories representing longer-form narrative coherence. The same attention heads, MLPs, and mechanisms support both modes.
