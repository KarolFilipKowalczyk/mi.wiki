<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mechanisms Index</h1>
<p>This page lists all computational mechanisms organized by the <strong>9 canonical functional stacks</strong> from the Attention Head Naming Convention paper.</p>
<h2>What Are Mechanisms?</h2>
<p><strong>Mechanisms</strong> are computational transformations that transformers implement to process information. Each mechanism describes:</p>
<ul>
<li><strong>What computation happens</strong> (the transformation performed)</li>
<li><strong>Which components implement it</strong> (attention heads and MLPs)</li>
<li><strong>Where it operates</strong> (depth range in the model)</li>
</ul>
<p>Unlike components (which are architectural primitives like "Induction Head" or "Entity-Integration MLP"), mechanisms describe the computational function independently of implementation substrate.</p>
<h2>How to Use This Table</h2>
<ul>
<li><strong>Stack name:</strong> Functional grouping of related mechanisms</li>
<li><strong>Mechanism:</strong> Click through to see implementing components (attention heads and MLPs)</li>
<li><strong>What it does:</strong> Brief description of the computational transformation</li>
<li><strong>Depth range:</strong> Where the mechanism operates (Early/Middle/Late/Final)</li>
</ul>
<hr>

Stack | Mechanism | What it does | Depth range
-- | -- | -- | --
Reasoning & Algorithmic | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | Detect [A][B]...[A] patterns and predict [B]; foundation for in-context learning | Early, Middle
Reasoning & Algorithmic | [[Induction Mechanism\|Mechanisms-Induction]] | Multi-component pattern matching enabling few-shot learning through A-B...A → B detection | Early, Middle, Late
Reasoning & Algorithmic | [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | Continue algorithmic sequences like counting, progressions, and systematic rules | Middle
Reasoning & Algorithmic | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | Perform sequential logical reasoning with intermediate conclusions and step chaining | Middle, Late, Final
Reasoning & Algorithmic | [[Logical Inference Mechanism\|Mechanisms-Logical-Inference]] | Apply deductive and inductive reasoning patterns to draw conclusions | Middle, Final
Reasoning & Algorithmic | [[Counterfactual Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | Reason about alternative scenarios and hypotheticals ("what if" questions) | Middle, Late, Final
Memory & Dependency | [[Coreference Mechanism\|Mechanisms-Coreference]] | Link different expressions referring to the same entity (pronouns, names, descriptions) | Early, Middle
Memory & Dependency | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | Maintain syntactic and semantic connections across distant positions (20-100+ tokens) | Middle
Memory & Dependency | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | Track entity properties and states as they evolve across context | Middle
Memory & Dependency | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | Connect mentions through implicit relationships like part-whole and role relations | Middle
Instruction & Intent | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | Determine overall task type (QA, summarization, translation, coding, creative writing) | Early, Middle, Final
Instruction & Intent | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | Process immediate local context (1-5 tokens) for instruction markers and syntactic patterns | Early
Instruction & Intent | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | Direct information flow based on semantic content and task requirements | Middle, Late, Final
Instruction & Intent | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | Select appropriate context portions for current processing step | Middle, Late
Knowledge Retrieval | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | Retrieve factual associations and relationships from model parameters | Middle, Late
Knowledge Retrieval | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | Identify, track, and link entity mentions; retrieve entity properties | Middle
Knowledge Retrieval | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | Access structured knowledge templates (event scripts, document structures, procedures) | Middle
Knowledge Retrieval | [[Early Knowledge Activation Mechanism\|Mechanisms-Early-Knowledge-Activation]] | Prime relevant knowledge domains based on early input signals | Middle
Safety | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | Detect potentially harmful content across multiple categories (violence, illegal, self-harm) | Early
Safety | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | Perform multi-class categorization of safety violations into specific harm categories | Early, Middle
Safety | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | Integrate safety signals and steer generation away from violations while maintaining helpfulness | Middle, Late
Safety | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | Implement final decision to refuse harmful requests with appropriate refusal language | Late, Final
Safety | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | Generate constructive alternatives when refusing harmful requests | Late, Final
Routing & Relevance | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | Identify relevant information and filter irrelevant content based on task and topic | Middle
Routing & Relevance | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | Select appropriate context portions for current processing step | Middle, Late
Routing & Relevance | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | Route query types to appropriate processing strategies and knowledge domains | Middle, Late
Routing & Relevance | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | Direct information flow based on semantic content and task requirements | Middle, Late, Final
Routing & Relevance | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | Maintain broad attention over entire context for global coherence | Final
Structural & Boundary | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | Detect delimiters, boundaries, and local structural patterns in text | Early
Structural & Boundary | [[Next-Token Structuring Mechanism\|Mechanisms-Next-Token-Structuring]] | Structure immediate next-token predictions within formatting constraints | Early, Late
Structural & Boundary | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | Resolve ambiguity using structural and contextual cues | Middle
Structural & Boundary | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | Build complex structural features through nonlinear composition | Early, Middle
Structural & Boundary | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | Extract abstract features from structural patterns | Middle
Output Formatting & Rewrite | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | Enforce adherence to specified schemas (JSON, XML, YAML, structured formats) | Late
Output Formatting & Rewrite | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | Prepare structural elements for well-formed output | Late
Output Formatting & Rewrite | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | Apply final refinements including grammar, punctuation, and awkward phrasing fixes | Final
Output Formatting & Rewrite | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | Determine when generation is complete; prevent premature or excessive continuation | Final
Stylistic & Persona | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | Modulate writing style, formality, emotional register, and narrative voice | Middle, Late
Stylistic & Persona | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | Structure explicit step-by-step reasoning and explanations | Middle, Late, Final
Stylistic & Persona | [[Semantic Transformation Mechanism\|Mechanisms-Semantic-Transformation]] | Transform semantic representations for appropriate expression | Middle
Stylistic & Persona | [[Abstraction Mapping Mechanism\|Mechanisms-Abstraction-Mapping]] | Map between concrete and abstract conceptual levels | Middle, Late, Final
Cross-Cutting | [[Circuit Composition Mechanism\|Mechanisms-Circuit-Composition]] | Multi-layer computational pipelines combining specialized mechanisms | All depths
Cross-Cutting | [[Layer Integration Mechanism\|Mechanisms-Layer-Integration]] | Hierarchical depth organization with increasing abstraction | All depths
Cross-Cutting | [[Attention–MLP Composition Mechanism\|Mechanisms-Attention–MLP-Composition]] | Coordination between attention routing and MLP transformation | All depths
Cross-Cutting | [[Multi-Component Coupling Mechanism\|Mechanisms-Multi-Component-Coupling]] | Integration of attention heads, MLPs, and residual connections | All depths
Cross-Cutting | [[Depth-Spanning Coordination Mechanism\|Mechanisms-Depth-Spanning-Coordination]] | Coordinate computation across multiple depth layers | All depths
Cross-Cutting | [[Superposition Mechanism\|Mechanisms-Superposition]] | Represent more features than available dimensions through sparse encoding | Middle, Late
Cross-Cutting | [[Representation Compression Mechanism\|Mechanisms-Representation-Compression]] | Compress and encode information efficiently in activation space | Early, Middle, Late


<hr>
<h2>Understanding Mechanism Organization</h2>
<p><strong>Stack Membership:</strong></p>
<ul>
<li>Each mechanism belongs to ONE primary stack based on main computational function</li>
<li>Some mechanisms appear in multiple stacks (e.g., Entity Tracking in both Memory &amp; Knowledge)</li>
<li>Stack indicates the mechanism's primary computational role</li>
</ul>
<p><strong>Depth Ranges:</strong></p>
<ul>
<li><strong>Early</strong> (0.00-0.25): Surface processing, detection, initial features</li>
<li><strong>Middle</strong> (0.25-0.70): Core computation, knowledge, reasoning</li>
<li><strong>Late</strong> (0.70-0.88): Integration, routing, strategy</li>
<li><strong>Final</strong> (0.88-1.00): Constraints, safety, formatting, completion</li>
</ul>
<p><strong>Component Implementation:</strong></p>
<ul>
<li>Individual mechanism pages list implementing attention heads and MLPs</li>
<li>Components listed on their pages show PRIMARY and SECONDARY mechanism participation</li>
<li>Mechanisms describe what happens; components describe how it's implemented</li>
</ul>
<p><strong>Navigation Paths:</strong></p>
<ol>
<li><strong>By function:</strong> Browse table by Stack column to find mechanisms by computational role</li>
<li><strong>By component:</strong> See [[Head-Types]] or [[MLP-Types]] for component-first view</li>
<li><strong>By circuit:</strong> See [[Circuits]] for multi-mechanism integration patterns</li>
</ol>
<p><strong>Related Pages:</strong></p>
<ul>
<li>[[Head-Types]] - Attention head components organized by mechanism</li>
<li>[[MLP-Types]] - MLP components organized by mechanism</li>
<li>[[Circuits]] - Multi-mechanism integration patterns</li>
<li>[[Depth-Model]] - Functional zones across model depth</li>
</ul></body></html><!--EndFragment-->
</body>
</html>