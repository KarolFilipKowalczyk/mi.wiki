# Mechanisms Index

This page lists computational mechanisms organized by the **9 canonical functional stacks** from the Attention Head Naming Convention paper.

Each mechanism describes a computational transformation independently of implementation substrate. Implementation details (specific attention heads and MLP types) are documented on individual mechanism pages.

---

## 1. Reasoning & Algorithmic Stack

Mechanisms for pattern matching, sequence continuation, and algorithmic reasoning.

- **[[Mechanisms/Pattern Completion]]** - Detect [A][B]...[A] patterns and predict [B]; foundation for in-context learning
- **[[Mechanisms/Induction]]** - Multi-component pattern matching enabling few-shot learning  
- **[[Mechanisms/Sequential Continuation]]** - Continue algorithmic sequences (counting, progressions, systematic rules)
- **[[Mechanisms/Multi-Step Inference]]** - Perform sequential logical reasoning with intermediate conclusions
- **[[Mechanisms/Logical Inference]]** - Apply deductive and inductive reasoning patterns
- **[[Mechanisms/Counterfactual Reasoning]]** - Reason about alternative scenarios and hypotheticals

---

## 2. Memory & Dependency Stack

Mechanisms for tracking references, resolving coreferences, and maintaining dependencies across context.

- **[[Mechanisms/Coreference]]** - Link different expressions referring to the same entity
- **[[Mechanisms/Long-Range Dependency]]** - Maintain syntactic and semantic connections across distant positions (20-100+ tokens)
- **[[Mechanisms/Entity Tracking]]** - Track entity properties and states as they evolve across context
- **[[Mechanisms/Bridging Inference]]** - Connect mentions through implicit relationships (part-whole, role relations)

---

## 3. Instruction & Intent Stack

Mechanisms for processing user instructions, system prompts, and task specifications.

- **[[Mechanisms/Task Mode Detection]]** - Determine overall task type (QA, summarization, translation, coding, creative writing)
- **[[Mechanisms/Local Pattern Detection]]** - Process immediate local context (1-5 tokens) for instruction markers and syntactic patterns
- **[[Mechanisms/Semantic Routing]]** - Direct information flow based on semantic content and task requirements
- **[[Mechanisms/Context Selection]]** - Select appropriate context portions for current processing step

---

## 4. Knowledge Retrieval Stack

Mechanisms for retrieving factual information, entity properties, and routing information to output positions.

- **[[Mechanisms/Factual Recall]]** - Retrieve factual associations and relationships from model parameters
- **[[Mechanisms/Entity Tracking]]** - Identify, track, and link entity mentions; retrieve entity properties
- **[[Mechanisms/Schema Retrieval]]** - Access structured knowledge templates (event scripts, document structures)
- **[[Mechanisms/Early Knowledge Activation]]** - Prime relevant knowledge domains based on early input signals

---

## 5. Safety Stack

Mechanisms for detecting harmful content, enforcing policies, and generating refusals.

- **[[Mechanisms/Content Detection]]** - Detect potentially harmful content across multiple categories
- **[[Mechanisms/Safety Classification]]** - Perform multi-class categorization of safety violations
- **[[Mechanisms/Policy Enforcement]]** - Integrate safety signals and steer generation away from violations
- **[[Mechanisms/Refusal Mechanism]]** - Implement final decision to refuse harmful requests
- **[[Mechanisms/Redirection Mechanism]]** - Generate constructive alternatives when refusing

---

## 6. Routing & Relevance Stack

Mechanisms for determining information relevance, routing attention, and managing focus.

- **[[Mechanisms/Relevance Filtering]]** - Identify relevant information and filter irrelevant content
- **[[Mechanisms/Context Selection]]** - Select appropriate context portions for current processing step
- **[[Mechanisms/Routing Control]]** - Route query types to appropriate processing strategies
- **[[Mechanisms/Semantic Routing]]** - Direct information flow based on semantic content
- **[[Mechanisms/Global Attention Routing]]** - Maintain broad attention over entire context for global coherence

---

## 7. Structural & Boundary Stack

Mechanisms for processing positional information, detecting boundaries, and tracking structure.

- **[[Mechanisms/Local Pattern Detection]]** - Detect delimiters, boundaries, and local structural patterns
- **[[Mechanisms/Next-Token Structuring]]** - Structure immediate next-token predictions within formatting constraints
- **[[Mechanisms/Semantic Disambiguation]]** - Resolve ambiguity using structural and contextual cues
- **[[Mechanisms/Feature Construction]]** - Build complex structural features through nonlinear composition
- **[[Mechanisms/Latent Feature Extraction]]** - Extract abstract features from structural patterns

---

## 8. Output Formatting & Rewrite Stack

Mechanisms for enforcing output schemas, managing structure, and stabilizing completion.

- **[[Mechanisms/Output Schema Enforcement]]** - Enforce adherence to specified schemas (JSON, XML, YAML)
- **[[Mechanisms/Formatting Preparation]]** - Prepare structural elements for well-formed output
- **[[Mechanisms/Response Polishing]]** - Apply final refinements (grammar, punctuation, awkward phrasing)
- **[[Mechanisms/Completion Stabilization]]** - Determine when generation is complete; prevent premature or excessive continuation

---

## 9. Stylistic & Persona Stack

Mechanisms for modulating style, tone, and persona.

- **[[Mechanisms/Style Modulation]]** - Modulate writing style, formality, emotional register, and narrative voice
- **[[Mechanisms/Chain-of-Thought Scaffolding]]** - Structure explicit step-by-step reasoning and explanations
- **[[Mechanisms/Semantic Transformation]]** - Transform semantic representations for appropriate expression
- **[[Mechanisms/Abstraction Mapping]]** - Map between concrete and abstract conceptual levels

---

## Cross-Cutting Mechanisms

System-level mechanisms describing architectural patterns:

- **[[Mechanisms/Circuit Composition]]** - Multi-layer computational pipelines combining specialized mechanisms
- **[[Mechanisms/Layer Integration]]** - Hierarchical depth organization with increasing abstraction
- **[[Mechanisms/Attention–MLP Composition]]** - Coordination between attention routing and MLP transformation
- **[[Mechanisms/Multi-Component Coupling]]** - Integration of attention heads, MLPs, and residual connections
- **[[Mechanisms/Depth-Spanning Coordination]]** - Coordinate computation across multiple depth layers
- **[[Mechanisms/Superposition]]** - Represent more features than available dimensions through sparse encoding
- **[[Mechanisms/Representation Compression]]** - Compress and encode information efficiently in activation space

---

## Understanding This Organization

**Stack membership** indicates a mechanism's primary computational function:
- Each mechanism belongs to ONE primary stack
- Some mechanisms support secondary functions in other stacks (e.g., Entity Tracking in both Memory & Knowledge stacks)
- Implementation components (heads, MLPs) are listed on individual mechanism pages

**Navigation paths:**
1. **By function:** Browse stacks to find mechanisms by what they do
2. **By component:** Individual mechanism pages list implementing heads and MLPs
3. **By circuit:** Circuit pages show how mechanisms combine into complex behaviors

**Related pages:**
- [[Head Types]] - Attention head components organized by stack and mechanism
- [[MLP Types]] - MLP component reference
- [[Circuits]] - Multi-mechanism integration patterns
- [[Depth Model]] - Functional zones across model depth
- [[Methods]] - How to study mechanisms experimentally