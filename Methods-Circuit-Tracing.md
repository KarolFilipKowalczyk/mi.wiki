# Methods: Circuit Tracing

Circuit Tracing is a 2025 methodology for reconstructing end-to-end causal computations inside transformer models. It identifies how information flows through *features*, *attention heads*, and *MLP transformations*, producing interpretable circuits expressed as attribution graphs. Circuit Tracing replaces earlier neuron-level approaches with feature-level causal programs.

---

## Summary

Circuit Tracing provides:
- Interpretable feature representations (via SAEs, Crosscoders, or CLT-native features)
- Cross-layer causal mappings using Cross-Layer Transcoders (CLTs)
- Attribution graphs showing which features influence which downstream features
- Validated computational circuits through intervention tests

It is the current state-of-the-art method for mechanistic interpretability of large models.

---

## Key Components

### Cross-Layer Transcoders (CLTs)
Small interpretable models trained to approximate an MLP block’s effect on the residual stream.  
They provide:
- Sparse latent features
- Mappings between upstream and downstream features
- Local attribution graphs per layer

### Attribution Graphs
Directed graphs describing causal influence:
- Nodes: latent features or attention components
- Edges: causal contribution strengths
- Subgraphs: coherent computational motifs (e.g. induction, refusal, planning)

### Local Replacement Models
Replace an MLP with its CLT to test whether the transcoder preserves task performance.  
High preservation → CLT captures real computation.

---

## Workflow

1. *Select behavior*  
   Choose a targeted phenomenon (reasoning, safety refusal, IOI, factual recall).

2. *Collect activations*  
   Gather residual stream activations across base and counterfactual prompts.

3. *Feature extraction*  
   Use SAEs, Crosscoders, or CLT-native features to define semantic directions.

4. *Train CLTs*  
   For each block, learn sparse transformations capturing residual updates.

5. *Build local attribution graphs*  
   Identify upstream features causing downstream activations.

6. *Integrate into global circuit*  
   Merge per-layer graphs into a whole-program causal diagram.

7. *Validate*  
   Use interventions (feature knockout, CLT replacement, patching) to confirm causal edges.

---

## Typical Findings

Circuit tracing commonly reveals:
- Multi-step reasoning pathways
- Safety refusal activation cascades
- Name-mover and S-inhibition interactions (IOI)
- Routing and mode-selection subcircuits
- Context selection and long-range dependency chains
- Planning and quality-monitoring features (reasoning-oversight)

---

## Strengths

- Produces full causal computational graphs  
- Works across attention and MLP pathways  
- Provides cross-layer interpretability absent in SAEs alone  
- Enables reproducible, testable circuit hypotheses  
- Integrates naturally with ablations and activation patching

---

## Limitations

- Requires significant compute and data  
- Attribution graphs may be large or noisy  
- CLTs approximate MLPs, not exact replicas  
- Some features remain polysemantic or context-dependent

---

## When to Use

Circuit Tracing is recommended when:
- Investigating complex multi-layer behaviors  
- Validating suspected circuits (e.g., refusal, induction, planning)  
- Auditing safety pathways  
- Understanding global reasoning structure  
- Reconstructing mechanistic explanations for tasks of interest

---

See also:
- [[Methods-Crosscoders]]
- [[Methods-Sparse-Autoencoders]]
- [[Methods-Activation-Patching]]
- [[Methods-Benchmarks-and-Evaluation]]
