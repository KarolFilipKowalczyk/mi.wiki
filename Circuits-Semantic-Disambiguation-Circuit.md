## Summary
The **Semantic Disambiguation Circuit** is the multi-layer computation that resolves ambiguity in meaning — selecting the correct interpretation when a token, phrase, clause, or entity could refer to multiple things.  
It integrates contextual cues, entity/role information, and semantic features across depth to produce a coherent interpretation before output.

This circuit underlies pronoun disambiguation, word-sense disambiguation, syntactic ambiguity resolution, and contextual interpretation in reasoning tasks.

---

## High-Level Flow (E → M → L)

1. **Early (cue detection)**  
   - Local-Pattern and Previous-Token Heads capture surface-level clues.  
   - Reference-Resolution Heads detect potential antecedents or meanings.  
   - Structure cues (comma placement, clause boundaries) are encoded.  
   See: [[Depth Model/Early]]

2. **Middle (meaning competition + selection)**  
   - Coreference Heads compute semantic similarity between reference and candidates.  
   - Topic-Relevance and Global-Attention Heads gather meaning-defining context.  
   - Semantic-Disambiguation MLPs activate latent sense/meaning features.  
   See: [[Depth Model/Middle]]

3. **Late (resolution + output routing)**  
   - Router Heads and Reasoning-Oversight Heads stabilize the chosen interpretation.  
   - Name-Mover or value-insertion heads may insert the resolved entity or concept.  
   - Output-Schema Heads maintain grammatical consistency.  
   See: [[Depth Model/Late]]

The result is a stable, context-driven interpretation that flows into later mechanisms and circuits.

---

## Components Involved

### Attention Heads
- [[Head Types/Reference-Resolution Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Router Head]]

### MLP Blocks
MLPs contribute by:
- encoding latent meaning/sense clusters  
- tracking semantic role and context compatibility  
- suppressing interpretations inconsistent with the context  
- propagating the “resolved meaning” forward into late layers  

MLPs often carry the strongest semantic disambiguation representations.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early/Middle Stage (sense clustering & selection):**
- [[MLP Types/Feature-Construction MLP]] (builds sense-distinguishing features)
- [[MLP Types/Semantic-Transformation MLP]] (adapts meanings based on context)
- [[MLP Types/Context-Selection MLP]] (selects disambiguation-relevant context)
- [[MLP Types/Bridging-Inference MLP]] (resolves ambiguity through inference)

**Middle/Late Stage (meaning stabilization):**
- [[MLP Types/Relevance-Filtering MLP]] (suppresses incorrect sense interpretations)
- [[MLP Types/Entity-Integration MLP]] (maintains resolved entity meanings)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes selected meaning)

MLPs encode sense clusters and propagate resolved meanings through late layers.

---

## Associated Mechanisms
This circuit implements:

- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Next-Token Structuring]]

---

## Implementation Details

### Attention Signatures
- attention from ambiguous token → multiple earlier candidates (Early)  
- narrowing attention to one meaning → suppression of others (Middle)  
- consistent focus on the resolved meaning in Late layers  
- broad topic-sensitive attention for semantic cues  

### Residual + MLP Flow
Residual stream maintains candidate meanings.  
MLPs sharpen the final meaning-choice by amplifying one interpretation and suppressing others.

### Multi-Layer Processing
Semantic Disambiguation is a quintessential distributed circuit: early collection, mid-layer selection, late reinforcement.  
See also: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Pronoun ambiguity**
    
    "Tom thanked Bill because he was helpful."
    → Circuit selects correct “he” based on context.

**Word sense disambiguation**
    
    "The bat flew out of the cave."
    → selects the animal sense of “bat”.

**Attachment ambiguity**
    
    "She saw the man with the telescope."
    → chooses plausible attachment based on context.

**Semantic role consistency**
    
    "Jim told Bob that he should leave."
    → circuit evaluates sentence structure + semantics to resolve “he”.

---

## Notes
- Semantic Disambiguation increases markedly with model scale.  
- Larger models rely more on deep semantic features and less on surface-form cues.  
- This circuit interacts frequently with Coreference and Entity Tracking circuits.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Head Types/Reference-Resolution Head]]  
- [[Head Types/Coreference Head]]  
- [[Depth Model]]