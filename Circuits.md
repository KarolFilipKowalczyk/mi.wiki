# Circuits Index

This page provides a complete index of all documented circuits - multi-component computational pathways that integrate multiple mechanisms across transformer depth to implement complex behaviors.

## What Are Circuits?

**Circuits** are multi-layer computational pipelines that combine multiple mechanisms into integrated behaviors. Unlike individual mechanisms (which describe single computational transformations), circuits show how transformers coordinate computation across:

- **Multiple depth layers** (Early → Middle → Late → Final)
- **Multiple mechanisms** working in sequence or parallel
- **Multiple component types** (attention heads + MLPs working together)

Think of circuits as **horizontal integration** across the vertical stack organization:
- **Stacks** organize by function (top-to-bottom: what the model does)
- **Circuits** show information flow (horizontal: how computation unfolds across layers)

## How to Use This Table

- **Circuit:** Click through to see detailed processing stages and component integration
- **What it does:** Brief description of the computational behavior
- **Mechanisms:** The computational transformations coordinated by this circuit
- **Depth span:** Where the circuit operates across model layers
- **Status:** Documentation and research maturity

**Circuit complexity:** Simple circuits coordinate 2-3 mechanisms; complex circuits integrate 4-5+ mechanisms across multiple depth transitions.

**Depth ranges:**
- **Early** (0.00-0.25): Surface processing, detection, initial features
- **Middle** (0.25-0.70): Core computation, knowledge, reasoning
- **Late** (0.70-0.88): Integration, routing, strategy
- **Final** (0.88-1.00): Constraints, safety, formatting, completion

---

| Circuit | What it does | Mechanisms | Depth span | Status |
|---------|--------------|------------|------------|--------|
| [[IOI Circuit\|Circuits-IOI-Circuit]] | Identifies correct indirect object in multi-entity contexts through entity tracking, role assignment, and competitive selection | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]], [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | Early, Middle, Late | Well-characterized |
| [[Induction Circuit\|Circuits-Induction-Circuit]] | Implements A-B...A → B pattern matching to enable in-context learning and few-shot capabilities | [[Induction Mechanism\|Mechanisms-Induction]], [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | Early, Middle, Late | Well-characterized |
| [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] | Tracks entity properties and states across long contexts, maintaining identity through different forms and references | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]], [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | Early, Middle, Late | Characterized |
| [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] | Retrieves factual information from model parameters and routes it to output positions for generation | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]], [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | Middle, Late | Characterized |
| [[Coreference Circuit\|Circuits-Coreference-Circuit]] | Resolves pronouns and descriptions to their referent entities through syntactic and semantic analysis | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | Early, Middle | Characterized |
| [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] | Performs sequential logical reasoning with intermediate conclusions through coordinated multi-step processing | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]], [[Logical Inference Mechanism\|Mechanisms-Logical-Inference]], [[Counterfactual Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | Middle, Late, Final | Characterized |
| [[Chain-of-Thought Circuit\|Circuits-Chain-of-Thought-Circuit]] | Structures step-by-step reasoning chains for transparency, maintaining reasoning coherence across generation | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]], [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]], [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | Middle, Late, Final | Characterized |
| [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] | Interprets user instructions, determines task mode, and configures processing strategies accordingly | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]], [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | Early, Middle, Late | Characterized |
| [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] | Routes different query types to appropriate processing strategies based on task classification | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]], [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | Early, Middle, Late | Characterized |
| [[Safety Pipeline\|Circuits-Safety-Pipeline]] | Progressive safety filtering from early detection through middle classification to final refusal with alternatives | [[Content Detection Mechanism\|Mechanisms-Content-Detection]], [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]], [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | Early, Middle, Late, Final | Characterized |
| [[Policy Enforcement Circuit\|Circuits-Policy-Enforcement-Circuit]] | Modulates generation away from policy violations through soft steering and hard refusal interventions | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | Early, Late, Final | Characterized |
| [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] | Ensures outputs match specified formats (JSON, XML, YAML) with syntax correctness and consistency polish | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]], [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]], [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]], [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | Early, Late, Final | Characterized |
| [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] | Maintains hierarchical document organization, tracking sections and structural boundaries throughout generation | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]], [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]], [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | Early, Middle, Late | Characterized |
| [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] | Resolves semantic and structural ambiguity using contextual information and discourse coherence | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]], [[Coreference Mechanism\|Mechanisms-Coreference]] | Early, Middle | Under investigation |
| [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] | Maintains narrative consistency, character states, and plot progression across long-form story generation | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]], [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | Middle, Late | Under investigation |
| [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] | Maintains multi-turn dialogue coherence with speaker tracking and topic continuity across conversation | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]], [[Context Selection Mechanism\|Mechanisms-Context-Selection]], [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | Early, Middle, Late | Under investigation |
| [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] | Retrieves information from distant context positions (50+ tokens) maintaining connections without degradation | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]], [[Context Selection Mechanism\|Mechanisms-Context-Selection]], [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | Middle, Late | Under investigation |
| [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] | Retrieves schemas and populates them with contextually appropriate content for structured generation tasks | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]], [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]], [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]], [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | Middle, Late, Final | Under investigation |

----

**Related Pages:**
- [[Mechanisms]] - Computational transformations organized by stack
- [[Head-Types]] - Attention head components organized by mechanism
- [[MLP-Types]] - MLP components organized by mechanism
- [[Depth-Model]] - Functional zones across model depth
