# **Glossary**
*A comprehensive reference of terms used across mechanistic interpretability (MI) and this wiki.*

**Last Updated**: November 2025  
**Includes**: 2024-2025 terminology (Circuit Tracing, Crosscoders, CLTs, MIB, SAEBench, etc.)

Terms are alphabetized for convenience and cross-linked to relevant Mechanisms, Circuits, Head Types, and Methods pages.

---

## **A**

### **Abstraction**
A transformation mapping concrete representations into general conceptual forms.
See: [[Mechanisms/Abstraction Mapping]]

### **Activation Patching**
A causal technique where activations from one run are replaced into another.
See: [[Methods/Activation-Patching]]

### **Activation Replacement**
A technique where activations from one run are directly substituted into another.
Base primitive used in:
- path patching
- interchange intervention
- causal scrubbing
See: [[Methods/Activation-Patching]]

### **Activation Space**
The vector space defined by hidden states inside the transformer.

### **Ablation**
Disabling a model component (head, MLP, feature, layer) to test necessity.
See: [[Methods/Ablation]]

### **Algorithmic Head**
Head implementing stepwise or rule-like reasoning behavior.
See: [[Head Types/Algorithmic-Continuation Head]]

### **Attention Pattern**
The distribution showing how tokens attend to each other.

### **Attention Saturation**
When an attention head focuses nearly all weight on one or a small set of tokens. Indicates strong, deterministic head behavior or induction-like patterns.

---

### **Attribution Graph**
A directed acyclic graph (DAG) showing causal influence between features across transformer layers. Nodes represent latent features or attention components; edges represent causal contribution strengths. Primary output of Circuit Tracing methodology. Attribution graphs enable visualization of end-to-end computational pathways and identification of minimal circuits.  
See: [[Methods/Circuit-Tracing]]

## **B**

### **Boundary**
A syntactic or structural break in text.
See: [[Head Types/Boundary Head]]

### **Bridging**
Mechanism linking implicit or indirect references.
See: [[Mechanisms/Bridging Inference]]

### **Bypass Path**
A shortcut where residual information flows forward with minimal transformation.

---

## **C**

### **Causal Scrubbing**
A methodology asserting that a proposed explanation for a model's behavior must specify **all causal pathways**, and the model should behave identically when replaced with an abstracted version containing only those pathways.
Used to test completeness of circuit explanations.

### **Chain-of-Thought (CoT)**
Reasoning with explicit intermediate steps.
See: [[Mechanisms/Chain-of-Thought Scaffolding]]

### **Circuit**
A coordinated multi-layer computation.
See: [[Circuits]]

### **Circuit Composition**
Mechanism describing how circuits form from multiple components.
See: [[Mechanisms/Circuit Composition]]

### **Clean Run**

### **Circuit Tracing**
A 2025 methodology for reconstructing end-to-end causal computations in transformers using Cross-Layer Transcoders (CLTs) to create feature-level attribution graphs. Enables comprehensive mapping of how information flows through features, attention heads, and MLP transformations across layers. Represents current state-of-the-art for mechanistic circuit discovery.  
See: [[Methods/Circuit-Tracing]]

### **CLT (Cross-Layer Transcoder)**
A specialized autoencoder that models the computational transformation between transformer layers, enabling interpretable feature-to-feature mappings. CLTs approximate MLP computation by learning sparse latent representations of upstream features and modeling how they transform into downstream features. Central to circuit tracing methodology for creating attribution graphs.  
See: [[Methods/Circuit-Tracing]], [[MLP-Types/Cross-Layer-Transcoder]]

### **Crosscoder**
A feature-learning model that identifies cross-layer latent features shared across multiple transformer layers, producing unified feature dictionaries that reduce duplication and simplify circuit analysis. Unlike per-layer SAEs, crosscoders train on multiple layers simultaneously to discover layer-invariant features. Particularly useful for eliminating duplicate features, model comparison, multi-layer circuit reconstruction, and stable entity/safety/planning features.  
See: [[Methods/Crosscoders]]
A prompt run exhibiting correct behavior in MI contrast experiments. The correct or benign input used in causal analysis.

### **Component**
An internal unit such as a head, MLP, or layer norm.

