# Circuits Index

This page provides a complete index of all documented circuits - multi-component computational pathways that integrate multiple mechanisms across transformer depth to implement complex behaviors.

## What Are Circuits?

**Circuits** are multi-layer computational pipelines that combine multiple mechanisms into integrated behaviors. Unlike individual mechanisms (which describe single computational transformations), circuits show how transformers coordinate computation across:

- **Multiple depth layers** (Early → Middle → Late → Final)
- **Multiple mechanisms** working in sequence or parallel
- **Multiple component types** (attention heads + MLPs working together)

Think of circuits as **horizontal integration** across the vertical stack organization:
- **Stacks** organize by function (top-to-bottom: what transformers do)
- **Circuits** show information flow (horizontal: how computation unfolds across layers)

## Circuit Organization

**Circuit vs Mechanism:**
- A **mechanism** is a single computational transformation (e.g., "Entity Tracking")
- A **circuit** implements one or more mechanisms through coordinated multi-layer processing
- Mechanisms are documented on their individual pages with full component details

**Documentation status:**
- **Well-characterized:** Extensive research with traced components
- **Characterized:** Good understanding of mechanism composition and flow
- **Under investigation:** Preliminary characterization, ongoing research

**Component details:** Click through to individual mechanism pages to see implementing attention heads and MLPs.

---

## Core Cognitive Circuits

Fundamental transformer capabilities studied extensively in interpretability research.

### [[IOI Circuit|Circuits-IOI-Circuit]] - Indirect Object Identification

**Depth span:** Early, Middle, Late

**What it does:** Identifies the correct indirect object in multi-entity contexts. Given "Alice gave Bob a book. Carol gave Dan a book. Alice gave ___", the circuit resolves to Bob through entity tracking, role assignment, and competitive selection across multiple processing stages.

**Mechanisms:**
- [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]
- [[Pattern Completion Mechanism|Mechanisms-Pattern-Completion]]

**Status:** Well-characterized

---

### [[Induction Circuit|Circuits-Induction-Circuit]] - Pattern Completion

**Depth span:** Early, Middle, Late

**What it does:** Implements A-B...A → B pattern matching to enable in-context learning. Detects when a token appears again in the sequence and predicts what came after the first occurrence, enabling few-shot learning without parameter updates.

**Mechanisms:**
- [[Induction Mechanism|Mechanisms-Induction]]
- [[Pattern Completion Mechanism|Mechanisms-Pattern-Completion]]

**Status:** Well-characterized

---

### [[Entity Tracking Circuit|Circuits-Entity-Tracking-Circuit]] - Entity Coherence Maintenance

**Depth span:** Early, Middle, Late

**What it does:** Tracks entity properties and states across long contexts with multiple references. Maintains entity identity through different forms (names, pronouns, descriptions) and preserves entity-specific information across 50+ tokens.

**Mechanisms:**
- [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Bridging Inference Mechanism|Mechanisms-Bridging-Inference]]

**Status:** Characterized

---

### [[Factual Retrieval Circuit|Circuits-Factual-Retrieval-Circuit]] - Knowledge Recall

**Depth span:** Middle, Late

**What it does:** Retrieves factual information from model parameters and routes it to output positions. Accesses stored knowledge about entities, relationships, and properties, then moves the relevant information to where it's needed for generation.

**Mechanisms:**
- [[Factual Recall Mechanism|Mechanisms-Factual-Recall]]
- [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]

**Status:** Characterized

---

### [[Coreference Circuit|Circuits-Coreference-Circuit]] - Reference Resolution

**Depth span:** Early, Middle

**What it does:** Resolves pronouns and descriptions to their referent entities. Links "she" to "Alice", "the engineer" to "Bob", and similar references through syntactic and semantic analysis across multiple stages.

**Mechanisms:**
- [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]

**Status:** Characterized

---

## Reasoning & Inference Circuits

Circuits implementing multi-step reasoning and logical inference.

### [[Reasoning Circuit|Circuits-Reasoning-Circuit]] - Multi-Step Inference

**Depth span:** Middle, Late, Final

**What it does:** Performs sequential logical reasoning with intermediate conclusions. Chains together reasoning steps, maintains intermediate state, and applies logical rules to reach final conclusions through coordinated processing across depth.

