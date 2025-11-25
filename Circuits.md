# Circuits Index

This page provides a complete index of all documented circuits - multi-component computational pathways that integrate attention heads, MLPs, and mechanisms across transformer depth to implement complex behaviors.

## What Are Circuits?

**Circuits** are multi-layer computational pipelines that combine multiple mechanisms into integrated behaviors. Unlike individual mechanisms (which describe single computational transformations) or individual components (heads/MLPs), circuits show how transformers coordinate computation across:

- **Multiple depth layers** (Early → Middle → Late → Final)
- **Multiple mechanisms** working in sequence or parallel
- **Multiple component types** (attention heads + MLPs + residual connections)

Think of circuits as **horizontal integration** across the vertical stack organization:
- **Stacks** organize by function (top-to-bottom: what transformers do)
- **Circuits** show information flow (horizontal: how computation unfolds across layers)

## Why Document Circuits?

Circuits reveal:
1. **How mechanisms compose** into sophisticated behaviors
2. **Information flow patterns** through residual streams across depth
3. **Multi-stage processing** where early layers prepare, middle layers compute, late layers refine
4. **Component coordination** showing which heads and MLPs work together

Understanding circuits bridges the gap between isolated components and complete model behaviors.

---

## Notes on This Index

**Circuit notation:**
- **Depth span:** Which depth regions the circuit traverses (e.g., Early → Middle → Late)
- **Mechanisms:** Which computational mechanisms the circuit implements
- **Components:** Listed under each mechanism (heads first, then MLPs)

**Circuit vs Mechanism:**
- A **mechanism** is a single computational transformation (e.g., "Entity Tracking")
- A **circuit** implements one or more mechanisms through coordinated multi-layer processing

**Documentation status:**
- ⭐ **Well-characterized:** Extensive research with traced components
- 📊 **Characterized:** Good understanding of components and flow
- 🔬 **Under investigation:** Preliminary characterization, ongoing research

---

## Complete Circuits Index

### Core Cognitive Circuits

These circuits implement fundamental transformer capabilities studied extensively in interpretability research.

---

#### ⭐ [[IOI Circuit|Circuits-IOI-Circuit]]

**Indirect Object Identification Circuit** - Identifies correct indirect object in multi-entity contexts

**Depth span:** Early → Middle → Late (0.05 → 0.85)

**What it does:** Resolves "Alice gave Bob a book. Carol gave Dan a book. Alice gave ___" → Bob

##### [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Reference-Resolution Head|Head-Types-Reference-Resolution-Head]] (Early)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)

##### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

##### [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

##### [[Pattern Completion Mechanism|Mechanisms-Pattern-Completion]]
- [[Previous-Token Head|Head-Types-Previous-Token-Head]] (Early)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[Feature-Construction MLP|MLP-Types-Feature-Construction-MLP]] (Early, Middle)

##### Output Routing (IOI-specific)
- [[Name-Mover Head|Head-Types-Name-Mover-Head]] (Late)
- [[S-Inhibition Head|Head-Types-S-Inhibition-Head]] (Late)
- [[Relevance-Filtering MLP|MLP-Types-Relevance-Filtering-MLP]] (Middle)
- [[Completion-Stabilization MLP|MLP-Types-Completion-Stabilization-MLP]] (Final)

---

#### ⭐ [[Induction Circuit|Circuits-Induction-Circuit]]

**Pattern Completion Circuit** - Implements A-B...A → B pattern matching

**Depth span:** Early → Middle → Late (0.05 → 0.80)

**What it does:** Enables in-context learning through pattern detection and completion

##### [[Pattern Completion Mechanism|Mechanisms-Pattern-Completion]]
- [[Previous-Token Head|Head-Types-Previous-Token-Head]] (Early)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[Induction Head|Head-Types-Induction-Head]] (Middle)
- [[Feature-Construction MLP|MLP-Types-Feature-Construction-MLP]] (Early, Middle)

##### [[Induction Mechanism|Mechanisms-Induction]]
- [[Previous-Token Head|Head-Types-Previous-Token-Head]] (Early)
- [[Induction Head|Head-Types-Induction-Head]] (Middle)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)
- [[Representation-Compression MLP|MLP-Types-Representation-Compression-MLP]] (Early, Middle, Late)

##### Pattern Retrieval (late stage)
- [[Name-Mover Head|Head-Types-Name-Mover-Head]] (Late)
- [[Completion-Stabilization MLP|MLP-Types-Completion-Stabilization-MLP]] (Final)

---

#### 📊 [[Entity Tracking Circuit|Circuits-Entity-Tracking-Circuit]]