### **Content Detection**
Identifying unsafe or harmful content.
See: [[Mechanisms/Content Detection]]

### **Contrast Pair**
Two inputs that differ **only in one critical variable**, used to test causal hypotheses via clean–dirty or clean–corrupt experiments.
See: [[Methods/Experimental-Design]]

### **Copy-Suppression**
Mechanism preventing unintended token copying.
See: [[Head Types/Copy-Suppression Head]]

### **Counterfactual Input**
Modified input designed to test model behavior under controlled changes.

---

## **D**

### **Dead Feature**
A latent feature (neuron, SAE unit, direction) that **never activates meaningfully** across the dataset.
May indicate redundancy, overcomplete dictionaries, or unused capacity.

### **Deep Feature**
A feature dominant in late layers of the model.

### **Depth Model**
A taxonomy of Early, Middle, Late, and Final layer roles.
See: [[Depth Model]]

### **Dictionary Learning**
A family of methods (including SAEs) that approximate a latent space using a **sparse, interpretable basis** of features.
The dictionary consists of feature vectors that reconstruct model activations.
Used to resolve superposition.

### **Disentanglement**
Separation of overlapping latent features, often via SAEs.

### **Distribution Shift**
A change in input domain affecting mechanism activation. A mismatch between the data a circuit/feature was trained on and the data it is evaluated on. Often reveals brittle or overly specific mechanisms.

---

## **E**

### **Early Knowledge Activation**
Early-layer activation of knowledge-related cues.
See: [[Mechanisms/Early Knowledge Activation]]

### **Embedding**
Vector representation of tokens entering the model.

### **Entity**
A real-world or abstract object represented internally.
See: [[Head Types/Entity Head]]

### **Evidence Tier**
Classification of evidence strength:
1. Observational
2. Correlational
3. Causal (patching/ablation)
4. Replicated (multiple models)
See: [[Spec]]

---

## **F**

### **Fact Head**
Head retrieving factual content.
See: [[Head Types/Fact Head]]

### **Feature**
A latent semantic or structural direction in activation space.

### **Feature Absorption**
A failure mode where an SAE feature becomes overly broad and begins absorbing **multiple different concepts**, mimicking polysemantic neurons.
Occurs when the learned dictionary is too small or sparsity is weak.

### **Feature Construction**
MLP creation of new semantic or structural features.
See: [[Mechanisms/Feature Construction]]

### **Feature Geometry**
The study of geometric relationships between latent features—angles, norms, sparsity patterns, clustering, and overlaps.
Useful for understanding how features interact, interfere, or combine inside the residual stream.

### **Feature Map**
Examples or contexts that strongly activate a feature.

### **Feature Splitting**
A failure mode in SAEs where a single true feature is incorrectly divided into **multiple sparse features**, each capturing only part of the semantic meaning.
Often caused by excessive sparsity pressure or suboptimal dictionary size.

### **Feature-to-Feature Causality**
The causal relationship between latent features across layers, as measured by circuit tracing methods. Feature-to-feature edges in attribution graphs show how upstream features influence downstream features through attention and MLP computations. Enables more precise circuit understanding than component-level (head/MLP) analysis alone.  
See: [[Methods/Circuit-Tracing]]

### **Formatting**
Mechanisms enforcing structured output formats.
See: [[Mechanisms/Output Schema Enforcement]]

### **Formatting Feature**
A latent feature encoding structured output formats:
- bullets
- JSON
- XML
- lists
See: [[Circuits/Output-Formatting-Circuit]]

### **Forward Pass**
One inference run through the model.

---

## **G**

### **Global Attention**
Long-range attention connecting distant spans.
See: [[Head Types/Global-Attention Head]]

### **Gradient-Based Editing**
Modifying model behavior by adjusting weights via gradients.


### **Grokking**
A training phenomenon where models show sudden jumps in generalization after long periods of memorization-dominated training. Characterized by rapid improvement after plateau, emergence of clean algorithmic circuits post-transition, replacement of "shortcut circuits" with deeper reasoning pathways, and MLP feature reorganization. Often studied through training dynamics analysis.  
See: [[Methods/Training-Dynamics]]