**Mechanisms:**
- [[Multi-Step Inference Mechanism|Mechanisms-Multi-Step-Inference]]
- [[Logical Inference Mechanism|Mechanisms-Logical-Inference]]
- [[Counterfactual Reasoning Mechanism|Mechanisms-Counterfactual-Reasoning]]

**Status:** Characterized

---

### [[Chain-of-Thought Circuit|Circuits-Chain-of-Thought-Circuit]] - Explicit Reasoning

**Depth span:** Middle, Late, Final

**What it does:** Structures step-by-step reasoning chains for transparency and accuracy. Scaffolds explicit intermediate steps, formats reasoning processes, and maintains reasoning coherence across generation.

**Mechanisms:**
- [[Chain-of-Thought Scaffolding Mechanism|Mechanisms-Chain-of-Thought-Scaffolding]]
- [[Multi-Step Inference Mechanism|Mechanisms-Multi-Step-Inference]]
- [[Style Modulation Mechanism|Mechanisms-Style-Modulation]]

**Status:** Characterized

---

## Instruction Processing Circuits

Circuits handling user instructions and task specification.

### [[Instruction Following Circuit|Circuits-Instruction-Following-Circuit]] - Command Processing

**Depth span:** Early, Middle, Late

**What it does:** Interprets user instructions, determines task mode, and configures processing accordingly. Detects imperative structures, classifies task type, and routes to appropriate processing strategies.

**Mechanisms:**
- [[Task Mode Detection Mechanism|Mechanisms-Task-Mode-Detection]]
- [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Context Selection Mechanism|Mechanisms-Context-Selection]]

**Status:** Characterized

---

### [[Task Mode Circuit|Circuits-Task-Mode-Circuit]] - Task Classification

**Depth span:** Early, Middle, Late

**What it does:** Routes different query types to appropriate processing strategies. Distinguishes between factual questions, creative requests, analytical tasks, and coding challenges to activate suitable processing paths.

**Mechanisms:**
- [[Task Mode Detection Mechanism|Mechanisms-Task-Mode-Detection]]
- [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Relevance Filtering Mechanism|Mechanisms-Relevance-Filtering]]

**Status:** Characterized

---

## Safety & Policy Circuits

Circuits implementing content moderation and safety enforcement.

### [[Safety Pipeline|Circuits-Safety-Pipeline]] - Multi-Stage Safety

**Depth span:** Early, Middle, Late, Final

**What it does:** Progressive safety filtering from detection through refusal. Implements multi-stage safety processing: early lexical detection, middle semantic classification, late policy enforcement, and final hard refusal with constructive alternatives.

**Mechanisms:**
- [[Content Detection Mechanism|Mechanisms-Content-Detection]]
- [[Safety Classification Mechanism|Mechanisms-Safety-Classification]]
- [[Policy Enforcement Mechanism|Mechanisms-Policy-Enforcement]]
- [[Refusal Mechanism|Mechanisms-Refusal-Mechanism]]
- [[Redirection Mechanism|Mechanisms-Redirection-Mechanism]]

**Status:** Characterized

---

### [[Policy Enforcement Circuit|Circuits-Policy-Enforcement-Circuit]] - Safety Steering

**Depth span:** Early, Late, Final

**What it does:** Modulates generation away from policy violations through soft and hard interventions. Attempts to maintain helpfulness while steering away from harmful content, escalating to hard refusal when necessary.

**Mechanisms:**
- [[Safety Classification Mechanism|Mechanisms-Safety-Classification]]
- [[Policy Enforcement Mechanism|Mechanisms-Policy-Enforcement]]
- [[Refusal Mechanism|Mechanisms-Refusal-Mechanism]]

**Status:** Characterized

---

## Structural & Formatting Circuits

Circuits managing document structure and output formatting.

### [[Output Formatting Circuit|Circuits-Output-Formatting-Circuit]] - Schema Enforcement

**Depth span:** Early, Late, Final

**What it does:** Ensures outputs match specified formats like JSON, XML, YAML, or structured schemas. Detects format requirements, enforces structural constraints, maintains syntax correctness, and applies final consistency polish.