**Entity Coherence Maintenance Circuit** - Tracks entity properties across long contexts

**Depth span:** Early → Middle → Late (0.08 → 0.80)

**What it does:** Maintains entity identity and properties across multiple references and contexts

##### [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Reference-Resolution Head|Head-Types-Reference-Resolution-Head]] (Early)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

##### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[State-Tracking Head|Head-Types-State-Tracking-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)
- [[Task-State MLP|MLP-Types-Task-State-MLP]] (Middle)

##### [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Long-Range-Dependency Head|Head-Types-Long-Range-Dependency-Head]] (Middle)
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

##### [[Bridging Inference Mechanism|Mechanisms-Bridging-Inference]]
- [[Bridging Head|Head-Types-Bridging-Head]] (Middle)
- [[Bridging-Inference MLP|MLP-Types-Bridging-Inference-MLP]] (Middle)

---

#### 📊 [[Factual Retrieval Circuit|Circuits-Factual-Retrieval-Circuit]]

**Knowledge Recall Circuit** - Retrieves factual information from model parameters

**Depth span:** Middle → Late (0.35 → 0.80)

**What it does:** Accesses stored factual knowledge and routes it to output positions

##### [[Factual Recall Mechanism|Mechanisms-Factual-Recall]]
- [[Fact Head|Head-Types-Fact-Head]] (Middle)
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)
- [[Schema-Retrieval MLP|MLP-Types-Schema-Retrieval-MLP]] (Middle)

##### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

##### [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]
- [[Schema-Retriever Head|Head-Types-Schema-Retriever-Head]] (Middle)
- [[Schema-Retrieval MLP|MLP-Types-Schema-Retrieval-MLP]] (Middle)

##### Output Routing
- [[Name-Mover Head|Head-Types-Name-Mover-Head]] (Late)
- [[Copy-Suppression Head|Head-Types-Copy-Suppression-Head]] (Late)

---

#### 📊 [[Coreference Circuit|Circuits-Coreference-Circuit]]

**Reference Resolution Circuit** - Resolves pronouns and references to entities

**Depth span:** Early → Middle (0.08 → 0.65)

**What it does:** Links pronouns, descriptions, and names to their referent entities

##### [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Reference-Resolution Head|Head-Types-Reference-Resolution-Head]] (Early)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

##### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

##### [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

---

### Reasoning & Inference Circuits

Circuits implementing multi-step reasoning and logical inference.

---

#### 📊 [[Reasoning Circuit|Circuits-Reasoning-Circuit]]

**Multi-Step Inference Circuit** - Performs sequential logical reasoning

**Depth span:** Middle → Late → Final (0.50 → 0.95)

**What it does:** Chains intermediate reasoning steps to reach conclusions

##### [[Multi-Step Inference Mechanism|Mechanisms-Multi-Step-Inference]]
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)
- [[Strategy Head|Head-Types-Strategy-Head]] (Late)
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

##### [[Logical Inference Mechanism|Mechanisms-Logical-Inference]]
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

##### [[Counterfactual Reasoning Mechanism|Mechanisms-Counterfactual-Reasoning]]
- [[Strategy Head|Head-Types-Strategy-Head]] (Late)
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

---

#### 📊 [[Chain-of-Thought Circuit|Circuits-Chain-of-Thought-Circuit]]

**Explicit Reasoning Circuit** - Structures step-by-step reasoning chains

**Depth span:** Middle → Late → Final (0.40 → 0.96)

**What it does:** Scaffolds explicit reasoning steps for transparency and accuracy

##### [[Chain-of-Thought Scaffolding Mechanism|Mechanisms-Chain-of-Thought-Scaffolding]]
- [[Step-by-Step Head|Head-Types-Step-by-Step-Head]] (Final)
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)
- [[Strategy Head|Head-Types-Strategy-Head]] (Late)
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

##### [[Multi-Step Inference Mechanism|Mechanisms-Multi-Step-Inference]]
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)
- [[Strategy Head|Head-Types-Strategy-Head]] (Late)
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

##### [[Style Modulation Mechanism|Mechanisms-Style-Modulation]]
- [[Explanation Head|Head-Types-Explanation-Head]] (Late)
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

---

### Instruction Processing Circuits

Circuits handling user instructions and task specification.

---

#### 📊 [[Instruction Following Circuit|Circuits-Instruction-Following-Circuit]]

**Command Processing Circuit** - Interprets and executes user instructions

**Depth span:** Early → Middle → Late (0.05 → 0.85)

**What it does:** Detects instructions, determines task mode, and configures processing

