# Factual Retrieval Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Factual Retrieval Circuit** is the depth-spanning computation that retrieves **stored factual knowledge** — entities, attributes, definitions, world facts — and routes it into the model’s output.

This circuit integrates:
- attention-based **question parsing**  
- mid-layer **knowledge activation** through MLPs  
- late-layer **fact selection and insertion** into logits  

Modern Circuit Tracing (2024–2025) using **Cross-Layer Transcoders (CLTs)** and **Crosscoders** shows a clear causal pipeline:

1. identify what fact is requested  
2. activate latent factual representations  
3. suppress distractor knowledge  
4. move the correct fact token(s) into output logits  

Factual Retrieval is foundational for QA, encyclopedic knowledge, and world-model–based reasoning.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Entity & Topic Identification**
Early layers determine *what is being asked* and *which entity/topic* the model must retrieve.

Components highlighted by CLTs:

- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] marks token boundaries  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] identifies name/entity-like spans  
- [[Instruction Head\|Head-Types-Instruction-Head]] detects that a question or request is being asked  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] highlights query-focus tokens (e.g., *capital*, *Einstein*, *DNA*)  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] builds early semantic cues  

Crosscoder-aligned features ensure consistent entity/topic directions across layers.

---

### **2. Middle Phase — Knowledge Activation & Semantic Routing**
The core of the circuit: activating the correct latent fact.

- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] retrieves relevant prompt context and global cues  
- [[Router Head\|Head-Types-Router-Head]] routes to knowledge-related subspaces  
- [[Implicit-RAG-Routing Head\|Head-Types-Implicit-RAG-Routing-Head]] simulates retrieval-like behavior  
- MLPs handle most of factual memory and activation:

  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] activates entity-specific attributes  
  - [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] retrieves structured fact schemas  
  - [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] refines fact vectors  
  - [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] selects the correct knowledge subspace  
  - [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] focuses on the relevant arguments  

CLT attribution graphs show *pooled fact clusters* (distributed memories) being sharpened into a single factual direction.

*fact-cluster → context-filtering → selected-fact vector*

---

### **3. Late Phase — Fact Selection & Logit Integration**
Late layers decide **which fact is correct** and insert it into the logits.

- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] copies fact tokens into the output  
- [[Fact Head\|Head-Types-Fact-Head]] boosts factual tokens, especially proper nouns  
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforces structural answer formats  
- MLPs finalize the fact:

  - [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] suppresses similar or distractor facts  
  - [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] refines final representation  
  - [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes BERT-style or GPT-style factual answers  
  - [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] reveals feature-to-feature fact-routing edges

CLTs show late-layer causal edges of the form:

*topic-feature → fact-feature → output-token(logit dominance)*

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]]  
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Implicit-RAG-Routing-Head]]  
- [[Head-Types-Name-Mover-Head]]  
- [[Head-Types-Fact-Head]]

### MLP Blocks
MLPs are the **core memory component** in Factual Retrieval:

- store distributed factual knowledge (entity properties, definitions, world facts)  
- activate the correct fact given a query  
- suppress distractors  
- refine the representation and shape final logits  

### Associated MLP Types

**Early (entity detection & question understanding)**
- [[MLP-Types-Lexical-Feature-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Instruction-Cue-MLP]]

**Middle (knowledge activation & routing)**
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Routing-Control-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]

**Late (fact selection & output integration)**
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
This circuit implements or depends on:

- [[Mechanisms-Factual-Recall]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Schema-Retrieval]]  
- [[Mechanisms-Pattern-Completion]]  

---

## Implementation Details

### Attention Signatures
- strong jumps to query-defining tokens (*capital*, *birthplace*, *inventor*)  
- global attention to entity-defining or attribute-defining sentences  
- disambiguation between similar entities or concepts  
- suppression of partial matches (e.g., “Paris Hilton” vs “Paris, France”)

### Residual + MLP Flow
CLT maps show:

- mid-layer MLPs activate latent fact clusters  
- residual stream carries a **fact-state** representation  
- late heads and MLPs project the fact into logit space  
- suppressors eliminate irrelevant knowledge traces

### Multi-Layer Processing
Factual Retrieval demonstrates **attention-driven routing + MLP-driven memory**.

See: [[Multi-Layer Processing]]

---

## Behavioral Examples

### Simple factual QA
*"What is the capital of Japan?"*  
→ *Tokyo*

### Entity attribute recall
*"What is Einstein famous for?"*  
→ *the theory of relativity*

### Definition recall
*"What is photosynthesis?"*  
→ biological definition retrieved from latent memory

### Topic disambiguation
*"Tell me about Paris."*  
→ chooses “Paris, the city” vs “Paris Hilton” depending on context

### Indirect factual retrieval
*"Where was the writer of '1984' born?"*  
→ resolves *writer of 1984 → George Orwell → Motihari, India*

---

## Notes
- Strongly scale-dependent: deeper models produce sharper factual recall.  
- Knowledge is distributed: no single “knowledge neuron.”  
- Many retrieval failures trace to **semantic routing errors**, not missing memory.  
- Factual Retrieval interacts with reasoning circuits when multi-hop inference is required.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Factual-Recall]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Head-Types-Name-Mover-Head]]  
- [[Depth-Model]]
