# Dialogue-Coherence Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Dialogue-Coherence Circuit** is the multi-layer computation that maintains **continuity, consistency, and contextual grounding across multi-turn conversations**.  
It ensures the assistant responds in a way that matches prior dialogue state, preserves persona, and respects past user information.

This circuit enables:
- memory of earlier turns  
- consistent answers across time  
- cross-turn reference resolution  
- stable tone and persona expression  
- coherent multi-turn reasoning and task progression  

It forms the backbone of conversational LLM behavior.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Role & Turn Recognition**
Early layers detect the structural markers of conversation.

Heads:
- [[Instruction Head\|Head-Types-Instruction-Head]] identifies conversational commands  
- [[System-Prompt Head\|Head-Types-System-Prompt-Head]] reads assistant/user role metadata  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detects turn boundaries  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] highlights salient terms in the latest message

MLPs:
- [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] builds turn-structure features  
- [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] marks speaker changes  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] constructs early discourse cues

---

### **2. Middle Phase — Memory Integration & Discourse Reasoning**
Middle layers gather long-range context and produce a **dialogue-state vector**.

Heads:
- [[Long-Range-Dependency Head\|Head-Types-Long-Range-Dependency-Head]] retrieves information from distant turns  
- [[Coreference Head\|Head-Types-Coreference-Head]] links entities across messages  
- [[Router Head\|Head-Types-Router-Head]] directs computation to context-relevant pathways  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] selects earlier messages relevant to the new question

MLPs:
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] maintains entity identity across turns  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] selects which prior turns matter  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] resolves cross-turn references and logical links  
- [[Task-State MLP\|MLP-Types-Task-State-MLP]] maintains dialogue mode (teaching, coding, chatting, counseling)  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapts meaning based on multi-turn history

This stage integrates memory, preferences, commitments, unresolved questions, and context needed for coherent responses.

---

### **3. Late Phase — Persona Shaping, Tone & Coherence Enforcement**
Late layers maintain stylistic and persona consistency.

Heads:
- [[Tone Head\|Head-Types-Tone-Head]] maintains emotional tone  
- [[Persona Head\|Head-Types-Persona-Head]] enforces the assistant’s voice  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] ensures safety-aligned tone  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] maintains structural consistency (paragraphs, list continuity)

MLPs:
- [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] produces stable tone  
- [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] maintains aligned persona  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] refines conversational flow  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes multi-turn continuity

Late layers unify current-turn semantics with global conversation history.

---

## Components Involved

### Attention Heads
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-System-Prompt-Head]]  
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Tone-Head]]  
- [[Head-Types-Persona-Head]]  
- [[Head-Types-Safety-Persona-Head]]  
- [[Head-Types-Format-Consistency-Head]]

### MLP Blocks
MLPs encode:
- latent dialogue-state vectors (preferences, context, commitments)  
- persona and stylistic stability  
- cross-turn memory representations  
- topic continuity  
- suppression of outdated or irrelevant turns  

MLPs are the backbone of conversation memory and multi-turn coherence.

### Associated MLP Types

**Early**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Middle**
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Task-State-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Latent-Feature-MLP]]

**Late**
- [[MLP-Types-Style-Modulation-MLP]]  
- [[MLP-Types-Safety-Persona-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
The Dialogue-Coherence Circuit depends on:

- [[Mechanisms-Long-Range-Dependency]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Bridging-Inference]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Pattern-Completion]] (dialogue rhythm)  
- [[Mechanisms-Style-Modulation]]  

---

## Implementation Details

### Attention Signatures
- long-range retrieval of relevant earlier turns  
- selective focus on user preferences or previous assistant explanations  
- cross-turn coreference alignment  
- suppression of irrelevant or outdated conversation branches  
- persona-aligned attention patterns in late layers  

### Residual + MLP Flow
- early residuals encode turn and role structure  
- middle residuals integrate dialogue-state vectors  
- late residuals enforce tone, persona, and coherence  
- CLTs reveal stable propagation of dialogue memory across depth

### Multi-Layer Processing
Dialogue coherence is a canonical example of **deep contextual integration** across layers.  
See: [[Multi-Layer Processing]].

---

## Behavioral Examples

*“My favorite drink is green tea.” → Later: “What tea should I try?” leads to a response referencing green tea.*

*Persona established at the start remains stable throughout long interactions.*

*User asks a follow-up question referring implicitly to a previous explanation; the model links the prior step to the new query.*

*“That place you mentioned earlier—what was it?” resolves the cross-turn reference correctly.*

*Handling multi-turn tasks such as multi-step coding help, maintaining context across several exchanges.*

---

## Notes
- Coherence improves with scale and instruction tuning.  
- Failures usually stem from semantic-routing errors or insufficient long-range retrieval.  
- Persona consistency emerges largely from late-layer MLP modulation.  
- Safety circuitry may override coherence when required (e.g., harmful requests).  

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Long-Range-Retrieval-Circuit]]  
- [[Circuits-Entity-Tracking-Circuit]]  
- [[Circuits-Semantic-Disambiguation-Circuit]]  
- [[Head-Types-Long-Range-Dependency-Head]]  
- [[Mechanisms-Long-Range-Dependency]]  
- [[Depth-Model]]