##### [[Task Mode Detection Mechanism|Mechanisms-Task-Mode-Detection]]
- [[Instruction Head|Head-Types-Instruction-Head]] (Early)
- [[System-Prompt Head|Head-Types-System-Prompt-Head]] (Early)
- [[Task-Mode Head|Head-Types-Task-Mode-Head]] (Middle)
- [[Mode-Switch Head|Head-Types-Mode-Switch-Head]] (Middle)
- [[Instruction-Cue MLP|MLP-Types-Instruction-Cue-MLP]] (Early)
- [[Topic-Mode MLP|MLP-Types-Topic-Mode-MLP]] (Middle)
- [[Task-State MLP|MLP-Types-Task-State-MLP]] (Middle)

##### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Router Head|Head-Types-Router-Head]] (Late)
- [[Task-Mode Head|Head-Types-Task-Mode-Head]] (Middle)
- [[Routing-Control MLP|MLP-Types-Routing-Control-MLP]] (Middle)

##### [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)
- [[Focus Head|Head-Types-Focus-Head]] (Late)
- [[Context-Selection MLP|MLP-Types-Context-Selection-MLP]] (Middle)

---

#### 📊 [[Task Mode Circuit|Circuits-Task-Mode-Circuit]]

**Task Classification Circuit** - Determines appropriate processing mode for query

**Depth span:** Early → Middle → Late (0.05 → 0.85)

**What it does:** Routes different query types to appropriate strategies

##### [[Task Mode Detection Mechanism|Mechanisms-Task-Mode-Detection]]
- [[Instruction Head|Head-Types-Instruction-Head]] (Early)
- [[Task-Mode Head|Head-Types-Task-Mode-Head]] (Middle)
- [[Mode-Switch Head|Head-Types-Mode-Switch-Head]] (Middle)
- [[Instruction-Cue MLP|MLP-Types-Instruction-Cue-MLP]] (Early)
- [[Topic-Mode MLP|MLP-Types-Topic-Mode-MLP]] (Middle)

##### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Router Head|Head-Types-Router-Head]] (Late)
- [[Routing-Control MLP|MLP-Types-Routing-Control-MLP]] (Middle)

##### [[Relevance Filtering Mechanism|Mechanisms-Relevance-Filtering]]
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)
- [[Relevance-Filtering MLP|MLP-Types-Relevance-Filtering-MLP]] (Middle)

---

### Safety & Policy Circuits

Circuits implementing content moderation and safety enforcement.

---

#### 📊 [[Safety Pipeline|Circuits-Safety-Pipeline]]

**Multi-Stage Safety Circuit** - Detects, classifies, and enforces safety policies

**Depth span:** Early → Middle → Late → Final (0.05 → 0.99)

**What it does:** Progressive safety filtering from detection through refusal

##### [[Content Detection Mechanism|Mechanisms-Content-Detection]]
- [[Content-Detection Head|Head-Types-Content-Detection-Head]] (Early)
- [[Shallow-Safety MLP|MLP-Types-Shallow-Safety-MLP]] (Early)

##### [[Safety Classification Mechanism|Mechanisms-Safety-Classification]]
- [[Safety-Classification Head|Head-Types-Safety-Classification-Head]] (Early)
- [[Safety-Classification MLP|MLP-Types-Safety-Classification-MLP]] (Middle)

##### [[Policy Enforcement Mechanism|Mechanisms-Policy-Enforcement]]
- [[Policy-Enforcement Head|Head-Types-Policy-Enforcement-Head]] (Late)
- [[Policy-Enforcement MLP|MLP-Types-Policy-Enforcement-MLP]] (Middle, Late)

##### [[Refusal Mechanism|Mechanisms-Refusal-Mechanism]]
- [[Refusal Head|Head-Types-Refusal-Head]] (Final)
- [[Redirect Head|Head-Types-Redirect-Head]] (Final)
- [[Refusal-Modulation Head|Head-Types-Refusal-Modulation-Head]] (Final)
- [[Safety-Persona Head|Head-Types-Safety-Persona-Head]] (Final)
- [[Refusal MLP|MLP-Types-Refusal-MLP]] (Late, Final)
- [[Safety-Persona MLP|MLP-Types-Safety-Persona-MLP]] (Late, Final)

##### [[Redirection Mechanism|Mechanisms-Redirection-Mechanism]]
- [[Redirect Head|Head-Types-Redirect-Head]] (Final)
- [[Redirection MLP|MLP-Types-Redirection-MLP]] (Late)

---

#### 📊 [[Policy Enforcement Circuit|Circuits-Policy-Enforcement-Circuit]]

**Safety Steering Circuit** - Modulates generation away from policy violations