**Mechanisms:**
- [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Output Schema Enforcement Mechanism|Mechanisms-Output-Schema-Enforcement]]
- [[Response Polishing Mechanism|Mechanisms-Response-Polishing]]
- [[Completion Stabilization Mechanism|Mechanisms-Completion-Stabilization]]

**Status:** Characterized

---

### [[Structural Alignment Circuit|Circuits-Structural-Alignment-Circuit]] - Document Structure

**Depth span:** Early, Middle, Late

**What it does:** Maintains hierarchical document organization and section boundaries. Tracks sections, subsections, and structural hierarchy to ensure coherent document organization throughout generation.

**Mechanisms:**
- [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Feature Construction Mechanism|Mechanisms-Feature-Construction]]
- [[Latent Feature Extraction Mechanism|Mechanisms-Latent-Feature-Extraction]]

**Status:** Characterized

---

### [[Semantic Disambiguation Circuit|Circuits-Semantic-Disambiguation-Circuit]] - Ambiguity Resolution

**Depth span:** Early, Middle

**What it does:** Resolves semantic and structural ambiguity using contextual information. Distinguishes between multiple possible meanings or referents based on surrounding context and discourse coherence.

**Mechanisms:**
- [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]
- [[Coreference Mechanism|Mechanisms-Coreference]]

**Status:** Under investigation

---

## Discourse & Narrative Circuits

Circuits managing long-form coherence and narrative structure.

### [[Narrative Structure Circuit|Circuits-Narrative-Structure-Circuit]] - Story Coherence

**Depth span:** Middle, Late

**What it does:** Maintains narrative consistency, character states, and plot progression across story generation. Tracks character properties, narrative arcs, and maintains coherence across long-form storytelling.

**Mechanisms:**
- [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]
- [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]

**Status:** Under investigation

---

### [[Dialogue Coherence Circuit|Circuits-Dialogue-Coherence-Circuit]] - Conversational Consistency

**Depth span:** Early, Middle, Late

**What it does:** Maintains multi-turn dialogue coherence with speaker tracking and topic continuity. Tracks who said what, maintains conversational context, and ensures responses are appropriate to dialogue history.

**Mechanisms:**
- [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]

**Status:** Under investigation

---

### [[Long-Range Retrieval Circuit|Circuits-Long-Range-Retrieval-Circuit]] - Distant Information Access

**Depth span:** Middle, Late

**What it does:** Retrieves information from distant context positions (50+ tokens away). Maintains connections across long distances for information retrieval without degradation from position.

**Mechanisms:**
- [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Global Attention Routing Mechanism|Mechanisms-Global-Attention-Routing]]

**Status:** Under investigation

---

### [[Template Filling Circuit|Circuits-Template-Filling-Circuit]] - Structured Generation

**Depth span:** Middle, Late, Final

**What it does:** Retrieves schemas and populates them with contextually appropriate content. Activates templates for structured tasks (emails, reports, forms) and fills slots with relevant information while maintaining template structure.

**Mechanisms:**
- [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]
- [[Factual Recall Mechanism|Mechanisms-Factual-Recall]]
- [[Output Schema Enforcement Mechanism|Mechanisms-Output-Schema-Enforcement]]
- [[Completion Stabilization Mechanism|Mechanisms-Completion-Stabilization]]

**Status:** Under investigation

---

## Understanding Circuit Organization

**Horizontal vs Vertical:**
- **Vertical (Stacks):** Functional grouping - what the model does
- **Horizontal (Circuits):** Information flow - how computation unfolds across depth

**Circuit Complexity:**
- **Simple circuits:** 2-3 mechanisms (e.g., Induction Circuit)
- **Complex circuits:** 4-5+ mechanisms (e.g., IOI Circuit, Safety Pipeline)
- **Pipeline circuits:** Sequential stages with clear hand-offs (e.g., Safety Pipeline)

**Component Details:**
- For implementation details (attention heads and MLPs), see individual mechanism pages
- Each mechanism page lists all implementing components
- Circuit pages focus on mechanism composition and information flow

**Related Pages:**
- [[Mechanisms]] - Individual computational transformations organized by stack
- [[Head-Types]] - Attention head components organized by mechanism
- [[MLP-Types]] - MLP components organized by mechanism
- [[Depth-Model]] - Functional zones across model depth