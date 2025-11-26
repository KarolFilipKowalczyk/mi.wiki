# Coreference Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Coreference Circuit** computes coreference resolution: linking a pronoun or nominal mention (e.g., *he*, *she*, *they*, *the car*, *the city*) to the correct antecedent earlier in the context.

This circuit integrates:
- Early **mention detection**,  
- Mid-layer **semantic linking & antecedent selection**, and  
- Late **entity retrieval / insertion** into the logits.

Modern Circuit Tracing (2024–2025) using **Cross-Layer Transcoders (CLTs)** shows coreference as a depth-spanning attribution graph that combines entity identity, semantic similarity, and latent state features. It forms the backbone of entity tracking, narrative coherence, and multi-sentence reasoning.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Mention Detection & Boundary Encoding**
Early layers prepare the representations that allow coreference later on:

- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] marks token boundaries  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] identifies entity-like spans  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] begins clustering mentions  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] writes entity-category markers  
- Crosscoders ensure consistent latent identity features across layers

These layers encode “this is a mention,” forming the seed for later referential reasoning.

---

### **2. Middle Phase — Semantic Resolution & Antecedent Selection**
This is the computational core of the circuit.

- [[Coreference Head\|Head-Types-Coreference-Head]] computes similarity between the pronoun/mention and potential antecedents  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] links compatible mentions  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] filters candidate entities based on contextual relevance

MLPs refine entity identity and perform cross-sentence binding:
- [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] maintains and updates entity states  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] infers links between semantically related terms (*car* → *vehicle*)  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] aligns pronoun semantics with antecedent features  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] picks the best antecedent candidates  

CLTs reveal causal edges such as:

*mention-feature(pronoun) → similarity-feature(entity X) → antecedent-selected(entity X)*

---

### **3. Late Phase — Entity Retrieval, Movement & Stabilization**
Late layers insert the resolved entity into the model’s prediction.

- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] retrieves or copies the correct antecedent  
- Competing candidates are suppressed through  
  - [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]]  
  - [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]]  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] reveals how entity-state vectors transition into output logits

Attribution graphs often show a final sequence of operations:

*selected-entity-state → amplification → logit insertion*

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]] — boundary detection  
- [[Head-Types-Local-Pattern-Head]] — entity/mention pattern cues  
- [[Head-Types-Reference-Resolution-Head]] — linking early mentions  
- [[Head-Types-Coreference-Head]] — pronoun ↔ antecedent matching  
- [[Head-Types-Topic-Relevance-Head]] — filters candidates  
- [[Head-Types-Name-Mover-Head]] — final entity insertion  

### MLP Blocks
MLPs provide the majority of **entity identity propagation**, **role selection**, and **semantic refinement**:

- store and update entity-state vectors  
- integrate pronoun semantics with candidate entities  
- suppress distractor entities  
- prepare resolved entities for logit projection

### Associated MLP Types

**Early (mention detection & feature construction)**
- [[MLP-Types-Lexical-Feature-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]

**Middle (semantic resolution & linking)**
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]

**Late (entity retrieval & stabilization)**
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
The circuit implements or relies on:

- [[Mechanisms-Coreference]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Semantic-Disambiguation]]  
- [[Mechanisms-Local-Pattern-Detection]]  
- [[Mechanisms-Sequential-Continuation]] (list-like references)  
- [[Mechanisms-Next-Token-Structuring]] (grammatical correctness)

---

## Implementation Details

### Attention Patterns
Typical attribution signatures include:

- **pronoun → antecedent** attention spike  
- attention to multiple earlier mentions of the same entity  
- long-range jumps for entity definitions or descriptions  
- negative attention or suppressive features applied to incorrect entities

### Residual Pathway & Feature Flow
CLT-based mapping shows:

1. Early layers encode mention boundaries and lexical signals  
2. Middle layers compute entity similarity and select an antecedent  
3. Late layers amplify the correct entity-state vector and move it into logits

See: [[Multi-Layer Processing]].

---

## Behavioral Examples

### Simple pronoun resolution
*"Alice met Bob. She smiled."*  
→ resolves *She → Alice*

### Repeated entity linking
*"The city was quiet at night. The city"*  
→ links to the earlier mention of *the city*

### Semantic coreference
*"John bought a car. The vehicle was red."*  
→ *vehicle* → *car* using Bridging-Inference and Semantic-Transformation MLPs

### Role-dependent reference
*"Tom told Bill that he should leave."*  
→ attends to the syntactic and semantic structure to resolve *he*

---

## Notes
- Strongly scale-dependent: larger models perform deeper semantic coreference.  
- Interacts with Entity Tracking, Factual Retrieval, and Induction.  
- RLHF and instruction tuning influence pronoun resolution priorities.  
- One of the clearest demonstrations of multi-layer semantic reasoning.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Coreference]]  
- [[Head-Types-Coreference-Head]]  
- [[Head-Types-Reference-Resolution-Head]]  
- [[Depth-Model]]
