## Summary
**Circuit Composition** is the mechanism by which a transformer combines the behaviors of multiple components—attention heads, MLPs, layer norms, and the residual stream—into a cohesive **multi-layer computation** called a circuit.  
Where individual mechanisms describe *what* functions occur (e.g., induction, coreference, reasoning), Circuit Composition describes *how* these functions are implemented by **groups** of heads and MLPs acting in structured coordination.

It is the core integrative mechanism that produces higher-level behaviors.

---

## Functional Description
Circuit Composition enables the model to:

- combine multiple **attention heads** into coherent patterns of information flow  
- integrate attention + MLP transformations into **multi-stage computations**  
- chain operations across **depth zones** (Early → Middle → Late → Final)  
- coordinate positive (promotion) and negative (suppression) pathways  
- distribute sub-tasks across components (detection → transformation → routing → output)  
- construct circuits that implement complex, multi-step mechanisms  
- accumulate meaning and state through the residual stream over layers

This mechanism is what allows transformers to build *algorithms* from primitive components.

---

## Implementation Signals

### Attention
Attention contributes by:

- routing information to the correct components  
- forming sub-circuits (e.g., name-mover → S-inhibition → fact heads)  
- establishing token-to-token dependency flows  
- performing structural alignment necessary for multi-head cooperation  
- identifying which tokens feed into downstream MLPs

Attention provides the **connective tissue** for circuit structure.

### MLPs
MLPs contribute by:

- constructing and extracting semantic features needed by the circuit  
- amplifying or refining signals passed through attention  
- performing nonlinear transformations between circuit stages  
- stabilizing intermediate states  
- injecting or removing features that guide the circuit’s next step

MLPs are the **transformational engine** of circuits.

### Residual Stream
The residual stream integrates everything:

- accumulates partial outputs from many components  
- merges information from attention and MLP pathways  
- preserves long-range signals across depth  
- acts as the “memory buffer” for the entire circuit  

Without residual mixing, circuit composition would be impossible.

### Depth Structure
Circuit Composition follows the depth hierarchy:

- **Early** — detection (structure, role, syntax, safety signals)  
- **Middle** — core transformation (reasoning, retrieval, semantic mapping)  
- **Late** — routing and output structuring  
- **Final** — formatting, safety, stabilization

See: [[Depth Model]] and [[Multi-Layer Processing]].

---

## Evidence
Supported by:

- **activation patching**, showing that disabling a subset of heads breaks the circuit  
- **causal scrubbing**, confirming that multi-component pathways collectively implement functions  
- **SAE analysis**, revealing multi-component feature pipelines  
- **attention tracing**, showing multi-head interactions across layers  
- **model ablations**, where removing groups of heads disrupts entire emergent behaviors  
- **cross-model convergence** of similar circuits (e.g., induction circuits in GPT, LLaMA, Mistral)

Circuit Composition is central to mechanistic interpretability research.

---

## Related Mechanisms
Circuit Composition interacts with:

- [[Mechanisms/Multi-Component Coupling]]  
- [[Mechanisms/Attention–MLP Composition]]  
- [[Mechanisms/Layer Integration]]  
- [[Mechanisms/Depth-Spanning Coordination]]  
- All pattern, reasoning, routing, and knowledge mechanisms

---

## Associated Head Types
Some components that frequently participate in circuit composition:

- [[Head Types/Previous-Token Head]]  
- [[Head Types/Induction Head]]  
- [[Head Types/Entity Head]]  
- [[Head Types/Fact Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/Refusal Head]]  

Any component type can be involved, depending on the circuit.

---

## Associated MLP Types
MLP types that frequently participate in multi-component circuits:

**Early-Stage Circuit Components:**
- [[MLP Types/Lexical-Feature MLP]] (provides lexical features for circuit detection)
- [[MLP Types/Boundary-Signal MLP]] (marks structural boundaries for circuit flow)
- [[MLP Types/Instruction-Cue MLP]] (detects task mode for circuit routing)

**Middle-Stage Circuit Components:**
- [[MLP Types/Feature-Construction MLP]] (builds semantic features within circuits)
- [[MLP Types/Semantic-Transformation MLP]] (transforms features between circuit stages)
- [[MLP Types/Entity-Integration MLP]] (binds entity information in multi-step circuits)
- [[MLP Types/Reasoning-Step MLP]] (implements reasoning transformations in inference circuits)
- [[MLP Types/Schema-Retrieval MLP]] (provides knowledge retrieval in factual circuits)

**Late-Stage Circuit Components:**
- [[MLP Types/Routing-Control MLP]] (directs circuit flow in final stages)
- [[MLP Types/Response-Polishing MLP]] (refines circuit outputs)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes final circuit outputs)

**Safety & Policy Circuit Components:**
- [[MLP Types/Safety-Classification MLP]] (classifies risk in safety circuits)
- [[MLP Types/Refusal MLP]] (generates refusal signals in policy circuits)

Circuits integrate attention heads and MLPs in coordinated multi-layer pathways.

---

## Associated Circuits
Circuit Composition is present in *all* transformer circuits, including:

- [[Circuits/Induction Circuit]]  
- [[Circuits/IOI Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Safety Pipeline]]  
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]

General list: [[Circuits]]

---

## Behavioral Examples

**IOI circuit**
    
    Combines duplicate-token heads → S-inhibition heads → name-mover heads  
    to produce correct entity selection.

**Reasoning circuit**
    
    Early detection → mid-layer abstraction → late chaining  
    compose into multi-step inference.

**Narrative circuit**
    
    Boundary heads → state-tracking → long-range dependency → stylistic heads  
    yield coherent stories.

**Safety pipeline**
    
    detection → classification → refusal → persona shaping  
    compose into safe output pathways.

---

## Notes
- Circuit Composition is the transformer’s analogue of **function composition** in classical computation.  
- It explains why transformers can implement multi-step algorithms despite having no explicit loops.  
- Understanding circuit composition is essential for reverse-engineering model behavior.  
- Composition is often *distributed*, not localized — many small components collaborating.