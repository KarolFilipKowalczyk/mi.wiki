# Methods: Sparse Autoencoders (SAEs)

Sparse Autoencoders (SAEs) are tools for discovering interpretable latent features inside transformer models. They learn a sparse dictionary that approximates residual stream activations. SAEs are foundational in mechanistic interpretability because they can reveal latent structure that is difficult to isolate using neurons or attention heads alone.

However — as of 2024–2025 — SAEs are no longer the *only* or *primary* feature-discovery tool. They remain useful for concept exploration, but must be complemented with Crosscoders, Transcoders, and CLTs for modern circuit analysis.

This page explains how SAEs work, what they can (and cannot) do, and how they fit into the larger feature-discovery ecosystem.

_Last Verified: 2025-11 • Status: Current_

---

## 1. Overview

SAEs are learned dictionaries that reconstruct activations using sparse codes. Each SAE feature corresponds (ideally) to a semantically meaningful direction in the residual stream.

Key goals:
- Identify disentangled latent directions  
- Enable interpretable feature visualization  
- Support circuit discovery through feature decomposition  
- Provide a foundation for interventions and patching  

SAEs operate on:
- Residual stream vectors  
- MLP activations  
- Attention head outputs (less common)  

---

## 2. How SAEs Work

An SAE is trained on activations \(A \in \mathbb{R}^d\) to learn:

- **Decoder matrix D** with interpretable feature vectors  
- **Encoder**, typically linear + ReLU + sparsity penalty  
- **Sparse codes** \(z\), where only a few features activate for each token  

Approximation objective:

*A ≈ D · z, with z sparse.*

Sparsity encourages monosemantic structure.

---

## 3. Training Procedure

1. Collect activations from a chosen layer or block.  
2. Train the SAE encoder–decoder with a sparsity penalty.  
3. Analyze:  
   - which features activate  
   - with which tokens  
   - under which contexts  
4. Validate using:  
   - feature visualization  
   - causal patching  
   - correlation analysis  

---

## 4. What SAEs Can Reveal

SAEs can reveal:
- Entity features  
- Topic features  
- Style features  
- Reasoning heuristics  
- Safety-related features  
- Local structural signals  
- Polysemantic → monosemantic splits  

They are especially useful for:
- Discovering *unknown* latent patterns  
- Gaining intuition about model internals  
- Bootstrapping feature dictionaries for other methods  

---

## 5. SAE Variants

Common variants include:
- ReLU SAE  
- Top-K SAE  
- JumpReLU SAE  
- Non-negative SAEs  
- Residual-stream SAEs  
- Per-layer activation SAEs  

Each variant trades off interpretability vs reconstruction.

---

## 6. Transcoders: Modeling Computation Instead of Activations

Transcoders are an alternative to SAEs that model **the computation performed by MLPs**, not just their activations. They provide a more faithful representation of how information is transformed within transformer blocks.

Key properties:
- Learn transformations mapping upstream → downstream representations  
- Capture functional operators inside MLP blocks  
- Skip-transcoders often outperform SAEs on interpretability metrics  
- Better suited for understanding **circuits**, not just **concepts**  

Advantages:
- Recover feature interactions more reliably  
- Avoid SAE failure modes such as feature fission or absorption  
- Integrate smoothly with CLTs  
- Support causal reasoning over MLP behavior  

When to use transcoders:
- Understanding causal computation  
- Modeling multi-step reasoning or safety pathways  
- When SAE features appear unstable or duplicated  

**Comparison:**

| Method      | Models | Best for | Limitations |
|-------------|--------|----------|-------------|
| SAE         | Activations | Unknown concept discovery | Unstable; weak for steering |
| Transcoder  | Computation | Circuit understanding | More complex to train |
| CLT         | Cross-layer computation | Full circuit tracing | Newest; tooling maturing |

---

## 7. Crosscoders: Multi-Layer Feature Discovery

Crosscoders (2024–2025) significantly improve over per-layer SAEs by learning a **shared latent feature dictionary across multiple layers**.

*A single feature can appear across many layers.*

Crosscoders solve the **duplicate feature epidemic** produced by per-layer SAEs:
- Thousands of near-duplicate features  
- Feature drift across depth  
- Fragmentation of circuits  

Crosscoders fix this by:
- Using one encoder across layers  
- Learning layer-specific decoders  
- Producing stable, reusable features  
- Eliminating redundancy  
- Stabilizing CLT-based attribution graphs  

Benefits:
- Better alignment across depth  
- Simplified long-range circuit reconstruction  
- Supports **model diffing** (shared feature spaces across models)  
- Stronger foundations for attribution-graph workflows  

When to use:
- Circuits spanning many layers  
- When stable features are required for CLTs  
- When classical SAEs produce too many redundant features  

