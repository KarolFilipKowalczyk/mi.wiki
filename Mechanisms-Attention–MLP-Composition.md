## Summary
**Attention–MLP Composition** is the mechanism by which a transformer combines the strengths of **attention** (context selection, relational structure) with **MLPs** (feature construction, semantic transformation) to produce richer, more powerful computations than either submodule could provide alone.

This mechanism explains how:

- attention retrieves or highlights information  
- MLPs transform and integrate that information  
- the residual stream fuses both contributions  
- deeper layers build multi-stage reasoning and retrieval pipelines

It is the core of how transformers implement complex, multi-step, context-aware computation.

---

## Functional Description
Attention–MLP Composition enables the model to:

- use attention to *choose what matters* and MLPs to *decide what to do with it*  
- extract relational signals via attention, then convert them into semantic features  
- refine or reinterpret features using MLPs before passing them to later attention  
- pipeline computation: attention → MLP → attention → MLP across layers  
- bind distributed context into unified semantic representations  
- enable circuits where attention heads set up MLP transformations  
- create multi-phase reasoning steps in consecutive layers  

This composition is the **fundamental building block** of deep transformer behavior.

---

## Implementation Signals

### 1. Attention selects inputs
Attention provides:

- identification of relevant tokens, roles, entities  
- token-to-token relationships (who attends to whom)  
- context for disambiguation or retrieval  
- structural cues needed for MLP transformations  
- routing signals that determine which features MLPs should create or extract

Attention is the *context selector*.

### 2. MLPs transform and amplify
MLPs:

- construct or extract semantic features from attended contexts  
- amplify, refine, or suppress signals produced by attention  
- integrate distributed relational information into compact vectors  
- create latent directions that future layers rely on  
- implement nonlinear computation based on attention-selected inputs

MLPs are the *semantic engine*.

### 3. Residual stream fuses both
The residual stream:

- merges attention outputs + MLP updates  
- provides continuity across depth  
- accumulates multi-step transformations  
- serves as the “memory” that both submodules read and write  
- allows information to persist across dozens of layers

The residual stream is the *integration buffer*.

---

## Depth Behavior
Attention–MLP Composition follows a structured depth pattern:

- **Early** — attention extracts local structure; MLPs create basic features  
- **Middle** — attention performs contextual and semantic retrieval; MLPs integrate deeper meaning  
- **Late** — attention routes formatting, style, and safety information; MLPs polish high-level representations  
- **Final** — attention refines output ordering; MLPs apply stabilization and safety constraints

See also: [[Depth Model]] and [[Multi-Layer Processing]].

---

## Evidence
Supported by:

- **activation patching**: breaking attention destroys MLP utility, and vice versa  
- **tuned lens/logit lens**: showing layered alternation of attention vs MLP specialization  
- **SAE analysis**: features built by MLPs are frequently gated by attention patterns  
- **circuit analyses** (e.g., induction, IOI): show precise alternation of attention → MLP steps  
- **layer ablations**: removing either attention or MLP pathways collapses entire circuits  
- **cross-architecture convergence**: attention–MLP roles cluster consistently across model families

---

## Related Mechanisms
Attention–MLP Composition interacts with:

- [[Mechanisms/Circuit Composition]]  
- [[Mechanisms/Layer Integration]]  
- [[Mechanisms/Multi-Component Coupling]]  
- [[Mechanisms/Depth-Spanning Coordination]]  
- and nearly all functional mechanisms (reasoning, routing, retrieval, safety)

---

## Associated Head Types
Examples of head types that strongly rely on this composition:

- [[Head Types/Entity Head]]  
- [[Head Types/Induction Head]]  
- [[Head Types/Bridging Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Content-Detection Head]]  
- [[Head Types/Output-Schema Head]]

All attention heads interact with MLPs through this mechanism.

---

## Associated MLP Types
This mechanism involves MLPs across all depth ranges:

**Early-Stage MLPs:**
- [[MLP Types/Lexical-Feature MLP]] (constructs basic lexical features from attention-selected tokens)
- [[MLP Types/Boundary-Signal MLP]] (processes structural cues highlighted by attention)
- [[MLP Types/Feature-Construction MLP]] (builds initial semantic features from attention context)

**Middle-Stage MLPs:**
- [[MLP Types/Semantic-Transformation MLP]] (refines meaning using attention-selected context)
- [[MLP Types/Entity-Integration MLP]] (binds entity features from attention patterns)
- [[MLP Types/Bridging-Inference MLP]] (creates relational connections from attention links)
- [[MLP Types/Reasoning-Step MLP]] (transforms attention-identified patterns into reasoning states)

**Late-Stage MLPs:**
- [[MLP Types/Routing-Control MLP]] (processes routing signals from attention)
- [[MLP Types/Style-Modulation MLP]] (applies tone/register based on attention-detected cues)
- [[MLP Types/Response-Polishing MLP]] (refines outputs using attention-selected quality signals)

**Cross-Depth MLPs:**
- [[MLP Types/Latent-Feature MLP]] (supports feature persistence across attention layers)
- [[MLP Types/Representation-Compression MLP]] (compacts attention-distributed information)

The composition pattern is: attention selects → MLP transforms → residual accumulates → next layer repeats.

---

## Associated Circuits
Attention–MLP Composition is essential in:

- [[Circuits/Induction Circuit]]  
- [[Circuits/IOI Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Safety Pipeline]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Induction pipeline**
    
    Attention copies previous structure → MLP sharpens pattern → next attention reinforces → next MLP completes pattern.

**Semantic disambiguation**
    
    Attention finds anchor tokens → MLP transforms meaning based on context.

**Retrieval-like behavior**
    
    Attention selects the entity → MLP loads latent fact features → downstream heads move the fact into logits.

**Narrative-state propagation**
    
    Attention picks up character references → MLP updates narrative state → later attention uses it to maintain coherence.

**Safety enforcement**
    
    Attention detects risk → MLP generates caution signal → later layers enforce refusal or redirection.

---

## Notes
- Attention–MLP Composition is the **core computational primitive** of transformers.  
- It explains how transformers can implement multi-step algorithms despite being feed-forward.  
- Understanding this mechanism is crucial for interpreting deep circuits and reasoning behavior.  
- The interplay is often subtle—many layers perform *tiny* but coordinated attention→MLP steps.