---

## **H**

### **Head Type**
A general behavioral category of attention head.
See: [[Head Types]]

### **High-Level Feature**
Abstract semantic or stylistic representational direction.

---

## **I**

### **Induction**
Pattern repetition A→B→A→B.
See: [[Mechanisms/Induction]]

### **Induction Feature**
A latent feature that represents the pattern "[A][B] … [A] → [B]", essential for the **Induction Circuit**.
Often disentangled via SAEs.
See: [[Circuits/Induction-Circuit]]

### **Instruction Interpretation**
Detection and interpretation of instructions.
See: [[Head Types/Instruction Head]]

### **Interchange Intervention**
A causal intervention technique where values from a "source" run are inserted into a "target" run at specific components (layers/heads/MLPs) to determine which features are **responsible for which behaviors**.
General form of activation patching.

### **Intermediate Feature**
A feature created or transformed in middle layers.

### **IOI (Indirect Object Identification)**
Canonical circuit selecting the correct recipient in a sentence.
See: [[Circuits/IOI Circuit]]

### **Intermediate Feature**
A feature created or transformed in middle layers.

---

## **K**

### **Key (Attention)**
Vector representing what information a token *has*.

### **Knowledge Retrieval**
Activation of factual or definitional knowledge.
See: [[Mechanisms/Factual Recall]]

---

## **L**

### **Layer Integration**
Sequential accumulation of layer-level updates.
See: [[Mechanisms/Layer Integration]]

### **Latent Feature**
Feature encoded in hidden activations, often via SAEs.

### **Local Pattern**
Short-range sequence structure.
See: [[Mechanisms/Local Pattern Detection]]

### **Logit Attribution**
A method that decomposes the model's final logits into contributions from different layers, components, or features.
Often used with:
- Logit Lens
- Tuned Lens
- SAE feature attribution
See: [[Methods/Logit-Lens]]

### **Logit Lens**
Tool projecting hidden states to vocabulary logits.
See: [[Methods/Logit-Lens]]


### **Local Replacement Model**
A technique in circuit tracing where a real MLP block is replaced with its Cross-Layer Transcoder (CLT) to test whether the transcoder preserves task performance. High performance preservation indicates the CLT captures the real computational structure. Used to validate that CLT approximations are causally faithful.  
See: [[Methods/Circuit-Tracing]]

---

## **M**

### **Mechanism**
A functional behavior inside the model.
See: [[Mechanisms]]

### **Middle Layer**
Layers where semantic reasoning and entity linking often occur.

### **MLP**
Feedforward block creating or transforming features.

### **MIB (Mechanistic Interpretability Benchmark)**
A benchmark framework introduced to evaluate mechanistic explanations on two tracks: (1) Circuit Localization Track - measures whether methods correctly identify which components participate in known circuits, and (2) Causal Variable Identification Track - measures whether identified features correspond to true internal causal variables. First benchmark explicitly evaluating mechanistic correctness.  
See: [[Methods/Benchmarks-and-Evaluation]]

### **Model Diffing**
The process of comparing internal representations, features, and circuits between different models using shared feature dictionaries (typically from crosscoders). Enables systematic identification of common features across models, model-specific computational patterns, architectural differences at the feature level, and training-induced variations.  
See: [[Methods/Crosscoders]]

### **Multimodal Interpretability**
Extension of mechanistic interpretability beyond text-only models to vision, vision-language, and video transformers (ViTs, CLIP, VLMs). Involves spatial structure analysis, cross-modal alignment, exploiting contrastive models for automatic feature labeling, and cross-attention analysis. Tools like Prisma enable systematic multimodal circuit analysis.  
See: [[Methods/Multimodal-Interpretability]]

### **Mode Switching**
Changing between behavioral modes.
See: [[Head Types/Mode-Switch Head]]

### **Monosemanticity**
The property of a neuron or latent direction encoding **exactly one clean, interpretable feature**.
Achieved via Sparse Autoencoders (SAEs) or in certain low-dimensional toy models.
Opposite of polysemanticity.
See: [[Methods/Sparse-Autoencoders]]

---

## **N**

