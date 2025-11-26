# Methods: Crosscoders

Crosscoders are feature-learning models that identify *cross-layer latent features* shared across multiple transformer layers. Unlike SAEs (which learn per-layer activations) or CLTs (which model MLP computations), Crosscoders learn *global, layer-stable feature dictionaries* that make circuit reconstruction simpler, more consistent, and more reusable across contexts and models.

Crosscoders became widely adopted in 2024–2025 after demonstrating superior interpretability, reduced feature duplication, and improved circuit alignment across layers.

---

## Summary

A Crosscoder is trained to encode and decode residual stream activations from *multiple layers at once*, producing:

- A **unified feature space** covering a large depth range  
- **Layer-invariant features** (e.g., entities, safety markers, plans, roles, topics)  
- **Reduced feature duplication** across layers  
- **Clearer circuit boundaries** (the same feature appears in early, middle, and late layers)  
- **Better composability with CLTs** and circuit tracing

Crosscoders excel at explaining multi-layer computations and are often the preferred tool for feature discovery in modern interpretability work.

---

## Why Crosscoders

Traditional SAEs suffer from:

- Duplicated features across layers  
- Features drifting or morphing as depth increases  
- Difficulty linking circuits across depth  
- Large dictionaries containing many nearly identical features  

Crosscoders solve these problems by forcing a *shared* feature dictionary across layers.

This enables:
- Stable entity features  
- Stable safety features  
- Multi-layer planning or reasoning features  
- Cleaner interaction analysis across blocks  
- Consistent indexing of features for circuit tracing

---

## How They Work

Crosscoders operate on activation samples drawn from *multiple layers* of the model:

*L2, L6, L12, L18, L24, …*

Training process:

1. **Encode** each layer’s activation into a shared latent space  
2. **Decode** back into each layer’s activation space  
3. Optimize reconstruction across all participating layers simultaneously  
4. Encourage sparsity or low-rank structure for interpretability  
5. Optionally align latent dimensions with known features from SAEs or CLTs

This produces:

- One dictionary  
- One set of interpretable features  
- Multiple decoders (one per layer)

---

## Outputs

Crosscoders produce:

### Shared Latent Features  
One dictionary of semantic features such as:
- Entity embeddings  
- Roles (subject, indirect object)  
- Content detection signals  
- Reasoning substeps  
- Task mode indicators  
- Global routing indicators  
- Safety violations  
- Planning operators  
- Tone or stylistic markers  

### Layer-Specific Decoders  
Translate the same features into different layers’ residual stream geometry.

### Feature Activation Maps  
Show where each feature appears across depth.

---

## Strengths

- Greatly reduces feature duplication  
- Enables clean, multi-layer interpretations  
- Integrates directly with Circuit Tracing  
- Fewer “spurious features” than SAEs  
- Features remain stable across contexts  
- Easier comparison between models (“model diffing”)  
- Simplifies circuit reconstruction dramatically

---

## Limitations

- Requires careful training to avoid feature collapse  
- Reconstruction quality lower than per-layer autoencoders  
- May miss highly layer-specific features  
- Computationally expensive  
- Feature interpretability still context-dependent  
- No standard training recipe across architectures yet

---

## When to Use

Crosscoders are recommended when:

- You require *global circuits* spanning many layers  
- You need *consistent features* for CLTs or attribution graphs  
- You want to avoid layer-specific duplication typical of SAEs  
- You’re comparing two models or snapshots  
- You’re investigating reasoning, safety, or planning pathways  
- You need stable representations for large-scale circuit mapping

Crosscoders are especially useful for high-level circuits such as:
- Induction + long-range dependency hybrids  
- Safety refusal cascades  
- Routing and task mode detection  
- Planning and reasoning oversight  
- Schema-based factual recall

---

## Integration with Other Methods

- Works well with **Circuit Tracing** to produce global causal graphs  
- Complements **CLTs** by stabilizing feature identities  
- Can be used before **SAE training** to seed dictionaries  
- Useful for **Activation Patching** when features span layers  
- Helps cleanly define circuits for **Benchmarks & Evaluation**

---

## Example (Simplified)

*A crosscoder trained on layers 4, 12, and 20 reveals a shared “entity: Alice” feature.*

This feature appears as:
- Strong attention in early layers (entity detection)  
- Strong activation in mid layers (reasoning & linking)  
- Movement to output in late layers (name-mover pathways)

This reveals a unified, cross-layer role for the entity, without needing separate SAE features per layer.

---

See also:
- [[Methods-Circuit-Tracing]]
- [[Methods-Sparse-Autoencoders]]
- [[Methods-Benchmarks-and-Evaluation]]
- [[Methods-Activation-Patching]]
