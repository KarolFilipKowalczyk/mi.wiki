The **Depth Model** provides a scale-free way to refer to where a mechanism, head, or MLP feature operates inside a transformer.  
Instead of absolute layers, depth is expressed as a fraction of total model depth (0.00–1.00), grouped into four functional zones:

- **Early (E)** — 0.00 → 0.15  
- **Middle (M)** — 0.15 → 0.52  
- **Late (L)** — 0.52 → 0.88  
- **Final (F)** — 0.88 → 1.00  

Each zone will have its own subpage describing characteristic mechanisms, attention heads, MLP behaviors, and circuit patterns:

- [[Depth Model/Early]]  
- [[Depth Model/Middle]]  
- [[Depth Model/Late]]  
- [[Depth Model/Final]]

---

## Why relative depth?

Transformer models vary widely in size:

- 12 layers (GPT-2 Small)  
- 30–80 layers (LLaMA)  
- 96+ layers (GPT-4/5 class)  

Absolute layer numbering makes cross-model comparisons difficult.  
Relative depth normalizes everything to a shared functional space.

Example: A head at **0.40 depth** plays a similar role in both a 12-layer and 96-layer model.

---

## Functional roles across depth

Each depth zone has characteristic behaviors:

- **Early:** surface features, delimiters, boundaries, token-level processing  
- **Middle:** reasoning primitives, induction, memory, dependency tracking  
- **Late:** semantic selection, routing, entity movement, output structuring  
- **Final:** formatting, safety enforcement, completion control, polishing  

These patterns hold across families such as GPT, LLaMA, and Claude.

---

## Cross-model mapping example

| Model | Layers | Early | Middle | Late | Final |
|-------|--------|--------|---------|-------|--------|
| GPT-2 Small | 12 | 0–1 | 1–6 | 6–10 | 10–11 |
| GPT-J 6B | 28 | 0–4 | 4–14 | 14–23 | 23–27 |
| LLaMA-3 70B | 80 | ~0–12 | ~12–42 | ~42–70 | ~70–80 |

(Real mapping uses layer_index / total_layers.)

---

## Using depth notation

Mechanisms, heads, and circuits should be annotated with depth, e.g.:

- “Induction head at **0.33** (Middle)”  
- “S-inhibition head at **0.70** (Late)”  
- “Refusal head cluster around **0.92+** (Final)”  
- “State-tracking features concentrated at **0.45–0.55** (Middle)”

This allows researchers to generalize findings across architectures.

---

## Related pages

- [[Stacks Overview]]  
- [[Mechanisms]]  
- [[Head Types]]  
- [[Circuits]]
