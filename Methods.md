# Methods

This section documents the methodological tools, workflows, and interpretability techniques used throughout the wiki. Methods describe *how* we investigate, measure, or validate internal computation inside transformer models. They form the practical backbone for identifying mechanisms, circuits, attention head functions, and MLP roles.

Methods are organized into major categories:

- Activation-level analysis
- Causal interventions
- Feature discovery
- Cross-layer computation analysis
- Evaluation and benchmarking
- Multimodal interpretability
- Training dynamics and phase transitions
- General workflows and tools

Each subpage explains when to use the method, how it works, common pitfalls, and how it integrates with other components of the mechanistic interpretability stack.

---

## Core Method Families

### Activation Inspection
Basic tools for observing internal activations and understanding how information flows at inference time.

Pages:
- [[Methods-Logit-Lens]]
- [[Methods-Visualization]]

---

### Causal Interventions
Techniques that test causal influence inside the model by modifying or replacing specific components.

Pages:
- [[Methods-Ablation]]
- [[Methods-Activation-Patching]]
- [[Methods-Model-Editing]]
- [[Methods-Circuit-Tracing]]  (new)
- [[Methods-Counterfactual-Intervention]]  (optional future addition)

---

### Feature Discovery & Latent Representations
Methods for identifying and interpreting semantic features within the residual stream.

Pages:
- [[Methods-Sparse-Autoencoders]]  
- [[Methods-Crosscoders]]  (new)
- [[Methods-Feature-Analysis]]
- [[Methods-Representation-Clustering]]  (optional future addition)

---

### Cross-Layer Computation & Circuit Reconstruction
Tools for discovering programs that span multiple layers, and for reconstructing coherent mechanistic circuits.

Pages:
- [[Methods-Circuit-Tracing]]  (new)
- [[Methods-Crosscoders]]  (new)
- [[Methods-Activation-Patching]]
- [[Methods-Feature-Analysis]]

---

### Evaluation & Benchmarks
Systematic methods for validating whether an interpretability technique or circuit explanation is correct, causal, and reproducible.

Pages:
- [[Methods-Benchmarks-and-Evaluation]]  (new)
- [[Methods-Experimental-Design]]

---

### Multimodal Interpretability
Methods for vision, text–image models, and cross-modal alignment.

Pages:
- [[Methods-Multimodal-Interpretability]]  (new)

---

### Training Dynamics & Phase Transitions
Methods for analyzing how circuits form, reorganize, and emerge over training.

Pages:
- [[Methods-Training-Dynamics]]  (new)

---

### Tools & Workflows
Practical utilities, coding tools, and end-to-end interpretability processes.

Pages:
- [[Methods-Tools]]
- [[Methods-Workflows]]

---

## Recommended Reading Order

1. Start with **Activation Patching** and **Logit Lens** for basic causal and representational understanding.  
2. Move to **Circuit Tracing** and **Crosscoders** to learn modern 2025-era feature and circuit reconstruction.  
3. Use **Benchmarks and Evaluation** to validate mechanistic claims.  
4. Explore **Multimodal** or **Training Dynamics** methods if relevant to your research domain.  
5. Refer to **Workflows** for concrete examples of full investigations from start to finish.

---

## Integration With Other Sections

Methods underpin every other part of the wiki:

- **Head Types**: identified using activation patching, CLTs, and feature decomposition.  
- **MLP Types**: discovered using CLTs, crosscoders, sparse autoencoders, and causal validation.  
- **Mechanisms**: validated using intervention-based methods and attribution graph techniques.  
- **Circuits**: reconstructed and verified primarily via Circuit Tracing, cross-layer mapping, and causal ablations.

---

## Scope & Limitations

This section describes general interpretability workflows, not specific circuits or mechanisms. For functional components, see:

- [[Head-Types]]
- [[MLP-Types]]
- [[Mechanisms]]
- [[Circuits]]

Methods evolve rapidly; each page includes a “Last Verified” field and will be updated as new research emerges.