### **Name Mover Feature**
A feature that carries entity identity information forward in the sequence.
Used by Name-Mover Heads in the IOI circuit.
See: [[Head Types/Name-Mover-Head]]

### **Name-Mover Head**
Head moving entity names toward the output distribution.
See: [[Head Types/Name-Mover Head]]

### **Narrative Structure**
Long-range story coherence.
See: [[Circuits/Narrative-Structure Circuit]]

### **Negative Feature**
A latent feature whose activation suppresses certain outputs.

---

## **O**

### **Output Schema**
Expected structural format (JSON, list, key-value).
See: [[Head Types/Output-Schema Head]]

### **Output–Value Circuit (OV Circuit)**
A subcircuit that determines how attention heads **write information** into the residual stream using their **Value** vectors and output projections.
Key for:
- name moving
- entity recall
- formatting

### **Overshadowing**
When strong late-layer features override earlier computations.

---

## **P**

### **Path Patching**
A causal analysis technique that isolates the effect of **specific computational paths** (e.g., attention → MLP → attention).
Works by patching activations *only along a selected subset* of edges in the computational graph.
See: [[Methods/Activation-Patching]]

### **Pattern Completion**
Basic extension of shallow patterns.
See: [[Mechanisms/Pattern Completion]]

### **Policy Enforcement**
Alignment and safety rule enforcement.
See: [[Mechanisms/Policy Enforcement]]

### **Polysemanticity**
A phenomenon where a single neuron, dimension, or activation direction represents **multiple unrelated features** depending on context.
Occurs naturally due to superposition and limited dimensionality.
See: [[Mechanisms/Superposition]]

### **Positional Encoding**
Representation of token positions.

### **Privileged Basis**
A coordinate basis in which model activations become easier to interpret.
For example:
- embedding space
- SAE feature space
- logit lens space
The privileged basis makes certain features monosemantic or disentangled.

### **Privileged Feature Direction**
A latent direction that has a special role in a model, such as:
- sentiment direction
- "truth direction"
- "safety direction"
These directions are often used in model editing and steering.

### **Phase Transition**
A sudden change in model behavior or internal organization during training. Types include grokking transitions (memorization → generalization), induction phase transitions (emergence of induction heads), circuit reorganization (replacement of simple circuits with complex ones), and feature emergence (new latent directions becoming active). Often accompanied by loss landscape changes.  
See: [[Methods/Training-Dynamics]]

### **Projection**
Mapping activations into a specific logit or feature space.

---

## **Q**

### **QK Circuit (Query–Key Circuit)**
A subcircuit describing how attention scores are computed through dot-products between **Query** and **Key** vectors.
Important for:
- attention pattern formation
- focusing
- routing

### **Query (Attention)**
Vector representing what information a token *seeks*.

### **Query-Key Match**
Similarity score determining attention allocation.

---

## **R**

### **Redirection**
Shifting unsafe queries to safer topics.
See: [[Mechanisms/Redirection Mechanism]]

### **Refusal**
Declining to answer unsafe queries.
See: [[Mechanisms/Refusal Mechanism]]

### **Representation Compression**
Condensing semantic information into fewer dimensions.
See: [[Mechanisms/Representation Compression]]

### **Residual Stream**
The additive buffer accumulating all head & MLP outputs.

### **Routing**
Directing information across context.
See: [[Mechanisms/Semantic Routing]]

### **Representation Compression**
Condensing semantic information into fewer dimensions.
See: [[Mechanisms/Representation Compression]]

---

## **S**

### **SAE (Sparse Autoencoder)**
Tool extracting interpretable latent features.
See: [[Methods/Sparse-Autoencoders]]

### **SAEBench**
A benchmarking suite for evaluating Sparse Autoencoder quality across multiple dimensions: concept alignment, feature purity, robustness to counterfactual inputs, adversarial stability, reconstruction quality, and downstream usability in circuit tracing and patching. Enables comparison between SAEs, transcoders, and crosscoders.  
See: [[Methods/Benchmarks-and-Evaluation]]

### **Safety Classification**
Mechanism categorizing content as harmful or harmless.
See: [[Mechanisms/Safety Classification]]