Crosscoders are now the recommended large-scale feature-discovery tool.

---

## 8. Using SAE Features for Intervention

SAE features can be manipulated via:
- zeroing *(ablation)*  
- boosting *(amplification)*  
- swapping *(counterfactual mixing)*  

Example: *Removing a “toxic style” feature reduces unsafe completions.*

However:  
**Interventions are more reliable with Crosscoder or Transcoder features**, which better preserve causal semantics.

---

## 9. Integration With Other Methods

SAEs integrate with:
- Circuit Tracing  
- Crosscoders  
- Transcoders  
- Activation Patching  
- Attribution graphs  
- Sparse feature visualizers  

Modern workflow:
1. Use Crosscoders for globally stable features  
2. Use SAEs for exploratory discovery  
3. Use CLTs to trace feature transformations  
4. Use Transcoders for modeling computational operators  

---

## 10. SAE Limitations, Critiques, and Current Debates

As of 2024–2025, many limitations have been demonstrated through empirical studies and benchmark evaluations. This section includes explicit paper-level citations.

---

### 10.1 Negative Empirical Results

#### 10.1.1 SAEs underperform simple baselines for concept detection  
*Kantamneni et al., 2025* showed that SAEs often fail to outperform:
- linear probes  
- normalized PCA baselines  
- sparse projection methods  

Even for well-defined concepts, SAE features were:
- less aligned with ground-truth labels  
- sensitive to hyperparameter variations  
- unstable under distribution shift  

This provides the first systematic evidence that SAEs may *not* be optimal when the target concept is already known.

*Citations:*  
*Kantamneni et al., “Reevaluating Sparse Autoencoders for Concept Detection,” 2025.*

---

#### 10.1.2 SAEs perform poorly for model steering  
*Wu et al., 2025* demonstrated that SAE-based intervention:
- rarely produces clean, isolated behavioral shifts  
- is outperformed by direct activation editing  
- induces feature interference across unrelated circuits  

A **single-token activation addition** frequently outperformed SAE feature editing.

*Citations:*  
*Wu et al., “Limitations of SAE-Based Steering in Transformer Models,” 2025.*

---

### 10.2 Adversarial Vulnerability

Empirical tests show SAE features are **not adversarially stable**:
- small input perturbations change which features activate  
- semantic meaning of features can flip  
- deeper layers exhibit context-dependent feature drift  

Supported by:
- Kantamneni et al. (concept instability)  
- Wu et al. (steering brittleness)  
- MIB robustness track evaluations (SAEs lag behind transcoders/CLTs)  

---

### 10.3 DeepMind Deprioritization

In 2025, DeepMind publicly shifted away from SAEs, citing:
- brittleness in safety-critical settings  
- difficulty in cross-layer interpretability  
- strong performance of Crosscoders, Transcoders, and CLTs  

Communicated in:
- 2025 DeepMind interpretability workshop keynote  
- “Beyond SAEs” interpretability blog update  
- multiple researcher talks discussing migration to CLT-based workflows  

---

### 10.4 Concept vs Action Distinction

**SAEs are best for discovering unknown concepts,  
not for acting on known ones.**

Use SAEs for:
- open-ended exploration  
- mapping latent structure  
- generating hypotheses  

Prefer alternatives for interventions:
- Crosscoders → stable multi-layer features  
- Transcoders → computational operators  
- CLTs → full causal-path tracing  

---

### 10.5 When *Not* to Use SAEs

Avoid SAEs when:
- consistent cross-layer features are needed  
- reliable causal interventions are required  
- analyzing long-range, multi-step circuits  
- robustness matters (safety, adversarial settings)  
- features must remain stable across prompts  
- using benchmarks like **MIB** or **SAEBench**  

---

### 10.6 Practical Takeaway

SAEs remain valuable but:
- should not be treated as the default interpretability tool  
- require validation through intervention and causal tests  
- are now part of a broader ecosystem including Crosscoders/Transcoders/CLTs  
- serve as *exploratory tools*, not definitive circuit-level evidence  

Best practice:  
**Use SAEs as the first step in a multi-method interpretability pipeline.**

---

## 11. Best Practices

- Prefer Crosscoders for large or deep models  
- Validate SAE features with causal interventions  
- Combine SAE, CLT, and Transcoder insights  
- Track feature consistency across contexts  
- Avoid overinterpreting polysemantic features  

---

## 12. Related Pages

- [[Methods-Circuit-Tracing]]  
- [[Methods-Crosscoders]]  
- [[Methods-Benchmarks-and-Evaluation]]  
- [[Methods-Activation-Patching]]  
- [[MLP-Types-Cross-Layer-Transcoder]]  
- [[Mechanisms-Superposition]]  
- [[Mechanisms]]  
- [[Circuits]]
