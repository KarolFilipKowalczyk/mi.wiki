# Methods: Benchmarks and Evaluation

Benchmarks and evaluation methods measure whether an interpretability explanation is *correct, causal, reproducible, and generalizable*. Mechanistic interpretability claims must be validated with robust tests rather than relying solely on activation patterns or visualizations. This page outlines modern (2024–2025) evaluation standards, including MIB, SAEBench, causal metrics, and task-specific diagnostics.

Benchmarks provide:
- Quantitative validation  
- Comparability between methods  
- Guardrails against overinterpretation  
- Structured reproducibility  
- Detection of spurious correlations  

---

## Goals of Evaluation

Interpretability methods should answer:

- Does this mechanism *actually* cause the observed behavior?  
- Does the circuit hold across prompts and variations?  
- Is the explanation more accurate than baselines?  
- Are the features meaningful, stable, and uniquely responsible?  
- Are the results replicable across models and seeds?

Evaluation separates genuine circuits from artifacts of visualization or overfitting.

---

## Core Evaluation Frameworks

### 1. Mechanistic Interpretability Benchmark (MIB)
A benchmark introduced to evaluate mechanistic explanations on two axes:

#### Circuit Localization Track
Measures whether a method correctly identifies which components (heads, MLPs, features) are involved in a known circuit.

Tests:
- Localization accuracy  
- False positives  
- False negatives  
- Sensitivity to adversarial variations  
- Layer and component ranking quality  

#### Causal Variable Identification Track
Measures whether features identified by an interpretability tool correspond to the true internal causal variables underlying a synthetic or semi-synthetic task.

Tests:
- Mapping accuracy  
- Stability across contexts  
- Feature semantics correctness  
- Interchange intervention robustness  

MIB is the first benchmark explicitly evaluating *mechanistic* correctness.

---

### 2. SAEBench
A benchmarking suite for Sparse Autoencoders assessing:

- Concept alignment  
- Feature purity  
- Robustness to counterfactual inputs  
- Adversarial stability  
- Reconstruction quality  
- Downstream usability (e.g., in circuit tracing or patching)  

SAEBench helps compare:
- SAEs vs. transcoders  
- Per-layer SAEs vs. cross-layer crosscoders  
- Interpretability vs. reconstruction tradeoffs  

---

## Causal Evaluation Methods

### Knockout Testing
Zero out a feature, neuron, head, or block and observe behavioral change.  
Strong method for causal attribution.

### Replacement / Swap Tests
Swap activations or features between prompts:
- If the behavior swaps, the feature is causal.  
- If not, the feature is incidental.

### Activation Patching Performance Scores
Measure accuracy before/after patching critical components.

### CLT Replacement Tests
Replace an MLP with its CLT:
- High performance → CLT captures causal structure  
- Low performance → missing or misaligned features  

### Gradient-Free Causal Tracing
Perturb selective features and observe model behavior without relying on gradients.

---

## Feature-Level Evaluation Metrics

### Simulation Score
Evaluate how well a discovered feature predicts downstream behavior.

### Fuzzing Score
Perturb the model across many variations; measure feature robustness.

### Detection Score
External classifier predicts feature semantics from its activations.

### Context Stability
Evaluate whether the feature maintains the same meaning across:
- Context lengths  
- Prompt styles  
- Model roles  
- Paraphrases  

### Substitutability
Check if different features correspond to redundant or identical functionality.

---

## Circuit-Level Evaluation Metrics

### Path Consistency
Are causal pathways stable across similar prompts?

### Intervention Sensitivity
How much does behavior change when a causal edge is weakened?

### Attribution Graph Coherence
Measured by:
- Outlier edges  
- Branch density  
- Depth-wise consistency  
- Redundant nodes  

### Generalization Tests
Does the circuit hold:
- With different entities?  
- With reordered information?  
- With distractors?  
- With more/less context?  

---

## Evaluation of Specific Method Classes

### SAEs
Use:
- SAEBench  
- Feature purity  
- Counterfactual consistency  
- Robustness across layers  
- Alignment with CLT or Crosscoder features  

### Crosscoders
Evaluate:
- Feature duplication reduction  
- Cross-layer stability  
- Reconstruction vs. interpretability tradeoff  
- Alignment with CLT-derived features  

### Circuit Tracing
Validate with:
- CLT replacement  
- Feature knockout  
- Attribution path pruning  
- Global graph sparsity and coherence  

---

## Practical Workflow

1. Identify candidate mechanism or circuit.  
2. Collect baseline performance.  
3. Run localization tests (patching, knockout).  
4. Run causal tests (replacement, swaps).  
5. Evaluate feature properties (purity, stability, semantics).  
6. Validate circuit with CLT or crosscoder mappings.  
7. Compare results to benchmarks (MIB, SAEBench).  
8. Document evidence level and failure cases.

---

## Evidence Classification in this Wiki

Every Head, MLP, Circuit, and Mechanism can be assigned one of four evidence levels:

- **Observed**  
  Pattern noticed; no causal proof.

- **Correlational**  
  Strong association but no intervention.

- **Causal**  
  Intervention demonstrates influence.

- **Replicated**  
  Causally validated across models and contexts.

Benchmarks ensure consistent application of these labels.

---

## When to Use Benchmarks

You should use benchmarking when:
- Publishing a new circuit explanation  
- Comparing methods (SAE vs Crosscoder vs CLT)  
- Evaluating safety-critical circuits  
- Auditing model behavior  
- Verifying reproducibility across seeds or architectures  

---

## Related Pages

- [[Methods-Circuit-Tracing]]  
- [[Methods-Crosscoders]]  
- [[Methods-Sparse-Autoencoders]]  
- [[Methods-Activation-Patching]]  
- [[Methods-Experimental-Design]]
