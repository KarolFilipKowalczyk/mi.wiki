# Circuits Index

This page provides a complete index of all documented circuits — multi-layer computational pipelines that implement complex behaviors by coordinating attention heads, MLPs, and latent features across transformer depth.

## What Are Circuits?

**Circuits** are multi-layer computational pipelines that combine:

- **Multiple depth layers** (Early → Middle → Late → Final)
- **Multiple mechanisms** working in sequence or parallel
- **Multiple component types** (attention heads + MLPs working together)

Think of circuits as **horizontal integration** across the vertical stack organization:
- **Stacks** organize by function (top-to-bottom: what the model does)
- **Circuits** show information flow (horizontal: how computation unfolds across layers)

---

## Modern Circuit Reconstruction

Since 2024–2025, circuit reconstruction has shifted from hand-drawn sketches to **causal, feature-level graphs** powered by new methods:

- **[[Methods-Circuit-Tracing]]**  
  Uses Cross-Layer Transcoders (CLTs) and attribution graphs to reconstruct end-to-end feature→feature causal paths.

- **[[MLP-Types-Cross-Layer-Transcoder]]**  
  Models the computation of MLP blocks to expose how upstream features transform into downstream features.

- **[[Methods-Crosscoders]]**  
  Provides stable, cross-layer feature dictionaries so circuits can be expressed in consistent latent units.

These tools are now the primary way we:

- Localize which components participate in a circuit  
- Trace feature propagation across layers  
- Validate circuits with interventions and replacement tests

The table below lists circuits at a high level; the **detailed shape** of each one is documented on its own page, often including depth-by-depth attribution graphs.

---

## How to Use This Table

- **Circuit:** Click through to see detailed processing stages and component integration.  
- **What it does:** Brief description of the computational behavior.  
- **Mechanisms:** The computational transformations coordinated by this circuit.  
- **Depth span:** Where the circuit operates across model layers.  
- **Status:** Documentation and research maturity.

**Circuit complexity:** Simple circuits coordinate 2–3 mechanisms and a handful of components; complex circuits integrate 4–5+ mechanisms across multiple depth transitions.

**Depth ranges:**
- **Early** (0.00–0.25): Surface processing, detection, initial features  
- **Middle** (0.25–0.70): Core computation, knowledge, reasoning  
- **Late** (0.70–0.88): Integration, routing, strategy  
- **Final** (0.88–1.00): Constraints, safety, formatting, completion

---

| Circuit | What it does | Mechanisms | Depth span | Status |
|---------|--------------|------------|------------|--------|
| [[IOI Circuit\|Circuits-IOI-Circuit]] | Identifies the correct entity in Indirect Object Identification (IOI) setups and copies it into the output. | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | Early, Middle, Late | Well-characterized |
| [[Induction Circuit\|Circuits-Induction-Circuit]] | Implements induction: copies tokens or patterns that appear later in the sequence, enabling in-context learning. | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | Early, Middle, Late | Well-characterized |
| [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] | Tracks entities (people, objects, concepts) across long contexts and keeps their state consistent. | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | Early, Middle, Late | Characterized |
| [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] | Retrieves stored facts from parameter space given an entity or cue. | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]], [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | Middle, Late | Characterized |
| [[Coreference Circuit\|Circuits-Coreference-Circuit]] | Resolves pronouns and other references to the correct antecedent. | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | Early, Middle | Characterized |
| [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] | Performs sequential logical reasoning and multi-step inference, sometimes including counterfactual branches. | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]], [[Counterfactual Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | Middle, Late, Final | Characterized |
| [[Chain-of-Thought Circuit\|Circuits-Chain-of-Thought-Circuit]] | Produces chain-of-thought style intermediate steps and explanations. | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]], [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | Middle, Late, Final | Characterized |
| [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] | Parses instructions, identifies tasks, and routes behavior accordingly. | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]], [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | Early, Middle, Late | Characterized |
| [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] | Routes between different internal modes (chat, coding, analysis, etc.) based on input signals. | [[Routing Control Mechanism\|Mechanisms-Routing-Control]], [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | Early, Middle, Late | Characterized |
| [[Safety Pipeline\|Circuits-Safety-Pipeline]] | Progressive safety cascade: content detection → safety classification → policy enforcement → refusal and redirection. | [[Content Detection Mechanism\|Mechanisms-Content-Detection]], [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]], [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | Early, Middle, Late, Final | Characterized |
| [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]] | Applies policy rules to decide when and how to refuse, warn, or redirect the user. | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | Early, Late, Final | Characterized |
| [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] | Enforces structured outputs such as lists, JSON, tables, and code blocks. | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]], [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]], [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | Early, Late, Final | Characterized |
| [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] | Aligns structural patterns between inputs and outputs (e.g., preserving sectioning, bullet structure, or schema). | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]], [[Depth-Spanning Coordination\|Mechanisms-Depth-Spanning-Coordination]] | Early, Middle, Late | Characterized |
| [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] | Resolves ambiguous meanings using context and world knowledge. | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]], [[Coreference Mechanism\|Mechanisms-Coreference]] | Early, Middle | Under investigation |
| [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] | Maintains long-range narrative structure: plot threads, foreshadowing, and callbacks. | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]], [[Depth-Spanning Coordination\|Mechanisms-Depth-Spanning-Coordination]] | Middle, Late | Under investigation |
| [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] | Maintains topic continuity, speaker roles, and discourse coherence over multiple turns. | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | Early, Middle, Late | Under investigation |
| [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] | Retrieves information from far back in the context, including earlier turns or documents. | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]], [[Early Knowledge Activation Mechanism\|Mechanisms-Early-Knowledge-Activation]] | Middle, Late | Under investigation |
| [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] | Fills structured templates, forms, and repeated patterns in a consistent way. | [[Next Token Structuring Mechanism\|Mechanisms-Next-Token-Structuring]], [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | Middle, Late, Final | Under investigation |

----

**Related Pages:**
- [[Mechanisms]] — Computational transformations organized by stack  
- [[Head-Types]] — Attention head components organized by mechanism  
- [[MLP-Types]] — MLP components organized by mechanism  
- [[Depth-Model]] — Functional zones across model depth
