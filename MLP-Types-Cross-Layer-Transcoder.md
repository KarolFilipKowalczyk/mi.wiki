## Canonical Name
**Cross-Layer Transcoder Multi-Layer Perceptron (MLP)**  
(also: *CLT-MLP*, *cross-layer mapping MLP*, *transformation-alignment MLP*, *causal-mapping MLP*)

---

## Summary
The **Cross-Layer Transcoder MLP** models the *computational transformation* that an MLP block performs on latent features as they propagate across layers.  
It is central to **Circuit Tracing**, where CLTs serve as interpretable surrogates for real MLP blocks, enabling the reconstruction of **feature-to-feature causal paths**.

Where classical MLP types operate locally within a single depth, the Cross-Layer Transcoder MLP captures **how features evolve**, **branch**, or **combine** as they pass from layer *L* to *L+1*.  
This allows researchers to produce **attribution graphs**, identify **causal operators**, and reconstruct multi-step reasoning or safety pathways.

It is foundational for modern 2024–2025 interpretability workflows, especially those involving:  
- attribution graph composition  
- feature-path tracing across depth  
- safety cascade reconstruction  
- reasoning step decomposition  
- detection of implicit “thought motifs”

---

## Functional Description
The Cross-Layer Transcoder MLP:

- Learns a **sparse latent representation** of upstream features.  
- Models how those features are **transformed, gated, or recombined** into downstream features.  
- Provides **interpretable mappings** between latent directions across layers.  
- Reveals how MLP blocks implement:
  - reasoning operators  
  - planning transitions  
  - safety-policy triggers  
  - content-detection cascades  
  - stylistic or persona shifts  
- Enables *local replacement*, where the transcoder substitutes the real MLP block with minimal loss — demonstrating causal faithfulness.  
- Integrates tightly with other feature-discovery tools (e.g., [[Crosscoders\|Methods-Crosscoders]], [[Sparse Autoencoders\|Methods-Sparse-Autoencoders]]).  

Behaviorally, CLT-MLPs:

- Are **sparse** and **interpretable** by construction.  
- Provide **layer-spanning continuity** for feature identities.  
- Are less polysemantic than low-level SAEs and more stable than per-layer dictionaries.  
- Support the reconstruction of end-to-end circuits through **attribution edges**.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Cross-Layer Computation** (PRIMARY) | [[Circuit Composition\|Mechanisms-Circuit-Composition]], [[Depth-Spanning Coordination\|Mechanisms-Depth-Spanning-Coordination]] | [[Router Head\|Head-Types-Router-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]], [[Explanation Head\|Head-Types-Explanation-Head]] | [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]], [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Safety Pipeline Circuit\|Circuits-Safety-Pipeline]], [[Instruction-Following Circuit\|Circuits-Instruction-Following-Circuit]] |
| **Representation & Abstraction** (SECONDARY) | [[Superposition\|Mechanisms-Superposition]], [[Feature Construction\|Mechanisms-Feature-Construction]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]] | [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