### **Safety Feature**
A latent direction representing safety-related signals (e.g., harmful content detection, refusal intent).
Prominent in Late–Final layers.
See: [[Circuits/Safety-Pipeline]]

### **Sectioning**
Detection of major structural segments.
See: [[Head Types/Sectioning Head]]

### **Semantic Disambiguation**
Choosing the correct meaning of ambiguous text.
See: [[Mechanisms/Semantic Disambiguation]]

### **Semantic Routing**
A mechanism where attention heads or MLPs direct the flow of information based on semantic similarity or relevance. Directing semantic signals across layers.
Often implemented by Topic-Relevance or Router Heads.
See: [[Mechanisms/Semantic-Routing]]

### **State Tracking**
Maintaining narrative or entity state across long contexts.
See: [[Head Types/State-Tracking Head]]

### **Steering Vector**
A direction in residual or feature space that, when added to activations, **modifies model behavior** (e.g., sentiment, formality, helpfulness). An activation direction used to modulate behavior.
See: [[Methods/Model-Editing]]

### **Superposition**
Overlapping of many features within the same activation dimensions.
See: [[Mechanisms/Superposition]]

### **Suppression**
Negative update decreasing activation of some features.
See: [[Head Types/Copy-Suppression Head]]

---

## **T**

### **Task Mode**
Active behavior mode (e.g., summarize, translate).
See: [[Mechanisms/Task Mode Detection]]

### **Transcoder**
An autoencoder variant that models MLP computation (transformations between layers) rather than just activations (states at layers). Transcoders approximate what MLPs compute by learning mappings from upstream to downstream activations, providing more interpretable features than traditional SAEs. Skip transcoders achieve Pareto improvements on interpretability vs. reconstruction loss tradeoffs.  
See: [[Methods/Sparse-Autoencoders]] (section 5.5)

### **Training Dynamics**
The study of how transformer models develop, reorganize, and refine internal computation over the course of training. Investigates when and how circuits emerge, feature evolution, phase transitions and grokking, effects of curriculum and data ordering, and representation drift during fine-tuning. Critical for understanding why models behave as they do.  
See: [[Methods/Training-Dynamics]]

### **Template Filling**
Using structured templates to generate output.
See: [[Circuits/Template-Filling Circuit]]

### **Token Importance Map**
A visualization showing which tokens contribute most strongly to an internal activation, feature, or logit.
Often used with SAEs or attention pattern analysis.

### **Topic Relevance**
Identifying context spans relevant to the query.
See: [[Head Types/Topic-Relevance Head]]

### **Tuned Lens**
Improved logit lens using learned projections.

---

## **U**

### **Unembedding Matrix**
Matrix mapping hidden states to logits.

### **Update Direction**
Contribution added to the residual stream by a head or MLP.

---

## **V**

### **Value Vector (Attention)**
Vector representing information written into the residual stream.

### **Vector Editing**
Modifying model behavior via latent direction shifts.
See: [[Methods/Model-Editing]]


### **ViT (Vision Transformer)**
Transformer architecture adapted for image processing, treating image patches as tokens. Increasingly studied in multimodal interpretability research. Shows similar organizational principles as language transformers: early layers process low-level features (edges, textures), middle layers handle monosemantic task-relevant features, and late layers perform global integration.  
See: [[Methods/Multimodal-Interpretability]]

---

## **W**

### **Window (Attention Window)**
Span of context a head focuses on.

---

## **Z**

### **Zero Attention**
A pattern where the head attends almost uniformly zero across all tokens. May indicate redundancy, dead heads, or highly specialized gating.

### **Zero-Attention**
When an attention head outputs near-zero weights or contribution.

---

## **Related Pages**

- [[Mechanisms]]
- [[Head Types]]
- [[Circuits]]
- [[Depth Model]]
- [[Methods]]
- [[Methods/Circuit-Tracing]] — Circuit tracing methodology (2025)
- [[Methods/Crosscoders]] — Cross-layer feature discovery
- [[Methods/Benchmarks-and-Evaluation]] — MIB, SAEBench, validation frameworks
- [[Methods/Multimodal-Interpretability]] — Vision, CLIP, multimodal methods
- [[Methods/Training-Dynamics]] — Grokking, phase transitions, circuit emergence