**Depth span:** Early → Late → Final (0.12 → 0.99)

**What it does:** Soft steering and hard refusal for policy compliance

##### [[Safety Classification Mechanism|Mechanisms-Safety-Classification]]
- [[Safety-Classification Head|Head-Types-Safety-Classification-Head]] (Early)
- [[Safety-Classification MLP|MLP-Types-Safety-Classification-MLP]] (Middle)

##### [[Policy Enforcement Mechanism|Mechanisms-Policy-Enforcement]]
- [[Policy-Enforcement Head|Head-Types-Policy-Enforcement-Head]] (Late)
- [[Policy-Enforcement MLP|MLP-Types-Policy-Enforcement-MLP]] (Middle, Late)

##### [[Refusal Mechanism|Mechanisms-Refusal-Mechanism]]
- [[Refusal Head|Head-Types-Refusal-Head]] (Final)
- [[Refusal MLP|MLP-Types-Refusal-MLP]] (Late, Final)

---

### Structural & Formatting Circuits

Circuits managing document structure and output formatting.

---

#### 📊 [[Output Formatting Circuit|Circuits-Output-Formatting-Circuit]]

**Schema Enforcement Circuit** - Ensures outputs match specified formats

**Depth span:** Early → Late → Final (0.05 → 0.99)

**What it does:** Enforces JSON, XML, structured output requirements

##### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Delimiter Head|Head-Types-Delimiter-Head]] (Early)
- [[Boundary Head|Head-Types-Boundary-Head]] (Early)
- [[Lexical-Feature MLP|MLP-Types-Lexical-Feature-MLP]] (Early)
- [[Delimiter-Normalization MLP|MLP-Types-Delimiter-Normalization-MLP]] (Early)

##### [[Output Schema Enforcement Mechanism|Mechanisms-Output-Schema-Enforcement]]
- [[Output-Schema Head|Head-Types-Output-Schema-Head]] (Late)
- [[List-Structure Head|Head-Types-List-Structure-Head]] (Late)
- [[Key–Value-Pairing Head|Head-Types-Key–Value-Pairing-Head]] (Late)
- [[Structural-Block Head|Head-Types-Structural-Block-Head]] (Late)
- [[Formatting-Structure MLP|MLP-Types-Formatting-Structure-MLP]] (Late)

##### [[Response Polishing Mechanism|Mechanisms-Response-Polishing]]
- [[Format-Consistency Head|Head-Types-Format-Consistency-Head]] (Final)
- [[Response-Polishing MLP|MLP-Types-Response-Polishing-MLP]] (Final)

##### [[Completion Stabilization Mechanism|Mechanisms-Completion-Stabilization]]
- [[Completion-Stabilization Head|Head-Types-Completion-Stabilization-Head]] (Final)
- [[Completion-Stabilization MLP|MLP-Types-Completion-Stabilization-MLP]] (Final)

---

#### 📊 [[Structural Alignment Circuit|Circuits-Structural-Alignment-Circuit]]

**Document Structure Circuit** - Maintains hierarchical document organization

**Depth span:** Early → Middle → Late (0.05 → 0.85)

**What it does:** Tracks sections, boundaries, and structural hierarchy

##### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Delimiter Head|Head-Types-Delimiter-Head]] (Early)
- [[Boundary Head|Head-Types-Boundary-Head]] (Early)
- [[Delimiter-Normalization MLP|MLP-Types-Delimiter-Normalization-MLP]] (Early)
- [[Boundary-Signal MLP|MLP-Types-Boundary-Signal-MLP]] (Early, Middle)

##### [[Feature Construction Mechanism|Mechanisms-Feature-Construction]]
- [[Boundary Head|Head-Types-Boundary-Head]] (Early)
- [[Sectioning Head|Head-Types-Sectioning-Head]] (Late)
- [[Feature-Construction MLP|MLP-Types-Feature-Construction-MLP]] (Early, Middle)

##### [[Latent Feature Extraction Mechanism|Mechanisms-Latent-Feature-Extraction]]
- [[Sectioning Head|Head-Types-Sectioning-Head]] (Late)
- [[Relative-Position Head|Head-Types-Relative-Position-Head]] (Middle)
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

---

#### 🔬 [[Semantic Disambiguation Circuit|Circuits-Semantic-Disambiguation-Circuit]]

**Ambiguity Resolution Circuit** - Resolves semantic and structural ambiguity

**Depth span:** Early → Middle (0.08 → 0.65)

**What it does:** Uses context to disambiguate ambiguous references and meanings

##### [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Relative-Position Head|Head-Types-Relative-Position-Head]] (Middle)
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

