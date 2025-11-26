# Semantic Disambiguation Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Semantic Disambiguation Circuit** is the multi-layer computation that resolves ambiguous meaning — deciding which entity, sense, clause, or interpretation is correct when multiple are plausible.  
It integrates contextual cues, entity-role features, topic relevance, and semantic compatibility across depth to stabilize a single coherent meaning.

This circuit underlies:
- pronoun resolution when multiple antecedents are possible  
- word-sense disambiguation  
- syntactic ambiguity resolution  
- semantic role interpretation in reasoning tasks  

It works alongside the Coreference, Entity Tracking, and Semantic Routing circuits.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Cue Detection**
Early layers gather structural and lexical signals that mark potential ambiguity.

Heads:
- [[Previous-Token Head\|Head-Types-Previous-Token-Head]]  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]]  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]]

These detect:
- possible antecedents  
- clause boundaries  
- comma or modifier placement  
- multi-sense words with ambiguous contexts  

---

### **2. Middle Phase — Meaning Competition & Selection**
Middle layers evaluate competing interpretations and select the semantically consistent one.

Heads:
- [[Coreference Head\|Head-Types-Coreference-Head]] computes similarity between ambiguous token and candidate meanings  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] focuses on meaning-defining context  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] integrates long-range cues  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] maintains internal consistency

MLPs:
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapts meaning to context  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] builds sense-distinguishing features  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] isolates disambiguation-relevant regions  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] fills inferential gaps to pick the correct interpretation

These layers perform the core sense-selection step.

---

### **3. Late Phase — Meaning Stabilization & Output Routing**
Late layers stabilize the chosen interpretation and route it to the output.

Heads:
- [[Router Head\|Head-Types-Router-Head]] sends computation down the chosen meaning pathway  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] enforces consistency with prior logic  
- Name-mover-type heads may insert the resolved entity where needed  
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] supports grammatical consistency

MLPs:
- [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] suppresses incompatible meanings  
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] maintains resolved entity/sense vectors  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes final meaning

The result is a single cohesive interpretation propagated into subsequent circuits.

---

## Components Involved

### Attention Heads
- [[Head-Types-Reference-Resolution-Head]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Head-Types-Router-Head]]

### MLP Blocks
MLPs encode:
- latent sense clusters  
- contextual compatibility signals  
- semantic similarity or role match  
- suppression vectors for discarded interpretations  

MLPs often carry the strongest meaning-resolution features in the circuit.

### Associated MLP Types

**Early / Middle**
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]

**Middle / Late**
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]] (stabilizes meaning across depth)

---

## Associated Mechanisms
This circuit implements or interacts with:

- [[Mechanisms-Semantic-Disambiguation]]  
- [[Mechanisms-Coreference]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Next-Token-Structuring]]

---

## Implementation Details

### Attention Signatures
- early broad attention from ambiguous tokens to all plausible candidates  
- mid-layer narrowing to the semantically compatible interpretation  
- late-layer reinforcement of the resolved meaning  
- topic-sensitive attention to long-range semantic cues  

### Residual + MLP Flow
Residual streams carry pool-of-candidates meaning vectors.  
Middle → late MLPs sharpen these into a single committed interpretation by amplifying one meaning and suppressing alternatives.

### Multi-Layer Processing
Semantic Disambiguation shows the classic pattern:
- Early collection of candidates  
- Mid-layer selective inference  
- Late stabilization of chosen meaning  

See: [[Multi-Layer Processing]].

---

## Behavioral Examples

*“Tom thanked Bill because he was helpful.” — the circuit resolves which person “he” refers to based on context.*

*“The bat flew out of the cave.” — selects the animal sense of “bat,” not the sports equipment.*

*“She saw the man with the telescope.” — chooses the plausible attachment (who has the telescope).*

*“Jim told Bob that he should leave.” — resolves “he” using structural and semantic cues.*

---

## Notes
- Disambiguation strength rises sharply with model size.  
- Larger models lean more on semantic and role features than on surface cues.  
- This circuit closely interacts with Coreference, Entity Tracking, and Reasoning circuits.  
- Failures often arise from mid-layer competition rather than late-layer output behavior.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Semantic-Disambiguation]]  
- [[Mechanisms-Coreference]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Head-Types-Reference-Resolution-Head]]  
- [[Head-Types-Coreference-Head]]  
- [[Depth-Model]]
