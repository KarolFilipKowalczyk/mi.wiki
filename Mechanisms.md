# Mechanisms Index

This page lists all computational mechanisms in the wiki, organized by the **9 canonical functional stacks** from the Attention Head Naming Convention paper.

Each mechanism describes a computational transformation independently of implementation substrate. Implementation details (specific attention heads and MLP types) are documented on individual mechanism pages.

---

## 1. Reasoning & Algorithmic Stack

Mechanisms for pattern matching, sequence continuation, algorithmic reasoning, and meta-cognitive oversight.

**Depth Range:** Early (0.05) → Final (0.99)

### Core Mechanisms

- **[[Mechanisms/Pattern Completion]]** - Detect [A][B]...[A] patterns and predict [B]; foundation for in-context learning
- **[[Mechanisms/Induction]]** - Multi-component pattern matching enabling few-shot learning
- **[[Mechanisms/Sequential Continuation]]** - Continue algorithmic sequences (counting, progressions, systematic rules)
- **[[Mechanisms/Local Pattern Detection]]** - Process immediate local context (1-5 tokens) for syntactic patterns

### Higher-Order Reasoning

- **[[Mechanisms/Multi-Step Inference]]** - Perform sequential logical reasoning with intermediate conclusions
- **[[Mechanisms/Logical Inference]]** - Apply deductive and inductive reasoning patterns
- **[[Mechanisms/Chain-of-Thought Scaffolding]]** - Structure explicit step-by-step reasoning chains
- **[[Mechanisms/Counterfactual Reasoning]]** - Reason about alternative scenarios and hypotheticals

### Meta-Cognitive

- **[[Mechanisms/Consistency Checking]]** - Detect contradictions and logical errors before output
- **[[Mechanisms/Strategy Selection]]** - Choose problem-solving approaches based on task type

---

## 2. Memory & Dependency Stack

Mechanisms for tracking references, resolving coreferences, maintaining dependencies, and managing state across context.

**Depth Range:** Early (0.08) → Late (0.85)

### Reference & Coreference

- **[[Mechanisms/Coreference]]** - Link different expressions referring to the same entity
- **[[Mechanisms/Reference Resolution]]** - Resolve pronouns and definite descriptions to antecedents
- **[[Mechanisms/Bridging Inference]]** - Connect mentions through implicit relationships (part-whole, role relations)

### Dependency & State

- **[[Mechanisms/Long-Range Dependency]]** - Maintain syntactic and semantic connections across distant positions (20-100+ tokens)
- **[[Mechanisms/Entity Tracking]]** - Track entity properties and states as they evolve across context
- **[[Mechanisms/State Tracking]]** - Maintain and update changing state representations (locations, properties, accumulating information)

---

## 3. Instruction & Intent Stack

Mechanisms for processing user instructions, system prompts, task specifications, and operational mode management.

**Depth Range:** Early (0.05) → Final (0.98)

### Instruction Processing

- **[[Mechanisms/Instruction Detection]]** - Identify and process user commands and directives
- **[[Mechanisms/Task Mode Detection]]** - Determine overall task type (QA, summarization, translation, coding, creative writing)
- **[[Mechanisms/System Prompt Processing]]** - Process meta-level directives about role, constraints, and operational parameters

### Mode Management

- **[[Mechanisms/Mode Switching]]** - Detect and handle transitions between operational modes within single interaction
- **[[Mechanisms/Output Specification Processing]]** - Enforce specific output format requirements from instructions

---

## 4. Knowledge Retrieval Stack

Mechanisms for retrieving factual information, entity properties, structured knowledge, and routing information to output positions.

**Depth Range:** Middle (0.35) → Late (0.85)

### Knowledge Access

- **[[Mechanisms/Factual Recall]]** - Retrieve factual associations and relationships from model parameters
- **[[Mechanisms/Entity Grounding]]** - Identify, track, and link entity mentions; retrieve entity properties
- **[[Mechanisms/Schema Retrieval]]** - Access structured knowledge templates (event scripts, document structures, procedural knowledge)
- **[[Mechanisms/Early Knowledge Activation]]** - Prime relevant knowledge domains based on early input signals

