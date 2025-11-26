# Methods: Training Dynamics

Training Dynamics refers to the study of *how transformer models develop, reorganize, and refine internal computation over the course of training*. Rather than treating the final model as a fixed object, training dynamics methods reveal:

- When and how circuits emerge  
- How features strengthen, merge, or disappear  
- Phase transitions such as grokking  
- Reorganizations driven by scaling, loss landscape shifts, or data curriculum  
- Formation of safety behaviors, reasoning pathways, and specialization  

Understanding training dynamics is critical for explaining why models behave as they do, predicting future behavior, and designing safer training procedures.

---

## Why Training Dynamics Matter

Real-world model behaviors result from long training trajectories, not single snapshots.  
Training dynamics help answer:

- When do induction heads appear?  
- When does in-context learning emerge?  
- How do safety mechanisms form?  
- Why do models “grok” tasks suddenly?  
- Which circuits are stable vs transient?  
- How do representations drift when fine-tuned?  

Training dynamics also reveal failure modes early, enabling targeted interventions during training rather than after deployment.

---

## Core Phenomena

### 1. Phase Transitions & Grokking
Models often show sudden jumps in generalization after long periods of memorization-dominated training.

Characteristics:
- Rapid improvement after plateau  
- Emergence of clean circuits post-transition  
- Loss decomposition reveals short-term “shortcut circuits” replaced by deeper algorithmic ones  
- Often accompanied by reorganization of MLP features and attention patterns

Grokking occurs in both small and large models, especially on algorithmic tasks.

---

### 2. Emergence of Attention Head Specialization
Training dynamics methods show that head specialization follows a predictable pattern:

- Early: delimiter detectors, local patterns, reference resolution  
- Mid: induction heads, long-range dependencies, routing heads  
- Late: name-movers, safety heads, output-formatting heads  

Some circuits (e.g., induction) appear *very early* and stabilize; others (e.g., safety-refusal circuits) often emerge late or during fine-tuning.

---

### 3. Feature & Circuit Evolution
Features evolve across training:

- New features emerge as low-level directions sharpen  
- Polysemantic features split into monosemantic ones  
- Circuits form as chains of features strengthen across layers  
- Redundant features die out or are repurposed  
- Cross-layer correlations increase as the model learns long-range dependencies

Crosscoder and CLT tools are especially informative for tracking this evolution.

---

### 4. Curriculum and Data Effects
Training data order influences feature and circuit development:

- Algorithmic tasks encourage early induction circuits  
- Safety examples during RLHF/constitutional training spawn late-stage safety MLP features  
- Pretraining-only models develop different patterns than fine-tuned models  
- Multimodal models form vision circuits earlier than text-image fusion circuits

Studying dynamics requires capturing activation statistics at multiple checkpoints.

---

### 5. Representation Drift & Fine-Tuning
Fine-tuning can:

- Modify existing circuits  
- Add new safety/refusal pathways  
- Suppress harmful features  
- Reweight routing or planning pathways  
- Introduce mode-switch heads not present in base model  
- Cause representation drift that weakens older circuits

Tracking drift explains why fine-tuned models sometimes hallucinate less (or more), or behave differently in compositional reasoning tasks.

---

## Methods & Tools

### Checkpoint Sweeps
Analyze activations, heads, features, and circuits at multiple training checkpoints:

- Collect activations for standard probes  
- Train SAEs or crosscoders on each checkpoint  
- Track feature stability over time  
- Measure circuit strength via patching or CLT attribution  
- Visualize circuit formation step-by-step

Checkpoint sweeps enable “time-lapse” reconstruction of mechanistic development.

---

### Loss Decomposition
Break down the model’s loss into components:

- Factual recall  
- Induction / pattern completion  
- Safety behaviors  
- Routing accuracy  
- Structural understanding  

Shifts in loss contributions often correspond to phase transitions.

---

### Circuit Strength Metrics
Measure:
- Activation magnitude of circuit components  
- Attention weight consistency  
- CLT causal edge weights  
- Feature purity and sparsity  
- Patch-based performance impact over time  

These metrics quantify how circuits emerge, strengthen, or fade.

---

### Feature Tracking Across Time
Track feature identity using:

- Cross-layer matching (e.g., crosscoders)  
- Cluster alignment between checkpoints  
- Projection of old features into new latent spaces  
- Feature similarity metrics (cosine, mutual info, nearest neighbors)

This reveals which features persist across training and which are replaced.

---

### Intervention-Based Dynamics
Run interventions at checkpoints to see when behaviors become causally grounded:

- Early checkpoint: patching induction heads may have no effect  
- Later checkpoint: patching same heads may break generalization  
- Fine-tuned model: safety features become causal only late in training  

This identifies the moment a behavior becomes mechanistically real.

---

## Typical Workflows

### Workflow A — Tracking Circuit Emergence
1. Select target circuit (e.g. induction, refusal, planning)  
2. Gather checkpoints across training  
3. Extract features with SAEs or crosscoders  
4. Run circuit tracing at each stage  
5. Compare attribution graphs  
6. Identify emergence moment and causal consolidation  

---

### Workflow B — Analyzing Grokking
1. Train a small model on a simple algorithmic task  
2. Save frequent checkpoints  
3. Track loss, circuit activation, and feature purity  
4. Identify memorization → generalization transition  
5. Visualize before/after circuits  

Often reveals “shortcut circuits” replaced by algorithmic ones.

---

### Workflow C — Fine-Tuning Drift Analysis
1. Compare base vs fine-tuned checkpoints  
2. Track feature identities and drift  
3. Identify new safety or refusal features  
4. Test causal importance using patching or CLT replacement  
5. Document circuit rewrites and newly emergent components  

---

## Challenges & Open Problems

- Identifying true feature identity across training steps  
- Understanding why certain circuits form late  
- Modeling interactions between safety and reasoning pathways  
- Predicting catastrophic forgetting or harmful drift  
- Applying training dynamics to multimodal transformers  
- Understanding how RLHF modifies or overwrites pretrained circuits  

Training dynamics remains one of the least understood but most important areas of mechanistic interpretability.

---

## When to Use This Method

Use training dynamics analysis when you need to:

- Understand *how* circuits arise  
- Study generalization failures or sudden improvements  
- Determine the effect of curriculum or data order  
- Analyze fine-tuning or RLHF impact  
- Predict behavior in future scaled models  

---

## Related Pages

- [[Methods-Circuit-Tracing]]  
- [[Methods-Crosscoders]]  
- [[Methods-Sparse-Autoencoders]]  
- [[Methods-Activation-Patching]]  
- [[Methods-Benchmarks-and-Evaluation]]  
- [[Mechanisms]]  
