Transformers implement computation through **multi-layer processing**: information is repeatedly transformed, routed, and integrated across dozens of layers.  
Mechanisms and circuits are not confined to a single layer; they **unfold over depth**.

This page explains how Early, Middle, Late, and Final layers work together, and how mechanisms are distributed across them.

---

## Layer-wise vs. Mechanism-wise Views

Two complementary ways to look at a model:

- **Layer-wise view** – “What does layer N do?” (attention patterns, MLP features, residual mixing).  
- **Mechanism-wise view** – “How is mechanism X implemented across layers?” (Pattern Completion, Factual Recall, Safety Enforcement, etc.).

Multi-layer processing is the link between these views:
- each mechanism has a **depth profile** (where it is strongest), and
- each layer hosts contributions from multiple mechanisms.

---

## Depth Zones and Roles

Using the [[Depth Model]], we divide depth into functional zones:

- **Early** – token-level, structural, and shallow safety/instruction cues.  
- **Middle** – reasoning primitives, memory, dependency tracking, schema/knowledge activation.  
- **Late** – integration, routing, entity movement, formatting, persona shaping.  
- **Final** – safety enforcement, refusal, output stabilization, policy and formatting control.

Multi-layer processing describes how information moves through these zones as circuits execute.

---

## Mechanism Trajectories

Each mechanism can be thought of as having a **trajectory across depth**:

- **Pattern Completion**: mainly Early → Middle  
- **Induction**: Early (setup) → Middle (pattern detection) → Late (entity movement)  
- **Factual Recall**: Middle (retrieval) → Late (selection and routing) → Final (formatting/safety)  
- **Safety Enforcement**: Early (content detection) → Late (policy enforcement) → Final (refusal/redirection)

Mechanism pages (e.g., [[Mechanisms/Pattern Completion]]) should document:
- where the mechanism tends to be implemented,
- which components participate at each stage,
- which circuits realize it.

---

## Components in Multi-Layer Processing

Multi-layer processing relies on:

- **Attention heads**
  - determine where information flows within and across layers.
  - different head types activate at different depths (see [[Head Types]]).

- **MLPs**
  - create, store, and transform features.
  - often encode knowledge, intermediate states, or safety signals.

- **Residual stream**
  - carries and accumulates information across many layers.
  - allows later mechanisms to access earlier computations.

- **Layer norms and other glue**
  - stabilize and modulate contributions.

Mechanisms and circuits are patterns in how these components interact over depth.

---

## Stacks × Depth

Multi-layer processing can also be viewed as a **Stacks × Depth** grid:

- each **stack** (e.g., Pattern & Sequential, Memory & Knowledge, Safety & Policy) has a characteristic depth distribution;
- each **depth zone** has typical dominant stacks (e.g., Memory & Knowledge in Middle, Safety & Policy in Final).

See:
- [[Stacks Overview]]
- stack-specific pages under `Stacks/...`

---

## Circuits as Multi-Layer Objects

Circuits are concrete instances of multi-layer processing:

- [[Circuits/Induction Circuit]] – Early heads set up local patterns; Middle heads detect induction; Late heads move entities.  
- [[Circuits/IOI Circuit]] – spans 6–8 layers with a chain of specialized heads and MLPs.  
- [[Circuits/Safety Pipeline]] – carries safety signals from Early detection to Final refusal.

Each circuit shows:
- how information is introduced,
- how it is transformed,
- where decisions and control are applied.

---

## How to Document Multi-Layer Behavior

When creating mechanism or circuit pages, try to specify:

- **Depth profile** – which zones and approximate ranges are involved.  
- **Key layers** – if known, which specific layers in studied models are central.  
- **Component roles by depth** – which heads and MLPs act in Early vs. Middle vs. Late vs. Final.  
- **Interaction with stacks** – which stacks are dominant at each stage.

This makes it easier to compare models and generalize findings.

---

## Related pages

- [[Depth Model]]  
- [[Circuits]]  
- [[Mechanisms]]  
- [[Stacks/Composition & Integration Mechanisms]]
