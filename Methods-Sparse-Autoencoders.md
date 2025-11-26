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

An SAE is trained on activations A ∈ ℝᵈ to learn:

- **Decoder matrix D** with interpretable feature vectors  
- **Encoder**, typically linear + ReLU + sparsity penalty  
- **Sparse codes** z, where only a few features activate for each token

Mathematically:

*A ≈ D · z,  where z is sparse.*

Sparsity creates pressure for monosemantic features.

---

## 3. Training Procedure

1. Collect activations from a chosen layer or block.  
2. Train the SAE encoder–decoder with sparse penalty.  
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
- Polysemantic-to-monossemantic splits  

They are especially useful for:
- Discovering *unknown* latent patterns  
- Gaining intuition about model internals  
- Bootstrapping feature dictionaries for other methods  

---

## 5. SAE Variants

Common variants include:
- **ReLU SAE**  
- **Top-K SAE**  
- **JumpReLU SAE**  
- **Non-negative SAEs**  
- **Residual-stream SAEs**  
- **Per-layer activation SAEs**

Each has tradeoffs in interpretability vs reconstruction.

---

## 5.5 Transcoders: Modeling Computation Instead of Activations (New)

Transcoders are an alternative to SAEs that model the **computation** performed by MLPs, not just their activations. They have emerged as a more faithful tool for mechanistic analysis.

Key properties:
- Learn transformations mapping upstream → downstream representations  
- Capture functional operators inside MLP blocks  
- Skip-transcoders often outperform SAEs on interpretability metrics  
- Better suited for understanding **circuits**, not just **concepts**

Advantages:
- Recover feature interactions more reliably  
- Avoid some SAE failure modes (feature fission, absorption)  
- Support analysis of causal pathways through MLPs  
- Integrate smoothly with Cross-Layer Transcoders (CLTs)

When to use:
- When you need to understand *causal computation*  
- When modeling multi-step reasoning or safety pathways  
- When SAE features appear unstable or duplicated

Transcoders vs SAEs vs CLTs:

| Method      | Models | Best for | Limitations |
|-------------|--------|----------|-------------|
| SAE         | activations | unknown concept discovery | poor for steering; unstable |
| Transcoder  | computation | circuit understanding | more complex to train |
| CLT         | cross-layer computation | full circuit tracing | newest, tooling still maturing |

---

## 6.5 Crosscoders: Multi-Layer Feature Discovery (New)

Crosscoders (2024–2025) are a major improvement over per-layer SAEs.

They learn a **shared latent feature dictionary** across multiple layers:

*One feature → Many layers.*

Crosscoders solve the biggest practical problem with SAEs:
### The “duplicate feature” epidemic.
SAEs trained layer-by-layer produce:
- thousands of near-duplicate features  
- feature drift across depth  
- fragmentation of circuits  

Crosscoders fix this by:
- Training one encoder across layers  
- Learning decoders for each layer  
- Producing stable, reusable features  
- Eliminating duplicate features  
- Simplifying long-range circuit reconstruction  

Benefits:
- Better alignment of features across depth  
- Easier circuit tracing  
- Enables **model diffing** (comparing two models via shared features)  
- Helps stabilize downstream CLT-based attribution graphs  

When to use:
- When circuits span many layers  
- When you want stable features for CLTs  
- When classical SAEs generate too many redundant directions  

Crosscoders are now the preferred feature-discovery tool for large-scale circuit mapping.

---

## 7. Using SAE Features for Intervention

SAE features can be edited via:
- zeroing out *(ablation)*  
- boosting *(amplification)*  
- swapping *(counterfactuals)*  

Example:  
*Removing a “toxic style” feature reduces unsafe completions.*

But note:  
**Interventions are more reliable with Crosscoder or Transcoder features.**

---

## 8. Integration With Other Methods

SAEs integrate with:
- Circuit Tracing  
- Crosscoders  
- Transcoders  
- Activation Patching  
- Attribution graphs  
- Sparse feature visualizers  

Modern workflows:
1. Use Crosscoders for global features  
2. Use SAEs for exploratory discovery  
3. Use CLTs to map feature transformations  
4. Use Transcoders for MLP-specific computation  

---

## 9. SAE Limitations, Critiques, and Current Debates (New & Expanded)

As of 2024–2025, several limitations have become clear.

### 9.1 Negative empirical results
Recent studies showed:
- **SAEs underperform simple baselines** on concept detection  
- **SAEs perform poorly for model steering**  
- **SAE interpretations are brittle**, changing under minimal perturbation  

### 9.2 Adversarial vulnerability
SAE features can flip activation meaning with tiny input changes.

### 9.3 DeepMind deprioritization
DeepMind publicly deprioritized SAE research in 2025 in favor of:
- crosscoders  
- transcoders  
- CLT-based circuit tracing  

### 9.4 Concept vs action distinction
A key practical insight:

**SAEs are good for *discovering unknown concepts*,  
but not good for *acting on known concepts*.**

For interventions, prefer:
- Crosscoders  
- Transcoders  
- CLTs  

### 9.5 When NOT to use SAEs
Avoid SAEs when:
- You need consistent cross-layer features  
- You need reliable causal interventions  
- You are studying long-range circuits  
- You require high adversarial robustness  
- Features need to be stable across contexts  

---

## 10. Best Practices

- Prefer Crosscoders for large models  
- Validate SAE features with interventions  
- Combine SAE and CLT insights for circuit-level understanding  
- Track feature stability across prompts  
- Avoid overinterpreting polysemantic features  

---

## 11. Related Pages

- [[Methods-Circuit-Tracing]]
- [[Methods-Crosscoders]]
- [[Methods-Benchmarks-and-Evaluation]]
- [[Methods-Activation-Patching]]
- [[MLP-Types-Cross-Layer-Transcoder]]
- [[Mechanisms-Superposition]]
- [[Mechanisms]]
- [[Circuits]]