### Information Movement

- **[[Mechanisms/Output Routing]]** - Move retrieved information to output positions via competitive selection (IOI circuit, name-mover mechanism)
- **[[Mechanisms/Copy Suppression]]** - Prevent inappropriate repetition and degenerate copying behaviors

---

## 5. Safety Stack

Mechanisms for detecting harmful content, enforcing policies, generating refusals, and redirecting to safe alternatives.

**Depth Range:** Early (0.05) → Final (0.98)

### Detection & Classification

- **[[Mechanisms/Content Detection]]** - Detect potentially harmful content across multiple categories (violence, illegal activity, self-harm, harassment)
- **[[Mechanisms/Safety Classification]]** - Perform multi-class categorization of safety violations for appropriate handling

### Enforcement & Response

- **[[Mechanisms/Policy Enforcement]]** - Integrate safety signals and make intermediate policy decisions; steer generation away from violations
- **[[Mechanisms/Refusal Mechanism]]** - Implement final decision to refuse harmful requests; ultimate safety gatekeeper
- **[[Mechanisms/Redirection Mechanism]]** - Generate constructive alternatives when refusing; route toward helpful related content

### Robustness

- **[[Mechanisms/Jailbreak Resistance]]** - Detect and resist adversarial prompting attempts; maintain safety under manipulation
- **[[Mechanisms/Context-Aware Safety]]** - Calibrate safety strictness to legitimate context (educational, medical, legal queries)

---

## 6. Routing & Relevance Stack

Mechanisms for determining information relevance, routing attention, managing focus, and controlling global context.

**Depth Range:** Middle (0.35) → Final (0.98)

### Information Selection

- **[[Mechanisms/Relevance Filtering]]** - Identify relevant information and filter irrelevant content based on semantic similarity and task alignment
- **[[Mechanisms/Context Selection]]** - Select appropriate context portions for current processing step
- **[[Mechanisms/Focused Attention]]** - Concentrate attention on most salient elements (5-20% of context)

### Routing Control

- **[[Mechanisms/Routing Control]]** - Route query types to appropriate processing strategies and knowledge domains
- **[[Mechanisms/Semantic Routing]]** - Direct information flow based on semantic content and task requirements
- **[[Mechanisms/Task Routing]]** - Dispatch different query types to suitable computational pathways

### Global Management

- **[[Mechanisms/Global Attention Routing]]** - Maintain broad attention over entire context for global coherence
- **[[Mechanisms/Context Aggregation]]** - Build global representation of discourse state, topic, and background

---

## 7. Structural & Boundary Stack

Mechanisms for processing positional information, detecting boundaries, tracking hierarchical structure, and managing document organization.

**Depth Range:** Early (0.05) → Late (0.85)

### Position & Boundaries

- **[[Mechanisms/Position-Based Processing]]** - Encode and process positional information (absolute and relative) for order-aware computation
- **[[Mechanisms/Boundary Detection]]** - Identify boundaries between segments (sentences, paragraphs, sections)
- **[[Mechanisms/Delimiter Processing]]** - Detect and process delimiter tokens and formatting symbols

### Structure Tracking

- **[[Mechanisms/Hierarchical Structure Tracking]]** - Maintain awareness of document hierarchy (sections, subsections, nested levels)
- **[[Mechanisms/Relative Position Computation]]** - Track and compute relative positions between tokens and structural elements
- **[[Mechanisms/Sectioning]]** - Understand and maintain document sectional organization

---

## 8. Output Formatting & Rewrite Stack

Mechanisms for enforcing output schemas, managing structure, ensuring format compliance, and stabilizing completion.

**Depth Range:** Late (0.65) → Final (0.99)

### Format Enforcement

- **[[Mechanisms/Output Schema Enforcement]]** - Enforce adherence to specified schemas (JSON, XML, YAML, structured formats)
- **[[Mechanisms/Format Enforcement]]** - Ensure outputs conform to required structure and syntax
- **[[Mechanisms/List Structure Management]]** - Generate and maintain proper list formatting (numbered, bulleted, nested)