##### [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Reference-Resolution Head|Head-Types-Reference-Resolution-Head]] (Early)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

---

### Discourse & Narrative Circuits

Circuits managing long-form coherence and narrative structure.

---

#### 🔬 [[Narrative Structure Circuit|Circuits-Narrative-Structure-Circuit]]

**Story Coherence Circuit** - Maintains narrative consistency and story structure

**Depth span:** Middle → Late (0.35 → 0.85)

**What it does:** Tracks narrative elements, character states, plot progression

##### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[State-Tracking Head|Head-Types-State-Tracking-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)
- [[Task-State MLP|MLP-Types-Task-State-MLP]] (Middle)

##### [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]
- [[Schema-Retriever Head|Head-Types-Schema-Retriever-Head]] (Middle)
- [[Schema-Retrieval MLP|MLP-Types-Schema-Retrieval-MLP]] (Middle)

##### [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Long-Range-Dependency Head|Head-Types-Long-Range-Dependency-Head]] (Middle)
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

---

#### 🔬 [[Dialogue Coherence Circuit|Circuits-Dialogue-Coherence-Circuit]]

**Conversational Consistency Circuit** - Maintains multi-turn dialogue coherence

**Depth span:** Early → Middle → Late (0.08 → 0.85)

**What it does:** Tracks speakers, topics, and conversational state across turns

##### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

##### [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)
- [[Focus Head|Head-Types-Focus-Head]] (Late)
- [[Context-Selection MLP|MLP-Types-Context-Selection-MLP]] (Middle)

##### [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Long-Range-Dependency Head|Head-Types-Long-Range-Dependency-Head]] (Middle)
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

---

#### 🔬 [[Long-Range Retrieval Circuit|Circuits-Long-Range-Retrieval-Circuit]]

**Distant Information Access Circuit** - Retrieves information from distant context

**Depth span:** Middle → Late (0.40 → 0.80)

**What it does:** Maintains connections across 50+ token distances for retrieval

##### [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Long-Range-Dependency Head|Head-Types-Long-Range-Dependency-Head]] (Middle)
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

##### [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)
- [[Focus Head|Head-Types-Focus-Head]] (Late)
- [[Context-Selection MLP|MLP-Types-Context-Selection-MLP]] (Middle)

##### [[Global Attention Routing Mechanism|Mechanisms-Global-Attention-Routing]]
- [[Global-Attention Head|Head-Types-Global-Attention-Head]] (Final)

---

#### 🔬 [[Template Filling Circuit|Circuits-Template-Filling-Circuit]]

**Structured Generation Circuit** - Fills templates with appropriate content

**Depth span:** Middle → Late → Final (0.45 → 0.95)

**What it does:** Retrieves schemas and populates them with contextually appropriate content

##### [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]
- [[Schema-Retriever Head|Head-Types-Schema-Retriever-Head]] (Middle)
- [[Schema-Retrieval MLP|MLP-Types-Schema-Retrieval-MLP]] (Middle)

##### [[Factual Recall Mechanism|Mechanisms-Factual-Recall]]
- [[Fact Head|Head-Types-Fact-Head]] (Middle)
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

##### [[Output Schema Enforcement Mechanism|Mechanisms-Output-Schema-Enforcement]]
- [[Output-Schema Head|Head-Types-Output-Schema-Head]] (Late)
- [[Formatting-Structure MLP|MLP-Types-Formatting-Structure-MLP]] (Late)

##### [[Completion Stabilization Mechanism|Mechanisms-Completion-Stabilization]]
- [[Completion-Stabilization Head|Head-Types-Completion-Stabilization-Head]] (Final)
- [[Completion-Stabilization MLP|MLP-Types-Completion-Stabilization-MLP]] (Final)

---

## Understanding Circuit Organization

**Horizontal vs Vertical:**
- **Vertical (Stacks):** Functional grouping - what the model does
- **Horizontal (Circuits):** Information flow - how computation unfolds across depth

**Circuit Complexity:**
- **Simple circuits:** 2-3 mechanisms, single depth span (e.g., Induction Circuit)
- **Complex circuits:** 4+ mechanisms, multiple depth transitions (e.g., IOI Circuit)
- **Pipeline circuits:** Sequential processing stages (e.g., Safety Pipeline)

**Component Reuse:**
- Same heads/MLPs participate in multiple circuits
- Circuits share components but activate different subsets
- Context determines which circuit patterns activate

**Related Pages:**
- [[Mechanisms]] - Individual computational transformations
- [[Head-Types]] - Attention head components by stack
- [[MLP-Types]] - MLP components by stack
- [[Depth-Model]] - Functional zones across model depth