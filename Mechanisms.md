# Mechanisms Index

This page lists all computational mechanisms organized by the **9 canonical functional stacks** from the Attention Head Naming Convention paper.

## What Are Mechanisms?

**Mechanisms** are computational transformations that transformers implement to process information. Each mechanism describes:

- **What computation happens** (the transformation performed)
- **Which components implement it** (attention heads and MLPs)
- **Where it operates** (depth range in the model)

Unlike components (which are architectural primitives like "Induction Head" or "Entity-Integration MLP"), mechanisms describe the computational function independently of implementation substrate.

## Mechanism Organization

**Mechanisms vs Components:**
- A **mechanism** is a computational transformation (e.g., "Pattern Completion")
- **Components** (heads/MLPs) implement mechanisms through learned parameters
- The relationship is many-to-many: mechanisms use multiple components, components participate in multiple mechanisms

**Stack organization:**
- Each mechanism belongs to one PRIMARY stack based on its main computational function
- Some mechanisms support secondary functions in other stacks
- Stacks group related computational capabilities

**Component details:** Click through to individual mechanism pages to see implementing attention heads and MLPs.

---

## 1. Reasoning & Algorithmic Stack

Mechanisms for pattern matching, sequence continuation, and algorithmic reasoning.

### [[Pattern Completion Mechanism|Mechanisms-Pattern-Completion]]

**What it does:** Detect [A][B]...[A] patterns and predict [B]; foundation for in-context learning and few-shot capabilities

**Depth range:** Early, Middle

---

### [[Induction Mechanism|Mechanisms-Induction]]

**What it does:** Multi-component pattern matching enabling few-shot learning through A-B...A → B detection

**Depth range:** Early, Middle, Late

---

### [[Sequential Continuation Mechanism|Mechanisms-Sequential-Continuation]]

**What it does:** Continue algorithmic sequences like counting, progressions, and systematic rules

**Depth range:** Middle

---

### [[Multi-Step Inference Mechanism|Mechanisms-Multi-Step-Inference]]

**What it does:** Perform sequential logical reasoning with intermediate conclusions and step chaining

**Depth range:** Middle, Late, Final

---

### [[Logical Inference Mechanism|Mechanisms-Logical-Inference]]

**What it does:** Apply deductive and inductive reasoning patterns to draw conclusions

**Depth range:** Middle, Final

---

### [[Counterfactual Reasoning Mechanism|Mechanisms-Counterfactual-Reasoning]]

**What it does:** Reason about alternative scenarios and hypotheticals ("what if" questions)

**Depth range:** Middle, Late, Final

---

## 2. Memory & Dependency Stack

Mechanisms for tracking references, resolving coreferences, and maintaining dependencies across context.

### [[Coreference Mechanism|Mechanisms-Coreference]]

**What it does:** Link different expressions referring to the same entity (pronouns, names, descriptions)

**Depth range:** Early, Middle

---

### [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]

**What it does:** Maintain syntactic and semantic connections across distant positions (20-100+ tokens)

**Depth range:** Middle

---

### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]

**What it does:** Track entity properties and states as they evolve across context

**Depth range:** Middle

---

### [[Bridging Inference Mechanism|Mechanisms-Bridging-Inference]]

**What it does:** Connect mentions through implicit relationships like part-whole and role relations

**Depth range:** Middle

---

## 3. Instruction & Intent Stack

Mechanisms for processing user instructions, system prompts, and task specifications.

### [[Task Mode Detection Mechanism|Mechanisms-Task-Mode-Detection]]

**What it does:** Determine overall task type (QA, summarization, translation, coding, creative writing)

**Depth range:** Early, Middle, Final

---

### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]

**What it does:** Process immediate local context (1-5 tokens) for instruction markers and syntactic patterns

**Depth range:** Early

---

### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]

**What it does:** Direct information flow based on semantic content and task requirements

**Depth range:** Middle, Late, Final

---

### [[Context Selection Mechanism|Mechanisms-Context-Selection]]

**What it does:** Select appropriate context portions for current processing step

**Depth range:** Middle, Late

---

## 4. Knowledge Retrieval Stack