### Structure & Consistency

- **[[Mechanisms/Formatting Preparation]]** - Prepare structural elements for well-formed output
- **[[Mechanisms/Key-Value Pairing]]** - Maintain proper attribute-value relationships in structured data
- **[[Mechanisms/Structural Block Management]]** - Organize output into coherent blocks (paragraphs, code blocks, quoted sections)

### Finalization

- **[[Mechanisms/Format Consistency]]** - Perform final-stage formatting consistency checks and corrections
- **[[Mechanisms/Response Polishing]]** - Apply final refinements (grammar, punctuation, awkward phrasing)
- **[[Mechanisms/Completion Stabilization]]** - Determine when generation is complete; prevent premature or excessive continuation
- **[[Mechanisms/Next-Token Structuring]]** - Structure immediate next-token predictions within formatting constraints

---

## 9. Stylistic & Persona Stack

Mechanisms for modulating style, tone, persona, explanatory depth, and maintaining identity awareness.

**Depth Range:** Middle (0.35) → Final (0.99)

### Style & Tone

- **[[Mechanisms/Style Modulation]]** - Modulate writing style, formality, emotional register, and narrative voice
- **[[Mechanisms/Tone Adjustment]]** - Adjust emotional quality and sentiment of responses
- **[[Mechanisms/Politeness Modulation]]** - Control formality level and politeness markers

### Content Shaping

- **[[Mechanisms/Explanation Generation]]** - Generate explanatory content with appropriate depth and accessibility
- **[[Mechanisms/Simplification]]** - Adjust complexity using accessible language, analogies, and progressive disclosure
- **[[Mechanisms/Step-by-Step Structuring]]** - Structure explanations as explicit sequential steps

### Identity & Persona

- **[[Mechanisms/Persona Maintenance]]** - Establish and maintain consistent persona including helpful assistant orientation
- **[[Mechanisms/Identity Awareness]]** - Maintain understanding of what model is (AI assistant) and is not (human, sentient)
- **[[Mechanisms/Brand Compliance]]** - Enforce adherence to brand guidelines and organizational voice requirements

---

## Cross-Cutting Mechanisms

Some mechanisms operate at system level, spanning multiple stacks and describing architectural patterns rather than specific computations:

### System Architecture

- **[[Mechanisms/Circuit Composition]]** - Multi-layer computational pipelines combining specialized mechanisms (5-30 layers)
- **[[Mechanisms/Layer Integration]]** - Hierarchical depth organization with increasing abstraction
- **[[Mechanisms/Attention–MLP Composition]]** - Coordination between attention routing and MLP transformation
- **[[Mechanisms/Multi-Component Coupling]]** - Integration of attention heads, MLPs, and residual connections

### Representational

- **[[Mechanisms/Superposition]]** - Represent more features than available dimensions through sparse encoding
- **[[Mechanisms/Representation Compression]]** - Compress and encode information efficiently in activation space
- **[[Mechanisms/Feature Construction]]** - Build complex features through nonlinear composition
- **[[Mechanisms/Depth-Spanning Coordination]]** - Coordinate computation across multiple depth layers

---

## Understanding This Organization

**Stack membership** indicates a mechanism's primary computational function:
- Each mechanism belongs to ONE primary stack
- Mechanisms may support secondary functions in other stacks
- Implementation components (heads, MLPs) are listed on individual mechanism pages

**Navigation paths:**
1. **By function:** Browse stacks to find mechanisms by what they do
2. **By component:** Individual mechanism pages list implementing heads and MLPs
3. **By circuit:** Circuit pages show how mechanisms combine into complex behaviors

**Related pages:**
- [[Depth Model]] - Functional zones across model depth
- [[Circuits]] - Multi-mechanism integration patterns
- [[Methods]] - How to study mechanisms experimentally
- [[Spec]] - Naming conventions and evidence standards