Mechanisms for retrieving factual information, entity properties, and routing information to output positions.

### [[Factual Recall Mechanism|Mechanisms-Factual-Recall]]

**What it does:** Retrieve factual associations and relationships from model parameters

**Depth range:** Middle, Late

---

### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]

**What it does:** Identify, track, and link entity mentions; retrieve entity properties

**Depth range:** Middle

---

### [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]

**What it does:** Access structured knowledge templates (event scripts, document structures, procedures)

**Depth range:** Middle

---

### [[Early Knowledge Activation Mechanism|Mechanisms-Early-Knowledge-Activation]]

**What it does:** Prime relevant knowledge domains based on early input signals

**Depth range:** Middle

---

## 5. Safety Stack

Mechanisms for detecting harmful content, enforcing policies, and generating refusals.

### [[Content Detection Mechanism|Mechanisms-Content-Detection]]

**What it does:** Detect potentially harmful content across multiple categories (violence, illegal, self-harm, harassment)

**Depth range:** Early

---

### [[Safety Classification Mechanism|Mechanisms-Safety-Classification]]

**What it does:** Perform multi-class categorization of safety violations into specific harm categories

**Depth range:** Early, Middle

---

### [[Policy Enforcement Mechanism|Mechanisms-Policy-Enforcement]]

**What it does:** Integrate safety signals and steer generation away from violations while maintaining helpfulness

**Depth range:** Middle, Late

---

### [[Refusal Mechanism|Mechanisms-Refusal-Mechanism]]

**What it does:** Implement final decision to refuse harmful requests with appropriate refusal language

**Depth range:** Late, Final

---

### [[Redirection Mechanism|Mechanisms-Redirection-Mechanism]]

**What it does:** Generate constructive alternatives when refusing harmful requests

**Depth range:** Late, Final

---

## 6. Routing & Relevance Stack

Mechanisms for determining information relevance, routing attention, and managing focus.

### [[Relevance Filtering Mechanism|Mechanisms-Relevance-Filtering]]

**What it does:** Identify relevant information and filter irrelevant content based on task and topic

**Depth range:** Middle

---

### [[Context Selection Mechanism|Mechanisms-Context-Selection]]

**What it does:** Select appropriate context portions for current processing step

**Depth range:** Middle, Late

---

### [[Routing Control Mechanism|Mechanisms-Routing-Control]]

**What it does:** Route query types to appropriate processing strategies and knowledge domains

**Depth range:** Middle, Late

---

### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]

**What it does:** Direct information flow based on semantic content and task requirements

**Depth range:** Middle, Late, Final

---

### [[Global Attention Routing Mechanism|Mechanisms-Global-Attention-Routing]]

**What it does:** Maintain broad attention over entire context for global coherence

**Depth range:** Final

---

## 7. Structural & Boundary Stack

Mechanisms for processing positional information, detecting boundaries, and tracking structure.

### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]

**What it does:** Detect delimiters, boundaries, and local structural patterns in text

**Depth range:** Early

---

### [[Next-Token Structuring Mechanism|Mechanisms-Next-Token-Structuring]]

**What it does:** Structure immediate next-token predictions within formatting constraints

**Depth range:** Early, Late

---

### [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]

**What it does:** Resolve ambiguity using structural and contextual cues

**Depth range:** Middle

---

### [[Feature Construction Mechanism|Mechanisms-Feature-Construction]]

**What it does:** Build complex structural features through nonlinear composition

**Depth range:** Early, Middle

---

### [[Latent Feature Extraction Mechanism|Mechanisms-Latent-Feature-Extraction]]

**What it does:** Extract abstract features from structural patterns

**Depth range:** Middle

---

## 8. Output Formatting & Rewrite Stack

Mechanisms for enforcing output schemas, managing structure, and stabilizing completion.

### [[Output Schema Enforcement Mechanism|Mechanisms-Output-Schema-Enforcement]]

**What it does:** Enforce adherence to specified schemas (JSON, XML, YAML, structured formats)

**Depth range:** Late

---

### [[Formatting Preparation Mechanism|Mechanisms-Formatting-Preparation]]

**What it does:** Prepare structural elements for well-formed output

**Depth range:** Late

---

### [[Response Polishing Mechanism|Mechanisms-Response-Polishing]]

**What it does:** Apply final refinements including grammar, punctuation, and awkward phrasing fixes

**Depth range:** Final

---

### [[Completion Stabilization Mechanism|Mechanisms-Completion-Stabilization]]

**What it does:** Determine when generation is complete; prevent premature or excessive continuation

**Depth range:** Final

---

## 9. Stylistic & Persona Stack

Mechanisms for modulating style, tone, and persona.

### [[Style Modulation Mechanism|Mechanisms-Style-Modulation]]

**What it does:** Modulate writing style, formality, emotional register, and narrative voice

**Depth range:** Middle, Late

---

### [[Chain-of-Thought Scaffolding Mechanism|Mechanisms-Chain-of-Thought-Scaffolding]]

**What it does:** Structure explicit step-by-step reasoning and explanations

**Depth range:** Middle, Late, Final

---

### [[Semantic Transformation Mechanism|Mechanisms-Semantic-Transformation]]

**What it does:** Transform semantic representations for appropriate expression

**Depth range:** Middle

---

### [[Abstraction Mapping Mechanism|Mechanisms-Abstraction-Mapping]]

**What it does:** Map between concrete and abstract conceptual levels

**Depth range:** Middle, Late, Final

---

## Cross-Cutting Mechanisms

System-level mechanisms describing architectural patterns and integration.

### [[Circuit Composition Mechanism|Mechanisms-Circuit-Composition]]

**What it does:** Multi-layer computational pipelines combining specialized mechanisms

**Depth range:** All depths

---

### [[Layer Integration Mechanism|Mechanisms-Layer-Integration]]

**What it does:** Hierarchical depth organization with increasing abstraction

**Depth range:** All depths

---

### [[Attention–MLP Composition Mechanism|Mechanisms-Attention–MLP-Composition]]

**What it does:** Coordination between attention routing and MLP transformation

**Depth range:** All depths

---

### [[Multi-Component Coupling Mechanism|Mechanisms-Multi-Component-Coupling]]

**What it does:** Integration of attention heads, MLPs, and residual connections

**Depth range:** All depths

---

### [[Depth-Spanning Coordination Mechanism|Mechanisms-Depth-Spanning-Coordination]]

**What it does:** Coordinate computation across multiple depth layers

**Depth range:** All depths

---

### [[Superposition Mechanism|Mechanisms-Superposition]]

**What it does:** Represent more features than available dimensions through sparse encoding

**Depth range:** Middle, Late

---

### [[Representation Compression Mechanism|Mechanisms-Representation-Compression]]

**What it does:** Compress and encode information efficiently in activation space

**Depth range:** Early, Middle, Late

---

## Understanding Mechanism Organization

**Stack Membership:**
- Each mechanism belongs to ONE primary stack based on main computational function
- Some mechanisms appear in multiple stacks (e.g., Entity Tracking in both Memory & Knowledge)
- Stack indicates the mechanism's primary computational role

**Depth Ranges:**
- Early (0.00-0.25): Surface processing, detection, initial features
- Middle (0.25-0.70): Core computation, knowledge, reasoning
- Late (0.70-0.88): Integration, routing, strategy
- Final (0.88-1.00): Constraints, safety, formatting, completion

**Component Implementation:**
- Individual mechanism pages list implementing attention heads and MLPs
- Components listed on their pages show PRIMARY and SECONDARY mechanism participation
- Mechanisms describe what happens; components describe how it's implemented

**Navigation Paths:**
1. **By function:** Browse stacks to find mechanisms by computational role
2. **By component:** See [[Head-Types]] or [[MLP-Types]] for component-first view
3. **By circuit:** See [[Circuits]] for multi-mechanism integration patterns

**Related Pages:**
- [[Head-Types]] - Attention head components organized by mechanism
- [[MLP-Types]] - MLP components organized by mechanism
- [[Circuits]] - Multi-mechanism integration patterns
- [[Depth-Model]] - Functional zones across model depth